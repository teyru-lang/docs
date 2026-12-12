---
title: "JSON 與 Gson 相容層"
description: "Gson 形狀的樹狀 API，以及執行期讀取類別欄位的物件綁定。"
---

Teyru 的 JSON 分成兩層：`lib/10_json.teyru` 是 Gson 的**樹狀 API**（純 Teyru，不需要
編譯器配合），`lib/19_gson.teyru` 與 `lib/27_json_binding.teyru` 是**物件綁定**——執行期
讀類別的欄位，跟 Gson 一樣。

## 樹狀 API（lib/10）

`JsonElement`、`JsonObject`、`JsonArray`、`JsonPrimitive`、`JsonNull`、
`JsonParser.parseString`、`Gson`、`GsonBuilder`、`JsonSyntaxException`，
行為對齊 Gson 2.10，包含幾個容易做錯的細節：

- `JsonNull` 繼承 `JsonElement` 而不是 `JsonPrimitive`。
- 自 0.6.2 起，`array.addAll(array)` 只追加一次原本的元素，不會深層複製物件。見 `t382_json_array_self_add`。
- 解析後的數字保留原始字面量，所以 `1e5` 印回來還是 `1e5`，不會變成 `100000.0`。
- 逸出規則照 Gson 的替換表：`"` 與 `\` 會逸出、五個短形式 `\b \t \n \f \r`、
  其餘小於 0x20 的用 `\u00xx`（小寫十六進位）、`/` **不**逸出、非 ASCII 以 UTF-8
  輸出而不是 `\u` 逸出，只有 U+2028／U+2029 例外；`<`、`>`、`&`、`=`、`'` 只在
  htmlSafe 的寫法（預設的 `new Gson()`）下逸出，`JsonElement.toString()` 不逸出。
- 空物件與空陣列在 pretty print 時保持一行（`{}`、`[]`）。

與 Gson 的差異（刻意的）：

- `JsonParser.parseString` 是嚴格的（RFC 8259）。Gson 寬鬆模式接受的 `{a:1}`、
  `'單引號'`、`01`、`+1`、`.5`、`1.`、`NaN`、`[1,]` 一律拒絕並丟
  `JsonSyntaxException`；空文件也拒絕，尾端多餘資料一律拒絕。
- `entrySet()` 回傳 `List<JsonMember>`、`keySet()` 回傳 `List<String>`（Gson 給的是
  `Set`）；`JsonMember` 的 `getKey`／`getValue` 對應 `Map.Entry`。
- 數字只到 `long`，沒有 `getAsBigDecimal`／`getAsBigInteger`。
- 數值存取器丟 `IllegalArgumentException` 而不是 `NumberFormatException`
  （前者是後者的父類別，所以 catch 父類別的程式碼不受影響；指名
  `NumberFormatException` 的 catch 攔不到它們）。

## 物件綁定（lib/19 與 lib/27）

Gson 用反射把物件綁到 JSON。這裡也是：`lib/27_json_binding.teyru` 用
`java.lang.reflect`（`lib/26_reflect.teyru`）讀類別的欄位，所以編譯器沒看過被綁定的類別
照樣綁得起來。

```teyru
import teyru.*

class Address {
  String city
  String zip
}

class Person {
  String name
  int age
  @SerializedName("home_address") Address address
}

Gson gson = new Gson()
Person p = gson.fromJson(json, Person.class)   // 不需要 cast
String out = gson.toJson(p)
```

`fromJson(s, Person.class)` 是 Gson 的 `<T> T fromJson(String, Class)`：`Class` 在這裡
不是泛型，但回傳的是方法自己的型別參數，所以呼叫點拿到的就是目標類別。綁定在第一次
用到某個類別時從類別本身建 reader／writer，每個 `Gson` 設定各留一份——排除修飾符、
`@Expose`、版本範圍、命名政策與轉接器都從那份設定讀，所以同一個類別在兩個設定不同的
`Gson` 底下可以綁出不同結果。因此：

- **不需要 cast**：`<T> T fromJson(String, Class)` 的型別參數由呼叫點決定，編譯器寫的
  cast 就是那個型別。
- **欄位型別沒有映射不是編譯錯誤**：讀到那個欄位時才失敗——不能綁的值丟
  `JsonParseException`，建不出來的類別在建構時失敗。`TY-TYP-0108`／`TY-TYP-0110` 已經
  移除。
- **綁定跟著類別走，不跟著呼叫點走**：任何類別都能在執行期綁定，包含編譯器沒看過被
  綁定的類別；欄位清單是讀類別當下的（Lombok 產生的成員也在內）。

支援的欄位型別：`String`、`boolean`/`byte`/`short`/`char`/`int`/`long`/`float`/
`double` 與其裝箱類別、enum（寫成常數名稱，讀回來比對名稱，與 Gson 相同；名字對不上
時 Gson 留 `null`，這裡丟 `JsonParseException`）、其他可綁定的類別（遞迴）、
`Object`（保留原始樹：讀進來的 `JsonObject` 原樣寫回去），以及**容器**——`List`／`Set`／
`Map`／`Deque` 等介面與其實作、陣列，容器裡的**物件元素**也綁定（元素型別由編譯器寫進
欄位描述子，`Field.getElementType()` 讀得到；反射本身仍然沒有泛型型別）。`char` 和 Gson
一樣寫成單字元字串、也從字串讀回來。

`GsonBuilder` 的旋鈕（`serializeNulls`／`setPrettyPrinting`／`setLenient`／
`setFieldNamingPolicy` 的五種政策／`excludeFieldsWithModifiers`／
`excludeFieldsWithoutExposeAnnotation`／`setVersion`）、`@Expose`／`@Since`／`@Until`／
`@SerializedName` 的過濾與改名、`JsonSerializer`／`JsonDeserializer` 轉接器
（`registerTypeAdapter`／`registerTypeHierarchyAdapter`／`@JsonAdapter`）與串流
`JsonReader`／`JsonWriter` 都在（`t166_gson_builder`、`t167_gson_annotations`、
`t168_gson_adapters`；容器是 `t157_json_collections`、`t165_json_container_elements`）。

**仍然不支援的**：元素型別只記**一層**（`List<List<Person>>` 的內層元素按文件的形狀判讀，
裡面是物件或陣列就明確拒絕；宣告為 `Object` 的元素也一樣）、陣列的 component 是
`? super` 或未定界型別變數時沒有類別可以建立陣列（該成員明確拒絕）、
`@SerializedName` 的 `alternate`（多個名稱要用**重複標註**寫，第一個是寫出用的名字，
其餘是讀入也接受的替代名）、`@JsonAdapter` 用**字串**命名轉接器類別。

### 執行期綁定

靜態型別是 `Object` 的參考（`gson.toJson(someObject)`）不需要編譯器看穿：`toJson` 讀
值自己的類別，`JsonBinding` 再從那個類別建（或取用）一份 writer——這正是 Gson 反射
給的答案。沒有任何註冊表，也沒有「為整個程式產生綁定」這種事：問到哪個類別就綁哪個
類別，用過的留在 `JsonBinding` 裡。

## 相關測試

- `tests/programs/t93_json.teyru` — 樹狀 API：逸出、數字、pretty print、往返。
- `tests/programs/t101_gson.teyru` — 物件綁定：巢狀類別、`@SerializedName`、
  缺欄位、只透過 `Object` 傳遞的類別。
- `tests/programs/t140_json_binding_edges.teyru` — 邊界：`char` 往返、`Object`
  欄位裡的樹、只透過 `Object` 傳遞的類別、enum 與未知的常數名稱。

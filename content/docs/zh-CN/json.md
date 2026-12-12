---
title: "JSON 与 Gson 兼容层"
description: "Gson 形状的树状 API，以及运行期读取类字段的对象绑定。"
---

Teyru 的 JSON 分成两层：`lib/10_json.teyru` 是 Gson 的**树状 API**（纯 Teyru，不需要
编译器配合），`lib/19_gson.teyru` 与 `lib/27_json_binding.teyru` 是**对象绑定**——运行期
读取类字段，跟 Gson 一样。

## 树状 API（lib/10）

`JsonElement`、`JsonObject`、`JsonArray`、`JsonPrimitive`、`JsonNull`、
`JsonParser.parseString`、`Gson`、`GsonBuilder`、`JsonSyntaxException`，
行为对齐 Gson 2.10，包含几个容易做错的细节：

- `JsonNull` 继承 `JsonElement` 而不是 `JsonPrimitive`。
- 从 0.6.2 起，`array.addAll(array)` 只追加一次原来的元素，不会深拷贝对象。见 `t382_json_array_self_add`。
- 解析后的数字保留原始字面量，所以 `1e5` 打印回来还是 `1e5`，不会变成 `100000.0`。
- 转义规则照 Gson 的替换表：`"` 与 `\` 会转义、五个短形式 `\b \t \n \f \r`、
  其余小于 0x20 的用 `\u00xx`（小写十六进制）、`/` **不**转义、非 ASCII 以 UTF-8
  输出而不是 `\u` 转义，只有 U+2028／U+2029 例外；`<`、`>`、`&`、`=`、`'` 只在
  htmlSafe 的写法（默认的 `new Gson()`）下转义，`JsonElement.toString()` 不转义。
- 空对象与空数组在 pretty print 时保持一行（`{}`、`[]`）。

与 Gson 的差异（刻意的）：

- `JsonParser.parseString` 是严格的（RFC 8259）。Gson 宽松模式接受的 `{a:1}`、
  `'单引号'`、`01`、`+1`、`.5`、`1.`、`NaN`、`[1,]` 一律拒绝并抛出
  `JsonSyntaxException`；空文档也拒绝，尾端多余数据一律拒绝。
- `entrySet()` 返回 `List<JsonMember>`、`keySet()` 返回 `List<String>`（Gson 给的是
  `Set`）；`JsonMember` 的 `getKey`／`getValue` 对应 `Map.Entry`。
- 数字只到 `long`，没有 `getAsBigDecimal`／`getAsBigInteger`。
- 数值访问器抛出 `IllegalArgumentException` 而不是 `NumberFormatException`
  （前者是后者的父类，所以 catch 父类的代码不受影响；指名
  `NumberFormatException` 的 catch 拦不到它们）。

## 对象绑定（lib/19 与 lib/27）

Gson 用反射把对象绑定到 JSON。这里也是：`lib/27_json_binding.teyru` 用
`java.lang.reflect`（`lib/26_reflect.teyru`）读取类的字段，所以编译器没见过被绑定的类
照样绑得起来。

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

`fromJson(s, Person.class)` 是 Gson 的 `<T> T fromJson(String, Class)`：`Class` 在这里
不是泛型，但返回的是方法自己的类型参数，所以调用点拿到的就是目标类。绑定在第一次
用到某个类时从类本身建 reader／writer，每个 `Gson` 配置各留一份——排除修饰符、
`@Expose`、版本范围、命名策略与适配器都从那份配置读，所以同一个类在两个配置不同的
`Gson` 底下可以绑出不同结果。因此：

- **不需要 cast**：`<T> T fromJson(String, Class)` 的类型参数由调用点决定，编译器写的
  cast 就是那个类型。
- **字段类型没有映射不是编译错误**：读到那个字段时才失败——不能绑的值抛
  `JsonParseException`，建不出来的类在构造时失败。`TY-TYP-0108`／`TY-TYP-0110` 已经
  移除。
- **绑定跟着类走，不跟着调用点走**：任何类都能在运行期绑定，包含编译器没见过被绑定
  的类；字段列表是读类当时的（Lombok 生成的成员也在内）。

支持的字段类型：`String`、`boolean`/`byte`/`short`/`char`/`int`/`long`/`float`/
`double` 与其装箱类型、enum（写成常量名，读回来比对名字，与 Gson 相同；名字对不上
时 Gson 留 `null`，这里抛 `JsonParseException`）、其他可绑定的类（递归）、
`Object`（保留原始树：读进来的 `JsonObject` 原样写回去），以及**容器**——`List`／`Set`／
`Map`／`Deque` 等接口与其实、数组，容器里的**对象元素**也绑定（元素类型由编译器写进
字段描述符，`Field.getElementType()` 读得到；反射本身仍然没有泛型类型）。`char` 和 Gson
一样写成单字符字符串、也从字符串读回来。

`GsonBuilder` 的旋钮（`serializeNulls`／`setPrettyPrinting`／`setLenient`／
`setFieldNamingPolicy` 的五种策略／`excludeFieldsWithModifiers`／
`excludeFieldsWithoutExposeAnnotation`／`setVersion`）、`@Expose`／`@Since`／`@Until`／
`@SerializedName` 的过滤与改名、`JsonSerializer`／`JsonDeserializer` 适配器
（`registerTypeAdapter`／`registerTypeHierarchyAdapter`／`@JsonAdapter`）与流式
`JsonReader`／`JsonWriter` 都在（`t166_gson_builder`、`t167_gson_annotations`、
`t168_gson_adapters`；容器是 `t157_json_collections`、`t165_json_container_elements`）。

**仍然不支持的**：元素类型只记**一层**（`List<List<Person>>` 的内层元素按文档的形状判读，
里面是对象或数组就明确拒绝；声明为 `Object` 的元素也一样）、数组的 component 是
`? super` 或未定界类型变量时没有类可以建数组（该成员明确拒绝）、
`@SerializedName` 的 `alternate`（多个名字要用**重复标注**写，第一个是写出用的名字，
其余是读入也接受的替代名）、`@JsonAdapter` 用**字符串**命名适配器类。

### 运行期绑定

静态类型是 `Object` 的引用（`gson.toJson(someObject)`）不需要编译器看穿：`toJson` 读
值自己的类，`JsonBinding` 再从那个类建（或取用）一份 writer——这正是 Gson 反射给出
的答案。没有任何注册表，也没有「为整个程序生成绑定」这回事：问到哪个类就绑哪个类，
用过的留在 `JsonBinding` 里。

## 相关测试

- `tests/programs/t93_json.teyru` — 树状 API：转义、数字、pretty print、往返。
- `tests/programs/t101_gson.teyru` — 对象绑定：嵌套类、`@SerializedName`、
  缺字段、只通过 `Object` 传递的类。
- `tests/programs/t140_json_binding_edges.teyru` — 边界：`char` 往返、`Object`
  字段里的树、只通过 `Object` 传递的类、enum 与未知的常量名称。

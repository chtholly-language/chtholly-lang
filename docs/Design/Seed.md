# Chtholly seed

seed 是使用 C++ 实现的种子编译器，目标提供足够的语义，保证 Chtholly 编写的编译器可以自我编译，并自我迭代，本文列出 seed 需要支持的语法和语义

## 注释与字面量

源文件后缀为`.cns` 使用UTF-8，支持以下写法：

- 行注释和块注释：`//`、`/* */`
- 整数字面量及类型后缀：`10`、`10usize`、`255u8`
- 字符、字符串和字节字面量：`'a'`、`"text"`、`b'a'`、`b"text"`
- 布尔值：`true`、`false`

`'a'` 的类型为 `char`，`b'a'` 的类型为 `u8`

字符和字符串支持 `\n`、`\r`、`\t`、`\0`、`\\`、`\u{...}` 等适用的转义

seed 的普通字符串按 UTF-8 编码，字节字面量的原始字符限 ASCII，字节字符串可以用 `\xNN` 表示任意字节

两种字符串均为静态只读字节切片 `&u8[]`，长度不包含额外的结尾 NUL

## 数据类型

| 类型 | 写法 | 复制规则 |
| --- | --- | --- |
| 有符号整数 | `i8`、`i16`、`i32`、`i64`、`isize` | Copy |
| 无符号整数 | `u8`、`u16`、`u32`、`u64`、`usize` | Copy |
| 布尔值 | `bool` | Copy |
| Unicode 标量字符 | `char` | Copy |
| unit | `()` | Copy |
| never | `!` | 无可构造的值 |
| 结构体、枚举 | `struct`、`enum` | 默认非 Copy |
| 数组 | `T[N]` | T 为 Copy 时为 Copy |
| 元组 | `(A, B)`、`(T,)` | 所有元素为 Copy 时为 Copy |
| 引用 | `&T`、`&mut T` | Copy |
| 切片 | `T[]` | 通过 `&T[]` 或 `&mut T[]` 使用 |

`(T)` 是括号中的类型，`(T,)` 才是单元素元组，切片类型 `T[]` 不按值存储或传递，必须通过引用方式进行传递

`isize` 和 `usize` 的位宽由目标平台决定，与等宽的 `i64`、`u64` 仍是不同类型

`char` 不包含 Unicode 代理区或超出 U+10FFFF 的值

无后缀整数根据当前位置的类型要求确定类型，没有类型要求时默认为 `i32`，不同具体类型之间不自动转换，使用 `as` 显式转换

## 运算

seed 支持整数算术、比较、位运算、布尔运算、赋值和复合赋值

- 算术操作数使用相同的具体整数类型
- 条件必须是 `bool`；`&&` 和 `||` 短路求值
- 溢出、除零、非法移位和不可表示的类型转换会 trap
- 有符号整数除法向零截断；最小有符号整数除以或余于 -1 会 trap
- 移位计数使用 `usize`，计数必须小于左操作数的位宽。有符号右移保留符号，左移丢弃移出位
- 需要回绕运算时，显式使用 `wrapping_add`、`wrapping_sub`、`wrapping_mul`
- 常量声明、数组长度等必须在编译期求值的位置采用相同规则，计算失败时报编译错误
- 实参和普通操作数从左到右求值，复合赋值的左侧只求值一次

`as` 在整数之间、整数与 `char` 之间转换，并检查目标范围；不能把非法 Unicode 值转为 `char`

## 变量

使用 `let` 创建不可变绑定，`var` 创建可变绑定，声明时必须初始化

~~~cns
let value = 20;
var count: i32 = 30;
count = count + 1;
~~~

`let` 创建的拥有对象，其字段初始化后不能重新赋值；`var` 创建的对象可以修改字段

绑定是否可变，与引用是否可写分别处理：

~~~cns
var value = 1;
let reference: &mut i32 = &mut value;

*reference = 2; // 可以修改目标
// reference = &mut other; // reference 是 let，不能重新绑定
~~~

## 默认复制，显式移动

普通按值使用一个位置时进行复制；类型不支持 Copy 时，必须显式使用 `move`，这里的位置包括变量、字段和解引用目标

- `copy value` 复制值，源仍可使用
- `move value` 移出值，源不能继续读取，即使该类型支持 Copy
- 临时值可以直接交付给接收方
- 传参、返回、构造字段和按值匹配使用相同规则

~~~cns
struct Person {
    age: i32;
}

let person = Person { age: 22 };
let other = move person;
// person 已移出，不能再使用

struct Number {
    value: i32;
}
impl Copy for Number {}

let first = Number { value: 10 };
let second = first;
let third = copy first;
~~~

移动只转交值及其清理责任，不对被移动值执行 Drop

没有自定义 Drop 的结构体或元组可以移出字段，剩余字段继续可用并在退出时清理；有自定义 Drop 的类型不能部分移出

不能通过借用或数组、切片索引直接移出非 Copy 元素，取出这类值使用 `replace` 或 `pop`，移出后的 `var` 可以重新赋值，`let` 不能重新初始化

## 函数与结构体

函数参数必须写类型，省略返回类型表示返回 `()`，返回非 unit 值时必须使用 `return`，不使用函数体尾表达式隐式返回

~~~cns
fn add(x: i32, y: i32) -> i32 {
    return x + y;
}

fn do_nothing() {
}
~~~

参数可以使用 `var` 修饰，允许重新赋值当前函数的形参，修改引用指向的目标由 `&mut T` 决定

~~~cns
struct Value {
    pub v: i32;
}

impl Value {
    fn new(v: i32) -> Self {
        return Self { v };
    }

    fn get(self: &Self) -> i32 {
        return self.v;
    }

    fn set(self: &mut Self, v: i32) {
        self.v = v;
    }
}

impl Copy for Value {}

var value = Value::new(10);
value.set(20);
let number = value.get();
~~~

`Self` 表示当前类型，接收者 `self: &Self` 和 `self: &mut Self` 可以简写为 `&self` 和 `&mut self`

方法调用可以按接收者类型自动借用对象；字段访问可以自动解引用一层内建引用，普通函数实参仍显式写 `&value` 或 `&mut value`

非 Copy 类型的按值方法接收者需要显式移动，写作 `(move value).method()`

声明和字段默认模块私有，使用 `pub` 对其他模块公开

## 泛型与接口

seed 支持类型参数，用于实现 `Storage<T>`、`Vec<T>`、`Option<T>` 和 `Result<T, E>` 等基础类型

~~~cns
struct Pair<T> {
    left: T;
    right: T;
}

impl<T> Copy for Pair<T> where T: Copy {}

fn duplicate<T>(value: T) -> (T, T)
where T: Copy {
    return (value, value);
}
~~~

支持使用 `interface` 声明接口，使用 `impl Interface for Type` 实现接口，并在 `where` 中约束类型参数

~~~cns
interface Equal {
    fn equal(self: &Self, other: &Self) -> bool;
}

impl Equal for Value {
    fn equal(self: &Self, other: &Self) -> bool {
        return self.v == other.v;
    }
}
~~~

`Copy` 和 `Drop` 是核心接口，实现 Copy 要求所有字段或枚举载荷均为 Copy，且类型没有自定义 Drop

## 块与 if

`{}`是一个块，块末若存在没有分号的表达式时，此表达式将作为值，空块的值为 `()`

`if` 可以作为语句或表达式，条件写在括号中，作为表达式时，正常返回值的各分支类型必须相同

没有 `else` 的 `if` 返回 `()`；`return`、`break`、`trap` 等不产生正常值的分支不影响其他分支的结果类型

~~~cns
let number = 5;

if (number >= 10) {
} else if (number >= 5) {
} else {
}

let result = if (number >= 0) { 1 } else { 0 };
~~~

## loop 与 while

`loop` 支持 `break` 和 `continue`，也可以通过 `break value` 返回值

~~~cns
var value = 0;

let result = loop {
    if (value >= 10) {
        break value;
    }
    value = value + 1;
};
~~~

同一个 loop 的各个 break 值必须同型；`break;` 不携带值

`break` 和 `continue` 作用于最近的循环，不能正常退出的 `loop` 类型为 `!`

`while` 只作为语句使用，支持 `break;` 和 `continue;`

`break value;` 只能用于 `loop`，不能用于 `while`

~~~cns
var value = 10;

while (value > 0) {
    value = value - 1;
}
~~~

## 数组与元组

~~~cns
let values = [1, 2, 3, 4, 5];
let repeated = [10; 10usize];
let empty: i32[0] = [];

let pair = (1, true);
let single: (i32,) = (10,);
let first = pair.0;
~~~

数组长度必须是编译期 `usize` 常量，空数组需要从类型标注或上下文确定元素类型；重复多个元素时，元素类型必须支持 Copy

`[expression; N]` 的初始化表达式只求值一次，N 为 0 时仍求值并清理结果；N 为 1 时不要求元素为 Copy

索引使用 `usize`，访问时检查边界，元组支持数字字段访问和解构绑定

## 切片

切片通过借用形成：`&array[range]` 得到只读切片，`&mut array[range]` 得到可写切片

~~~cns
var values = [1, 2, 3, 4, 5];

let all: &i32[] = &values[..];
let tail: &i32[] = &values[1..];
let prefix: &i32[] = &values[..3];
let inclusive: &i32[] = &values[..=3];
let middle: &i32[] = &values[1..3];
let writable: &mut i32[] = &mut values[1..3];
~~~

切片支持 `len()`、索引和继续取子切片

半开范围 `start..end` 要求 `start <= end <= len`，闭区间 `start..=end` 要求 `start <= end < len`，半开范围允许空切片

切片保留原存储的来源和权限；只读切片不能变为可写切片

## 枚举与模式匹配

~~~cns
enum Color {
    Red;
    Rgb(u8, u8, u8);
    Rgba { r: u8; g: u8; b: u8; a: u8; }
}

let color = Color::Red;

match (move color) {
    Color::Red => {
    },
    Color::Rgb(var r, g, b) => {
    },
    Color::Rgba { r, g: green, b: var blue, var a } => {
    },
}
~~~

`match` 可以作为语句或表达式，必须覆盖全部可能情况，支持枚举、结构体和元组解构、名称绑定、`var` 绑定及 `_` 忽略模式。

分支写为 `pattern => expression`，用逗号分隔；块式分支可以省略逗号，作为表达式时，正常产值的各分支类型必须相同

按值匹配遵循 Copy/Move 规则，匹配 `&value` 或 `&mut value` 时，取得的是载荷引用，不移出载荷

## Option 与 Result

基础库提供：

~~~cns
enum Option<T> {
    None;
    Some(T);
}

enum Result<T, E> {
    Ok(T);
    Err(E);
}
~~~

`Option` 表示可能没有值，`Result` 表示成功或失败

## 模块和导入

每个源文件必须以 `module` 声明模块，随后使用 `import` 导入模块或公开项

~~~cns
module mathutil;

import std::math as m;
import std::math::{add, sub};

pub fn add_util(x: i32, y: i32) -> i32 {
    return add(x, y);
}
~~~

支持模块别名和分组导入，同一次编译中的模块名必须唯一

## alias 与常量

`alias` 为类型起别名，也支持类型参数：

~~~cns
pub alias Outcome<T, E> = Result<T, E>;
~~~

支持模块常量、关联常量和局部常量，常量必须能在编译期求值

~~~cns
const COUNT: usize = 10;

struct Limits {
    const INITIAL: usize = 16;
}

fn main() -> i32 {
    const LOCAL: usize = 5;
    return 0;
}
~~~

## 引用与安全检查

`&T` 是只读路径，`&mut T` 是可写路径，两者均可复制

`&mut T` 表示共享可变，不表示独占

~~~cns
var value = 1;
let reader = &value;
let writer = &mut value;

*writer = 2;
// reader 可以读到 2
~~~

seed 需要检查：

- 引用目标在使用时仍然存活
- 复制引用、返回引用和把引用放入聚合时，保留其来源
- 移动、销毁、整体替换或容器结构修改，不破坏仍要使用的引用
- 引用最后一次使用后，可以进行原本与它冲突的操作
- 分支、循环和函数调用中的引用遵守相同规则

普通标量写入不结束位置；整体替换结构体或枚举时，指向旧字段或旧载荷的引用失效

## where 与契约

`where` 用于类型约束和函数边界上的安全规则

| 规则 | 作用 |
| --- | --- |
| `meta::from` | 描述返回值或输出中的引用可以来自哪里 |
| `meta::escape_bound` | 限制输入引用可以流向哪些输出 |
| `meta::alias` | 允许指定参数之间存在别名 |
| `meta::disjoint` | 要求指定参数的访问范围分离 |
| `meta::effect_bound` | 限制读取、写入和失效效果 |
| `meta::preserves` | 保持相应对象或结构不被撤销 |

读取、写入和失效分别使用 `meta::read`、`meta::write`、`meta::invalidate` 描述，`meta::result()` 表示函数返回值

~~~cns
fn choose<T>(a: &T, b: &T, first: bool) -> &T
where {
    meta::from(meta::result(), a, b)
} {
    return if (first) { a } else { b };
}
~~~

默认规则：

- 可写引用参数与其他引用参数的相关访问范围分离；需要允许别名时显式使用 `meta::alias`
- 返回引用只有一个输入来源时，可以省略 `from`；方法默认关联引用接收者
- 多个可能的返回来源需要显式声明
- 引用默认不保存到其他输出位置，需要保存时声明流向
- 没有显式效果上界时，按参数权限及其内部引用能力检查

这些规则也适用于聚合内部的引用，`from` 描述来源，不延长目标的存活时间

## 自动清理

seed 支持自动清理和自定义 `Drop`，其方法形式为：

~~~cns
fn drop(self: &mut Self);
~~~

- 退出作用域时，局部值按声明逆序清理
- 结构体先执行用户 Drop，再按字段声明逆序清理
- 元组按成员逆序清理，数组按索引逆序清理，枚举只清理当前变体的载荷
- 返回、break 和 continue 会清理所离开的作用域
- 返回时先计算返回值，再清理局部值；返回的引用在清理后仍须有效
- 普通赋值先计算新值，再清理被覆盖的旧值
- 已移出的值不再由原位置清理
- `trap` 立即终止，不进行异常栈展开

## 核心原语

核心原语由编译器提供，用于构建普通 Chtholly 库。只有编译器授权的核心声明能够获得这些能力

### `Storage<T>`

`Storage<T>` 拥有一段连续元素存储，并记录：

- `capacity`：最多可存放的元素数量
- `len`：已经初始化的元素数量，始终满足 `len <= capacity`

单个 Storage 的容量创建后固定，需要扩容时，由普通库创建更大的 Storage，再转移元素

Storage 不可 Copy，移动 Storage 转交存储及其中元素的拥有责任

元素不能携带外部借用，包括包装在结构体、枚举和其他元素中的借用，从 Storage 临时借出元素或切片是允许的

### 基本操作

| 操作 | 行为 |
| --- | --- |
| `try_new(capacity)` | 创建空存储，len 为 0；失败时返回分配错误 |
| `len()` | 返回已初始化元素数量 |
| `capacity()` | 返回容量 |
| `as_slice()` | 借出已初始化前缀的只读切片 |
| `as_mut_slice()` | 借出已初始化前缀的可写切片 |
| `try_push(value)` | 在末尾放入元素，不扩容；满时把 value 随失败结果交回 |
| `pop()` | 移出最后一个元素并返回 Some；空时返回 None |
| `clear()` | 逆序清理已初始化元素，len 归零，容量不变 |

零容量存储合法，访问范围由 len 决定，不能访问仅有容量但尚未初始化的位置

容量计算溢出时返回错误

`try_push` 成功时由存储接管 value，失败时由返回值接管；已经 move 的原变量不会恢复，`pop` 不对返回的元素执行 Drop

### 批量移动

`try_move_all(source, target)` 将源存储的全部元素按原顺序追加到目标，源和目标必须分离

容量足够时：

- source 的 len 变为 0
- target 的 len 增加原 source 的 len
- 两者容量不变。
- 元素只转交责任，不执行 Copy 或 Drop

容量不足时返回失败，双方的元素、长度和拥有责任保持不变，不产生部分转移

### 引用与清理

`try_push`、`pop`、`clear`、`try_move_all` 和销毁等结构操作，不能与仍要使用的旧元素引用冲突，即使操作可能失败，也按它可能改变结构的情况检查

销毁 Storage 时，先逆序清理 `[0, len)` 的元素，再释放存储，已取出或转移的元素不再由原存储清理

零大小元素同样具有长度和清理责任

### 其他核心操作

| 操作 | 行为 |
| --- | --- |
| `drop(value)` | 消耗并清理拥有值 |
| `replace(slot, value)` | 替换已初始化位置中的旧值并返回旧值，不执行旧值的 Drop |
| `swap(left, right)` | 交换两个分离位置中的值，不复制或析构 |
| `size_of<T>()` | 返回目标平台下 T 的大小 |
| `align_of<T>()` | 返回目标平台下 T 的对齐要求 |
| `trap()` | 立即终止，返回类型为 `!` |

这些操作同样检查初始化、权限和引用有效性

## 基础库与系统操作

为编写和编译自身，seed 还需要支持：

- 基于 Storage 实现的 `Vec<T>`
- 字节缓冲、文本读取与构造、整数格式化
- 字节比较、哈希和符号表
- 命令行参数
- 文件读取、写入、关闭，以及标准输出和错误输出
- 分配和 I/O 错误返回；文件读写能够处理部分进展

这些能力由核心原语和普通 Chtholly 库共同提供
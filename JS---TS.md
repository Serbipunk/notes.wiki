https://webpack.js.org/

## interactive tool

`npx tsx`



## variable initialisation


- var : function-scoped  (global object will polutes window, not recommended)
- let / const : block-scoped


## JS built in 8 data types:


```
boolean
string
number
bigint
symbol
object
undefined
null
```


## class constructor

```
class User {
  constructor(name) {
    this.name = name;
  }
}

const u1 = new User("Alice");  // ✅ 正确
const u2 = User("Alice");       // ❌ TypeError: Class constructor User cannot be invoked without 'new'
```


## never

never 类型的一个重要特点是，可以赋值给任意其他类型

```
let x: never;
let y: string = x; // ✅ OK
```

Q 所以现在typescript用来做js的接口封装是常见做法咯？
A
是的，非常常见，而且有两种场景：

1. 库作者自己写（比如 drei 这里）
库用 TypeScript 写，发布时同时输出 .js（运行）和 .d.ts（类型），用户 import 时自动获得类型提示。

2. 社区补写（针对纯 JS 的老库）
有些库本身是纯 JavaScript 写的，没有类型。社区会单独维护一个 @types/xxx 包，专门只包含 .d.ts 文件。比如：


npm install lodash          # 纯 JS，没有类型
npm install @types/lodash   # 社区补的类型声明
所以现在 JS 生态里基本是：

新库 → 直接用 TypeScript 写，自动生成 .d.ts
老库 → 靠 @types/ 补类型
你项目里用的 @react-three/drei 就是第一种，TypeScript 写的，.d.ts 是构建时自动生成的。

Q好的，有用ts写实现的么？

A有，而且现在大多数现代库都是直接用 TypeScript 写实现的。

drei 本身就是，你可以看它的源码：



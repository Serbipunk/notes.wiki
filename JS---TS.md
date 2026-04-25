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



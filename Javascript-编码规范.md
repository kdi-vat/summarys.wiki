# Javascript 编码规范


## 目录

* [JavaScript 书写规范](#基本书写)
  + [基本书写](#基本书写)
  + [变量定义](#变量定义)
  + [基本类型](#基本类型)
  + [对象与数组](#对象与数组)
  + [函数](#函数)
  + [类定义](#类定义)
  + [模块](#模块)
  + [语句](#语句)
  + [逻辑与循环](#逻辑与循环)
  + [错误处理](#错误处理)
* [组件及 JSX 书写规范](#基本规范)
  + [基本规范](#基本规范)
  + [通用约束与建议](#通用约束与建议)
  + [其他](#其他)


## JavaScript 书写规范
### 基本书写

#### 使用两个空格进行缩进
> 不要混合使用空格与制表符作为缩进

```
function hello (name) {
  console.log('hi', name)   // ✓ 正确
    console.log('hello', name)   // ✗ 错误
}
```

#### 除了缩进，不要使用多个空格
```
const id =    1234;    // ✗ 错误
const id = 1234;       // ✓ 正确
```

#### 在句末保留分号
```
const a = 'a';   // ✓ 正确
const a = 'a'  // ✗ 错误
```

#### 字符串统一使用单引号
```
console.log('hello there');
// 如果遇到需要转义的情况，请按如下三种写法书写
const x = 'hello "world"';
const y = 'hello \'world\'';
const z = `hello 'world'`;
```

#### 代码块中避免多余留白
```
if (user) {
                            // ✗ 错误
  const name = getName();
 
}
 
if (user) {
  const name = getName();   // ✓ 正确
}
```

#### 关键字后面加空格
```
if (condition) { ... }   // ✓ 正确
if(condition) { ... }    // ✗ 错误
```

#### 函数声明时括号与函数名间加空格
```
function name (arg) { ... }   // ✓ 正确
function name(arg) { ... }    // ✗ 错误

run(function () { ... })      // ✓ 正确
run(function() { ... })       // ✗ 错误
```

#### 展开运算符与它的表达式间不要留空白
```
fn(... args)    // ✗ 错误
fn(...args)     // ✓ 正确
```

#### 遇到分号时空格要后留前不留
```
for (let i = 0 ;i < items.length ;i++) {...}    // ✗ 错误
for (let i = 0; i < items.length; i++) {...}    // ✓ 正确
```

#### 代码块首尾留空格
```
if (admin){...}     // ✗ 错误
if (admin) {...}    // ✓ 正确
```

#### 圆括号间不留空格
```
getName( name )     // ✗ 错误
getName(name)       // ✓ 正确
```

#### 属性前面不要加空格
```
user .name      // ✗ 错误
user.name       // ✓ 正确
```

#### 一元运算符前面跟一个空格
```
typeof!admin        // ✗ 错误
typeof !admin        // ✓ 正确
```

#### 注释首尾留空格
```
//comment           // ✗ 错误
// comment          // ✓ 正确
 
/*comment*/         // ✗ 错误
/* comment */       // ✓ 正确
```

#### 模板字符串中变量前后不加空格
```
const message = `Hello, ${ name }`;    // ✗ 错误
const message = `Hello, ${name}`;      // ✓ 正确
```

#### 逗号后面加空格
```
// ✓ 正确
const list = [1, 2, 3, 4];
function greet (name, options) { ... }
```
```
// ✗ 错误
const list = [1,2,3,4];
function greet (name,options) { ... }
```

#### 不允许有连续多行空行
```
// ✓ 正确
const value = 'hello world';
console.log(value);
```

```
// ✓ 正确
// ✗ 错误
const value = 'hello world';



console.log(value);
```

#### 单行代码块两边加空格
```
function foo () {return true}    // ✗ 错误
function foo () { return true }  // ✓ 正确
if (condition) { return true }  // ✓ 正确
```

#### 始终将逗号置于行末
```
const obj = {
  foo: 'foo'
  ,bar: 'bar'   // ✗ 错误
};

const obj = {
  foo: 'foo',
  bar: 'bar'   // ✓ 正确
};
```

#### 点号操作符须与属性需在同一行
```
console.log('hello');  // ✓ 正确

console.
  log('hello');  // ✗ 错误

console
  .log('hello'); // ✓ 正确
```

#### 函数调用时标识符与括号间不留间隔
```
console.log ('hello'); // ✗ 错误
console.log('hello');  // ✓ 正确
```

#### 键值对当中冒号与值之间要留空白
```
const obj = { 'key' : 'value' };    // ✗ 错误
const obj = { 'key' :'value' };     // ✗ 错误
const obj = { 'key':'value' };      // ✗ 错误
const obj = { 'key': 'value' };     // ✓ 正确
```

### 变量定义

#### 使用 const/let 定义变量
> 当前作用域不需要改变的变量使用 const，反之则使用 let
```
const a = 'a';
a = 'b';   // ✗ 错误，请使用 let 定义

let test = 'test';

var noVar = 'hello, world';   // ✗ 错误，请使用 const/let 定义变量
```

#### 每个 const/let 关键字单独声明一个变量
```
// ✓ 正确
const silent = true;
let verbose = true;
 
// ✗ 错误
const silent = true, verbose = true;
 
// ✗ 错误
let silent = true,
    verbose = true;
```

#### 不要重复声明变量
```
let name = 'John';
let name = 'Jane';     // ✗ 错误
 
let name = 'John';
name = 'Jane';         // ✓ 正确
```

#### 不要使用 undefined 来初始化变量
```
let name = undefined;    // ✗ 错误
 
let name;
name = 'value';          // ✓ 正确
```

#### 对于变量和函数名统一使用驼峰命名法
```
function my_function () { }    // ✗ 错误
function myFunction () { }     // ✓ 正确

const my_var = 'hello';           // ✗ 错误
const myVar = 'hello';            // ✓ 正确
```

#### 不要定义未使用的变量
```
function myFunction () {
  const result = something()   // ✗ 错误
}
```

#### 避免将变量赋值给自己
```
name = name   // ✗ 错误
```

### 基本类型

#### 字符串拼接操作符 (Infix operators) 之间要留空格
```
// ✓ 正确
const x = 2;
const message = 'hello, ' + name + '!';
```

```
// ✗ 错误
const x=2;
const message = 'hello, '+name+'!';
```

#### 不要使用多行字符串
```
const message = 'Hello \
                 world';     // ✗ 错误
```

#### 检查 NaN 的正确姿势是使用 isNaN()
```
if (price === NaN) { }      // ✗ 错误
if (isNaN(price)) { }       // ✓ 正确
```

#### 用合法的字符串跟 typeof 进行比较操作
```
typeof name === undefined;       // ✗ 错误
typeof name === 'undefined';     // ✓ 正确
```

### 对象与数组

#### 对象中定义了存值器，一定要对应的定义取值器
```
const person = {
  set name (value) {    // ✗ 错误
    this._name = value
  }
};
 
const person = {
  set name (value) {
    this._name = value
  },
  get name () {         // ✓ 正确
    return this._name
  }
};
```

#### 使用数组字面量而不是构造器
```
const nums = new Array(1, 2, 3);   // ✗ 错误
const nums = [1, 2, 3];            // ✓ 正确
```

#### 不要解构空值
```
const { a: {} } = foo;         // ✗ 错误
const { a: { b } } = foo;      // ✓ 正确
```

#### 对象字面量中不要定义重复的属性
```
const user = {
  name: 'Jane Doe',
  name: 'John Doe'    // ✗ 错误
}
```

#### 不要扩展原生对象
```
Object.prototype.age = 21     // ✗ 错误
```

#### 外部变量不要与对象属性重名
```
let score = 100;
function game () {
  score: while (true) {      // ✗ 错误
    score -= 10
    if (score > 0) continue score
    break
  }
}
```

#### 对象属性换行时注意统一代码风格
```
const user = {
  name: 'Jane Doe', age: 30,
  username: 'jdoe86'            // ✗ 错误
};
 
const user = { name: 'Jane Doe', age: 30, username: 'jdoe86' };    // ✓ 正确
 
const user = {
  name: 'Jane Doe',
  age: 30,
  username: 'jdoe86'
};
```

#### 避免使用不必要的计算值作对象属性
```
const user = { ['name']: 'John Doe' };   // ✗ 错误
const user = { name: 'John Doe' };       // ✓ 正确
```

### 函数

#### 避免使用 arguments.callee 和 arguments.caller
```
function foo (n) {
  if (n <= 0) return;
 
  arguments.callee(n - 1);   // ✗ 错误
}
 
function foo (n) {
  if (n <= 0) return;
 
  foo(n - 1);
}
```

#### 不要使用 eval()
```
eval( "var result = user." + propName );   // ✗ 错误
const result = user[propName] ;            // ✓ 正确
```

#### 注意隐式的 eval()
```
setTimeout("alert('Hello world')");                   // ✗ 错误
setTimeout(function () { alert('Hello world') });     // ✓ 正确
```

#### 嵌套的代码块中禁止再定义函数
```
if (authenticated) {
  function setAuthUser () {}    // ✗ 错误
}
```

#### 禁止使用 Function 构造器
```
const sum = new Function('a', 'b', 'return a + b');    // ✗ 错误
```

#### 禁止使用 Object 构造器
```
let config = new Object();   // ✗ 错误
```

#### 自调用匿名函数 (IIFEs) 使用括号包裹
```
const getName = function () { }();     // ✗ 错误
 
const getName = (function () { }());   // ✓ 正确
const getName = (function () { })();   // ✓ 正确
```

### 类定义

#### 类名要以大写字母开头
```
class animal {}
const dog = new animal();    // ✗ 错误
 
class Animal {}
const dog = new Animal();    // ✓ 正确
```

#### 避免对类名重新赋值
```
class Dog {};
Dog = 'Fido';    // ✗ 错误
```

#### 子类的构造器中一定要调用 super
```
class Dog {
  constructor () {
    super();   // ✗ 错误
  }
};
 
class Dog extends Mammal {
  constructor () {
    super();   // ✓ 正确
  }
};
```

#### 使用 this 前请确保 super() 已调用
```
class Dog extends Animal {
  constructor () {
    this.legs = 4;     // ✗ 错误
    super();
  }
}
```

#### 无参的构造函数调用时要带上括号
```
function Animal () {}
const dog = new Animal;    // ✗ 错误
const dog = new Animal();  // ✓ 正确
```

#### new 创建对象实例后需要赋值给变量
```
new Character();                     // ✗ 错误
const character = new Character();   // ✓ 正确
```

### 模块

#### 同一模块有多个导入时一次性写完
```
import { myFunc1 } from 'module';
import { myFunc2 } from 'module';           // ✗ 错误
 
import { myFunc1, myFunc2 } from 'module';  // ✓ 正确
```

#### import, export 和解构操作中，禁止赋值到同名变量
```
import { config as config } from './config';     // ✗ 错误
import { config } from './config';               // ✓ 正确
```

### 语句

#### 避免在 return 语句中出现赋值语句
```
function sum (a, b) {
  return result = a + b;     // ✗ 错误
}
```

#### 禁止使用 with
```
with (val) {...}    // ✗ 错误
```

#### 不要随意更改关键字的值
```
let undefined = 'value';     // ✗ 错误
```

#### return，throw，continue 和 break 后不要再跟代码
```
function doSomething () {
  return true;
  console.log('never called');     // ✗ 错误
}
```

### 逻辑与循环

#### 始终使用 === 替代 ==
> 例外： obj == null 可以用来检查 null || undefined
```
if (name === 'John')   // ✓ 正确
if (name == 'John')    // ✗ 错误
```
```
if (name !== 'John')   // ✓ 正确
if (name != 'John')    // ✗ 错误
```

#### 避免将变量与自己进行比较操作
```
if (score === score) {}   // ✗ 错误
```

#### if/else 关键字要与花括号保持在同一行
```
// ✓ 正确
if (condition) {
  // ...
} else {
  // ...
}
```

```
// ✗ 错误
if (condition)
{
  // ...
}
else
{
  // ...
}
```

#### 多行 if 语句的的括号不能省略
```
// ✓ 正确
if (options.quiet !== true) console.log('done');
```
```
// ✓ 正确
if (options.quiet !== true) {
  console.log('done');
}
```
```
// ✗ 错误
if (options.quiet !== true)
  console.log('done')
```

#### 对于三元运算符 ? 和 : 与他们所负责的代码处于同一行
```
// ✓ 正确
const location = env.development ? 'localhost' : 'www.api.com';
 
// ✓ 正确
const location = env.development
  ? 'localhost'
  : 'www.api.com';
 
// ✗ 错误
const location = env.development ?
  'localhost' :
  'www.api.com';
```

#### 请书写优雅的条件语句（avoid Yoda conditions）
```
if (42 === age) { }    // ✗ 错误
if (age === 42) { }    // ✓ 正确
```

#### 避免使用常量作为条件表达式的条件（循环语句除外）
```
if (false) {    // ✗ 错误
  // ...
}
 
if (x === 0) {  // ✓ 正确
  // ...
}
 
while (true) {  // ✓ 正确
  // ...
}
```

#### 如果有更好的实现，尽量不要使用三元表达式
```
let score = val ? val : 0;     // ✗ 错误
let score = val || 0;          // ✓ 正确
```

#### switch 语句中不要定义重复的 case 分支
```
switch (id) {
  case 1:
    // ...
  case 1:     // ✗ 错误
}
```

#### 避免不必要的布尔转换
```
const result = true;
if (!!result) {   // ✗ 错误
  // ...
}
 
const result = true;
if (result) {     // ✓ 正确
  // ...
}
```

#### 避免使用逗号操作符
```
if (doSomething(), !!test) {}   // ✗ 错误
```

### 错误处理

#### 不要丢掉异常处理中 err 参数
```
// ✓ 正确
run(function (err) {
  if (err) throw err;
  window.alert('done');
})
```
```
// ✗ 错误
run(function (err) {
  window.alert('done');
})
```

#### catch 中不要对错误重新赋值
```
try {
  // ...
} catch (e) {
  e = 'new value';             // ✗ 错误
}
 
try {
  // ...
} catch (e) {
  const newVal = 'new value';  // ✓ 正确
}
```

#### 用 throw 抛错时，抛出 Error 对象而不是字符串
```
throw 'error';               // ✗ 错误
throw new Error('error');    // ✓ 正确
```

#### finally 代码块中不要再改变程序执行流程
```
try {
  // ...
} catch (e) {
  // ...
} finally {
  return 42;     // ✗ 错误
}
```

#### 使用 Promise 一定要捕捉错误
```
asyncTask('google.com').catch(err => console.log(err));   // ✓ 正确
```

## 组件及 JSX 书写规范

### 基本规范

#### 单引号
> JSX 属性均使用单引号
```
class MyComponent extends Component {
  render () {
    return (
      <View className='test'>                     // ✓ 正确
        <Text className="test_text">12</Text>     // ✗ 错误
      </View>
    )
  }
}
```

#### 对齐方式
> 多个属性，多行书写，每个属性占用一行，标签结束另起一行
```
//bad
<Foo superLongParam='bar'
     anotherSuperLongParam='baz' />

// good
<Foo
  superLongParam='bar'
  anotherSuperLongParam='baz'
/>

// 如果组件的属性可以放在一行就保持在当前一行中
<Foo bar='bar' />

// 多行属性采用缩进
<Foo
  superLongParam='bar'
  anotherSuperLongParam='baz'
>
  <Quux />
</Foo>
```

#### 空格使用
```
// bad
<Foo/>

// very bad
<Foo                 />

// bad
<Foo
 />

// good
<Foo />
```

#### 属性书写
```
// bad
<Foo
  UserName='hello'
  phone_number={12345678}
/>

// good
<Foo
  userName='hello'
  phoneNumber={12345678}
/>
```

#### JSX 与括号
```
// bad
render () {
  return <MyComponent className='long body' foo='bar'>
           <MyChild />
         </MyComponent>
}

// good
render () {
  return (
    <MyComponent className='long body' foo='bar'>
      <MyChild />
    </MyComponent>
  );
}

// good
render () {
  const body = <div>hello</div>
  return <MyComponent>{body}</MyComponent>
}
```

#### 标签
> 当标签没有子元素时，始终时候自闭合标签
```
// bad
<Foo className='stuff'></Foo>

// good
<Foo className='stuff' />
```

> 如果控件有多行属性，关闭标签要另起一行
```
// bad
<Foo
  bar='bar'
  baz='baz' />

// good
<Foo
  bar='bar'
  baz='baz'
/>
```

### 通用约束与建议

#### 推荐使用对象解构的方式来使用 state、props
```
class MyComponent extends Component {
  state = {
    myTime: 12;
  }
  render () {
    const { isEnable } = this.props;     // ✓ 正确
    const { myTime } = this.state;       // ✓ 正确
    return (
      <View className='test'>
        {isEnable && <Text className='test_text'>{myTime}</Text>}
      </View>
    )
  }
}
```

#### map 循环时请给元素加上 key 属性
```
list.map(item => {
  return (
    <View className='list_item' key={item.id}>{item.name}</View>
  )
})
```

#### 不要定义没有用到的 state
```
class MyComponent extends Component {
  state = {
    myTime: 12,
    noUsed: true   // ✗ 没有用到
  }
  
  render () {
    const { myTime } = this.state;
    return (
      <View className='test'>
        <Text className='test_text'>{myTime}</Text>
      </View>
    )
  }
}
```

#### 组件最好定义 defaultProps
```
class MyComponent extends Component {

  static defaultProps = {
    isEnable: true
  }
  
  state = {
    myTime: 12
  }
  
  render () {
    const { isEnable } = this.props;
    const { myTime } = this.state;

    return (
      <View className='test'>
        {isEnable && <Text className='test_text'>{myTime}</Text>}
      </View>
    )
  }
}
```

#### 值为 true 的属性可以省略书写值
```
<Hello personal />
<Hello personal={false} />
```

#### JSX 属性或者表达式书写时需要注意空格
```
<Hello name={ firstname } />   // ✗ 错误
<Hello name={ firstname} />   // ✗ 错误
<Hello name={firstname } />   // ✗ 错误
<Hello name={{ firstname: 'John', lastname: 'Doe' }} />      // ✓ 正确
```

#### 使用箭头函数来获取本地变量
```
function ItemList(props) {
  return (
    <ul>
      {props.items.map((item, index) => (
        <Item
          key={item.key}
          onClick={() => doSomethingWith(item.name, index)}
        />
      ))}
    </ul>
  );
}
```

#### 如果 state 依赖 props，在 constructor 中定义
```
class Bar extends Component {
    constructor(props) {
        super(props);   // must be called first
        this.state = {
            value: props.value,
        };
    }
}
```

#### 不要使用 mixins
Mixins 会增加隐式的依赖，导致命名冲突，并且会以雪球式增加复杂度。在大多数情况下Mixins可以被更好的方法替代，如：组件化，高阶组件，工具模块等。  
See the [mixins considered harmful](https://facebook.github.io/react/blog/2016/07/13/mixins-considered-harmful.html) blog post for details of how to convert mixins to higher order components.

#### React 组件生命周期顺序
```
class Foo extends Component {
    // Static properties
    static defaultProps = {}

    // The `constructor` method
    constructor() {
        super();
    }

    // Instance properties
    state = { hi: 5}

    // Flow `state` annotation
    // NOTE: `state` is special. All other Flow annotations live below.
    state: { hi: number }

    // React lifecycle hooks.
    // They should follow their chronological ordering:
    // 1. componentWillMount
    // 2. componentDidMount
    // 3. componentWillReceiveProps
    // 4. shouldComponentUpdate
    // 5. componentWillUpdate
    // 6. componentDidUpdate
    // 7. componentWillUnmount
    componentDidMount() { ... }

    // All other Flow annotations
    props: { ... }
    someRandomData: string,

    // All other instance methods
    handleClick = (e) => { ... }

    // Finally, the render method
    render() { ... }
}
```

#### 无状态组件
> 编写组件优先考虑无状态组件（函数式组件）
```
import React from 'react';

const propTypes = { message: React.PropTypes.string };

export default function Foo({ message }) {
    return <div>Foo {message}</div>;
}
```

#### render 方法必须有返回值

















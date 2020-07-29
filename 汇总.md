# 关于css给html，body添加 {height: 100%}的问题

浏览器会自动给html和body分配最大的宽度，但是不会自动分配高度，高度会由子元素给撑起来。

如果子元素需要依赖父元素的高度，那么必须给向上的依赖确定高度 body{height: 100%} -> html{height: 100%} -> 浏览器的高度。

参考：https://www.cnblogs.com/huashanqingzhu/p/8572623.html


# es5里作用域
### 一共有两种作用域
> 全局作用域

1. 直接编写在script标签中的JS代码，都是全局作用域
2. 全局作用域在页面打开时创建，在页面关闭时销毁
3. 在全局作用域中有个全局对象**window**，它代表的是一个浏览器的窗口，它由浏览器创建，我们可以直接使用。
4. 在全局作用域中，创建的变量都会作为window对象属性保存，创建的函数都会作为window对象的方法保存。
5. 全局作用域中的变量都是全局变量，在页面的任意部分都可以访问到

[参考链接-b站](https://www.bilibili.com/video/BV1YW411T7GX?p=58)

> 函数作用域
1. 调用函数时创建函数作用域，函数执行完毕后，函数作用域销毁
2. 每调用一次函数就会创建一个新的函数作用域，它们之间是互相独立的
3. 在函数作用域中可以访问到全局作用域的变量，在全局作用域中无法访问到函数作用域的变量
4. 当函数作用域操作一个变量时，它会先在自身的作用域中寻找，如果有就直接使用；如果没有，则向上一级作用域中寻找，直到找到全局作用域。如果全局作用域中依然没有找到，则会报错 ReferenceError
5. 在函数中要访问全局变量可以使用window对象

[参考链接-b站](https://www.bilibili.com/video/BV1YW411T7GX?p=59)

# 关于变量声明

例子： `var a = b = c = 10`  ==  `var a;  a = b = c = 10` ，因此只有变量a是通过var声明的，不能跨函数访问。b和c则因为没有通过var声明，所以是全局变量。

var : 没有作用域，但是不能够跨函数。
let / const : 具有作用域，不能跨函数。

# 关于函数提升

函数表达式是不会提升。 `const fn = () => {}`


# js 变量声明

js基本数据类型`null/undefined/Number/Boolean/String`等声明后，是保存在栈内存里，是相互独立的。
![基本数据类型声明](https://raw.githubusercontent.com/Irving0601/remark/master/images/%E5%8F%98%E9%87%8F%E7%9A%84%E5%A3%B0%E6%98%8E%E6%83%85%E5%86%B5-1.png)

js引用类型`Object`声明后，是会在堆内存里新建一个内存来存放相应的属性值。
![对象声明](https://raw.githubusercontent.com/Irving0601/remark/master/images/%E5%8F%98%E9%87%8F%E7%9A%84%E5%A3%B0%E6%98%8E%E6%83%85%E5%86%B5-2.png)

# js 判断对象是否是数组/对象的元素/属性

格式： (变量 in 对象)

当‘对象’是数组时：“变量”指的是数组的“索引”；

当‘对象’为对象是，“变量”指的是对象的“属性”。

`let arrs = ['a', 'b', 'c']`

`console.log('b' in arrs) // false`

`console.log(2 in arrs) // true --- 变量为数组索引`

`let obj = {
   a: 'one',
   b: 'two',
   c: 'three'
}`

`console.log(2 in obj) // false`

`console.log('a' in obj) // true --- 变量为对象属性`

# 函数形参传值问题

假如有两个函数 ：

`const add = (num) => { return num + 1 }`

`const fn = (arg) => {console.log(arg)}`

请问以下函数传值有什么区别？

`fn(add)` 和 `fn(add(1))`

答案：

`fn(add)` // '(num) => {return num + 1}' ==> 传的是函数对象，相当于直接使用函数对象

`fn(add(1))` // '2' ==> 传的值是调用函数，相当于使用函数的返回值

# Vue - new Vue 实例化里的方法

`var vm = new Vue ({`

`  el: "#app",`


`  data: {},`

`  methods: {},`

`  filters: {},`

`  directives: {},`

`  //钩子函数`  
`  beforeCreate() {},`

`  created() {},`

`  beforeMount() {},`

`  mounted() {},`

`  beforeUpdate() {},`

`  updated() {},`

`  beforeDestroy() {},`

`  destroyed() {}`

`})`
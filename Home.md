1. ### 关于css给html，body添加 {height: 100%}的问题

浏览器会自动给html和body分配最大的宽度，但是不会自动分配高度，高度会由子元素给撑起来。

如果子元素需要依赖父元素的高度，那么必须给向上的依赖确定高度 body{height: 100%} -> html{height: 100%} -> 浏览器的高度。

参考：https://www.cnblogs.com/huashanqingzhu/p/8572623.html


# 关于变量声明

例子： `var a = b = c = 10`  ==  `var a;  a = b = c = 10` ，因此只有变量a是通过var声明的，不能跨函数访问。b和c则因为没有通过var声明，所以是全局变量。

var : 没有作用域，但是不能够跨函数。
let / const : 具有作用域，不能跨函数。

# 关于函数提升

函数表达式是不会提升。 `const fn = () => {}`


# js 基础

js基本数据类型`null/undefined/Number/Boolean/String`等声明后，是保存在栈内存里，是相互独立的。


js引用类型`Object`声明后，是会在堆内存里新建一个内存来存放相应的属性值。


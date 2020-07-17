1. ### 关于css给html，body添加 {height: 100%}的问题

浏览器会自动给html和body分配最大的宽度，但是不会自动分配高度，高度会由子元素给撑起来。

如果子元素需要依赖父元素的高度，那么必须给向上的依赖确定高度 body{height: 100%} -> html{height: 100%} -> 浏览器的高度。

参考：https://www.cnblogs.com/huashanqingzhu/p/8572623.html
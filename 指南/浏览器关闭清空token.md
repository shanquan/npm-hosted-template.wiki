如果不考虑兼容旧方案，将`token`写入的存储方案从`LocalStorage`改为`sessionStorage`即可，类似OA方案；

前提：默认当前页打开菜单链接

代码：`src/App.vue`文件添加`onbeforeunload`：
```js
mounted(){
    window.onresize = ()=>{
      this.$root.screenSize = document.documentElement.clientWidth+'*'+document.documentElement.clientHeight;
    };
    window.onbeforeunload = ()=>{
      this.$root.logout();
    }
  }
```

注意： 某些浏览器存在不兼容的情况，如果强制要求清空的话，则所有页面设置均不缓存`token`，这种情况可能存在的问题是每次页面刷新也需要重新登录

区别刷新的方案：<https://blog.csdn.net/robin90814/article/details/90603369>

参考[eoms项目](http://10.12.5.188:10023/appdev/eoms/)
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

### localStorage兼容方案参考
登录后，有些系统要求监听浏览器的关闭/刷新事件，并执行一些操作或者调用接口，比如`EOMS`要求关闭浏览器时，退出当前登录，并记录当前所有用户的在线数量。
`App.vue`中添加如下代码：
```vue
mounted(){
    window.addEventListener('beforeunload', e => this.beforeunloadHandler(e));
    window.addEventListener('unload', e => this.unloadHandler(e));
},

destroyed() {
    window.removeEventListener('beforeunload', e => this.beforeunloadHandler(e));
    window.removeEventListener('unload', e => this.unloadHandler(e))};
}

methods:{
    beforeunloadHandler(){
       this._beforeUnload_time=new Date().getTime();
    },

    unloadHandler(e){
       this._gap_time=new Date().getTime()-this._beforeUnload_time;
       //判断是窗口关闭还是刷新
       if(this._gap_time<=5){
         //如果是登录状态，关闭窗口前，移除用户
          this.logout();
       }
    }
}
```
【注意】以上方法只针对整个系统只有一个窗口的情况下有效，比如`EOMS`、`EPLM`（除了预览新窗口页面、高级搜索点击进入新窗口页面），像`FLAMES`这种每个菜单一个新窗口页面的就不适用。
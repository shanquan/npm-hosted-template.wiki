以下方式已弃用，推荐前端新的`routes`和`langs`自动加载方案，直接在`views`中根据模块和项目进行文件夹区分即可，参考[FLAMES前端routers优化与分支合并注意事项](http://10.12.5.188:10023/appdev/mes3/-/wikis/FLAMES前端routers优化与分支合并注意事项)

### ~~配置示例~~

vue.config.js
```javascript
process.env.VUE_APP_DEV = "http://10.12.5.188:20003/"
process.env.VUE_APP_PRO = "http://10.12.5.188:20008/"
process.env.VUE_APP_LOCAL = "http://127.0.0.1:10020/"

process.env.VUE_APP_CODE = "BYD_FLAMES"
process.env.VUE_APP_PRE_URL = "mes/api/"
process.env.VUE_APP_MENU_ROOT = "web"

process.env.VUE_APP_MENU_MOBILE = "pda"
process.env.VUE_APP_ID = "com.byd.flames"
process.env.VUE_APP_VERSION = "V0.0.1"
// 客户端工序程序对应路由前缀，或许也可以用与表明系统事业部，比如十四部：Flames.Div14
process.env.VUE_APP_PREFIXTYPE = "Flames.Web"
// 分模块的路由数组打包配置，逗号分隔。移动模式下建议仅打包pda或client即可
process.env.VUE_APP_ROUTE_CONFIG = "web,pda" // client
```

router.js或router/index.js
说明：除设置不同平台打包不同路由组件外，还可支持将制定项目的路由组件整理在独立的router文件中根据配置打包，可精简前端项目打包文件
```js
//...
import web from './router.web'
import pda from './router.pda'
import client from './router.client'

Vue.use(Router)

let routers = [];

if(process.env.VUE_APP_ROUTE_CONFIG==undefined){
    routers = routers.concat(web.router,pda.router)
}else{
    if(process.env.VUE_APP_ROUTE_CONFIG.split(',').includes('pda'))
    routers = routers.concat(pda.router)
    if(process.env.VUE_APP_ROUTE_CONFIG.split(',').includes('web'))
    routers = routers.concat(web.router)
    if(process.env.VUE_APP_ROUTE_CONFIG.split(',').includes('client'))
    routers = routers.concat(client.router)
}

export default new Router({
    mode: 'history',
    base: process.env.BASE_URL,
    routes: [
    //...
    ].concat(routers)
})

```

另一种优化项目打包的方式，合理设置webpack的`webpackChunkName`，将相同模块、项目的组件打包在同一个文件中。


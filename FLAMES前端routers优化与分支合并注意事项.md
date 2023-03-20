为减少`router.js`修改合并冲突，FLAMES前端框架路由优化为支持自动合并`routers`下所有`router.xx.js`（公共）和`views`下所有router.xx.js（页面），[参考代码提交](http://10.12.5.188:10023/appdev/mes3/commit/1cad0c5b3752247ff0c6ece728e7a691f96f65e9),说明如下：
1. `src/router.*.js`文件统一移动到`routers`文件夹下，且router文件里的`./`路径统一更新为`@/`;
2. `routers/index.js`默认会自动加载`routers`下和`views`下所有文件命名符合`router.*.js`格式的文件路由配置，所以推荐新页面开发时，创建子文件夹，包含`xx.vue`和`router.xx.js`

`Login.vue`文件获取项目列表接口的传参`hostname`自动判断，开发环境使用`process.env.VUE_APP_DEV`，发布环境使用`window.location.host`

`main.js`文件添加`checkParams`函数用于判断报表查询和导出时参数是否为空，默认所有新增页面都需要添加，代码合并时需评审
### 环境变量配置
前端环境变量包括多种，部分同时需要代码和`vue.config.js`中使用的变量以`VUE_APP_`开头配置，前端模板项目`template`新增本地环境变量配置文件，参考配置示例：[.env.xy](http://10.12.5.188:10023/appdev/npm-hosted/template/blob/template/.env.xy)

`vue.config.js`默认使用`.env`文件的环境变量配置，本地环境使用`.env.local`，新增环境`xy`使用`.env.xy`配置，指定环境命令：`npm run serve -- --mode xy`或`npm run build -- --mode xy`

代理配置也可以在`.env`文件中配置，以下本地服务联调配置建议参考`template`模板项目的方式更新

### ~~后端使用本地服务联调[旧版]~~
前端代码修改`vue.config.js`中的`devServer.proxy`如下：
```js
process.env.VUE_APP_DEV = "http://10.12.5.188:20003/"
process.env.VUE_APP_LOCAL = "http://127.0.0.1:10020/"
//...
proxy: {
            '/user/*': {
                target: process.env.VUE_APP_DEV,
                ws: true,
                changeOrigin: true,
                // proxyTimeout: 60000,
                // onProxyReq: (proxyReq)=>{
                //     console.log(proxyReq.getHeader('host')+proxyReq.path)
                // }
            },
            '/zatanna//*': {
                target: process.env.VUE_APP_LOCAL,
                changeOrigin: true,
                pathRewrite: {
                     "^/zatanna": '/'
                 }
            }
        }
```
前端代码使用测试服务器配置如下：
```js
process.env.VUE_APP_DEV = "http://10.12.5.188:20003/"
process.env.VUE_APP_LOCAL = "http://127.0.0.1:10020/"
//...
proxy: {
            '/user/*': {
                target: process.env.VUE_APP_DEV,
                ws: true,
                changeOrigin: true
            },
            '/zatanna//*': {
                target: process.env.VUE_APP_DEV,
                changeOrigin: true
            }
        }
```
说明：这种方式下所有接口均经过`nodejs`进行了一次代理，所以加载慢的接口`timeout`时间不再是axios里的配置值，需要增加配置devServer里的timeout

### 直接使用axios
`api.js export`中添加了`axios`, 建议不必再修改`api.js`文件中的`MODLES`或新增请求方法(容易引起合并冲突)，可直接使用`this.$http.axios`发起请求：
```vue
// getPage\getList等公共接口方法，传递路径前缀(如ms_url)调用
this.$http.getList(`${this.$http.ms_url}standardUph`, formParams)
.then((response) => {
    this.list = response.DATA;
});
// 以saveRouteFlow接口为例，直接使用axios调用：
this.$http.axios.post(`${this.$http.mes_url}mesRoute/saveRouteFlow`, data).then(res=>{})

```

### POST方法实现excel导出
对于参数中存在`textarea`多行输入的导出接口，因为GET方法存在内容长度限制，所以建议使用POST方法实现导出，请求时设置`responseType: 'blob'`, 获取数据后利用`<a>`实现下载导出，示例如下：
```md
// template
<a id="aExport" href="#" target="_blank" class="hide"></a>
// js
this.$http.showLoading = true; // 防止用户重复操作导出
this.$http.axios.post(`${this.$http.mes_url}mesTraceabilityReport/exportNew`,formParams,{
        responseType: 'blob'
      }).then(res=>{
          const blob = new Blob([res])
          let $a = document.getElementById("aExport")
          $a.download = 'traceability报表.xlsx'
          $a.href = URL.createObjectURL(blob)
          $a.click()
          URL.revokeObjectURL($a.href);
      })
```

设置`responseType: 'blob'`后的响应默认是`blob`格式，如果接口报错返回的`json`数据也会以`blob`格式返回导致无法捕获报错信息，需要在响应拦截器中将`blob`转换为`json`格式后再读取报错信息展示，代码参考如下：[ref commit](http://10.12.5.188:10023/appdev/npm-hosted/template/commit/cb7add339a9c35402ed2df09dab9f0662aa77684)
```js
// src/api.js
// ...
axios.interceptors.response.use(function(response) {
// ...
if (response.request.responseType == 'blob' && response.headers['content-type'].indexOf('application/json') > -1) {
                const reader = new FileReader();
                reader.readAsText(response.data, 'utf-8');
                reader.onload = function() {
                    try {
                        response.data = JSON.parse(reader.result);
                    } catch (e) {
                        response.data.CODE = -2;
                        response.data.MESSAGE = "json解析错误：" + e.toString();
                    }
                    execErr();
                }
                return Promise.reject(response.data);
            } else {
                execErr();
                return Promise.reject(response.data);
            }
//...
},function(error) {
// 控制台打印error
// console.info([error]) 
// ...
if (error.response) {
            code = error.response.status;
            // 处理解析blob请求报错json
            if(error.response.request.responseType == 'blob'){
                const reader = new FileReader();
                reader.readAsText(error.response.data, 'utf-8');
                reader.onload = function() {
                    try {
                        error.response.data = JSON.parse(reader.result);
                    } catch (e) {
                        error.response.data.CODE = -2;
                        error.response.data.MESSAGE = "json解析错误：" + e.toString();
                    }
                    if (Api.showError&&error.config.headers.showError!==false)
                        showErrMsg(`${method}:${code}`, code == 0 ? i18n.t('L00035') : error.response.data.message||error.message)
                    Api.showError = true;
                }
                return Promise.reject(error.response.data);
            }
        }
// ...
})
```

### 接口配置
`showError`用于配置接口异常是否执行统一拦截器报错，默认`true`。如某个接口不需要执行统一拦截器，配置为`false`;

`showLoading`用于配置接口请求过程中是否显示加载框，默认`false`, 如某个接口请求延时较大，可设置为`true`, 显示加载框优化用户体验；

一种通过`this.$http`配置，写法简单，大多都使用这种，不过页面首次自动加载时可能无效，示例：
```js
this.$http.showError = false;
this.$http.axios.post("user/exi/mesSysMsg/getList", data).then((res) => {
            // ...
          })
```
另一种通过在请求`headers`中添加配置，页面首次加载时建议采用此种方式配置，示例：
```js
this.$http.axios.post("user/exi/mesSysMsg/getList", data ,{
            headers: {
                'showError': false
            }
          }).then((res) => {
            // ...
          })
```

### promptError配置
`api.js`中的`promptError`配置用于接口报错后的处理方式，web模式（系统默认）为`true`,即自动弹窗报错，~~如不需要弹窗报错则将接口名称加入`BYPASS`数组中；~~ (新模板中已取消BYPASS，改为手动设置showError)

客户端模式，为方便报错后快速扫描，`promptError`配置改为`false`, 即客户端模式下所有接口报错都改为提示框，不影响扫描操作，示例如下：
```js
this.$http.showLoading = true // 显示加载框
this.$http.showError = false // 不在拦截器中提示错误，需要手动处理错误
this.$http.login(user).then(response => {
//...RESULT:PASS，正常流程
}).catch(err=>{
//...异常
// 如果CODE==-1, 提示接口报错
   this.errMsg = `api/login${this.$t("L00034")}: ${err.MESSAGE}`
// 如果CODE>=0, 提示请求失败
   this.errMsg = `api/login:${err.CODE}: ${err.MESSAGE}`
});
/**
 * 异常捕获err格式如下：
 * {
 * "CODE",
 * "MESSAGE",
 * "URL"
 * }
 * CODE类型说明：
 * CODE: 0 或404,500等，服务器或网络连接问题
 * CODE: -1 接口报错，RESULT:FAIL
 * CODE: -2 JSON解析错误，返回非JSON格式
 */
```

PDA模式，headers中添加playPassAudio和playFailAudio配置支持接口成功/失败提示音频
```js
this.$http.axios.post("user/exi/mesSysMsg/getList", data ,{
            headers: {
                'playPassAudio': true,
                'playFailAudio': true,
            }
          }).then((res) => {
            // ...
          })
```

### async/await
使用`async/await`语法糖，可同步方式写异步调用，示例：
```js
async function login(){
    let res1 = await this.$http.login();
    // 如果报错，后面不会执行
    console.log(res1);
    let res2 = await this.$http.getConfig();
    console.log(res2);
}
```

### axios创建实例
ref: <http://www.axios-js.com/zh-cn/docs/#创建实例>

```js
import axios from 'axios'
const axiosIns = axios.create({
  baseURL: '/',
  headers: {'Content-Type': 'application/json'}
})
axiosIns.post().then()
```

MES2.0接口响应头已添加`access-control-allow-origin:*`，浏览器调用仍报`CORS`错误：`Request header field baseurl is not allowed by Access-Control-Allow-Headers in preflight response`，需要删除特殊请求头
```js
import axios from 'axios'
// 创建实例并删除flames请求头
const axiosIns = axios.create({
  transformRequest: [function (data, headers) {
    // 对发送的 data 进行任意转换处理
    delete headers.common.token;
    delete headers.common.sysCode;
    delete headers.common.projectId;
    delete headers.common.baseUrl;
    return data;
  }],
})
```

### Frontend Mock Dev

**前端开发人员可参考`views/report/uphHoursReport.vue`中的`getMockFile`函数使用模拟接口数据调试**

**PDA开发人员通过`http://localhost:8080/flames-web/login?mock=true`进入模拟数据模式**

In file `app.js`:
- Development: set `mock` to `true`
- Production: set `mock` to `false`

`mock`数据位于`public/mock`文件夹下，默认文件名称为其对应接口名称的后两级，比如`user/api/login`接口的模拟数据文件名为`api_login`

### change baseUrl

when `mock` is set to `false`, you can set baseUrl in login page with query `baseUrl`. 

example: `http://localhost:8080/mes3/login?baseUrl=http://localhost:10001/`

### ~~set model as a specific url~~
已弃用，请参考[直接使用axios](### 直接使用axios)

~~当多个接口路径共用一个子路径名称时，可设置`model`参数，比如基础数据的增删改查接口，其他情况可不用`model`参数。
原先项目对`model`进行了限制，但限制增加了复杂度并减少了灵活性，所以自[commit](711ced071cdb415d59ecd20fd9252ab799b2a88e)起基础数据的增删改查接口不再对`model`进行校验~~

for example: 
```js
// api.js
getList(model, data) {
    data = data || {}
    let url = model.includes('/')?model:mes_url+model;
    let promise = axios.post(`${url}/getList`, data);
    return promise;
}
// model as a specific url in *.vue
this.$http.getList("http://10.12.6.188:10000/api/vm/bydBdFactory/", formParams)
.then((response) => {
    this.list = response.DATA;
});
// model not included in MODLES
this.$http.getList("api/vm/bydBdFactory", formParams)
.then((response) => {
    this.list = response.DATA;
});
```

### ~~no model param~~
已弃用，请参考[直接使用axios](#直接使用axios)

~~接口（最后一级）子路径唯一（不会重复）时，使用子路径名作为函数名即可，可使用统一路径前缀`mes_url`~~

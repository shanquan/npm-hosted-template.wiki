## SSO 两种方案
方案一：[interview/api.http/SSOlogin1](http://10.12.5.188:10023/appdev/interview/blob/frontend-whole/api.http)接口，通过`token`调用`source/checkCode`接口鉴权，目标站点需要连接`source`站点，不需要两个站点用户密码同步；

方案二：[interview/api.http/SSOlogin2](http://10.12.5.188:10023/appdev/interview/blob/frontend-whole/api.http)接口获取加密密文`encrypted`，目标站点通过`login`接口解密鉴权，目标站点不需要连接`source`，需要两个站点用户密码同步；

### 运营平台两种SSO兼容方案
前端通过应用管理的URL配置`encrypted`参数或`token`参数进行判断：
- 如果配置了`token`参数未配置`encrypted`参数，采用方案一；
- 如果配置了`encrypted`参数，采用方案二；

PS：后端用户模块也同时支持两种方案，根据系统实际情况选择。

### 运营平台应用管理配置URL的格式参考
唯一项目自动登录，token不同用户模块时需要传source参数
- <http://xxx/login?token=123>
- <http://xxx/login?token=123&source=xxx>
- <http://xxx/login?encrypted=123>

多项目通过增加projectId参数自动登录，如果不传projectId，则跳转到站点后需要下拉选择一个项目点确定后登录；
- <http://xxx/login?token=123&projectId=3>
- <http://xxx/login?token=123&source=xxx&projectId=3>
- <http://xxx/login?encrypted=123&projectId=30>

## 前端模板更新兼容自动登录跳转代码
模板源码参考：<http://10.12.5.188:10023/appdev/interview/blob/frontend-whole/src/views/Login.vue>
- Login.vue
```js
//... 可搜索loginDirect查看自动登录相关代码修改
// 获取项目列表后判断URL参数，是否自动登录
this.$http.getList(this.getConfigUrl("user/exi/mesSysProject"), formParam)
          .then((res) => {
            this.errMsg = "";
            this.projects = res.DATA;
            if((this.$route.query.token||this.$route.query.encrypted)&&(this.projects.length==1||this.$route.query.projectId)){
              if(this.projects.length==1){
                this.project = this.projects[0].id
              }else{
                // 判断传入projectId是否匹配
                let pr = this.projects.find((el) => el.id == this.$route.query.projectId);
                if(pr)
                this.project = this.$route.query.projectId
              }
              this.loginDirect();
              return;
            }else if(this.$route.query.token||this.$route.query.encrypted){
              this.loginDirectly = true;
            }
//...
login(){
//... 
this.$http
        .login(user)
        .then((response) => {
          if (response.DATA.IS_CHANGE_PWD == true) {
            this.isChangePwd = true;
            return false;
          }
          if (this.remember) {
            localStorage.setItem(
              "aUser",
              AES.encrypt(JSON.stringify(user), nonce).toString()
            );
          } else {
            localStorage.removeItem("aUser");
          }
          // 提取login接口成功后的代码，作为新建公共loginPass函数内容
          this.loginPass(response);
        }).catch((err) => {
          this.errMsg = err.MESSAGE || err.toString();
        });
},
loginDirect(){
      if(this.$route.query.encrypted){
        this.loginByCiphertext()
      }else if(this.$route.query.token){
        this.getAuthorityMenu()
      }
    },
// 拷贝loginByCiphertext、getAuthorityMenu
// 新增loginPass函数（不同系统可能内容有所不同，以各自系统为准），直接拷贝其他项目的可能引起登录功能异常
```
- resetPwd.vue
```js
//... 提示文字从接口获取，搜索tips查看改动地方
 this.$http.resetPwd(formParam).then((res) => {
            this.tips = res.TIPS;
//...
          })
```
- components/changePsw.vue
```js
this.$http.changePwd({
            //...
          }).then((res)=>{
            this.$message.success(res.TIPS||this.$t('L00044'));
            // ... 提示文字接口获取
          })
```

[OA登录集成前端代码提交](http://10.12.5.188:10023/appdev/interview/commit/998bde48ddea920e43ce7c4a690b602caad2f7c6)

### 待更新系统
- [ ] Flames -- 叶杰鑫（在feature-zgg-添加自动登录方案 分支基础上添加“OA登录集成”并合并dev测试分支，其他分支待修改与测试：feature-bg(BG)、feature-bg-oppo(金属三厂Gamma)、feature-pstest（BE8））
- [ ] Tickets -- 陈灶奇（master,无dev）
- [ ] WMS3.0 -- 饶怡（master,asn,先合dev测试环境）
- [ ] 驾驶舱 -- 叶杰鑫(master,先合dev测试环境)
- [ ] EPLM -- 邝秋红（master,先合dev测试环境）-- 登录接口不同，encrypted方案已有，待与黄鸿达确认
- [ ] EMS -- 陈懿臻（master,先合dev测试环境）-- dev分支已测试，建议master新开发分支按前端方案开发
- [ ] EOPS -- 饶怡（master,先合dev测试环境）-- dev分支已测试，建议master新开发分支按前端方案开发
- [ ] EPMS -- 刘绍锦（master,先合dev测试环境）-- 孙思妍周日再检查和测试一遍
- [ ] GBWMS -- （master,无dev,http://10.12.5.188:10023/appdev/gbwms-web，郭志超) -- 待确认，先不处理
- [ ] ABUWMS -- （master,先合dev测试环境,http://10.12.5.188:10023/dc/wms-web/，李云祥） -- 待确认，先不处理

## 自动登录方案（方案一）
1. 电子运营平台的用户模块与外链系统（目标系统）的用户模块不同，token存储在不同的redis中，需要接口进行互信认证；
2. 运营平台中配置外链系统的URL和名称，运营平台访问地址为`/login?token=&source=`, source(可选)传入`window.location.host`;
3. 外链系统登录页检测有`token`参数时，判断获取项目列表是否只有一个项目，如果只有一个项目，则调用`getAuthorityMenu`接口，传入`projectId`,`code`,`source`参数；后端接口先判断source的用户模块中code传入的token是否有效，假如有效则外链系统自动登录成功，返回外链系统的token;
假如外链系统登录页的项目列表有多个，则弹框让用户选择其中一个项目进行登录；

- [getAuthorityMenu接口定义(ApiPost)](https://console-docs.apipost.cn/preview/386c915a47d15bc4/0fe11eb525711eb4)
- [前端Login代码示例](http://10.12.5.188:10023/appdev/interview/blob/frontend-whole/src/views/Login.vue)

## 注意事项
1. 用户模块的getAuthorityMenu接口假设存在跨用户模块验证的情况，所以可以增加可选参数：source，假如不传source就判断同用户模块的token，传source就校验source地址的用户模块的token
2. 登录页，检测有token参数时，显示空白加载框，调用getAuthorityMenu接口，报错在加载框提示错误信息，成功后跳转主页；
3. 外链主页路由无法返回（返回login跳转页又会自动跳到主页）问题处理：离开时，（企业微信端）判断如果返回是登录页，则返回至运营平台；参考无纸化`PPL-web`项目
4. Web端外链系统是新标签页打开，但是企业微信端只能当前标签打开，需要测试token更换的问题；

## 两种方案对比
- 源系统不存储目标系统的sysCode和projectId等信息，统一在目标系统中进行展示和处理，单一数据维护原则；
- 无集中中间件，P2P互信认证，支持多系统之间任意互联；

## 互信系统安全性分析
- 在`getAuthorityMenu`接口可简化配置source信任逻辑：内网10开头IP统一自动信任，外网只能通过域名白名单过滤，防止中间人伪造攻击；
- 在`getAuthorityMenu`接口可配置统一日志服务，记录每个用户每次跳转；
- 支持参考`getAuthorityMenu`接口格式，授权目标系统的其他资源，比如后面员工权限流程可能会用到的`getAuthorityRoles`接口；
- 待确认方案：1. 企业微信外网平台如何安全地（检测登录凭证）开通内部服务端口（FLAMES/WMS）；2. 不同用户模块是否需要统一数据源，并支持异地多节点高可用架构；

## 信息中心SSO集成
- [x] 内部系统支持OA工号和密码登录

具体方案：

前端加载时调用`getPublicKey`接口获取公钥，获取公钥成功后，密码框图标变成两把锁，`submitForm`登录按钮提交时，判断是否有`publicKey`，如果有就调集成OA登录的接口`loginWithOaAuthentication`，`header`请求头中增加传递RSA加密后的原文密码。参考：[OA登录集成前端代码提交](http://10.12.5.188:10023/appdev/interview/commit/998bde48ddea920e43ce7c4a690b602caad2f7c6)、[优化getPublicKey接口未发布问题](http://10.12.5.188:10023/appdev/interview/commit/5e4826048d646667e7d1702283596f4d08476515)

- OA中跳转内部应用（@todo）：URL拼接code参数传递信息中心SSO登录凭证，getAuthorityMenu接口增加一个参数code(原code参数改名token，以区分内部系统和信息中心凭证)，checkCode转为调用OA的接口验证OK后通过工号返回数据；
- 内部应用跳OA(@todo)：待确认方案

## 员工权限申请流程
方案参考：运营平台需要维护系统数据按`sysCode`和系统URL维护，流程表单中的系统下拉框选择后，可根据sysCode和系统URL获取系统的项目列表。增加`getAuthorityRoles`接口，参数和`getAuthorityMenu`一致，调用后也是先执行`checkCode`的逻辑，验证通过后则返回目标系统的所有角色数据；通过这个接口可实现在运营平台的流程中选择系统和项目后获取这个系统项目下的所有角色。
待确认问题：需要考虑运营平台的单项目多子系统，FLAMES多项目单系统，wms单项目单系统的不同类型的表单设计，还需要考虑区分哪些系统用户模块相同或不同。

## 运营平台主页如何仅显示当前用户有权限的应用？







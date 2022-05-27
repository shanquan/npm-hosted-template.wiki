## 基础教程
AngularJS/Ionic/Git 教程：（菜鸟教程）
- <https://www.runoob.com/angularjs/angularjs-tutorial.html>
- <https://www.runoob.com/ionic/ionic-tutorial.html>
- [ionicframework英文](https://ionicframework.com/docs/v1)

内网镜像资源：
- [ionic components](http://10.12.6.67:808/ionic-css/components)
- [ionicons](http://10.12.6.67:808/ionicons/)

## 开发规范
1. 样式写在CSS文件或style标签块内，尽量避免在html元素写style(html,css混合不易读).
2. 新开发功能，要求先跟后端确认接口请求和返回格式，开发内部只认两种接口格式：restclient的.http格式（用postman调试的需要转化下）、swagger.yaml格式。 确认格式后，使用mock模拟数据进行开发
即：在前端代码中需要维护api.http以及mock文件夹里的json模拟数据文件
3. 多看板轮播时的新看板开发遵循[Ionic看板轮播集成规范](##Ionic看板轮播集成规范)开发

## Ionic看板轮播集成规范
当前很多看板轮播框架基于“生产信息看板”框架搭建，多个不同看板轮播均在同一个`dashboard`中进行，生产信息看板的不同模块会集成在同一个页面，所以设计为一个页面处理多模块轮播。

但是现在很多看板，比如[BG项目产出看板](http://10.12.5.188:10023/appdev/board/bgboard)(包含以下示例)的轮播都是整个页面的轮播，如果仍在同一个页面中开发，很难处理代码合并和协作开发。符合这种情况的新看板开发请参考以下示例：

> 以下方案设计为实现dashboard内看板与新页面看板组合轮播，主要适用dashboard内已开发看板数量较多（比如BG项目产出），全部拆分出来比较耗时的情况。假如dashboard中本身只有一个或两个看板，可以将dashboard中的每个看板都独立分离出来

### 现有框架修改
1. services.js里增加公共请求方法
```js
//新看板页面推荐使用network发起请求
.factory('network', function($http) {
    var ip = "http://10.71.190.70:20008/"
    var ms_url = "bg/api/ms/"
 return {
     ms_url:ms_url,
     ip:ip,
     post: function(url, formParams) {
        var promise = $http({
            method: 'POST',
            url: ip + url,
            data: formParams,
            headers: {
                "token": localStorage.getItem('TOKEN'),
                "Content-Type": 'application/x-www-form-urlencoded'
            }
        });
        return promise;
    },
    postJson: function(url, body) {
        var promise = $http({
            method: 'POST',
            url: ip + url,
            data: body,
            headers: { 
                "token": localStorage.getItem('TOKEN'),
                "Content-Type": 'application/json' }
        });
        return promise;
    }
 }
})
```
2. dashboardCtrl里设置跳转至新看板路由
```js
// 跳转至指定看板函数
var goModuleIndex = function(index){
    if ($scope.MainModules[index].checked&&$scope.MainModules[index].url) {
        $state.go($scope.MainModules[index].url)
    }
 }
//...
switch ($scope.MainModuleIndex) {
  //case 0: ...
  default: goModuleIndex($scope.MainModuleIndex)
}
//...
$scope.$on('$ionicView.enter', function(e) {
  if (initialMMIndex == 0) {
   // ...
  }else{ // 新增
    goModuleIndex(initialMMIndex)
  }
}
```

### 新增看板页面示例
1. 新增模板html页面，配置路由和模块列表项
```js
// api.js
.state('menu.template', {
  url: '/template',
  cache: false,
  views: {
      'menuContent': {
          templateUrl: 'templates/template.html',
          controller: 'templateCtrl'
      }
  }
})
// services.js
var modelList = [
  // ...
  {
    'model': '看板模板-独立版',
    'checked': false,
    'url': 'menu.template' // url为看板的路由name
  }]

.factory('templateService', function() {
    return {
    }
})
```

2. 看板文件结构优化

每个看板controller、service使用单独的文件，前缀和html模板文件相同名，路径也统放在templates文件夹下，示例：
- templates
    - name.html
    - nameCtrl.js
    - nameSrv.js

模板示例：
name.html
```html
<!-- 
    @author 
    @since 
    @description XX 看板
 -->
<ion-view view-title="{{title}}">
<ion-nav-bar class=" bar-positive" align-title="center">
  <ion-nav-buttons side="left">
      <button tabindex="3"
          style="background-image:url(img/byd_white.png);background-size: 100% 100%; width: 90px;height: 60px;"
          class="button-clear bgbtn" menu-toggle="center">
      </button>
      <span ng-show='hasNewer' class="badge badge-assertive"
          style='height:22px;position:relative;left:-16px;top:2px'>New</span>
      <div style="position: relative;width: 160px;">
          <label class="item item-input input-right"
              style="margin: 0;padding: 0;border: 0;float: left;height: 100%;background: #387EF5;">
              <button tabindex="14" class="button button-clear bgbtn"
                  style="font-size: 16px;">{{dateTime}}</button>
          </label>
      </div>
  </ion-nav-buttons>
  <ion-nav-buttons side="right">
    <button tabindex="4" class="button button-clear bgbtn" style="font-size: 25px;">{{lefttime}}S</button>
    <button class="button button-icon button-clear bgbtn"
        ng-class="{false: 'ion-play', true: 'ion-pause'}[start]" ng-click='playORstop(start)'></button>
</ion-nav-buttons>
  </ion-nav-bar>
  <ion-content scroll="false" style="margin-top: 16px;">
    
  </ion-content>
</ion-view>
<style type="text/css">
</style>
```

nameCtrl.js
```js
/**
* @author 
* @since 
* @namespace  templateCtrl
* @description BG新增看板示例
* @memberOf controllers
* 说明：尽量避免修改dashboardCtrl和productboardService公共部分
* 1. 接口请求使用network
* 2. 图表配置等数据服务使用看板独立Service（templateCtrl），如不需要则不用
*/
angular.module('templateCtrl', [])

.controller('templateCtrl', function($scope, $state, $q,$interval, $rootScope, Utl,network,freshRate,productboardService,templateService) {
  $scope.hasNewer = productboardService.hasNewer;
  $rootScope.$on('$checkUpdated', function() {
      productboardService.hasNewer = true;
  });
  function serverErr(err) {
      var dashIndex = err.config.url.indexOf('/', 7);
      var questionIndex = err.config.url.indexOf('Service', dashIndex);
      if (err.status == 0) {
          $scope['error'] = true;
          $scope['errorMs'] = "网络故障，无法连接服务器" + err.config.url.substring(7, dashIndex);
      } else if (Math.floor(err.status / 100) == 4) {
          $scope['error'] = true;
          $scope['errorMs'] = "调用服务器（" + err.config.url.substring(7, dashIndex) + "）接口（" + err.config.url.substring(dashIndex + 1, questionIndex) + "）被拒绝，请联系接口开发处理，谢谢！！！";
      } else if (Math.floor(err.status / 100) == 5) {
          $scope['error'] = true;
          $scope['errorMs'] = "服务器（" + err.config.url.substring(7, dashIndex) + "）当前无法处理接口（" + err.config.url.substring(dashIndex + 1, questionIndex) + "）请求，请联系接口开发处理，谢谢！！！";
      } else {
          $scope['error'] = true;
          $scope['errorMs'] = "调用服务器（" + err.config.url.substring(7, dashIndex) + "）接口（" + err.config.url.substring(dashIndex + 1, questionIndex) + "）发生未知错误，HTTP状态码：" + err.status;
      }
  }
  var userFreshRate = localStorage.getItem("userFreshRate")||freshRate.freshRate;
  $scope.lefttime = userFreshRate / 1000;
  var MainModules = localStorage.getItem("localModelList")
  var moduleId = -1
  if(MainModules){
      MainModules = JSON.parse(MainModules)
      moduleId = MainModules.findIndex(function(el){return el.url == $state.current.name});
  }
  var timePromise = null;
  timePromise = $interval(function() {
      updateData();
  }, 1000);
  $scope.$on('$ionicView.leave', function(e) {
      $interval.cancel(timePromise);
  })
  $scope.start = true;
  $scope.playORstop = function(start) {
      $scope.start = !start;
  };
  var updateData = function(){
      $scope.dateTime = Utl.getCurrentDateAndTime(new Date())
      if($scope.start){
          if ($scope.lefttime <= 1) {
              var nextModuleUrlName = nextModuleUrl()
              if($state.current.name == nextModuleUrlName){
                  $scope.lefttime = userFreshRate / 1000;
                  GetMachineIntegrate()
              }else{
                  $state.go(nextModuleUrlName);
              }
          }else{
              $scope.lefttime--;
              // 看板内轮播刷新
          }
      }
  }
  var nextModuleUrl = function() {
      if(MainModules){
          // 如果后面还有选中的看板
          for (var i = moduleId+1; i < MainModules.length; i++) {
              if (MainModules[i].checked&&MainModules[i].url) {
                  return MainModules[i].url;
              }
          }
          // 如果前面有选中看板
          for (var i = 0; i < moduleId; i++) {
              if (MainModules[i].checked&&i<8) {
                  return 'menu.dashboard';
              }else if(MainModules[i].checked&&MainModules[i].url){
                return MainModules[i].url;
              }
          }
          return $state.current.name
      }else{
          return $state.current.name
      }
  }
  var GetMachineIntegrate=function(){
      var promise = network.postJson(network.ms_url+'appearanceSpotCheck/obtainComprehensiveDataOfMachine',{})
          $q.when(promise)
              .then(function(data) {
                  if(data.data.RESULT == "PASS"){
                      // 数据处理
                  }else{
                      $scope.error = true;
                      $scope.errorMs = data.data.MESSAGE;
                  }
              }, function(error) { serverErr(error) })
  }
  var initView = function(){
      if(moduleId!=-1)
      $scope.title = MainModules[moduleId].model;
      GetMachineIntegrate()
  }
  // 初始化
  initView();
})
```

nameSrv.js, 非必需
```js
/**
 * XX看板服务，存放图表配置等数据服务
 * @author
 * @since
 * @description 非必需
 */
angular.module('templateSrv', [])

.factory('templateService', function() {
    return {
    }
})
```

#### 模块文件导入
1. index.html中引入源文件
```html
    <!-- <script src="js/services.js"></script> ...  -->
 
    <script src="templates/templateCtrl.js"></script>
    <script src="templates/templateSrv.js"></script>
```
2. controllers.js和services.js模块中注入依赖模块
```js
angular.module('app.controllers', ['templateCtrl'])
angular.module('app.services', ['templateSrv'])
```



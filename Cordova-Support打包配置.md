## Android打包环境配置说明
所需安装软件均可以在云盘以下路径下载：/企业文件/电子事业群/IT服务管理中心/智造开发部/智慧工厂开发科/Android/cordova打包配置

### 安装环境
- nodejs
- jdk（云盘:jdk-8u77-windows-x64.exe，配置环境变量：JAVA_HOME）
- Android SDK(云盘：ASDK.rar，配置环境变量：ANDROID_HOME)
- gradle（云盘：.gradle_v2.2.1_v4.10.3.zip，配置环境变量：GRADLE_USER_HOME）

环境变量示例：
![path1](uploads/90f7bd2837d841885f5a4bf4d4890182/path1.png)

Path:
![path2](uploads/f5ef6fa047a2bcedcd896400431d548c/path2.png)

### 打包项目说明
其中`aubwms`和`ionic-v1base-android`必须完成本地配置及打包成功（云盘均可下载），237上除了`D:\wwl`下的远程打包环境仅供临时紧急异常打包使用，后续APP打包默认使用本地电脑环境编译，237上其他人的打包项目及备份资料会统一在2023/09/22进行删除清理。

1. .\abuwms: abuwms,gbwms,wipwms(ionic PDA，Android 11的PDA存在返回慢的问题，需替换为ionic-v1base-android项目打包)
2. .\tvBuild: 看板（默认横屏）
3. .\TVtemplates: 看板(支持应用内升级，禁用键盘)
4. .\ionic-v1base-android: flamesPda、emsPda(vue PDA)

### Cordova Support
get android project: <br>
`git clone -b flames ssh://git@10.12.5.188:10022/appdev/ionic-v1base-android`

1. In file `vue.config.js`
- Set `publicPath` to `android_asset/www` (for vue<=2.5.x or multiple webpackChunkNames)
- Set `publicPath` to `./`或空，默认为`/` (for vue^2.6.11 and just one webpackChunkName)
- Set `publicPath` to `/android_asset/www` (for vue^2.6.11 and multiple webpackChunkName)
- Set `outputDir` to `www`, or the www path of cordova project `ionic-v1base-android`

PS：*cordova-android 7.1.1, use `http://` and better to use `./`*

2. In file `router.js` add config for `/index.html`
```js
{
  path: '/index.html', // support cordova apps
  redirect: '/'
}
```

3. font-size with px in css may cause problems, fonts look like bigger(5~10px) in size on mobile. And mobile width should be >= `360px`

## FAQ
mock and router(import) are not supported on IOS, because of [cordova-ios加载本地文件问题](https://blog.csdn.net/weixin_45410246/article/details/110483114)

### Android 11 返回按键延迟或无响应问题
abuwms打包项目使用的是cordova-android 5.1.1版本，前几天在最新的Android 11版本PDA上测试物理返回按键有异常，abuwms以及gbwms两个仓库的打包地址需要更换到237 ionic-v1base-android路径下，cordova-android版本8.0打包返回按键是正常的。（看板打包环境可不用更换，电视的Android系统更新比较慢）

### 添加平台样式
在`App.vue`中的根节点添加`:class="$util.mobileClass()"`,然后在CSS中添加`.android`或`.ios`选择器即可,例：

```css
.ios .rotate90{transform: rotate(90deg);-webkit-transform: rotate(90deg);width:150px;height:113px;}
.ios .rotate-90{transform: rotate(-90deg);-webkit-transform: rotate(-90deg);width:150px;height:113px;}
.ios .rotate180{transform: rotate(180deg);-webkit-transform: rotate(180deg);}
```

### APP仅支持SPA模式
注意：移动端协议`file:///`仅支持SPA模式开发，假如执行类似`this.$router.go(0)`或`window.location.href=...`会报`Application Error`的错误

### Maven国内镜像问题
默认国内使用阿里云镜像`build.gradle`：
```.gradle
repositories {
        maven{ url 'https://maven.aliyun.com/repository/google'}
        maven { url 'https://maven.aliyun.com/repository/public/' }
        maven{ url 'https://maven.aliyun.com/repository/gradle-plugin'}
}
```

如阿里云镜像报“sun.security.validator.validatorexception: pkix path building failed: sun.security.provider.certpath.suncertpathbuilderexception: unable to find valid certification path to requested target”错误

分别检查并修改android\app\cordovaLib下`build.gradle`文件的`repositories`:
```.gradle
repositories {
        mavenCentral()
        maven { url 'https://plugins.gradle.org/m2/'}
        maven { url 'https://mirrors.cloud.tencent.com/gradle/' }
        maven { url 'https://mirrors.cloud.tencent.com/nexus/repository/maven-public/' }
        maven { url 'https://mirrors.tuna.tsinghua.edu.cn/maven/' }
        maven { url 'https://repo.huaweicloud.com/repository/maven/' }
}
```
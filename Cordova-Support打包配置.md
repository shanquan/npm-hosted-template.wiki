mock and router(import) are not supported on IOS, because of [cordova-ios加载本地文件问题](https://blog.csdn.net/weixin_45410246/article/details/110483114)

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
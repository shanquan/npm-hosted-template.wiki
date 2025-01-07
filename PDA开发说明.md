## PDA开发说明
1. crashHandle类捕获异常并文件记录sdcard/mescrash/xx.log
./D9OneFacMes/app/…/utils/CrashHandler

2. butterknife ref: /D9OneFacMes/app/.../ui/activity/DidMsgActivity
由DataBinding替换~

3. EventBus ref: /D9OneFacMes/app/.../ui/fragment/CheckSuppFragment
由RxJava替换~

4. 获取设备uuid、检查联网状态
./D9OneFacMes/http/…/HttpHead , /utils/CheckNetwork
./D9OneFacMes/hwloadupcheck/…/utils/NetStateUtils

4. 播放音频
./D9OneFacWms项目：`D9OneFacWms\wms\src\main\res\raw`
后台定时执行接口，获取预警并播放音频和震动，弹出对话框，参考项目：`./AndroidPdaGather/D1Fac/MES`

5. 相机扫码
参考.\AndroidPdaGather\D1Fac\D1PickProduction_formal项目按以下步骤迁移至template项目
    - a. build.gradle中引入zxing包：`implementation 'cn.yipianfengye.android:zxing-library:2.2'`
    - b. AndroidManifest.xml中添加权限申请：
        ```xml
        <uses-permission android:name="android.permission.CAMERA" />
            <uses-permission android:name="android.permission.FLASHLIGHT" />
            <uses-permission android:name="android.permission.VIBRATE" />
            <uses-permission android:name="android.permission.WAKE_LOCK" />

            <uses-feature android:name="android.hardware.camera" android:required="false" />
            <uses-feature android:name="android.hardware.camera.autofocus" android:required="false" />
        ```
    - c. TheApplication类中初始化：`ZXingLibrary.initDisplayOpinion(this);`
    - d. 复制scanner.png图片至res/mipmap-xhdpi，res/layout/activity_sample.xml中添加ImageView和onclick事件scan
    - e. SampleActivity中添加`scan`和`onActivityResult`方法实现代码

### 三类网络异步请求实现
  - a. /app(Handler)
  - b. /app(Handler+OnResultListener)：see /utils/simpleversion/* & LoginActivity
  - c. /csloadupcheck(Retrofit + RxJava)

PS：一部精密电子MES同时包含a和c，后续弃用a类调用，所有a类新开发将自动转为b类；转换参考此路径下app项目。

  - d. 新增简化的开发模板template, 主要以b类实现网络请求，同时支持c类的Databindings，并支持Android和JS在页面层级的混合开发；真实应用示例详见：HTCWarehouse项目；
  - e. 为a类项目新增接口打印日志功能，参考/app/../utils/HttpUtil类代码
  - f. 多个接口调用栈(see)： /D9OneFacSys/mes3f/../model/ConfigModel中的flapMap注释代码
  - g. c类应用中有的同时调用MES和WMS接口，BaseObserver中统一判断返回数据格式的，因为两个服务器接口返回格式不同，需要进行区分。详见../AndroidPdaGather/D1Fac/MES项目；

1. 模拟数据(MockService)以及接口调用日志写入本地文件开发已在（b类app/c类csloadupcheck）项目中完成了添加
  
  模拟开关语句okBuilder.addInterceptor(new SimpleMockInterceptor(false));

  b类的格式与c类格式有点不同，区别参考app/assets/mock.json(b类)和csloadupcheck项目http/assets/mock.json(c类)

  - 以下是b类app/assets/mock.json格式，mockService位于utils/mockService/下(跨项目复制时需要统一修改包名)，模拟开关修改位于TheApplication类（建议改为在URLs类中设置）
  ```json
  // 默认加载assets下的同名json文件
  ["GetDebug"]
  ```
  
  - 以下是c类http/assets/mock.json格式，mockService位于http模块下（在http模块下可直接复制使用），模拟开关修改位于/utl/HttpUtils类（建议：将模拟开关放入Constants类中便于切换）
  ```json
  //说明：如接口无body，则会加载assets下的同名json文件
  {
    "Login": {
      "code": 200,
      "protocol": "http/1.1",
      "message": "",
      "contentType": "application/json;charset=UTF-8"
    },
    "GetUserWarehouse": {
      "code": 200,
      "protocol": "http/1.1",
      "message": "",
      "contentType": "application/json;charset=UTF-8"
  },
    "ProStockIn": {
      "code": 200,
      "protocol": "http/1.1",
      "message": "",
      "contentType": "application/json;charset=UTF-8",
      "body":{"RESULT":"PASS"}
    }
  ```

  注意两种mock.json格式不同，不能混用。对于c类包含两个模块的应用，不同模块assets下文件一般会合并，如app和http模块的assets包含同名但内容不同的mock.json，将会以app模块的mock.json为准；
  
  仅对mock.json中设置的接口名称进行模拟调用，未设置的接口如实调用。

### 上料程序飞达管控服务端接口控制
  Fuji上料和非Fuji上料均通过`isFeederControl`控制（代码里搜索），不过的是Fuji上料通过`GetSystemConfigByName`接口的`IS_FEEDER_MONITOR`参数控制，返回`VALUE`值为0或1，如下所示：
  ```java
  // 接口sample: http://10.35.64.11/Service.action?method=GetSystemConfigByName&param={"LOGIN_ID":"-1","NAME":"IS_FEEDER_MONITOR"}
  // 获取系统参数 飞达
    private void getSystemConfigByName() {
        loadShowModel.getSystemConfigByName(this, new RequestImpl() {
            @Override
            public void loadSuccess(String str) {
                try {
                    JSONObject jsonObject = new JSONObject(str);
                    String value = jsonObject.getString("VALUE");
                    isFeederControl = "1".equals(value) ? true : false;
                    if (!isFeederControl) bindingView.etFeeder.setEnabled(false);
                    else bindingView.etFeeder.setEnabled(true);
                    ...
  ```

  非Fuji上料通过`GetSystemConfigByName`接口的`FeederLine`参数控制，返回`VALUE`值为线体字符串，如下所示：
  ```java
  // 接口sample: http://10.35.64.11/Service.action?method=GetSystemConfigByName&param={"LOGIN_ID":"-1","NAME":"FEEDER_LINE"}
  /**
     * 飞达管控
     *
     * @param context
     * @param json
     */
    public static void getConfigByName(Context context, String json) {
        try {
            JSONObject jsonObject = new JSONObject(json);
            String value = jsonObject.getString("VALUE");
            if (value.contains(ConfigurationBean.getInstance().getLineb())) {
                ConfigurationBean.getInstance().setFeederControl(true);
            } else {
                ConfigurationBean.getInstance().setFeederControl(false);
            }
            Intent intent = new Intent(context, MainActivity.class);
            context.startActivity(intent);
        } catch (JSONException e) {
            BaseUtil.showNoCancelDia(context, "提示", "GetSystemConfigByName接口解析异常:" + e.toString() + "\r\n本机ip:" + URLs.deviceIp, null);
            e.printStackTrace();
        }
    }
  ```

## android与webview混合应用开发

Android登录自动保存cookie并访问web在线网页，参考./wms项目；

新Android项目模板建议：./template项目，其中已集成了webview页面支持html开发，html页面支持使用ionic\vue\jquery\w3js等JS 框架开发页面，但是由于这个webview与cordova项目的webview不同，所以不支持cordova项目的插件系统的，只能开发浏览器网页一样的功能，template中的网页使用了w3js库，我在其基础上进行了功能扩充（post请求开发、模拟数据服务、请求拦截器等）以支持PDA的开发。

template项目通过`zxing`包实现相机条码扫码识别功能，cordova项目可通过`phonegap-plugin-barcodescanner`[https://github.com/phonegap/phonegap-plugin-barcodescanner]插件实现条码扫码功能(参考./dataCollection项目)

如何在已有Android原生项目内添加webview集成JS页面开发功能？
1.	限制：不能支持任何cordova插件功能；
2.	项目中添加webviewActivity，复制./D9OneFacMes/template项目下的WebViewActivity.java、MywebChromeClient.java文件，并在AndroidManifest.xml中添加其配置；
3.	在assets中添加www文件夹和接口模拟json数据；
4.	页面开发涉及到两个参数传递，一个是启动时从Menu页面传递给webview页面的URL路径，webview中加载的本地页面地址；另一个是APP中共享的服务器地址、登录会话等参数信息，需要传递给JS页面用于访问服务器的接口；
真实项目代码示例，请参考./AndroidPdaGather/HTCWarehouse项目中的口罩配货发货。

如何在cordova项目中添加android native开发页面？请参考示例项目：[Hybrid](http://10.6.78.246:8080/svn/repo1/hybridPda)


### ~~【已关闭】PDA JS开发中焦点移动问题~~ 可使用`v-scan`指令通过`inputmode`设置实现禁用键盘
PDA设备的输入以扫描为主，要求输入框扫描后焦点下移时均不需要弹出软键盘，Android开发的焦点切换通过设置`EditText`的`imeOptions`属性实现焦点下移，而且代码里使用`EditText.requestFocus()`进行焦点移动也不会触发软键盘弹起，只在触摸点击按钮时触发软键盘弹起，完美适合PDA扫描开发。

但是`webview`的`input.focus`实现不同，浏览器里通过Tab键实现焦点下移，而`webview js`的`focus()`执行时总会自动弹起软键盘（除了`autofocus`不会）。
所以考虑以下几个方向：

1. 在JS中模拟Tab键的方案（讯飞输入法有Tab键输出功能）
  ```js
  function setNext(el){ // 模拟Tab键: anyway it's not working ： ref: https://developer.mozilla.org/zh-CN/docs/Web/API/KeyboardEvent/KeyboardEvent
      try{
            var event = new KeyboardEvent("keydown", {"key":"Tab","code":"Tab","keyCode":9,"which":9});
            el.dispatchEvent(event);
        }catch(e){
            console.log(e);
        }
    }
  ```
  测试结果：无效

2. JS开发div标签开发自定义输入控件替代input和textarea，JS改动层较大，无法实现（div其他标签不支持focus，a标签不支持input事件）
3. Android设备均具备连接物理键盘后关闭软键盘的开关设置（但是有的PDA设置无效，比如CipherLab RK25WO，但这个有物理按键还会改变软键盘的显示方式，通过切换输入法可以启动正常模式的软键盘），可以通过Android系统设置的软键盘开关避免`js onfocus`时恼人的键盘弹起。或者又考虑在应用内增加软键盘开关，开关默认关闭
  ```java
  //禁用键盘后扫描也不可用，看日志有input event，但是扫描事件与keydown事件（刷卡器模拟按键）不同，导致输入框无法捕获keydown事件
  getWindow().addFlags(WindowManager.LayoutParams.FLAG_ALT_FOCUSABLE_IM);
  // 显示软键盘
  window.clearFlags(WindowManager.LayoutParams.FLAG_ALT_FOCUSABLE_IM);
  ```
  不可行，以上代码禁用键盘后扫描也无法输入了，所以只能结合Android系统设置的软键盘开关控制。

4. 使用自定义Webview侦听输入连接和触摸事件，仅当扫描输入时自动隐藏弹起后的键盘
```java
private static class CustomWebView extends WebView {

        Context context;
        Boolean startInput = false;
        //触摸并输入连接，通过定时器判断事件是否同时发生
        //如果触摸时键盘也发生了隐藏，则需要适当增加定时器的时间
        Boolean touchWithInput = false;
        Handler TimeoutHandler=new Handler();
        Runnable resetTouch=new Runnable() {
            @Override
            public void run() {
                touchWithInput = false;
            }
        };
        Runnable closeKeyboardRun=new Runnable()
        {
            @Override
            public void run()
            {
                //hide keyboard
                try{
                    InputMethodManager imm = (InputMethodManager)context.getSystemService(Context.INPUT_METHOD_SERVICE);
                    boolean isOpen=imm.isActive();
                    if(isOpen){
                        imm.hideSoftInputFromWindow(getWindowToken(), 0);
                    }
                }catch (Exception e){
                    DebugUtil.debug("Hide Keyboard Exception");
                    e.printStackTrace();
                }
                startInput = false;
            }
        };

        public CustomWebView(Context context) {
            super(context);
            this.context = context;
        }

        @Override
        public InputConnection onCreateInputConnection(EditorInfo outAttrs) {
            InputConnection inputConnection = super.onCreateInputConnection(outAttrs);
            if (outAttrs != null) {
                // 输入连接事件，每一次输入框focus会触摸均会发生两次
                // remove other IME_ACTION_*
                outAttrs.imeOptions &= ~EditorInfo.IME_ACTION_GO;
                outAttrs.imeOptions &= ~EditorInfo.IME_ACTION_SEARCH;
                outAttrs.imeOptions &= ~EditorInfo.IME_ACTION_SEND;
                outAttrs.imeOptions &= ~EditorInfo.IME_ACTION_DONE;
                outAttrs.imeOptions &= ~EditorInfo.IME_ACTION_NONE;
                // add IME_ACTION_NEXT instead
                outAttrs.imeOptions |= EditorInfo.IME_ACTION_NEXT;
                // 如输入连接时还没有触发touch事件
                if(startInput && !touchWithInput){
                    TimeoutHandler.removeCallbacks(closeKeyboardRun);
                    TimeoutHandler.postDelayed(closeKeyboardRun, 200);
                }else if(!touchWithInput){
                    startInput = true;
                    TimeoutHandler.postDelayed(closeKeyboardRun, 200);
                }
            }
            return inputConnection;
        }

        @Override
        public boolean onTouchEvent(MotionEvent event) {
            if(event.getAction() == MotionEvent.ACTION_DOWN){
                // 触摸时不执行键盘隐藏
                TimeoutHandler.removeCallbacks(closeKeyboardRun);
                touchWithInput = true;
                TimeoutHandler.postDelayed(resetTouch, 120);
            }
            return super.onTouchEvent(event);
        }
    }
```

通过调整定时器的时间值可以实现`js` `onfocus`键盘弹出时自动隐藏，手动触摸输入框时键盘正常弹起。

但是最佳的解决方案还是`Android webview`在实现`<input>`的`onfocus`事件时应该与`Android EditText`的`requestFocus()`执行一致：仅获取输入焦点不自动弹出软键盘，而在实现`<input>`的`onclick`默认事件响应时获取输入焦点并弹出软键盘。

## 权限申请与应用内安装
1. Build.gradles添加：`compile 'pub.devrel:easypermissions:0.4.2'`
2. AndroidManyfest.xml添加读写权限
3. Main Activity(首次启用页)，添加权限申请
4. Android 7.0以上应用内安装（下载）失败，在`TheApplication`中添加设置`StrictMode.VmPolicy.Builder`
5. Android 8.0以上应用内安装失败（Android 8.0的系统中，允许位置来源”应用的开关被移除，只能每次安装时手动授予“允许安装未知应用”的许可），在`AndroidManifest.xml`中添加`<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />`权限

## gradle版本设置说明
1. 尽量使用本地gradle(如`~/.gradle/wrapper/dists/gradle-4.6-all/bcst21l2brirad8k2ben1letg/gradle-4.6`）的同一版本，能够缓存；
2. /PROJECT/build.gradle的`com.android.tools.build:gradle:3.0.0`版本需要与`gradle`版本匹配；
3. 如无法连网，检查~/.gradle/gradle.properties或/PROJECT/gradle.properties中的http代理设置

## 命令行自动编译(test on 237)
1. template下新建release-signing.properties签名设置文件
   ```conf
    key.store=D:\\wwl\\Develop\\Android\\AndroidPdaGather\\documents\\bydpro.jks
    key.alias=bydpro
    key.store.password=bydadmin
    key.alias.password=bydadmin
   ```
2. 修改template下的build.gradle配置
   - 设置release签名读取自release-signing.properties文件
   - 自定义release输出路径
   - 自定义输出包名
3. 项目路径下新建autoDeploy.ps1,autoDeploy.sh脚本
   ```powershell
    $GRADLE_HOME="C:/Users/wang.weili/.gradle/wrapper/dists/gradle-4.6-all/bcst21l2brirad8k2ben1letg/gradle-4.6/bin"
    # $GRADLE_HOME/gradle [Module:]assemble # gradle -a
    # $GRADLE_HOME/gradle [Module:]assembleRelease # gradle -aR
    cmd /c "C:/Users/wang.weili/.gradle/wrapper/dists/gradle-4.6-all/bcst21l2brirad8k2ben1letg/gradle-4.6/bin/gradle template:assembleRelease"
   ```
   ```sh
    export GRADLE_HOME="/c/Users/wang.weili/.gradle/wrapper/dists/gradle-4.6-all/bcst21l2brirad8k2ben1letg/gradle-4.6/bin"
    # $GRADLE_HOME/gradle [Module:]assemble # gradle -a
    # $GRADLE_HOME/gradle [Module:]assembleRelease
    $GRADLE_HOME/gradle assembleRelease
   ```
    运行：`./autoDeploy.ps1`
ref: 
- cordova projects
- https://www.jianshu.com/p/38eb97d3477e
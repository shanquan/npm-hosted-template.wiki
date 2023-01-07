## 三类看板
- Ionic看板（兼容旧型号TV，支持遥控器操作）
- Vue看板（网页和TV两种主题模式，全屏按钮一键切换，但是旧版Android浏览器有兼容性问题@todo）
- AJ-Report配置大屏报表（开发效率高，iframe嵌入，注意权限和网络问题，跨系统维护复杂）

## 看板报表统一设计
1. banner包含：byd logo, 看板标题， 当前时间，数据刷新倒计时
2. 背景色
3. 底栏包含：报表编码（git仓库名`/reportCode/routeName`）, `© Copyright 电子事业群 IT服务管理中心`
4. 接口获取到数据后再开始倒计时
5. 数据接口报错形式不能使用alert框，消息提示框，或者固定位置红色文字。当接口服务中断并恢复后，不需要人为干预，看板显示自动恢复正常

![截屏2022-10-25_14.52.00](uploads/1ffd40d45141caca1f99a9f94fee3eed/截屏2022-10-25_14.52.00.png)

[Ref Issue](http://10.12.5.188:10023/appdev/interview/issues/14)

## Ionic看板新模板
项目地址：<http://10.12.5.188:10023/appdev/board/ionic-echart-template>

- Ionic项目集成到Vue项目示例：<http://10.12.5.188:10023/appdev/interview/tree/frontend-whole-dev/public/board>
- AngularJS echarts封装@todo
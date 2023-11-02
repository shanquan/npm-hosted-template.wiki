### 统一规范要求
1. APP版本登录及主页显示的版本号与上传的版本信息必须一致，版本号符合[语义化版本2.0.0规范](https://semver.org/lang/zh-CN/)；
2. FLAMES、EEMS、WMS3的测试版本统一上传到各系统的测试环境，上传版本、上传人系统必需可追踪，不允许通过邮件或企业微信发送测试版或正式版；
3. 正式版本由策划完成测试后上传正式环境的下载中心；
4. 其余系统的APP统一上传至<http://10.12.5.188:20003/>的下载中心

### 测试环境上传与下载地址
**Flames测试环境**：上Flames系统的工厂，MES及其他非WMS的APP默认上传到Flames的下载中心；
- 下载：<http://10.12.5.188:20003/flames-web/download>
- 上传及下载：<http://10.12.5.188:20003/flames-web/DownloadCenterReport>
- 中山：<http://10.71.190.70:20003/flames-web/download>

**Flames正式环境**：
- 越南：<http://10.40.248.100/flames-web/download> , 接口报404,用户模块未发布；

**WMS3测试环境** : 上WMS3系统的工厂，WMS的APP（原材料、成品、半成品）上传到WMS3的下载中心；
- 下载：<http://10.12.5.188:20016/wms-web/download>
- 上传：<http://10.12.5.188:20016/wms-web/DownloadCenterReport>

**EEMS测试环境** :因推广Web版应用，未使用下载中心
- 下载：<http://10.12.4.18:20010/download> (暂无)
- 上传：<http://10.12.5.188:20016/wms-web/DownloadCenterReport> (暂无)

**MES2测试环境**：未上Flames系统或WMS3或EEMS系统，APP可上传228进行测试下载与更新；
- 下载：<http://10.12.6.38/pda.action>
- 上传：<http://10.6.78.228/DownCenter.action>


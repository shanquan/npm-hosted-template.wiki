## SDK云盘路径
/企业文件/电子事业群/IT服务管理中心/智造开发部/智慧工厂开发科/Android/Android蓝牙打印机

共享：
<http://10.6.78.78/link?code=ORRIutE>
Y9nu9a

维护要求：每款打印机SDK需包含文档、lib文件、Demo源码项目，并提供打印机图片（与SDK同名）

## 源码项目
- 富士通LPK130(https://detail.zol.com.cn/label_printer/index1164305.shtml)
- 厦门汉印iMOVE-3pro, CPCL(https://cn.idprt.com/Products/iMOVE_3pro.html)
- HIKVISION_PDA打印一体机(https://www.hikvision.com/cn/products/Mobile-product/Portable-and-Wearable-Device/Tri-Proof-Portable-Terminal/ds-mdt401/)
- SNBC（新北洋：https://www.snbc.cn/bxdyj）
- 长潭 KSD-3200(http://mroshop.byd.com/views/inmallapp/#/bydmall/productDetail?productCode=230811175650774233)
- 斑马 ZR668(http://mroshop.byd.com/views/inmallapp/#/bydmall/productDetail?productCode=221221170030854363)
## 打印机适配记录
| 打印机型号 | 项目 | PDA源码仓库及分支 | 上线工厂 | 第三方打印脚本软件 | 标签设计端
| ------ | ------ | ------ | ------ | ------ | ------
| 富士通LPK130 | 原材料WMS，WMS3 | D9OneFacMes/wms,appdev/app/wms3pda |  九部三厂 | LPK130SDK2.0 | Android
| SNBC（新北洋） | 原材料WMS |  git clone ssh://git@10.12.5.188:10022/appdev/app/wms-web-app|   | SNBCSDKForBarcodePrinter | Android  
| PDA蓝牙打印一体 | 原材料WMS |  git clone ssh://git@10.12.5.188:10022/appdev/app/wms-web-app| 还没有实际应用  |    无 | 无| 无
| CPCL | 无 | D9FiveFacWms | 暂无  | CPCL_SDK_V1.12 |  Android
| 长潭 KSD-3200 | 原材料WMS,WMS3 | D9OneFacMes/wms,appdev/app/wms3pda,appdev/app/wmswebapp |  ALPHA组装，ALPHA结构|  ctaiotCtpl1.0.0.jar| WMS3图片打印使用Java服务端，wmsweb标签使用Android
| 斑马 ZR668 | 原材料WMS | git clone ssh://git@10.12.5.188:10022/appdev/app/wmsweb_abu |  ALPHA组装 |  ZSDK_ANDROID_API.jar| Android
| 普贴PT-82DC | 原材料WMS | git clone ssh://git@10.12.5.188:10022/appdev/app/wmsweb_abu |  ALPHA组装 |  PrintsSDK.jar、feasycom.jar| Android

- `D9OneFacWMS`项目包含LPK130和PDA打印一体机的集成，后面已全部迁移至`D9OneFacMes/wms`模块（wms web）源码中，D9OneFacWMS项目不再维护；
- `D9TwoFacWMS`项目包含LPK130和CPCL；
- `wms-web-app`项目包含LPK130,长潭 KSD-3200,山东新北洋和斑马 ZR668；
- `WMS3`项目包含LPK130和长潭 KSD-3200；



[vmi wms，已弃用](http://10.12.5.188:10023/appdev/ionic-v1base-android/tree/vmi-wms)项目使用SNBC，此型号不推荐；

## 开发要求
1. 优先已适配过的打印机型号
2. 是否支持传输标签图片打印，图片打印响应速度是否满足要求？
3. 是否支持脚本文本设计标签并打印
4. 是否支持Android系统打印机免驱直连（Mopria Print Service）
5. 是否能提供相关打印机技术文档或者打印源码

## TODO
- [x] LPK130打印机打印图片标签，每张6~7s存在性能问题，不适合WMS3Pda的打印方案
- [x] 新WMS3.0系统打印模板支持图片接口，传递给Android端/Web网页端/客户端进行蓝牙打印
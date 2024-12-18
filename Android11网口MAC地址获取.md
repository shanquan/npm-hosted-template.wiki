### 2024/12/17 Android13获取MAC地址异常
Android 13中Google 引入了新的隐私保护措施，限制了对mac地址的获取，强行读取也只能获取到固定的02:00:00:00:00:00。
使用Android ID代替mac地址作为设备的唯一标识符：Android ID为16个16位整数，截取前12个并加入分号以模拟mac地址。

按钮1代码：
```java
            byte[] wlan0 = null;
            byte[] eth0 = null;
            byte[] eth1 = null;
            try {
                List<NetworkInterface> all = Collections.list(NetworkInterface.getNetworkInterfaces());
                for (NetworkInterface nif : all) {
                    if (nif.getName().equalsIgnoreCase("wlan0"))
                        wlan0 = nif.getHardwareAddress();
                    if (nif.getName().equalsIgnoreCase("eth0"))
                        eth0 = nif.getHardwareAddress();
                    if (nif.getName().equalsIgnoreCase("eth0"))
                        eth1 = nif.getHardwareAddress();
                }
            } catch (Exception e) {
                e.printStackTrace();
            }
```
按钮2代码：
```java
            WifiManager wm = (WifiManager) this.getApplicationContext().getSystemService(this.WIFI_SERVICE);
            WifiInfo wi = wm.getConnectionInfo();
            if (wi == null || wi.getMacAddress() == null) {
                return;
            }
            return wi.getMacAddress().trim();
```
按钮3代码：
```java
            String strMacAddr = null;
            try {
                //获得IpD地址
                InetAddress ip = getLocalInetAddress();
                byte[] b = NetworkInterface.getByInetAddress(ip).getHardwareAddress();
                StringBuffer buffer = new StringBuffer();
                for (int i = 0; i < b.length; i++) {
                    if (i != 0) {
                        buffer.append(':');
                    }
                    String str = Integer.toHexString(b[i] & 0xFF);
                    buffer.append(str.length() == 1 ? 0 + str : str);
                }
                strMacAddr = buffer.toString().toUpperCase();
            } catch (Exception e) {
                tvMsg.setText(e.toString());
            }
            return strMacAddr;
```
按钮4代码：
```java
        String str = "";
        String macSerial = "";
        try {
            Process pp = Runtime.getRuntime().exec("cat /sys/class/net/wlan0/address ");
            InputStreamReader ir = new InputStreamReader(pp.getInputStream());
            LineNumberReader input = new LineNumberReader(ir);
            for (; null != str; ) {
               str = input.readLine();
                if (str != null) {
                    macSerial = str.trim();// 去空格
                    break;
                }
            }
        } catch (Exception ex) {
            ex.printStackTrace();
        }
        if (macSerial == null || "".equals(macSerial)) {
            try {
                return loadFileAsString("/sys/class/net/eth0/address").toUpperCase().substring(0, 17);
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
        return macSerial;

    private String loadFileAsString(String fileName) throws Exception {
        FileReader reader = new FileReader(fileName);
        String text = loadReaderAsString(reader);
        reader.close();
        return text;
    }
```
apk下载地址为http://10.6.78.237:808/MAC%E6%B5%8B%E8%AF%95%E5%B7%A5%E5%85%B7.apk
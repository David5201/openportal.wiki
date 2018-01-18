![wifi硬件设备认证图](https://github.com/David5201/openportal/blob/master/0.jpg)
硬件鉴权协议主要用于Portal型设备的鉴权方式改造，使设备可以通过识别微信身份给顾客放行。
顾客在手机上点选SSID唤起Portal页。点击页面上“微信连WI-FI”的按钮进入连接前页，展示公众号logo和名称。，点击“立即连网”按钮后开始
连WIFI，连接成功后，跳转到成功连接页，关注商家公众号。

1，用户A,手动选择大美画室SSID(大美画室SSID为例).
2, 触发手机弹出Portal(ECS服务器地址)。
3，2.1Portal页面打开（openportal首页面）。
4，用户触发点击Portal页面上的"微信认证“按钮。
5，请求临时放行设备。（放行的控制是在AC/AP）
6, 临时放行得到允许。
7，换取唤醒微信的ticket(appid,extend,timestamp,sign1,authurl,shopid,mac,ssid)(从微信服务器上得到ticket，网络连接通信层）
8，返回呼起微信的URL()
9，呼起微信（注意这是浏览器发起的）
10，核对连WIFI注册信息，及获取用户微信身份（ticket)
11,返回用户身份信息（openid,tid)
12,

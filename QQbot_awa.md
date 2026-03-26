此bot需要使用[NapCat](https://github.com/NapNeko/NapCatQQ)

使用方法仅windows

1.您需要一个python3.8及以上版本(3.9及以上未验证，3.8可以运行），安装`pip install aiohttp websockets pycryptodome`

2.在[NapCat](https://github.com/NapNeko/NapCatQQ)的releases下载NapCat.Shell.Windows.OneKey.zip

3.安装NapCat，并扫码登录QQ，然后ctrl+c退出

4.打开NapCat.Shell.Windows.OneKey\NapCat.版本.Shell\versions\版本\resources\app\napcat\config\onebot11_你的qq号.json

5.替换成并保存`{
  "network": {
    "httpServers": [],
    "httpSseServers": [],
    "httpClients": [],
    "websocketServers": [
      {
        "name": "default",
        "enable": true,
        "host": "127.0.0.1",
        "port": 3001,
        "token": ""
      }
    ],
    "websocketClients": [],
    "plugins": []
  },
  "musicSignUrl": "",
  "enableLocalFile2Url": false,
  "parseMultMsg": false,
  "imageDownloadProxy": "",
  "timeout": {
    "baseTimeout": 10000,
    "uploadSpeedKBps": 256,
    "downloadSpeedKBps": 256,
    "maxTimeout": 1800000
  }
}`

6.打开NapBot和qqbot_client.py

--------------------------------------------------------------
指令教程

！和!都可以

!ping - 测试

!link [地址] [密码]    !!!注意!!! 假设你的服务器地址是mc.1145.com,你需要把link的地址写成mc.1145.com:[端口]，请注意服务器端口开放情况

!unlink - 切断关联

!bind - 绑定码  给一个四位数验证码，在服务器中使用

!unbind - 解绑

!state [1/2] - 在线/隐身   state默认为1，若改变为2，message播报不会播报该玩家上下线

!message [on/off] - 播报开关  播报服务器在线/下线  实时播报玩家上下线

!disturb [开始] [结束]/none - 播报时间段   格式[hhmm] [hhmm]   例如!disturb 0600 0100就是在上午六点到第二天凌晨一点播报message

!server - 查看状态

-------------------------------------------------

awabot_config.json可以更改端口，密码



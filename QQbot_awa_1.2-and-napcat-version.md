**#此教程仅适用于v1.2及以前的版本和napcat的版本**


此 bot 需要使用 [NapCat](https://github.com/NapNeko/NapCatQQ)

**使用方法（仅 Windows）**

1. 您需要一个 Python 3.8 及以上版本（3.9 及以上未验证，3.8 可以运行），安装依赖：
   ```
   pip install aiohttp websockets pycryptodome
   ```

2. 在 [NapCat](https://github.com/NapNeko/NapCatQQ) 的 Releases 下载 `NapCat.Shell.Windows.OneKey.zip`

3. 安装 NapCat，并扫码登录 QQ，然后 `Ctrl + C` 退出

4. 打开配置文件：
   ```
   NapCat.Shell.Windows.OneKey\NapCat.版本.Shell\versions\版本\resources\app\napcat\config\onebot11_你的qq号.json
   ```

5. 替换成以下内容并保存：
   ```json
   {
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
   }
   ```

6. 打开 NapBot 和 `qqbot_client.py`

---

## 指令教程

`！` 和 `!` 来代替 `/`



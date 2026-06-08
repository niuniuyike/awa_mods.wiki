**#此教程仅适用于v1.2及以前的版本**

**#此教程仅适用于v1.2及以前的版本**

**#此教程仅适用于v1.2及以前的版本**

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

`！` 和 `!` 都可以

| 指令 | 说明 |
|------|------|
| `!ping` | 测试机器人连通状态 |
| `!link [地址] [密码]` | 绑定服务器。**注意**：地址格式填写 `IP:端口`，例：`mc.1145.com:1146`，请确保服务器端口正常开放（默认模式下禁用） |
| `!unlink` | 切断与当前服务器的关联（默认模式下禁用） |
| `!bind` | 获取4位绑定验证码，群聊需私聊机器人，拿到验证码后在游戏内完成绑定 |
| `!unbind` | 解除当前QQ与游戏账号的绑定 |
| `!state [1/2]` | 在线/隐身。默认 1（在线），设为 2 后，上下线不会在播报中展示 |
| `!message [on/off]` | 进出播报开关，控制是否实时播报玩家上下线 |
| `!disturb [开始] [结束]/none` | 限定播报时间段，时间格式为4位数字`hhmm`。例：`!disturb 0600 0100` 代表早6点至次日凌晨1点播报；`!disturb none` 恢复全天播报 |
| `!server` | 查看服务器在线人数与玩家列表 |
| `!tps` | 查看服务器实时TPS运行状态 |
| `!player [游戏ID]` | 查询玩家游玩数据，已绑定账号直接输入指令可查询自身数据 |
| `!admin` | 查看服务器管理员列表（管理员可用） |
| `!requests` / `!request` | 查看玩家进服审核列表（管理员可用） |
| `!accept [编号/all]` | 通过进服审核（管理员可用） |
| `!refuse [ID/QQ]` | 拒绝申请或解绑玩家（管理员可用） |
| `!ban [玩家名] [可选小时]` | 封禁玩家，不填时长为永久封禁（管理员可用） |
| `!unban [玩家名]` | 解除玩家封禁（管理员可用） |
| `!changelog` | 查看服务器更新日志 |
| `!changelog edit 内容` | 编辑更新日志（管理员可用） |
| `!help` | 查看简易指令列表 |
| `!helpmore` | 查看完整指令说明 |

---

`awabot_config.json` 可以更改端口、密码（服务器端的config文件夹下）

---

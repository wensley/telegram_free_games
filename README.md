Free games notifier for telegram. standalone version, part of [Alice](https://github.com/Mayuri-Chan/Alice)  
  
## Requirements  
• python 3.10  
• pip
  
## How to use   

### Prepare

• clone this repository  
• run in terminal   
```bash
pip3 install -r requirements.txt
```  
• open games folder  
• copy/rename sample_config.py to config.py  
• edit and fill config.py  
  
### Running bot
• run in terminal
```bash
python3 -m games
```  
  
## Configuration（配置文件说明）

把 `games/sample_config.py` 复制为 `games/config.py` 后逐项填写：

| 字段 | 类型 | 说明 |
|------|------|------|
| `API_ID` | int | 在 https://my.telegram.org → API development tools 获取的 App ID |
| `API_HASH` | str | 同上获取的 App Hash |
| `BOT_SESSION` | str | 由 `python3 session_maker.py` 生成的 bot 会话串 |
| `DATABASE_URL` | str | PostgreSQL 连接串（本项目仅支持 PostgreSQL，SQLAlchemy + psycopg2），MongoDB 串不可用 |
| `WORKERS` | int | 并发工作线程数，默认 `6` 即可 |
| `GAME_CHAT` | int/str/list | 接收免费游戏通知的群/频道/用户，支持超群 id（如 `-1001234`）、用户名（如 `"zhcnxyz"`）、话题格式 `"chat:thread_id"`（如 `"zhcnxyz:293"`）；填列表可发到多个目标 |
| `TZ` | str | 本地时区，如 `"Asia/Shanghai"` |
| `INTERVAL` | int | 扫描免费游戏的间隔秒数，默认 `30*60`（30 分钟） |

> 注意：`GAME_CHAT` 支持单个目标（数字 id / 用户名）也支持列表和话题格式。数字 id 要求 bot 会话已缓存过该群，填用户名字符串最稳定；话题格式用 `chat:thread_id`（如 `"zhcnxyz:293"`）。详见 Troubleshooting。

## Usage（完整使用流程）

1. **安装依赖**
   ```bash
   pip3 install -r requirements.txt
   ```
2. **生成配置文件**：复制 `games/sample_config.py` 为 `games/config.py`，按上表填写。
3. **生成 bot 会话**（先用 @BotFather 创建 bot 拿到 token）：
   ```bash
   python3 session_maker.py
   ```
   按提示输入 api_id / api_hash 和 bot token，把输出的 session string 填入 `config.py` 的 `BOT_SESSION`。
4. **把 bot 加进目标群**：在 Telegram 中把 bot 加入接收通知的群，并在群里发一条消息让 bot 感知到该群。
5. **前台运行**：
   ```bash
   python3 -m games
   ```
6. **（可选）作为 systemd 服务后台常驻**：参考 Troubleshooting 第 4 节创建 unit 文件，然后
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl enable --now tg-free-game
   journalctl -u tg-free-game -f
   ```

## Thanks To

• [Pyrogram](https://github.com/pyrogram)  
• [Joakim Hellsén](https://github.com/TheLovinator1)  

---

## Troubleshooting

### 1. APScheduler 导入失败
- 症状：`ModuleNotFoundError: No module named 'apscheduler.schedulers'`
- 原因：`requirements.txt` 指定的 git master 版 APScheduler（`4.0.0a6.post37`）包目录是 `_schedulers/`，与 `games/games.py` 中的导入路径不一致。
- 修复：`games/games.py` 第 6 行使用 `from apscheduler._schedulers.async_ import AsyncScheduler`。
- 注意：PyPI 上没有 `apscheduler==4.1.*`，不要这样安装。

### 2. 数据库连接失败（Supabase IPv6-only）
- 症状：`psycopg2.OperationalError ... Network is unreachable`
- 原因：本项目仅支持 PostgreSQL（SQLAlchemy + psycopg2）；部分 Supabase 数据库只有 AAAA(IPv6) 记录，VPS 无 IPv6 时无法连接。
- 诊断：`dig +short A db.xxx.supabase.co`（无输出 = 纯 IPv6）。
- 修复：改用带 IPv4 的连接池主机 `postgresql://postgres.<project_ref>:<password>@aws-0-<region>.pooler.supabase.com:6543/postgres?sslmode=require`。

### 3. GAME_CHAT 配置
- `GAME_CHAT` 支持单个目标，也支持列表发到多个目标：`GAME_CHAT = ["zhcnxyz", "-1001234:293"]`。
- 支持话题（forum）目标：用 `chat:thread_id` 格式，如 `"zhcnxyz:293"` 或 `"-1001234:293"`，通知会发到该群指定话题；不带 `:` 则发到群的普通消息 / General 话题。
- 数字 id 要求 bot 会话已缓存过该群（先让 bot 加群并收到一次消息）；直接填群 username 字符串最可靠，如 `GAME_CHAT = "zhcnxyz"`。

### 4. systemd 部署
- 入口必须用 `venv/bin/python -m games`，不能用 `python games.py`（后者 sys.path 不含项目根目录，`from games import ...` 会失败）。
- 示例 unit 文件：

```ini
[Unit]
Description=tg-free-game Bot
After=network.target

[Service]
User=root
WorkingDirectory=/root/telegram_free_games
ExecStart=/root/telegram_free_games/venv/bin/python -m games
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

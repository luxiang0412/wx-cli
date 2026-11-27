---
name: wx-cli
description: "wx-cli — 从本地微信数据库查询聊天记录、联系人、会话、收藏等。用户提到微信聊天记录、联系人、消息历史、群成员、收藏内容时，使用此 skill 安装并调用 wx-cli。"
---

# wx-cli

## Triggers

- 查微信聊天记录
- 微信消息历史
- 微信联系人
- 微信群成员
- 微信群昵称 / 群名片
- 微信收藏
- wechat history / messages / contacts
- wx-cli
- 帮我看看微信里
- 搜索微信消息

## Prerequisites

- macOS（Apple Silicon / Intel）、Linux 或 Windows
- 微信桌面版 4.x 已安装并**登录**
- Node.js >= 14（npm 安装）或 curl / 源码构建
- 首次 `wx init` 需要提升权限（macOS/Linux: `sudo`；Windows: 管理员）

### macOS 新用户注意（常见误区）

- **看签名决定要不要关 SIP**：`codesign -dvv /Applications/WeChat.app 2>&1 | grep -E "Signature|flags"`
  - `flags=0x2(adhoc)`：`sudo` 即可，SIP 可以开着
  - `flags=0x10000(runtime)`（App Store / 官方包）：SIP 开启时内核会拒绝 `task_for_pid` 与 lldb attach，**root 也不行**，需临时 `csrutil disable`（取完立刻 `csrutil enable`）
- **不需要**预先 `codesign` / ad-hoc 重签 WeChat（wx-cli 不会改 WeChat.app）
- 微信必须**已登录并在运行**；首次 init 用 `sudo`
- 「开发者工具」TCC 授权**不是** hardened runtime 包的解法（开发者模式已开也会被拒绝）

---

## 安装

源码仓库：[luxiang0412/wx-cli](https://github.com/luxiang0412/wx-cli)（当前 **private**）。
Gitee 镜像：`git@gitee.com:luxiang0412/wx-cli.git`。

### 推荐：源码构建（需仓库读权限 + SSH）

```bash
git clone git@github.com:luxiang0412/wx-cli.git && cd wx-cli
# 或镜像：git clone git@gitee.com:luxiang0412/wx-cli.git && cd wx-cli
cargo build --release
mkdir -p ~/.local/bin && rm -f ~/.local/bin/wx && cp target/release/wx ~/.local/bin/wx
wx --version
```

升级已有安装：

```bash
cd /path/to/wx-cli && git pull && cargo build --release \
  && rm -f ~/.local/bin/wx && cp target/release/wx ~/.local/bin/wx
```

> macOS 上直接 `cp` 覆盖同一路径的 ad-hoc 已签名二进制会被 AMFI 杀掉（`Killed: 9`），必须先 `rm` 再拷。

### 其他

- 有 `gh` 权限时：`gh release download -R luxiang0412/wx-cli -p 'wx-macos-arm64' -O ~/.local/bin/wx`
- **不要**依赖公开 npm 旧包（`@jackwener/wx-cli`，registry 上是旧版本）
- 匿名 curl `install.sh` 在 private 仓库下会 404

---

## 初始化（首次使用，只需一次）

### macOS

1. 打开并登录微信  
2. 在**本机 GUI Terminal** 执行：

```bash
sudo wx init
```

3. 若缺分片密钥（`unknown_shards` / 匹配数过低），用**短窗口 + 跳过内存重扫**分批补：

```bash
sudo wx key extract --hook-seconds 60 --skip-scan
```

窗口期内必须**真的在微信里操作**（hook 只在 DB 页被解密时才命中）：

| 参数 | 作用 |
|---|---|
| `--skip-scan` | 跳过每轮 GB 级内存重扫；已有密钥会保留 —— 补冷分片必用 |
| `--hook-seconds N` | 窗口上限；**N 秒无新 key 会提前 detach**（默认按窗口 1/4，最快 10s），不必手动中断 |
| `--wait-for-wechat S` | 先等微信进程出现再 attach（冷启动：命令先挂着，再打开微信） |

**写操作比读操作可靠**（读可能被 page cache 拦住，写必然解密+加密页）：给「文件传输助手」发一张图片 → `media_0`；发一条消息 → 对应 `message_N` 分片；收藏一条 → `favorite_fts`；通讯录/收藏搜索 → 对应 `_fts`。

**hook 期间微信会卡顿**（SQLCipher 每页解密都命中断点），所以用 20~60 秒短窗口、按功能分轮，不要开 300 秒长窗口。

`wx init` 会：检测数据目录 → 内存扫描 + LLDB hook 取 per-DB 密钥 → 写入 `~/.wx-cli/config.json` 与 `all_keys.json`。

**不要**执行 `codesign --force --deep --sign - /Applications/WeChat.app`：会打乱 TCC（截图/公众号权限异常等）。官方签名包的正确解法是**临时关闭 SIP**（`csrutil disable` → 取钥 → `csrutil enable`），重签只作为「不能关 SIP」时的最后手段。

### Linux

```bash
sudo wx init
```

### Windows（管理员 PowerShell）

```powershell
wx init
```

初始化完成后，后续查询**无需 sudo**，daemon 在首次调用时自动启动；日常查询**不要求微信进程一直运行**。

预检：

```bash
wx doctor --json
wx key list --json
```

缺关键分片时**只**推荐：`sudo wx key extract --hook-seconds 60 --skip-scan`（窗口内按上面的操作清单逐类补）。不要循环 `init --force`。

---

## 命令速查

所有命令默认输出 YAML，更省 token & 易读；`--json` 可切换为 JSON（方便 `jq` 处理等）。

### 会话与消息

```bash
# 最近 20 个会话
wx sessions

# 有未读消息的会话
wx unread

# 只看真人（私聊 + 群聊）的未读，过滤公众号与折叠入口
wx unread --filter private,group

# 上次检查后的新消息（增量）
wx new-messages
wx new-messages --json          # JSON 输出，适合 agent 解析

# 聊天记录（支持昵称/备注名）
wx history "张三"
wx history "张三" -n 2000
wx history "AI群" --since 2026-04-01 --until 2026-04-15 -n 100

# 全库搜索
wx search "关键词"
wx search "关键词" -n 500
wx search "会议" --in "工作群" --since 2026-01-01
```

`history` / `search` / `export` 都支持 `-n` / `--limit` 指定返回条数。默认值只是为了避免一次输出过多，不是硬上限。

`sessions` / `unread` / `history` / `new-messages` / `stats` 的输出都带 `chat_type` 字段，agent 可据此分流：

| 取值 | 含义 | username 特征 |
|------|------|--------------|
| `private` | 真人私聊 | `wxid_*` 或自定义短号 |
| `group` | 群聊 | `*@chatroom` |
| `official_account` | 公众号 / 订阅号 / 服务号 / 系统通知 | `gh_*`、`biz_*`、`mphelper`、`qqsafe`、`@opencustomerservicemsg` |
| `folded` | 折叠入口（订阅号折叠、折叠群聊的聚合条目） | `brandsessionholder`、`@placeholder_foldgroup` |

`wx unread --filter` 支持 `private` / `group` / `official` / `folded` / `all`，逗号分隔多选。默认 `all`。

群聊消息里的 `last_sender`、`sender` 和 `stats.top_senders` 会优先显示群昵称（群名片）。如果本地数据库没有群昵称，再回退到联系人备注、微信昵称或 username。

`history` / `search` / `new-messages` / `attachments` 和 `stats.top_senders` 在群上下文里同时输出稳定身份三件套：`sender_username`（稳定 wxid，用来区分同名成员）/ `sender_contact_display`（备注 > 昵称 > wxid 兜底）/ `sender_group_nickname`（群名片，等价于 `sender` 的来源，免去再做字符串解析）。当 wxid 解析不到时，这三字段不会输出，避免空字符串污染下游过滤。

`sessions` / `unread` / `history` / `search` / `new-messages` / `stats` / `attachments` 的 stdout 现在统一是 wrapper：

```json
{
  "messages": [...],
  "meta": {
    "status": "ok",
    "unknown_shards": [],
    "chat_latest_timestamp": 1715750400,
    "chat_latest_db": "message/message_2.db",
    "session_last_timestamp": 1715760000
  }
}
```

其中：

- `status = possibly_stale_unknown_shards`：磁盘上出现 daemon 不认识的新 `message_N.db`，先跑 `sudo wx key extract --hook-seconds 60 --skip-scan`
- `status = possibly_stale`：`session.db` 记录的最新时间明显领先于本次查到的最新消息，结果可能漏消息
- `status = windowed`：这次查询本来就是窗口化/过滤后的局部视图，不应把它当作"全量最新状态"
- `--with-meta`：额外返回 `per_shard_latest` / `cache_mode_per_shard`
- `--debug-source`：在 `--with-meta` 基础上再暴露真实 `shard_paths`

引用消息（appmsg `type=57`）在 `history` / `search` / `new-messages` 输出里会展开为两行：第一行是当前回复，第二行以 `↳` 开头显示被引用原文，例如：

```text
[引用] 当前回复
  ↳ 发送者: 被引用内容
```

`--type link` / `--type file` 会覆盖微信 appmsg 的链接、文件、合并聊天记录和引用消息等变体；`search --type link` 也会匹配解压并格式化后的引用原文。

### 联系人与群组

```bash
# 联系人列表 / 搜索
wx contacts
wx contacts --query "李"

# 群成员列表
wx members "AI交流群"
```

`wx members --json` 每个成员包含：

- `username`：微信内部 username
- `display`：推荐展示名，优先使用群昵称
- `contact_display`：联系人备注或微信昵称
- `group_nickname`：群昵称；没有记录时为空字符串
- `is_owner`：是否群主

Agent 展示群成员时优先用 `display`。需要区分群昵称和联系人名时，再读取 `group_nickname` 与 `contact_display`。

### 朋友圈（SNS）

三个命令，作用各不同：

```bash
# 1) 互动通知（点赞 / 评论，默认仅未读）
wx sns-notifications
wx sns-notifications --include-read --since 2026-04-01 -n 100

# 2) 时间线：浏览本地缓存的朋友圈帖子
wx sns-feed                                    # 近 20 条
wx sns-feed --user "张三"                      # 只看某人
wx sns-feed --since 2026-04-01 --until 2026-04-18 -n 100

# 3) 全文搜索：在正文里找关键词
wx sns-search "关键词"
wx sns-search "婚礼" --user "李四" --since 2023-01-01 -n 50
```

**字段区分**：

- `sns-notifications` 返回"通知"条目：`type`（`like`/`comment`）、`from_nickname`、`content`（评论正文，点赞为空）、`feed_preview` + `feed_author`（对应的原帖）
- `sns-feed` / `sns-search` 返回"帖子"条目：`author`、`content`（朋友圈正文）、`media`、`media_count`（图片/视频数）、`location`、`timestamp`；`media` 字段含每张图的 url/thumb/key/token/md5/enc_idx/size，供下游做图片代理或离线渲染。`media_count = media.len()`，按 DOM 解析的合法 `<media>` 子节点计数（malformed XML 返回 0）

> 只保存你本地刷到过的朋友圈（微信 app 按需下载）。没刷到过的帖子不在本地，任何命令都拿不到。

### 公众号文章

公众号的文章推送存在独立的 `biz_message_*.db` 分片，与普通 `message_0.db` 分开：

```bash
# 最近 50 篇（默认）
wx biz-articles

# 更多
wx biz-articles -n 200

# 限定公众号（名称模糊匹配 display name / username）
wx biz-articles --account "返朴"

# 时间范围（YYYY-MM-DD，发布时间，非接收时间）
wx biz-articles --since 2026-05-01 --until 2026-05-10

# 仅有未读消息的公众号，每号取最新 1 篇（适合"今天有什么新推送"扫描）
wx biz-articles --unread
wx biz-articles --unread --account "Datawhale"   # 与 --account 取交集

# 下游消费：拿 URL 做内容抓取
wx biz-articles --since 2026-05-10 --json | jq '.[].url'
```

每条返回的字段：`account` / `account_username`（`gh_*`）/ `title` / `url`（`mp.weixin.qq.com` 链接）/ `digest` / `cover_url` / `time` + `timestamp`（文章发布时间）/ `recv_time_str` + `recv_time`（微信接收推送的时间）。多图文推送会展开为多行。

### 附件提取（图片）

聊天里的图片本体在 `xwechat_files/<wxid>/msg/attach/...` 下加密存储（`.dat`），需要按消息所在 `message_resource.db` 的 md5 + 平台相关 image key 才能解码。两步走：

```bash
# 1) 先列出图片附件，拿到不透明的 attachment_id
wx attachments "张三"
wx attachments "AI群" --kind image -n 100
wx attachments "AI群" --since 2026-04-01 --until 2026-04-15

# 2) 用 attachment_id 把单个资源解密写到指定路径
wx extract <attachment_id> -o ~/Desktop/photo.jpg
wx extract <attachment_id> -o /tmp/x.jpg --overwrite
```

`attachments` 输出每条带：`attachment_id` / `kind`（当前固定 `image`）/ `type` / `local_id` / `timestamp` / `time`，群聊里另带 `sender` 和稳定身份三件套（同上文）。命令名保留成 `attachments` 是为了后续扩到其他附件类型时不 break CLI。

`extract` 报告里带：`md5` / `dat_path` / `dat_size` / `output` / `output_size` / `format`（实际识别出的图片格式：jpg / png / gif / webp / hevc 等）/ `decoder`（实际选用的解码器：`legacy_xor` / `v1_aes` / `v2`）。

支持的解码档位：
- **legacy XOR**：早期单字节 XOR，无 magic（按文件首字节探测格式自动反推）
- **V1 fixed-AES**（`07 08 V1 08 07`）：AES-128-ECB + 固定 key `cfcd208495d565ef`
- **V2 AES + XOR**（`07 08 V2 08 07`）：AES-128-ECB + raw + XOR；AES key 平台派生

V2 image key 提取（macOS / Windows 自动；Linux 暂不支持）：
- macOS：`kvcomm` cache（`key_<uin>_*.statistic` 文件名取 uin → `md5(str(uin) + wxid)[:16]`）+ brute-force fallback；`xor_key = uin & 0xff`
- Windows：扫 `Weixin.exe` 内存匹配 `[A-Za-z0-9]{32|16}` 候选，按 V2 template ciphertext-block 反验

### 收藏与统计

```bash
# 全部收藏
wx favorites

# 按类型筛选：text / image / article / card / video
wx favorites --type image

# 搜索收藏内容
wx favorites --query "关键词"

# 聊天统计（发言人、消息类型、活跃时段）
wx stats "AI群"
wx stats "AI群" --since 2026-01-01
```

### 导出

```bash
# 导出为 Markdown（默认）
wx export "张三" --format markdown -o chat.md
wx export "张三" -n 2000 --format markdown -o chat.md

# 导出为 JSON
wx export "AI群" --since 2026-01-01 --format json -o chat.json
```

### Daemon 管理

```bash
wx daemon status
wx daemon stop
wx daemon logs --follow
```

---

## Agent 使用建议

查询结果需要程序处理时，统一加 `--json`：

```bash
wx sessions --json
wx new-messages --json
wx search "关键词" --json | jq '.results[0]'
wx history "张三" --json -n 50 | jq '.messages[0]'
wx history "张三" --json | jq '.meta'
wx history "张三" --json --with-meta | jq '.meta.cache_mode_per_shard'
```

CHAT 参数支持昵称、备注名、微信 ID，模糊匹配。不确定准确名称时，先用 `wx contacts --query` 搜索。

---

## 数据文件位置

```
~/.wx-cli/            # 目录 0700
├── config.json       # 配置（0600）
├── all_keys.json     # 数据库密钥（0600，敏感，勿分享/勿提交/勿同步）
├── daemon.sock       # Unix socket（0600）
├── daemon.pid / .log # 0600
└── cache/            # 0700，**解密后的明文 SQLite**（0600）
```

`cache/` 里是明文库（内容与微信库等价），不需要时可以整个删掉，会按 mtime 自动重建：

```bash
rm -rf ~/.wx-cli/cache/*     # 或 tmutil addexclusion ~/.wx-cli 排除备份
```

---

## 取钥之后的收尾（每次取钥都要做）

```bash
# 1) 恢复 SIP（恢复模式终端）→ 重启
csrutil enable

# 2) 校验：SIP 已开、关键分片齐全、无残留调试器
csrutil status && wx doctor && pgrep -fl "lldb|debugserver"

# 3) 权限收紧（新版本自动做，老版本手动）＋ 备份密钥
chmod 700 ~/.wx-cli ~/.wx-cli/cache
chmod 600 ~/.wx-cli/all_keys.json ~/.wx-cli/daemon.log ~/.wx-cli/cache/*
cp ~/.wx-cli/all_keys.json <加密备份位置>/wx-cli-keys.backup.json
```

- `~/.wx-cli/cache/` 是**解密后的明文库**，不需要时 `rm -rf ~/.wx-cli/cache/*`，会按 mtime 自动重建；建议 `tmutil addexclusion ~/.wx-cli`
- 日常命令不需要 `sudo`，也不依赖 `task_for_pid`
- 详细权限模型与弹窗问题见 `docs/macos-permission-guide.md`

---

## 常见问题

**是不是必须关 SIP？**：看微信签名。`flags=0x2(adhoc)` 不用；`flags=0x10000(runtime)`（App Store / 官方包，无 `get-task-allow`）必须**临时**关（恢复模式 `csrutil disable` → 取钥 → `csrutil enable`）。TCC「开发者工具」不能代替。

**微信重启后密钥失效 / 新分片没 key**：`sudo wx key extract --hook-seconds 60 --skip-scan`（微信必须正在运行；每轮只做一类操作，输出会列出每个缺库该做什么）。hook 期间微信会卡顿（每页解密都命中断点），8 秒无新 key 会自动 detach。

**是不是必须 ad-hoc 重签微信？**：默认不需要。只有 SSH / 无 GUI 且 attach 失败时才考虑，且有副作用。

**daemon 无响应**：`wx daemon stop` 后重新调用任意命令自动重启。

**用 wx 会被微信 / 腾讯发现吗**：日常读取（`sessions` / `history` / `search` / `export`）不可感知——只读打开、不写出网流量，微信沙箱也看不到 `~/.wx-cli`；唯一可被检测的是取钥时的 LLDB attach（`P_TRACED` + 短暂卡顿）。微信 4.2 内存中不保留明文 AES key，说明有加固意识，但目前无主动检测/上报。详见 README「可感知性」章节。

**找不到聊天**：用 `wx contacts --query` 确认昵称/备注名，或用微信 ID 直接查询。

**为什么只能获取 500 条消息？**：这是默认输出条数，不是硬限制。显式传 `-n` 即可，例如 `wx history "张三" -n 2000` 或 `wx export "张三" -n 2000 -o chat.md`。
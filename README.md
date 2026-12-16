<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/graph.svg?title=bilibili-medal-gift&subtitle=Automated%20Bilibili%20Live%20Fan%20Medal%20Gift%20CLI&logo=bilibili&align=left&mode=dark" />
    <img alt="bilibili-medal-gift — Automated Bilibili Live Fan Medal Gift CLI" src="https://shieldcn.dev/header/graph.svg?title=bilibili-medal-gift&subtitle=Automated%20Bilibili%20Live%20Fan%20Medal%20Gift%20CLI&logo=bilibili&align=left&mode=light" />
  </picture>
</p>

<p align="center">
  给 B 站关注列表或指定分区中正在直播的主播各送 1 个粉丝团灯牌，支持粉丝牌等级过滤、当日幂等去重与 <code>--dry-run</code> 预演估算。
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#命令行参数">命令行参数</a> ·
  <a href="#送礼与过滤机制">送礼与过滤机制</a> ·
  <a href="#配置与本地记录">配置与本地记录</a> ·
  <a href="#测试与许可">测试与许可</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="AGPL-3.0 License" src="https://shieldcn.dev/github/license/Hello-Moeka/bilibili-medal-gift.svg?variant=secondary" /></a>
  <a href="#快速开始"><img alt="Python CLI" src="https://shieldcn.dev/badge/Python-CLI-52525b.svg?variant=secondary&logo=python" /></a>
  <a href="#配置与本地记录"><img alt="QR Cookie Auth" src="https://shieldcn.dev/badge/Auth-QR%20Cookie-52525b.svg?variant=secondary" /></a>
  <a href="#命令行参数"><img alt="Dry-Run Supported" src="https://shieldcn.dev/badge/Mode-Dry--Run-52525b.svg?variant=secondary" /></a>
</p>

> [!WARNING]
> - **真实付费消耗**：粉丝团灯牌（`gift_id=31164`）为金瓜子付费礼物，单价通过 `giftConfig` 动态获取（通常为 `100` 金瓜子 = `0.1` 元 / 个，换算 `1 元 = 1000 金瓜子`）。
> - **分区大额风险**：`--all-area` 默认遍历父分区 `9`（虚拟主播）全部在播直播间，在播人数较多时消费较大；非 `--dry-run` 模式下送礼前会打印预计花费并要求输入 `yes` 确认。建议先运行 `--dry-run` 核对名单。
> - **凭据隔离**：`.env` 保存登录 Cookie，`sent_log.json` 记录送礼明细，均已配置在 `.gitignore` 中，请勿提交或泄露。

## 适合谁

- 每天需要给一批正在开播的关注主播续灯牌，不想逐个直播间手动送礼的人
- 希望先通过 `--dry-run` 核对目标主播名单与预计消费，再决定是否实际送出的人

## 核心能力

- **关注列表在播采集**：默认调用 `GetWebList`（`page_size=50`），仅收集 `live_status == 1`（直播中）的主播，跳过 `live_status == 2`（轮播），遇到首个未开播（`0`）即停止翻页。
- **分区全量在播采集**：启用 `--all-area [PARENT_ID]` 时，走 Web 端 `second/getList` 接口（`finger/spi` 设备指纹 + `nav` Wbi 签名 + 分区页 `w_webid` JWT 令牌），按 `0.5s/页` 节流并做空页复确认；命中 `-352` 风控时按 `30s` / `60s` 退避重试，以 `online > 0` 预过滤并按 `uid` 去重。
- **粉丝牌过滤**：通过 `fansMedal/panel` 分页拉取全部粉丝牌等级。关注模式默认仅送 `>= 15` 级主播，分区模式默认 `0`（不过滤）；支持 `--min-medal-level N` 自定义阈值或 `--only-no-medal` 专送无牌主播。
- **当日幂等去重**：结果按本地日期写入 `sent_log.json`。当日已 `success` 的主播自动跳过，失败记录当日可重试，跨天自动新建当日分组。
- **止损与防呆保护**：检测到余额不足（`code == -403` 或匹配关键词）立即终止整轮；连续 `3` 次鉴权失败（`code == -101`）自动停止并提示检查 Cookie。

## 快速开始

1. 安装依赖（`httpx>=0.27.0`、`python-dotenv>=1.0.0`、`qrcode>=7.4.0`）：

```bash
pip install -r requirements.txt
```

2. 预演验证（不花钱）：

```bash
python main.py --dry-run
```

> 若项目根目录没有 `.env`，或缺失 `SESSDATA` / `bili_jct` / `DedeUserID`，程序会在终端打印 ASCII 二维码；使用哔哩哔哩 APP 扫码确认后，白名单 Cookie 会自动写入 `.env`，后续运行直接复用。

3. 正式运行与常用场景：

```bash
# 默认模式：向关注列表中粉丝牌 >= 15 级的在播主播各送 1 个灯牌
python main.py

# 强制重新扫码登录并覆盖 .env
python main.py --login

# 关闭等级过滤，给全部在播关注主播送灯牌
python main.py --min-medal-level 0

# 只给当前没有粉丝牌的关注主播送灯牌
python main.py --only-no-medal

# 分区模式预演（不传 ID 时默认 9=虚拟主播）
python main.py --all-area --dry-run

# 自定义两次送礼之间的随机间隔（秒）
python main.py --min-interval 1 --max-interval 3
```

## 命令行参数

| 参数 | 说明 | 默认值 |
| --- | --- | --- |
| `--dry-run` | 只列出待送名单，不查询单价且不实际送礼 | 关 |
| `--login` | 强制重新扫码登录并覆盖写入 `.env` | 关 |
| `--min-interval` | 两次送礼之间的最小随机间隔秒数（`float`） | `0.5` |
| `--max-interval` | 两次送礼之间的最大随机间隔秒数（`float`） | `1.5` |
| `--min-medal-level` | 粉丝牌最低等级才送礼，设为 `0` 关闭过滤（与 `--only-no-medal` 互斥） | 关注模式 `15` / 分区模式 `0` |
| `--only-no-medal` | 只给没有粉丝牌的主播送礼（与 `--min-medal-level` 互斥） | 关 |
| `--all-area [PARENT_ID]` | 遍历指定父分区全部在播主播（不填参数值时默认 `9` 虚拟主播；正式送礼前需输入 `yes` 确认） | 关 |

## 送礼与过滤机制

1. **鉴权加载**：读取 `.env`，缺失核心字段或传入 `--login` 时通过 `QrLogin` 完成扫码登录。
2. **名单采集**：默认拉取关注在播列表（`GetWebList`）；传入 `--all-area` 时拉取分区在播列表（`second/getList`）。
3. **当日去重**：读取 `sent_log.json`，跳过当日 `status == "success"` 的主播 `uid`。
4. **粉丝牌过滤**：当 `--only-no-medal` 启用或最低等级 `> 0` 时翻页拉取 `fansMedal/panel`，在终端展示最多前 `50` 条被跳过主播及原因。
5. **预演 / 单价 / 确认**：`--dry-run` 在此处输出名单并退出；否则从 `giftConfig`（带 `24h` 本地缓存）获取单价，在 `--all-area` 模式下打印预计金额并等待输入 `yes`。
6. **逐个送礼与汇总**：调用 `sendGold` 送出 `1` 个 `gift_id=31164` 金瓜子礼物并原子写入 `sent_log.json`；每轮间随机等待 `[--min-interval, --max-interval]` 秒，遇到余额不足或连续 `3` 次 `-101` 鉴权失败立即停止，最后打印成功/失败/跳过/剩余统计。

## 配置与本地记录

<details>
<summary>环境变量、Cookie 白名单与缓存路径说明（.env / .env.example）</summary>

`.env.example` 仅包含必需的 3 个登录字段占位符，推荐通过首次运行或 `--login` 自动扫码生成，也可手动填写后保存为 `.env`：

```env
SESSDATA=
bili_jct=
DedeUserID=
```

为避免持久化无关信息，`main.py` 中的 `ENV_COOKIE_FIELDS` 仅把以下白名单 Cookie 写入 `.env`：

`SESSDATA`、`bili_jct`、`DedeUserID`、`DedeUserID__ckMd5`、`buvid3`、`buvid4`、`buvid_fp`、`fingerprint`、`LIVE_BUVID`、`bili_ticket`、`bili_ticket_expires`、`sid`、`b_nut`、`b_lsid`

可选环境变量：

| 变量名 | 说明 | 默认值 |
| --- | --- | --- |
| `GIFT_PRICE_CACHE_FILE` | 覆盖灯牌单价本地缓存文件路径（缓存 TTL 为 `86400` 秒） | 项目根目录 `gift_price_cache.json` |

</details>

<details>
<summary>本地记录格式（sent_log.json）与项目结构</summary>

`sent_log.json` 按本地日期（`YYYY-MM-DD`）分组存储，键为目标主播 `uid`（字符串），通过 `.tmp` + `os.replace` 原子写入：

```json
{
  "2026-08-19": {
    "12345": {
      "uname": "主播A",
      "room_id": 67890,
      "sent_at": "2026-08-19 14:32:05",
      "status": "success"
    }
  }
}
```

目录结构：

```text
.
├── main.py                  # CLI 入口、参数解析与主送礼流程编排
├── requirements.txt         # 运行时依赖（httpx、python-dotenv、qrcode）
├── .env.example             # Cookie 环境变量模板
├── LICENSE                  # GNU AGPL-3.0 许可证
├── src/
│   ├── api/
│   │   ├── client.py        # BiliClient：httpx 会话、随机 UA、重试与 Cookie 注入
│   │   ├── login.py         # QrLogin：终端 ASCII 二维码扫码与 Cookie 提取
│   │   ├── follow.py        # get_live_follows：关注在播列表翻页
│   │   ├── area.py          # get_area_live_rooms：分区在播采集与 -352 退避
│   │   ├── wbi.py           # get_wbi_context / sign_area_params：Wbi 与 w_webid 签名
│   │   ├── medal.py         # get_medal_levels / filter_*：粉丝牌获取与过滤
│   │   └── gift.py          # get_medal_gift_price / send_medal_gift：单价缓存与送礼
│   └── storage/
│       └── sent_log.py      # sent_log.json 读写、当日幂等判定与原子持久化
└── tests/                   # 基于 mock 响应的 8 个单元测试模块
```

</details>

## 测试与许可

- **运行单元测试**（全部用例使用 `unittest.mock` 与构造的 `httpx.Response`，不会请求真实 B 站接口，也不会产生消费）：

```bash
python -m pytest -v
```

- **开源协议**：本项目基于 [GNU AGPL-3.0](LICENSE) 协议开源。

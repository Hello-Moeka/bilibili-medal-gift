# 粉丝团灯牌自动赠送工具

给 B 站关注列表里正在直播中的主播各送 1 个粉丝团灯牌，当日去重不重送。支持按粉丝牌等级过滤，默认仅向粉丝牌 15 级及以上的主播送礼。

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="灯牌赠送前检查在播状态和等级，今日已送的账号会跳过，支持 dry-run 预演。">
</p>

## 适合谁

- 每天要给一批在播熟人主播续灯牌，不想逐个手动送的人
- 想先 `--dry-run` 估算名单与花费，再决定是否真送的人

## 能做什么

- 默认送关注列表里 `live_status==1`（直播中）的主播，轮播跳过
- 分区模式走 web 端 `second/getList` 接口（Wbi 签名 + w_webid 令牌），仅返回开播中的直播间
- 另有 0.5s/页节流与 -352 风控退避重试，可选逐房间复核开播状态
- 粉丝牌等级通过 `fansMedal/panel` 接口翻页获取全部粉丝牌
- 当日已成功赠送的主播不再重送；失败的当日可重试；跨天自动新建当日记录
- 余额不足立即停止整轮

灯牌为付费礼物（`gift_id=31164`，100 金瓜子 = 0.1 元 / 个），请知悉。

## 快速开始

1. 安装依赖：`pip install -r requirements.txt`
2. 首次运行：`python main.py --dry-run`
   - 若没有 `.env`（或 cookie 失效），会自动弹出终端二维码，用哔哩哔哩 APP 扫码登录
   - 登录成功后 cookie 自动写入 `.env`，下次运行直接复用
3. 重新登录：`python main.py --login`（强制重新扫码，覆盖旧 cookie）
4. 预演（不花钱验证）：`python main.py --dry-run`
5. 正式运行：`python main.py`

依赖原文：`httpx>=0.27.0`、`python-dotenv>=1.0.0`、`qrcode>=7.4.0`。

## 参数

| 参数 | 说明 | 默认 |
| --- | --- | --- |
| `--dry-run` | 只列出不实际送礼 | 关 |
| `--login` | 扫码登录重新获取 cookie（覆盖 .env） | 关 |
| `--min-interval` | 最小送礼间隔秒 | 0.5 |
| `--max-interval` | 最大送礼间隔秒 | 1.5 |
| `--min-medal-level` | 粉丝牌最低等级才送礼，设 0 关闭过滤 | 关注模式 15，分区模式 0 |
| `--only-no-medal` | 只给没有粉丝牌的主播送礼（与 --min-medal-level 互斥） | 关 |
| `--all-area [ID]` | 遍历指定父分区全部在播主播送礼（默认 ID=9 虚拟主播）。正式送礼前要求输入 yes 确认花费 | 关 |

## 本地记录

送礼结果存于 `sent_log.json`，按日期分组。当日已成功赠送的主播不会重送；失败的主播当日可重试。跨天自动新建当日记录。

`.env` 仅存白名单内 cookie 字段（`SESSDATA`、`bili_jct`、`DedeUserID` 等），其它无关 cookie 不存。不要提交 `.env` 与 `sent_log.json`。

## 说明（原文保留要点）

- `--all-area` 模式会翻页拉取整个父分区的在播主播（虚拟主播分区约数百个开播），**花费可能较大**：预计金额 = 灯牌单价 x 待送数，正式送礼前必须输入 `yes` 确认。建议先用 `--dry-run` 估算
- `--min-medal-level N` 只送 N 级及以上的；`--only-no-medal` 只送没有粉丝牌的；两者互斥。分区模式默认不过滤，需要时显式传参
- 余额不足立即停止整轮

## 许可证

本项目基于 [AGPL-3.0](LICENSE) 协议开源。

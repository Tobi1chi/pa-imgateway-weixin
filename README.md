# @pa-imgateway/weixin

让 PA 住进你的微信：用官方的 ClawBot（iLink）收发消息。直接对接微信后端，不需要 OpenClaw。实现通道网关的 `ChannelAdapter`，可单独试用，也可作为 DSH 插件。

**没有在真实微信上验证过。** 装之前先看 [能不能这么接](docs/compliance.md)，装之后照 [实测清单](docs/real-device-checklist.md) 走一遍。

## 能做什么

- 扫码登录：终端二维码、PIN、本人/他人（他人要先实名）。登录后正在运行的通道自动接上，不用重启。
- 收：文字、图片、语音（微信自带转写放在附件 `transcript`，音频转成 wav）、文件、视频、引用。
- 发：文字（长文自动分条，不拆坏代码块）、图片、文件。语音按文件发。
- 正在输入提示。
- 没有按钮就用“回复 1 / 2”。同时有几个问题没答时，编号接着排（3 / 4…），也可以引用那条消息再回。
- 断线自动重连，重启不丢不重；发送有账本，同一个 `key` 只补没发出去的部分。
- 说实话：能不能主动发、为什么没发出去，都返回明确原因。

## 装

需要 Node ≥ 24.9。

```bash
npm ci --ignore-scripts
```

接到 DSH（0.2.2-rc.5，需要先装通道网关 `pa-imgateway/gateway`）：

```bash
dsh plugin --profile pa add ~/Workspace/AI/pa-imgateway/weixin
```

## 登录

```bash
PA_DATA_DIR=<数据目录> node bin/pa-weixin.ts login
```

`--pin` 主动要求手机显示 PIN。其他命令：`status`、`logout`、`trial`（不接 DSH 的真机试用）、`trial --report`、`push <文字>`。`push` 和 `trial` 要先停掉正在运行的通道。

## 配

什么都不填就能用。要改的话写 `<数据目录>/pa-imgateway/weixin/config.json`（0600）：

| 键 | 默认 | 什么时候改 |
|---|---|---|
| `receiptless` | `"unknown"` | 实测发现“微信不给消息编号但手机收得到”时改 `"ok"` |
| `maxTextLength` | 2000 | 想少分几条（每条都占额度）就调大 |
| `windowCooldownMs` | 600000 | 窗口关了之后多久再试一次 |
| `botAgent` | `PA-Weixin/0.1.0 DSH/0.2.2-rc.5` | 如实填你的客户端名 |
| `mediaRetentionDays` | 30 | 收到的附件保留天数，0 不清 |

全部键见 [设计](docs/design.md)。登录凭证在同目录 `account.json`（0600），不要删：有报告说丢了之后绑不回来。

## 已知不足

- **主动推送靠不住。** 用户不说话一段时间后微信拒收。公开报告从 2 分钟到 24 小时都有，没有官方数值，所以能力里只写 `window`、不写小时数。还有报告说每条用户消息之后最多回 10 条左右。窗口关了返回 `window-closed`，用户再发一句话就恢复。
- **“发送成功”可能是假的。** 2026 年 8 月以来不少账号返回 `ret:0` 但没有消息编号，手机上看不到。默认报 `unknown`，不当成功。
- **可能绑不上。** 手机提示“运行环境存在风险”时没有自助解法，不要反复扫码。
- 微信机器人没有群聊、没有按钮、不能改已发消息、不支持发语音条。
- 微信对重复发送的同一文件可能给错密钥（上游 #193），解不开时会告诉用户改名再发。
- `unknown` 之后再用同 key 调 `send` 会重发那一条；微信是否按 `client_id` 去重未知，所以没有声明 `idempotentSend`。
- 主人短回复恰好是“1”“2”或选项文字，会被当成回答还没答的问题（24 小时内）。
- 包导出的是 TypeScript 源码，只能以本地目录 link 的方式装；发 npm 要先编译。

## 测试

```bash
npm test
```

真 DSH 集成测试（假微信后端 + 假网关，不随 `npm test` 跑）：`DSH_BIN=<dsh 入口> node --test test/integration/dsh.test.mjs`，加 `DSH_BASE=1` 连 dsh-base 一起加载。

测试结果、没验证的、待决定的见 [交付报告](reports/delivery.md)。

腾讯代码的 MIT 声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 许可

MIT，见 [LICENSE](LICENSE)。第三方代码的声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

# ✦ Muse 邀请码互助站

**分享火花。** 一个社区共享的 [Muse](https://muse.ai/) 邀请码目录，由 [zyj-cool](https://github.com/zyj-cool) 维护。

[🚀 互动版（可直接发布 / 反馈 / 自动下架）](https://muse-invite-hub.app.workbuddy.host/) · [静态镜像](https://zyj-cool.github.io/muse-invite-hub/) · [提交邀请码](https://github.com/zyj-cool/muse-invite-hub/issues/new?template=share-code.yml) · [反馈](https://github.com/zyj-cool/muse-invite-hub/issues)

> 互动版使用云端存储：任何人都能直接发布邀请码，并对每个码反馈「能用 / 不能用」。累计 2 条「不能用」且多于「能用」时，该码自动从主列表下架并移入「已下架」区。静态镜像仅供查看源码中的清单数据。

> 独立社区项目，与 Muse / Meta 无关联。列表中的邀请码不保证可用、不保证仍有名额，也不构成任何奖励承诺。

## 我的邀请码

> 快来看看你的个人 AI 智能体 Muse。在加入后的 48 小时内通过「设置」兑现我的邀请码，我们就能分别获得 10 亿个 Muse 词元。

| 项目 | 内容 |
| --- | --- |
| 邀请码 | `A7MOPS` |
| 加入链接 | https://muse.ai/join |
| 兑换时限 | 加入后 48 小时内，在「设置」中兑现 |
| 奖励说明 | 双方各得 10 亿 Muse 词元（以 Muse 官方实际规则为准） |

## 怎么用

1. 打开 [https://muse.ai/join](https://muse.ai/join) 注册并加入。
2. 加入后 **48 小时内**进入「设置」。
3. 填入邀请码 `A7MOPS` 并兑现。
4. 按活动规则，双方各获得 10 亿 Muse 词元。

## 邀请码目录

所有已收录的邀请码保存在 [`data/invite-codes.json`](data/invite-codes.json)，网页版会自动读取该文件展示卡片。

| 邀请码 | 来源 | 备注 | 收录日期 |
| --- | --- | --- | --- |
| `A7MOPS` | [zyj-cool](https://github.com/zyj-cool) | 48 小时内通过设置兑现，双方各得 10 亿词元 | 2026-12-14 |

## 提交你的邀请码

**推荐：在[互动版](https://muse-invite-hub.app.workbuddy.host/)页面直接填写表单发布**，提交后立即展示。

也可以用 GitHub Issue：点击 [提交邀请码](https://github.com/zyj-cool/muse-invite-hub/issues/new?template=share-code.yml)，填写邀请码与来源，由维护者合并进静态清单。

- 邀请码为 6 位字母或数字（A–Z、0–9），不带连字符。
- 请只分享你有权公开、且不属于密码 / 验证码 / 会话令牌的码。
- 提交即表示你同意公开，并同意把邀请码收录进目录。
- 收录不代表官方验证；格式正确不代表一定能兑换。

## 反馈与下架

在互动版每张卡片上点「✓ 能用」或「✗ 不能用」即可反馈（同一浏览器每个码只能反馈一次）。

- 统计规则：分别累计「能用 / 不能用」人数，显示在卡片上。
- 下架规则：累计 **2 条及以上「不能用」且多于「能用」**时，该码自动从主列表移到「已下架 / 反馈失效」区，不再作为推荐展示。数据仍保留，可随时复查。
- 手动下架：维护者可对 `invite_codes.hidden` 置真，立即下架任意码。
- GitHub 静态清单的反馈仍走 [Issues](https://github.com/zyj-cool/muse-invite-hub/issues)。

## 本地预览

```sh
python3 -m http.server 8000
```

打开 <http://localhost:8000/>。

## 免责声明

本项目为社区互助整理，不是 Muse 官方项目，也不保证任何邀请码的有效性、剩余名额或奖励发放。请在加入前以 Muse 官方页面与活动条款为准。

## 许可

[MIT](LICENSE) © 2026 zyj-cool

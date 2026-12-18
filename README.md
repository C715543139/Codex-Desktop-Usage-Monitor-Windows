# Codex Usage Monitor for Windows

当前本地版本 **v3.4.1**，已合入上游 **v3.4.0**，保留旁支保存与设置页退出功能。

[![最新正式版](https://img.shields.io/github/v/release/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows)](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/releases/latest)
[![Windows CI](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/actions/workflows/ci.yml/badge.svg)](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/actions/workflows/ci.yml)

**在 Codex 输入框旁看剩余额度和 Token 用量。长任务因额度耗尽中断，还能在额度恢复后自动续跑。**

![Codex 输入框旁的监视条，显示会话 Token、5 小时和 7 天剩余额度以及输出速度](docs/images/monitor-collapsed.png)

查看官方订阅和本机用量 **无需 API Key**。本项目是非官方项目。

[让 Codex 帮我安装](#1-三步开始使用) · [下载正式版](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/releases/latest) · [更新日志](CHANGELOG.md)

## 点开监视条，查看用量和速度

![v3.3.8 展开面板，包含本会话、官方订阅、社区重置预测和近 7 天小时活跃度热图](docs/images/monitor-expanded.png)

*以上为 v3.3.8 界面，使用演示数据。勾选的指标会显示在输入框旁，面板底部可切换四张用量图表。*

| 常见问题 | 面板里能看到什么 |
| --- | --- |
| **额度还够吗？** | 直接读取 Codex 的 5 小时和 7 天剩余额度、重置时间，以及免费重置次数和最早到期时间。 |
| **刚才那轮用了多少？** | 对照上次回答和整个会话的 Token 用量与缓存命中率。多窗口分别统计任务用量，共享账号额度。 |
| **回答慢在哪里？** | 分开看首字延迟、估算的正文输出速度和整轮平均速度。 |
| **哪天、几点最忙？** | 近 7 天的小时热图、每日 Token、Token 构成和缓存命中率。点「历史」回看近 30 天的用量和额度变化。 |
| **额度用完了怎么办？** | 为长任务开启[额度恢复续跑](#3-额度恢复续跑什么时候触发)，恢复后自动向原对话发送「继续」或自定义消息。 |

<details>
<summary>查看极简模式</summary>

![极简模式隐藏指标名称，只显示 Token 用量、剩余百分比和输出速度](docs/images/monitor-minimal.png)

</details>

## 1. 三步开始使用

1. 把下面这句话发给已登录的 Windows 版 Codex。

   ```text
   请帮我安装 https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows 的最新正式版，按仓库 AGENTS.md 操作，验证桌面快捷方式，保留当前 Codex 会话。
   ```

2. 安装完成后，**正常退出 Codex**。
3. 从桌面的 **Codex Usage Monitor** 快捷方式启动。以后需要监视器时也用这个入口，原生图标只启动 Codex。

<details>
<summary>系统要求与手动安装</summary>

支持 Windows 10/11 的 Microsoft Store 版和非 Store 版 Codex。需要 Node.js 22+，推荐 PowerShell 7。

下载并解压[最新正式版](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/releases/latest)的 Windows ZIP，在解压目录运行 `pwsh -NoProfile -File .\install.ps1`，然后按上面的第 2、3 步启动。详见[安装与验证说明](AGENTS.md)。

监视器通过本机回环地址连接 Codex，不修改应用文件、登录信息或模型配置。遇到安全软件拦截时，请先核对下载来源和拦截记录，切勿直接关闭杀毒软件。

</details>

## 2. 把常看的数字留在输入框旁

点击监视条展开面板，**按想要的顺序勾选指标**，再点一次收起。鼠标悬停在名称或数值上，就能看到来源和计算方法。

- **日常使用**　勾选「7 天剩余」「重置时间」「当前会话累计 Token」。
- **观察长任务**　加上「上次回答消耗 Token」「自动压缩上下文次数」和「额度恢复续跑」。勾选只会固定开关。

在「官方订阅 → 设置」里可切换普通模式（最多 8 项）或极简模式（最多 14 项），开启倒计时可视化、自动更新，或把订阅和 API 的刷新间隔从 60 秒改为 30 秒。

## 3. 额度恢复续跑什么时候触发

**每个对话单独开启，默认关闭。** 在「本会话」里打开右侧开关，任务已因额度耗尽中断时也能开启。

监视器运行时，以下三个条件都满足才会向**原对话**发送一次「继续」或自定义消息。

1. 原任务因官方额度耗尽（`usage_limit_exceeded`）停止，之后没有开始新一轮。
2. 同一账号的新读数确认受限周期已恢复，其他主额度窗口也有剩余。即使 5 小时额度已满，周额度仍为零时也会继续等。
3. Codex 可以接收消息。支持官方队列时，会先等已有消息处理完。

手动开始新一轮或关闭开关会取消等待。倒计时归零和社区预测都不会触发续跑。[查看排队与重试说明](docs/troubleshooting.md#8-额度恢复后没有自动续跑)

<details>
<summary>更多数据源与读数说明</summary>

- **官方订阅**　「今日 Token」统计本机订阅用量，「近7天 Token」和累计值以官方汇总为基准。Pro 的 5 小时项显示 `--`，请看 7 天窗口。红灯表示本次读取失败，显示的可能是上次成功值。
- **社区预测**　[Codex Reset Observatory](https://github.com/gussuri/codex-reset-observatory) 提供重置概率、预告和 Tibo 动态（`latestTiboActivity`），仅供参考。
- **第三方 API**　默认隐藏。API 账户可查账户余额和请求日志，首次配置需服务地址、数字用户 ID、访问令牌和累计 Token 基准。API Key 可查单个密钥的限额、到期时间和请求状态，取决于服务商接口。请在[本机配置面板](docs/images/configure-api-key.png)填写密钥，由 Windows DPAPI 加密保存，切勿发到聊天里。

</details>

[指标与计算方法](docs/data-sources.md) · [启动与更新排障](docs/troubleshooting.md) · [反馈问题](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/issues)

## 本地功能

### 保存旁支聊天

从监视器快捷方式启动 Codex 后，本地旁支标签头会显示「保存」。等待本轮回复、工具与审批结束，再点击保存；成功后打开对应的普通聊天，原旁支没有新内容时关闭其标签。之后可以从聊天列表重新打开，关闭或重启 Codex 后仍保留。

功能使用现有本机 CDP 和 Node 后台，不依赖 Codex++。3.4.7 改用当前客户端的 Rspack 模块加载器，不再查找旧版命名模块。原生持久旁支通过原生分叉接口保存为普通聊天，完整历史由客户端处理；临时旁支在创建前固定父历史，再写入独立的原生会话文件并恢复。父聊天之后的新消息不合入保存结果，没有额外配置备份或历史哈希校验。

目前支持当前客户端的本地旁支、文字和工具记录。原生持久旁支直接复制原生历史；临时旁支中的图片附件暂不支持，且需要完整加载历史。仍在执行或接口版本不兼容时，会在按钮提示或保存结果中说明原因，失败保留原旁支。临时旁支建议在监视器启动后新建；缺少分叉快照的旧临时旁支只有在父历史未变化时才可恢复。

此版需要手动点击「保存」；原生关闭按钮继续按原方式关闭临时旁支。界面接口首次连接可能需要几秒；若显示「保存不可用」，悬停查看原因。该模块出错不会停用用量监视。

### 监控进程的启动与退出

监视器随专用快捷方式启动，普通启动 Codex 时不会自动接管。通过快捷方式启动后，Codex 应用内更新仍可触发[监视栏恢复](docs/troubleshooting.md#3-codex-更新后监视栏消失或位置异常)。

在设置中点击「退出监控进程」并确认，会关闭当前 Codex，再结束用量监视器与旁支保存后台。退出失败时可查看 `%LOCALAPPDATA%\CodexUsageMonitor\shutdown.log`。

这份本地版本包含 AGPL-3.0 衍生代码，来源和许可见 [NOTICE](NOTICE.md)，用于私人修改与运行。

## 贡献者

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Cheap-Cheer">
        <img src="https://avatars.githubusercontent.com/u/111098017?s=128" width="64" height="64" alt="Cheap-Cheer"><br>
        <strong>@Cheap-Cheer</strong>
      </a><br>
      修复 Dot 输入框遮挡<br>并补充回归测试<br>
      <a href="https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/pull/17">PR #17</a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/Peytonlukm">
        <img src="https://avatars.githubusercontent.com/u/274372511?s=128" width="64" height="64" alt="Peytonlukm"><br>
        <strong>@Peytonlukm</strong>
      </a><br>
      支持识别英文输入框<br>Work with ChatGPT<br>
      <a href="https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/pull/13">PR #13</a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/arccat-114">
        <img src="https://avatars.githubusercontent.com/u/214633032?s=128" width="64" height="64" alt="arccat-114"><br>
        <strong>@arccat-114</strong>
      </a><br>
      改进 PowerShell 7 下的<br>商店版 Codex 检测<br>
      <a href="https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/pull/7">PR #7</a>
    </td>
  </tr>
</table>

---

由 [+羊](https://github.com/JiaYang-BUAA) 发起和维护，[Codex](https://github.com/codex) 协作开发。运行时注入思路源自 [Fei-Away/Codex-Dream-Skin](https://github.com/Fei-Away/Codex-Dream-Skin)。[MIT License](LICENSE) · [第三方说明](NOTICE.md)

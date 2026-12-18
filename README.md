# Desktop Chat Interaction

[English](README.en.md) · [Skill 指令](SKILL.md) · [MIT](LICENSE)

一个用于改善桌面 Web 聊天体验的 Codex Skill。它引导编码助手从消息接收一路检查到屏幕渲染，定位流式输出卡顿、长回答跳动和滚动抢焦点的问题。

**试试这个场景**。回答还在生成，你向上滚动两屏查看引用。新段落和表格陆续出现，正在看的那一行应该留在原处。等你点击“回到底部”，界面再恢复自动跟随。

## 快速开始

在目标项目根目录执行以下命令，将 Skill 安装到该项目。

```sh
git clone https://github.com/luf583364/desktop-chat-interaction.git .agents/skills/desktop-chat-interaction
```

想让个人的多个项目共用它，可以改用下面的安装位置。两种方式任选一种。

```sh
git clone https://github.com/luf583364/desktop-chat-interaction.git "$HOME/.agents/skills/desktop-chat-interaction"
```

在 Codex 中打开目标项目并新建会话，输入 `$desktop-chat-interaction`。如果已经安装过同名 Skill，先核对安装位置，避免重复加载。也可以[下载 ZIP](https://github.com/luf583364/desktop-chat-interaction/archive/refs/heads/main.zip)，解压后将目录改名为 `desktop-chat-interaction`，确保 `SKILL.md` 就在该目录下。

## 直接复制给 Codex

**先做一次只读评审**

```text
$desktop-chat-interaction 沿实际消息链路检查桌面聊天页面。
用户向上滚动后，后续消息有时会把页面拉回底部。
请找出所有会改写滚动位置的代码，列出触发条件、证据和最小修复方案。
先不要修改文件。
```

**优化流式阅读体验**

```text
$desktop-chat-interaction 请优化当前项目的长回答展示。
使用合成消息模拟连续、突发和断续输出，定位文字堆积后一次性跳出的原因。
保留现有消息协议、引用和停止按钮。只修改相关前端代码，
用浏览器验证上滚、手动回到底部、切换会话和减少动态效果。
```

## 怎么判断改动有效

| 操作 | 应该看到的表现 |
| --- | --- |
| 一段文字分成多批到达 | 按原顺序出现，最终文字完整，表情不被拆开 |
| 生成中上滚、选字或打开引用 | 阅读位置保持稳定，后台内容继续接收 |
| 点击“回到底部” | 平滑追上最新内容，随后继续跟随 |
| 表格、公式或图表撑高页面 | 阅读列不横向溢出，滚动目标随内容高度更新 |
| 停止生成后切换会话 | 旧任务不会继续向新会话写字，历史消息直接显示 |
| 开启减少动态效果 | 正文直接呈现，定位无需等待滚动动画 |

排查延迟时，分别记录首段正文到达、首字显示、传输结束和正文显示完成的时间。这样可以区分网络等待和前端积压。只记录时间、尺寸与计数即可。

## 适用范围

仓库提供中文 [SKILL.md](SKILL.md) 和 [Codex 界面配置](agents/openai.yaml)，无需安装应用运行时依赖。安装后，助手会在你调用时按指令评审或修改目标项目。具体实现沿用项目自己的框架、样式和测试工具。

欢迎通过 [Issues](https://github.com/luf583364/desktop-chat-interaction/issues) 分享可复现的交互问题。请注明浏览器、窗口大小、操作步骤与预期行为，并使用合成对话。请勿提交真实聊天记录、凭据或内部文档。

采用 [MIT 许可证](LICENSE)。

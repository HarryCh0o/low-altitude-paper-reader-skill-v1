# Low-Altitude Paper Reader · 低空论文阅读助手

一个面向低空民航、无人机物流、城市风场和运筹优化论文的 Agent Skill。它把阅读重点放在「问题从哪来、难点是什么、作者如何解决、证据能支持什么」，默认先识别论文类型、提取基本信息，再完整中译摘要；随后梳理结构、按五问精读，最后做有依据的批判性评价。复现评估和研究选题只在需要时启用。

## 安装到 Codex

下载或克隆本仓库，将整个 `low-altitude-paper-reader/` 文件夹复制到目标项目的 `.agents/skills/` 下。若希望在多个项目使用，可复制到用户目录的 `.agents/skills/` 下（Windows 上是 `%USERPROFILE%\.agents\skills\`）。重新打开目标项目会话，在输入框输入 `$low-altitude-paper-reader` 或从技能列表选择它。

不需要安装 Python 包或启动服务。读取 PDF、访问网页和运行复现实验分别取决于当前客户端的工具、网络、权限和实验环境。发布到 GitHub 本身不会自动安装 Skill。

## 用法

- `$low-altitude-paper-reader` 深读我上传的论文。先翻译摘要，再讲清楚研究问题、难点、解决办法和实际创新。
- 这些城市 block 是按什么标准划分的？只回答这个问题，区分原文明说的和你的推断。
- 用一句话写一个文献备注，说明这篇论文真正新在哪里。
- 只评估复现可行性，不执行代码。告诉我需要哪些数据、代码和依赖，优先复现哪张图表。
- 从原文的局限出发给两个可验证的延伸方向。分别写出对照、指标和最容易失败的地方。

## 文件

- [`low-altitude-paper-reader/SKILL.md`](low-altitude-paper-reader/SKILL.md)：主要工作流、触发条件与输出约定。
- [`references/reproduction-and-extension.md`](low-altitude-paper-reader/references/reproduction-and-extension.md)：按需使用的复现与创新清单。

相关文档：[OpenAI Skills](https://developers.openai.com/plugins/concepts/skills) · [Agent Skills 规范](https://agentskills.io/specification)

本仓库不附带论文 PDF、数据集或第三方代码；使用外部资料时请遵守其各自的许可。

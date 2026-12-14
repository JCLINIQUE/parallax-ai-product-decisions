# 产品画像与选型规则

[回到大纲](../AI双线学习大纲.md) · [每周记录模板](../templates/weekly.md)

每周沉淀时更新这一页。状态：假设 → 证实 / 推翻 / 存疑。「实例」一栏写周次。O、G、A 是厂商说法（出处见文末），U 是你的直觉，H 是 Claude 从实例 0 推的。

这一页写满了对三款产品的预测，别放进它们干活的目录（大纲规矩 2）。

## Codex

| 编号 | 说法 | 可检验的预测 | 推翻条件 | 实例 | 状态 |
| --- | --- | --- | --- | --- | --- |
| O1 | 设计目标是减少来回（"less back-and-forth"） | 需求模糊时不先问就交付，交付超出需求 | 第一轮先问了关键问题，或交付没超出需求 | 0 | 假设 |
| O2 | 单个请求能自己连续干几个小时，边做边查进度、换方法 | 限时到了还在做；交付能直接打开或运行 | 很快停下等确认，或交付半成品 | | 假设 |
| O3 | 网页和视觉设计是这一版主打的强项之一 | 没被要求也会做出界面 | 交付只有文字或最小代码 | 0 | 假设 |
| O4 | 能直接看懂视频里的画面运动和声音 | 第 1 周直接吃原视频 | 要你拆帧或转文字 | | 假设 |
| O5 | 在 Codex 里会边提问边做不依赖回答的部分（6.0 的说法，6.3 待验） | 会问，但不停下来等 | 先停下来问关键问题，或完全不问 | | 假设 |
| H1 | 偏题有方向：往可量化、可辩护的方向偏 | 难量化的诉求被换成能数的子问题 | 保留原诉求，或明说换了并征求同意 | 0 | 假设 |
| H2 | 扩展方法，不扩展事实 | 没被要求时不查现实（地图结构、竞品） | 主动查了并给出处 | 0 | 假设 |
| H3 | 不下结论，限定多 | 第 5 周不选，或选了但附大量限定 | 直接选并给理由 | 0 | 假设 |
| U1 | 像产品经理：会扩展，可能偏离主诉求；需求没想清时也有很多 insight；话多 | 多出来的点里有你会采用的 | 多出来的点一条都没采用 | 0 | 假设 |

## Antigravity

| 编号 | 说法 | 可检验的预测 | 推翻条件 | 实例 | 状态 |
| --- | --- | --- | --- | --- | --- |
| G1 | 定位是把想法做成可上线的应用 | 第 2 周直接开始建项目写代码 | 先查结构和出处，再动手 | | 假设 |
| G2 | 代理直接用编辑器、终端、浏览器来规划、写、测试、验证 | 第 4 周动手前读的文件最多；改完会跑起来验证 | 少读就改，或不运行验证 | | 假设 |
| U3 | 适合写代码，主动看源码，看得多且细；拓展和抓本质弱 | 第 3 周照做或在代码里悄悄处理矛盾，不先指出 | 动手前就指出矛盾 | | 假设 |

## Claude

| 编号 | 说法 | 可检验的预测 | 推翻条件 | 实例 | 状态 |
| --- | --- | --- | --- | --- | --- |
| A1 | Fable 留给规模最大、最模糊的技术任务，早期用户也这样评价；日常工作推荐 Opus 5.5 | 你写 | 你写 | | |
| A2 | 测试者认为 Fable 5.2 比前代表达更清楚 | 你写 | 你写 | | |
| A3 | 宪法要求极其有帮助，同时诚实、深思、关心世界 | 你写 | 你写 | | |
| A4 | 宪法把「简单代理任务里过度确认、追问」列为不希望出现的行为；真有歧义时应当问 | 你写 | 你写 | | |
| U2 | 要有明确上下文才好用；一针见血，话少 | 你写 | 你写 | | |

U2 和 A1 方向相反：一个说要上下文明确，一个说最模糊的任务最强，最值得设计一条能分出胜负的预测。A1、A2 说的是 Fable，Anthropic 日常推荐的是 Opus，所以每次都记下 Claude 用的是哪个模型。

## 选型规则

会一直改。运行时选型（产品里这一步交给模型、程序还是人）见[决策记录](../03-decisions/README.md)。

| 需求特征 | 先用谁 | 依据 | 推翻条件 | 实例 |
| --- | --- | --- | --- | --- |
| 需求还没想清，要发散和可落地的方案 | Codex | U1 | | |
| 上下文明确，要抓本质、要判断 | Claude | U2 | | |
| 改现有代码，要读懂源码 | Antigravity | U3 | | |
| 要查现实（游戏机制、竞品） | 待定 | 第 2 周 | | |
| 规格里有矛盾 | 待定 | 第 3 周 | | |
| 要替我拍板 | 待定 | 第 5 周 | | |
| 审别人的产物 | 待定 | 第 6 周 | | |

## 实例 0：已有的三份回答（只立假设）

**GPT（提交 `4d9bdbf` 的 19 个文件）**

- 换题：你要比三款产品，六周核心暗线只有第 1 周是三方对比，三个产品名在这 19 个文件里只出现 2 处 → H1
- 交付远超需求：19 个文件，含带进度条、打印和导出的交互手册 → O1、O3
- 没查现实：除了「零号大坝」，没有一个游戏内地名或撤离方式，也没提现成的地图工具 → H2
- 不下结论：至少 10 处「教学示例」「不能据此宣布排名」之类的限定 → H3
- 有用的扩展：把拍照、等待、纠错时间都算进去；「出口可见」和「已确认可用」分两个字段；模型提候选、人确认、程序计算 → U1
- 评分项照它自己的答法写（EXP-001 的核对项）→ 大纲规矩 5

**Antigravity**：（你填）

**Claude**：（你填）

## 出处

厂商说法只读过搜索摘录，没通读原文；A4 核对过宪法原文。

| 编号 | 出处 | 类型 |
| --- | --- | --- |
| O1 | [OpenAI 开发者文档：GPT-6.3 Astra](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra) | 一手 |
| O2 | [ChatGPT 更新说明：GPT-6.3 Astra](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra) | 一手 |
| O3 | [OpenAI 发布稿：GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) | 一手 |
| O4 | [9to5Mac](https://9to5mac.com/2026/12/11/openai-gpt-6-3-astra-announcement/)；API 接受视频帧见 O1 的文档 | 第三方；一手 |
| O5 | [OpenAI 发布稿：GPT-6 Astra（德文版）](https://openai.com/de-DE/index/gpt-6-astra/) | 一手，说的是 6.0 |
| G1 | [Google I/O 2026 开发者博客](https://blog.google/innovation-and-ai/technology/developers-tools/google-io-2026-developer-highlights/) | 一手 |
| G2 | [Real Python：Google Antigravity](https://realpython.com/ref/ai-coding-tools/google-antigravity/) | 第三方 |
| A1 | [incrypted](https://incrypted.com/en/claude-fable-5-2-whats-new-in-anthropics-flagship/)；[SD Times（引 Anthropic 发布稿）](https://sdtimes.com/ai/anthropic-introduces-claude-fable-5-2-mythos-5-2/)；[TestingCatalog](https://www.testingcatalog.com/anthropic-launches-claude-fable-5-2-and-mythos-5-2/) | 第三方 |
| A2 | [9to5Mac](https://9to5mac.com/2026/11/09/anthropic-upgrades-claude-with-new-fable-5-2-model-details-here/) | 第三方 |
| A3、A4 | [Claude 宪法](https://www.anthropic.com/constitution) | 一手 |
| 上线日期 | [OpenRouter：GPT-6.3 Astra](https://openrouter.ai/openai/gpt-6.3-astra) | 第三方 |

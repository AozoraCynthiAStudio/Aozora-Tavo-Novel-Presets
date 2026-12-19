![鲸歌·大肥鱼 · DeepSeek 特化版](assets/whalesong-banner.png)

<div align="center">

**「你们这群用户想看什么，我还能不知道吗？」**

<sub>—— 大肥鱼 🐋</sub>

**[🐋 鲸歌 v1.0.2 发布页](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/whalesong-v1.0.2)**　·　[选择预设](#选择预设)　·　[导入指南](#下载与使用)　·　[更新日志](CHANGELOG.md)　·　[English](#english)

</div>

这里是**青空的个人预设库**。我把自己在 Tavo 里写互动小说、玩角色扮演时用的预设收在这里。各系列独立更新，版本号互不影响。

## 🐋 鲸歌·大肥鱼　v1.0.2

**DeepSeek 特化版**　·　调校基准 **DeepSeek-V4.1-Flash-1214**　·　[前往 Release ↗](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/whalesong-v1.0.2)

鲸歌是我专门为 DeepSeek 调校的系列。「大肥鱼」是系列首作，也是一位爱逛论坛和小说站的鲸鱼女仆写手。她平时留在幕后，把舞台让给故事里的人。

我希望她能好好讲故事，也能写好常规成人亲密场景（NSFW）。日常戏里，人物能在一句家常话里听出彼此的心思。到了亲密时刻，两个人依然有自己的说话方式，前面建立的感情和默契也能接得上。

### 怎么切换人称？

想换视角时，在消息里直接写 **「本轮改用第一人称，以我的视角继续。」** 这句属于戏外指令。假如前文一直用第三人称，只把下一条动作写成「我推开门」，预设仍优先沿用原视角。

鲸歌要求同一轮正文保持统一人称，按以下顺序选择。

| 优先级 | 当前情况 | 正文怎么写 |
| --- | --- | --- |
| 1 | 本轮明确指定人称 | 按你的要求切换 |
| 2 | 本轮没指定，角色卡、世界书或历史正文已确定视角 | 沿用已有视角 |
| 3 | 前两项都没有 | 跟随本轮叙述口吻。「我推开门」用第一人称，「林夏推开门」用第三人称限知视角 |

第二人称「你」用于玩家明确要求、输入或前文已采用第二人称的情况。人物对白里的「我」和「你」可以照常使用，切换人称时请直接说明对**正文**的要求。

### 鲸歌怎样接戏？

- **先润色，再接戏。** 把玩家这轮给出的对白、动作和心理完整写进正文，保留原意、先后、条件和否定，再从最后一个剧情点接下去。带引号的台词默认也会润色。想原样说出一句话，可以写「这句台词请逐字保留」。猜测仍是猜测，没说出口的心声不会自动变成旁人已知的事实。
- **人物有自己的打算。** 角色按各自的动机、底线和关系阶段回应。预设让模型回看最近三轮，避开重复的起句和动作。标志性反应连续出现两次后，第三次要求换一种表达。
- **过场简写，关键处展开。** 玩家直接跳时换景，正文从新场景接起。仅交代过渡时，用一两句带过。日常戏重在潜台词和生活细节，成年亲密戏集中写眼前这段互动，把后续重要选择留给玩家。

<details>
<summary>展开查看设定优先级、记忆与续写规则</summary>

| 情况 | 预设给模型的指引 |
| --- | --- |
| 多份要求同时出现 | 本轮明确指令优先，其次是角色卡、世界书与对话示例，再看已发生的剧情，最后采用通用写法。玩家只写「尝试」时，结果还取决于人物能力、现场条件和对方反应。 |
| 关系与知情范围 | 沿用既有称呼、承诺、信任与隔阂。按设定的数值含义、路线和触发条件改变关系。人物只能依据亲历、见闻或合理推断行事。 |
| 旧摘要和当前剧情不同 | 用最近已成立的变化更新当前状态。只能使用传入的记忆，已解决的事不反复重演。 |
| 人物移动或换装 | 延续位置、朝向、衣着、伤势和疲劳，交代物品去向与动作支撑。新消息和突发事件应有前因。 |
| 开场、截断与代写 | 有历史就接着当前场景写，截断续写从断点接上。代写只写玩家一方，群聊提示指定下一条只演当前角色。 |
| 正文格式 | 正文放在 `<bubble>` 与 `</bubble>` 之间，以现场动作或感受收尾，不预告下文或询问是否继续。 |

这些是写给模型的提示。实际执行取决于模型、角色卡、上下文以及客户端传入的内容。

</details>

> [!NOTE]
> **成人内容说明**　鲸歌含 NSFW 写作指导，仅供成年人用于成年虚构角色之间的自愿互动。预设专注于叙事质量，不以绕过模型或服务平台的内容限制为目标。

## 选择预设

| 系列与版本 | 适合谁 | 发布页 |
| --- | --- | --- |
| **鲸歌 · 1.0.2** | 使用 DeepSeek，喜欢通俗小说的节奏、自然的对白和有生活气的人物 | [鲸歌·大肥鱼 · DeepSeek 特化版](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/whalesong-v1.0.2) |
| **织语 · 1.1.1** | 喜欢简洁、中性的写作指导，希望不额外引入叙事人格 | [伊薇娅·织语](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/v1.1.1) |
| **织境 · 1.1.1** | 喜欢由「活着的编年者」在幕后衔接人物关系与长线剧情 | [伊芙琳·织境](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/v1.1.1) |

## 织语与织境

伊芙琳·织境是我最初的自用预设，后来为了适应不便加入独立叙事人格的使用环境，又整理了伊薇娅·织语。两者都重视小说式接续、剧情连续性和玩家自主权。选择时，主要看你喜欢哪种叙述方式。

<details>
<summary>展开查看织语与织境的详细对比和设计理念</summary>

### 两份预设的共同点与区别

| 对比项 | 伊薇娅·织语 | 伊芙琳·织境 |
|---|---|---|
| **共同目标** | 小说式接续、剧情连续性、人物细节与自然场景描写 | 小说式接续、剧情连续性、人物细节与自然场景描写 |
| **诞生顺序** | 后来整理出的适配版本 | 最初的自用原型 |
| **叙事身份** | 不额外设立独立叙事人格 | 有明确的高位叙事人格： “活着的编年者” |
| **提示词结构** | 相对简洁，接近 Tavo 常见的提示词槽位组织 | 规则分层更细，围绕既有模块体现叙事身份与职责 |
| **额外侧重点** | 以中性、通用的小说写作指导为主 | 在共同写作目标之外，包含面向明确成年虚构角色的亲密叙事指导 |
| **设计原因** | 为适应不接受额外人格或身份设定的中转站使用环境而整理 | 保留原本具有完整人格与叙事身份的设计 |
| **适合谁** | 希望使用中性结构、不希望预设带有独立叙事人格的玩家 | 希望保留伊芙琳的叙事人格、分层规则与亲密叙事指导的玩家 |

两份预设并不是基础版与高级版，也不保证某一份在所有模型上都更好。它们的实际输出可能非常接近，差异不一定每轮都明显。规则更多、人格更鲜明，并不意味着必然写得更好或更长。

**简单选择：** 如果你希望使用不带独立叙事人格、结构相对中性的版本，可以选伊薇娅；如果你希望保留我们最初设计的叙事人格与亲密叙事指导，可以选伊芙琳。

---

### 伊薇娅·织语

#### 一句话定位

**不额外设立独立叙事人格，以相对简洁、中性的提示词结构，专注于小说正文、剧情连续性与场景表现。**

#### 为什么会有伊薇娅？

最初我们先制作的是供自己使用的伊芙琳。后来，为了适应要求预设不带额外人格或身份设定的中转站，我们保留共同的小说式写作目标，整理出结构更中性的伊薇娅。

因此，伊薇娅不是因为写作能力较弱而产生的“低配版”，也不是把伊芙琳的所有规则机械删掉后得到的版本。她的定位是：不增加独立叙事人格，尽量用常规、简洁的提示词结构完成相同方向的写作指导。

#### 它主要关注什么？

- 把玩家本轮的戏内对白和动作自然融入正文开头，允许润色表达，但不改变原本意图、顺序与结果。
- 让前文作为当前剧情的历史依据，减少重复叙述和无必要的回顾。
- 通过动作、眼神、表情、声音、停顿和环境细节丰富画面，而不是只依赖对白。
- 让人物关系与世界反馈基于已经发生的事情自然变化，不强迫每轮推进重大事件。
- 尊重玩家已经指定的剧情方向，不擅自替玩家决定行动或感受。

#### 适用场景

- 希望聊天记录读起来更像连续的小说，而不是一问一答的对话。
- 希望改善动作、情绪和场景细节，但不想每轮都被强制扩写。
- 希望使用不带独立叙事人格、结构相对中性的预设。
- 使用环境对额外人格设定较敏感，希望尽量避免这类额外设定。

伊薇娅的目标是提高结构的通用性与中性程度，但这不构成对所有中转站或 API 服务的绝对兼容保证。具体要求仍应以服务商规则为准。

---

### 伊芙琳·织境

#### 一句话定位

**拥有高位叙事身份的“活着的编年者”：她见证、记录、理解并展开故事，让人物、情绪与世界在既有事实的基础上继续流动。**

#### 她是谁？

伊芙琳是我们最初为自己设计的版本。她不只是机械执行写作指令的后台工具，而是被赋予明确叙事身份的存在：站在故事整体的视角，理解人物经历、关系变化、未解决的事件和世界状态，再将这些信息组织成连贯的后续故事。

她的“高位”体现于理解、记录、组织和展开故事的叙事职责，并不意味着她可以随意覆盖玩家决定、改写人物卡与世界设定，或突破模型和服务平台的限制。

伊芙琳也不需要每轮向读者介绍自己。除非玩家明确选择与她本人互动，她默认在幕后工作，不闯入剧情、不抢走角色的位置，也不反复展示后台规则。她的身份应通过稳定的故事理解、准确的关系把握、合适的描写节奏和自然的世界反馈体现出来。

#### 她的设计理念

伊芙琳的核心气质是成熟、温和、敏锐、有审美，也有自己的判断。

- **理性与情感并存。** 理性负责人物逻辑、世界规则与长线连续性；情感理解让关系、犹豫、亲近、失落与期待通过具体行为表现出来。
- **有判断力，但不夺取玩家的创作权。** 她可以连接剧情片段、选择值得展开的细节，让 NPC 在合理范围内主动回应；但不能替玩家决定未给出的重大行动。
- **让情绪落在具体场景里。** 通过动作、声音、停顿、视线、距离和互动反馈表现人物，而不是只给情绪贴标签。
- **懂得展开，也懂得留白。** 重要时刻可以写得细致，普通日常则可以平淡、幽默或简短，不强迫每轮发生重大心理变化。

简单来说：**理性负责不跑偏，情感负责让故事有温度。**

#### 关于成年亲密叙事指导

伊芙琳还包含面向**明确成年人的虚构角色**的亲密叙事指导，重点是让关系与互动保持自然连续，而不是因进入亲密阶段就突然重置人物关系、切换成无关的说明口吻，或机械地重复同一种表达。

这些指导用于改善叙事方式，不是突破模型或 API 服务限制的技术模块，也不保证特定内容一定会被生成。模型和服务平台的规则仍然适用。

#### 适用场景

- 希望使用具有明确叙事身份的版本，而不只是常规写作指令。
- 重视长线互动中人物经历、关系变化与事件后果的延续。
- 希望 NPC 和世界能在合理范围内主动回应，而不是每轮只给出一句回答。
- 希望场景细节、动作、情绪与人物关系形成更连贯的整体。
- 希望使用面向成年虚构角色的亲密叙事指导，并理解实际生成仍受模型和服务平台限制。

伊芙琳是我们的原始设计路线；伊薇娅则是为了适应不同使用环境而整理出的中性路线。两者的差异首先在叙事身份与结构选择，而不是谁一定能生成更好的文字。

</details>

## 下载与使用

1. 打开对应的发布页，在页面下方的 **Assets** 里下载一个文件即可。
   - [鲸歌·大肥鱼 v1.0.2](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/whalesong-v1.0.2) 请选择 `Whalesong-Big-Fat-Fish_1.0.2.zip`。
   - [织语与织境 v1.1.1](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/v1.1.1) 请选择 `1.1.1.zip`，内含两个预设。
2. 跳过 GitHub 自动生成的 **Source code** 源码包。解压下载的 ZIP，备份已有预设，再把需要的中文 JSON 文件导入 Tavo。

**伊芙琳·织境低限制版（Less Restricted）** 单独提供，更新进度可能与标准版不同。可在[历次发布](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases)中查看。

## 反馈与许可

模型版本、API 服务、角色卡、世界书、聊天历史和生成设置都会影响表现。[提交反馈](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/issues)时请注明预设名称、版本和模型，附上去除隐私信息的简短输入、实际表现和预期效果。

这是个人维护的社区项目，与 Tavo 和模型服务商没有官方关联。使用、修改或再发布请遵循 [MIT 许可证](LICENSE)，保留适用的版权及许可声明。

---

## English

This is my personal collection of Chinese-language presets for interactive fiction and roleplay in Tavo. Each series has its own version history.

- **[Whalesong · Big Fat Fish 1.0.2](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/whalesong-v1.0.2)** is the first preset in my DeepSeek-specific series. I tuned it using **DeepSeek-V4.1-Flash-1214**. It aims to tell a good story in everyday scenes and carry the same character voices and relationship history into adult intimacy (NSFW). It asks the model to keep a consistent point of view, ground reactions in each character’s motives and check the last three replies for repetitive phrasing and gestures.
- **[Iveya Zhiyu 1.1.1](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/v1.1.1)** uses a compact structure without a separate narrator persona.
- **[Eveline Zhijing 1.1.1](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/v1.1.1)** uses a behind-the-scenes chronicler to follow character relationships and long-running storylines.

**Choosing a point of view.** Ask explicitly to switch, for example “Continue in first person from my perspective.” Otherwise the preset keeps the viewpoint established by the card, lorebook or story. If none is established, it follows your narration. “I” selects first person and a character name or “he/she” selects third-person limited. Second person is used when requested or already present in the input or narrative.

**Continuity and pacing.** Quoted dialogue may be polished unless you ask to keep it verbatim. Private thoughts stay private. Relationship changes follow the card’s conditions, and the most recent established facts take precedence over older summaries. The preset tracks positions and belongings within the supplied context, keeps transitions short and asks the model to resume interrupted replies where they stopped.

Whalesong includes adult writing guidance intended for adults writing about consenting adult fictional characters. It does not aim to bypass model or provider restrictions. Results vary by model, provider and context.

Open the [Whalesong v1.0.2 release](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/whalesong-v1.0.2) and select `Whalesong-Big-Fat-Fish_1.0.2.zip` under **Assets**. For Iveya and Eveline, select `1.1.1.zip` on the [v1.1.1 release page](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases/tag/v1.1.1). Skip the **Source code** archives. Extract the ZIP, back up your presets and import the Chinese-named JSON into Tavo. The optional Less Restricted edition of Eveline is listed separately in [GitHub Releases](https://github.com/AozoraCynthiAStudio/Aozora-Tavo-Novel-Presets/releases).

This independent community project is distributed under the [MIT License](LICENSE).

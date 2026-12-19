# Changelog

## 鲸歌·大肥鱼 1.0.2（DeepSeek 特化版）

- 强化小说式接续。模型先理解玩家这轮的完整输入，把简略的对白、动作和心声润色成小说正文，再从最后一个剧情点接下去。即使有既定正文格式，也不应跳过这一步。目标是减少漏写对白、只接动作或直接跳到下一幕的情况；实际效果仍取决于模型和上下文。

## 鲸歌·大肥鱼 1.0.0（DeepSeek 特化版）

- 鲸歌系列首作，以 DeepSeek-V4.1-Flash-1214 为调校基准。各系列从此独立编号。
- 人称按本轮明确要求、已有视角、本轮叙述口吻的顺序选择。支持第一人称、第三人称限知和有条件的第二人称。
- 支持台词润色与指定原话保留，延续关系阶段、知情范围和物品状态。日常剧情与成年亲密场景分别控制节奏。
- 提示模型结合人物动机和处境选择反应，并回看最近三轮，减少重复动作与惯用句式。
- 仓库首页改为青空的个人预设库。以下历史版本记录属于伊薇娅·织语和伊芙琳·织境。

## 1.1.1（正式版 · 2026-12-15）

- 两份预设都调整了对白、潜台词和场景细节的写法，帮助区分人物口吻，减少连续多轮重复的动作、情绪解释和收尾问句。
- **伊薇娅·织语**沿用 Tavo 经典单一 Main Prompt 结构，仅更新第六节的写作建议，保留原有槽位、顺序与开关。
- **伊芙琳·织境**加入编年纪念馆设定，调整成年虚构角色之间自愿亲密互动的接续方式，保留玩家的选择权。
- 两份预设均可直接导入，无需额外插件、工具调用或副 API。实际表现取决于模型、角色卡及上下文。

## 1.1.0（正式版 · 2026-12-06）

- **强化篇幅要求识别与控制：** 更明确地区分短篇/长篇、详细程度、具体字数/字符数/Token 数及其范围，识别近似目标、下限、上限与指定单位；没有明确要求时仍不设置默认篇幅。该调整旨在提高模型遵循玩家篇幅要求的稳定性。
- **尝试缓解阶段跳变：** 针对不同模型输出中可能出现的无故阶段跳变，补充相应的阶段连续性指导。此项仅为提示词层面的缓解尝试，不保证彻底消除；实际效果会因模型、上下文、Token 限制、安全过滤及 API 传输等因素而异。
- 补充正常 SFW 剧情的持续演绎与自然收束指导；不要求强行写完整场事件，也不改变玩家的行动与选择权。
- 两份预设分别在原有 Main Prompt / 模块中整合规则，不新增槽位、不改变 Tavo 原生架构，不修改 API 参数或其他叙事规则。

## 1.0.9（正式发布）

- 两份预设的通用叙事理念保持一致，但保留各自原定架构：织语继续采用 Tavo 原生单一 Main Prompt 结构；织境继续采用独立模块化结构。
- 织语使用中文单一主提示词，整合玩家素材接续、玩家自主权、设定执行、世界自主运转、关系连续性、时间与空间判断、情感表现及全局反模板化要求；不添加自定义身份、叙事人格或成人专项模块，不改变 Tavo 原生槽位、顺序、格式与默认设置。
- 织境保留独立叙事人格及其专项叙事模块。两者只统一通用创作原则，不强求提示词槽位、注入方式或正文格式相同。
- 不调整 API 参数；正式版本不变，实际模型效果待验证。

## 1.0.8（待测试）

- 基于正式版 1.0.6 整合修订已有叙事规则，不沿用 1.0.7 的推进强化方案，不增加提示词槽位。
- 保留世界自主运转与 NPC 主动性，明确玩家的自主行动、回应、选择与路线仍由玩家决定；描写深度与剧情推进跨度分开处理。
- 表现强度由人物、题材和情境决定；取消通用篇幅压力及隐性长度目标。
- 全局改善对白、心理、动作、景物、氛围、战斗、日常与叙事结构的模板化重复，保留有意义的重复和作品原有特色。
- 保持导入结构、原有心理活动接续、设定与关系规则、时间空间连续性及 API 参数不变。实际效果仍需模型测试。

## 1.0.7（测试方案，已由 1.0.8 取代）

- 移除可能间接诱导固定篇幅的通用描写要求，明确没有作者指定时不自行设定字数、段落数或隐性长度目标。
- 调整叙事节奏与表现强度：情境支持明显进展或强烈情绪时充分表现，简单交流及平静场景自然简洁，避免过度压缩或无意义扩写。
- 保持原有正文接续、人物设定、关系、世界及提示词槽位规则；不修改生成参数。这是通用提示词层面的尝试，仍需实际模型测试。

## 1.0.6（2026-11-04）

- **修复玩家心理素材被正文接续规则遗漏的情况：** 两份预设均明确将玩家本轮已写出的心理活动、感受、猜测、主观判断与打算纳入小说正文素材，不再只强调台词与外在动作。
- 保持想法、猜测、意图与客观事实、实际行动之间的区别；未说出口的心理不自动成为 NPC 的知情信息，也不擅自编造玩家未提供的新心理或决定。
- 正文从玩家本轮素材自然开始，允许依据内容分成连续的开头段落，保留原有顺序及只呈现一次的原则，不机械挤在第一段。
- 只改动原有正文接续提示词，不新增槽位，不触及关系、文风、世界或其他功能规则。这是提示词层面的修正，实际表现仍需模型测试。

## 1.0.5（2026-11-04）

- 调整两份预设对玩家已明确写入剧情的行为与结果的处理方式，尝试减少过度审查、过严判断或无依据地跳过已发生事件的情况。
- 保持角色对事件的反应由人物卡、世界书、既有关系和当前情境决定，不把反应与事件是否发生混为一谈。
- 保留原有提示词槽位、启用状态和导入结构；这是提示词层面的尝试，实际表现可能因模型和上下文而异。

## 1.0.4（2026-10-30）

- **尝试修正房号与空间关系理解：** 优先遵循人物卡、世界书、当前场景及前文明确的布局；仅在编号规则已知时才从房号推断楼层。明确区分同层、不同楼层、相邻房间与垂直对应关系，避免把304/305/306误判为不同楼层，或仅凭数字断定房间正上方/隔壁。
- 若编号规则或布局不明，避免武断推断，改用不超出已知事实的中性表述；不强行将常见三位房号规则套用于所有世界观。
- 补充“动作、身体接触、角色反应与关系变化分离”的原则，避免仅因玩家发起或完成接触，就默认 NPC 愿意接受、主动回应或关系自动升级。
- **修正设定执行与文风同质化风险：** 明确人物卡、世界书、对话示例及作者指定文风是实际演绎依据；具体攻略阶段、触发条件与角色变化优先于通用关系发展指导。
- 强调角色变化按设定的范围和程度呈现，未被改变的性格、语言、习惯与价值观继续保留；避免所有角色套用相同的情绪和动作表达。
- 明确亲密场景仍须遵循人物卡与世界书指定的叙述风格，不因场景类型自动切换成通用表达。
- 本次仅调整两份预设已有模块，不新增独立规则层；实际效果仍取决于模型与上下文。

## 1.0.3

- **尝试修复部分相对时间表达的理解：** 明确“今天、明天、后天”等词语应以故事当前日期为参照，并让已建立的约定和计划保留固定目标时间，避免剧情推进后仍反复把同一事件称为“明天”。
- 强调虚构故事时间应依据场景标记、用户指定的时间跳跃和已发生的剧情变化，不应直接套用现实日期，也不应仅因多生成一轮就默认过了一天。
- This is a prompt-level attempt; results may vary across models and context.

## 1.0.2

- **2026-10-25 · Updated release package:** Clarified Eveline's adult-narrative guidance to distinguish private adult thoughts/actions from interactions between characters, without changing the prompt structure. Iveya is unchanged.

- Clarified Eveline's high-level living-chronicler identity in the existing Eveline core prompt, without adding prompt slots or changing their enabled states.

First public repository baseline.

- Refined scene writing to better integrate spatial composition, physical behavior, gaze, expression, voice, pauses, and relevant environmental details.
- Emphasized continuous character presence throughout a scene, rather than relying mainly on dialogue with isolated gestures.
- Preserved the goal of incorporating the player's latest in-story words and actions into the prose.
- Retained narrative continuity, character logic, viewpoint boundaries, and natural scene extension.
- Avoided a fixed minimum response length; the goal is sufficient descriptive depth rather than length for its own sake.
- Kept two distinct preset approaches:
  - **Iveya Zhiyu:** default-style prompt-slot organization, without a standalone narrative persona.
  - **Eveline Zhijing:** custom layered prompt structure, an independent narrative identity, and adult-intimacy guidance.

Results may vary across models, API providers, character cards, world information, and generation settings.
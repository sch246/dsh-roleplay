# dsh-roleplay

给 DeepSeek Harness 的两个 agent preset：一个交互式角色扮演模式，一个给 `spawn_agent` 用的零框架演员。

## 安装（已完成）

```sh
cd /root/deepseek-harness
node apps/cli/lib/bin.js plugin --profile web add /root/dsh-roleplay
node apps/cli/lib/bin.js --profile web --dump-config | grep -A4 preset-actor
```

2026-10-13 已装进 live profile（`bundles` 与 `dependencies` 都含 `@local/dsh-roleplay`），**未重启**，正在跑的进程当场就能用 `preset: "actor"`——热挂验证通过。

## 两个 preset

| id | 用途 | 挂载 |
| --- | --- | --- |
| `roleplay` | 单人交互式角色扮演 | `persona`(frame) + `tool-fs` + `tool-fs-search`，记忆写在 `.roleplay-memory/` |
| `actor` | GM 主持的多 agent 场景里的演员 | **只有 `persona` 一行**：无工具、无工作区指令、无 runtime 快照 |

两者都是 `complete: true` + `includeRuntimeContext: false`。

## 上下文账（实测）

`complete: true` **只保证 persona 是唯一的人设段，遮不掉宿主部署层的段落**。用 `preset: actor` 起一个子代理：

| | 系统提示词 |
| --- | --- |
| 只用 preset | **3624**：卡 342 + frame 602 + 宿主身份 48 + `ui:deliverable-file-references` 1304 + `app:web-surface` 991 + `harness:source` 321 |
| preset + `overlay.sections` 覆盖这三段 | **401**：宿主身份 48 + 卡 342 + 三个占位符 |

所以**调用方必须带 `overlay.sections`**：

```yaml
overlay:
  temperature: 1.1
  presentation: "native"
  sections:
    - { name: "ui:deliverable-file-references", text: "。" }
    - { name: "app:web-surface",                 text: "。" }
    - { name: "harness:source",                  text: "。" }
```

（`text` 不能是空字符串，写一个字符即可。）

## 实测：规则块买正文，思考层付账

同角色、同两拍、只改规则放哪：

| 配置 | thinking |
| --- | --- |
| 卡 + marker，**无规则块** | **角色的中文内心独白**（约 6/7 命中） |
| 规则进**系统提示词** | 英文规划 / 中文写手规划 |
| 规则进**第一轮 user 消息** | 中文写手规划，还带"结构：1. 2. 3." |

- 规则块买到的是**正文形态**（乒乓链收敛、标签与分隔线消失），代价付在**思考层**。
- **标签体是卡片排版造成的**：卡里用 `名字：` 标说话人，正文就出现同款标签；卡改成连贯人话后，不加规则也不再出现。
- 所以：规则块要小、只写结构，放第一条 user 消息；"不要乒乓链"的另一半责任交给 GM（**一拍只抛一个钩子**）。系统提示词留给人物卡。
- `actor` 目前**不带 frame**（frame 会伤思考层）；frame 文本保留在本文件的 `preset-roleplay` 段里供单人模式用。

## 怎么用 actor

```
persona = <这张人物卡>            # 只放卡，不放规则块
prompt  = <场景拍> + <少量结构规则> + <【角色沉浸要求】marker>
preset  = "actor"
```

marker 原文：

```text
【角色沉浸要求】在你的思考过程（<think>标签内）中，请遵守以下规则：
1. 请以角色第一人称进行内心独白，用括号包裹内心活动，例如"（心想：……）"或"(内心OS：……)"
2. 用第一人称描写角色的内心感受，例如"我心想""我觉得""我暗自"等
3. 思考内容应沉浸在角色中，通过内心独白分析剧情和规划回复
```

- **marker 必须在第一轮 user 消息末尾**（训练时的注入位置），不是系统提示词；每拍重申一次（第二拍起 thinking 会漂回英文或规划）。
- 思考模式是**概率触发**；每局读 reasoning 验收，没中就重掷。

## 人物卡写法

用人物自己的口气写成一整段，**不要【】小标题、不要项目符号**（卡片排版会被抄成输出排版）。卡里要有：身份、一个不肯承认的矛盾、带画面的行为、嵌在叙述里的 2–3 句他会说的话、**他眼下要办的一件事**。

详见技能 `roleplay-direction` 及其 `references/anti-ai.md`。

## 已知边界

- `@deepseek-ai/dsh-persona` 的字段名是 `prefix`（必填），**不是 `text`**；写错会让 preset 激活失败。
- `actor` 是零工具的：演员不能自己掷骰、不能读写账本，机制交给 GM 或独立舞台监督。
- 卸载：`node apps/cli/lib/bin.js plugin --profile web remove @local/dsh-roleplay`。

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
| `actor` | GM 主持的多 agent 场景里的演员 | **只有 `persona` 一行**：preset 不带任何工具行，无工作区指令、无 runtime 快照 |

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

## 实测：规则块买正文，思考层付账（n=25）

同角色（连贯人话的卡）、同一拍、同模型（temp 1.1，reasoning high），只改规则块在不在、放哪里。判据：thinking 中文字符占比 ≥0.7 且是第一人称内心独白 = 入戏；正文非空 = 出得来。

| 规则块 | 抽样 | 正文出得来 | 思考入戏 |
| --- | --- | --- | --- |
| 有（系统提示词或 user 消息，长或短都算） | 16 | **15/16** | **2/16** |
| 没有 | 9 | 6/9 | **7/9** |

- **精简规则也没用**：精简成三条纯结构规则，入戏 0/6——其中 2 次 thinking 直接为空，独白漏进正文当 `（心想：…）`。
- **卡片语域比规则管用**：连贯人话的卡，不加规则也不出标签体和分隔线。规则真正买到的是"长度达标 + 结尾收在动作上"。
- **沉浸模式的代价是"只想不写"**：无规则时正文 3/9 为空，其余偏短（约 90–100 字）。要这条，就必须配验收脚本重掷。

### 两个模式（开关在调用方）

| 模式 | 调用配方 | 拿到 | 付出 |
| --- | --- | --- | --- |
| **正文优先（默认）** | `persona = 卡`；prompt = 拍 + 规则块 + marker | 正文 15/16 出得来 | 思考出戏（多为英文规划） |
| **沉浸** | `persona = 卡`；prompt = 拍 + marker | 思考入戏 7/9 | 正文 3/9 为空 |

**这个开关做不进 preset**：`spawn_agent.persona` 传的卡会顶掉 preset 的 persona 段（同一个 `deployment:persona-prefix`），而卡改从 user 消息给会让思考变英文（实测 6/6）。所以规则块的权威副本放在 `rules/prose-form.md`，由调用方决定加不加。

另有一条机制事实：`overlay.sections` 加的**自定义段能活过 `complete: true`**（实测 `卡 + overlay 规则段` = 1014 字符），这跟"宿主段要逐段覆盖才消失"是两回事。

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
- `actor` **不是零工具**（2026-10-13 更正）。preset 只声明一行 persona，但子代理仍继承**全局工具注册表**——实测一个 actor 子代理的工具是 7 个：`agentgame_game` / `get_weather` / `list_models` / `remote_exec` / `shared_room` / `shared_room_state` / `spawn_agent`（注意它还能再开子代理）。要真正砍掉必须由调用方传 `spawn_agent.disableTools`，且名字按全局工具名校验，写错会让整个 spawn 失败。
- 卸载：`node apps/cli/lib/bin.js plugin --profile web remove @local/dsh-roleplay`。

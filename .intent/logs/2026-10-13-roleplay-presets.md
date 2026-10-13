# 2026-10-13 · roleplay preset 的建立与一轮实测

## 目标

把"给大模型写扮演提示词"这一轮的经验，从散落在对话里的判断，固化成一个可安装、可回退的 DSH 组件，并留下实测数字。

## 决定

- 建 bundle `@local/dsh-roleplay`，声明两个 preset：`roleplay`（单人交互式）与 `actor`（给 `spawn_agent` 的零框架演员）。
- 两者都 `complete: true` + `includeRuntimeContext: false`。
- `actor` 默认 **不带 frame**：frame 放系统提示词会把 thinking 推回"写手规划"。
- 结构规则放**第一轮 user 消息**，人物卡由调用方经 `spawn_agent.persona` 传入。
- 系统提示词必须由调用方用 `overlay.sections` 覆盖三段宿主段落（`ui:deliverable-file-references` / `app:web-surface` / `harness:source`），否则压不到 401。

## 证据（同角色、同两拍）

| 配置 | 系统提示词 | thinking |
| --- | --- | --- |
| 卡 + marker，无规则块 | ~700 | 角色中文内心独白（约 6/7） |
| 规则进系统提示词 | 卡+规则 | 英文规划 / 中文写手规划 |
| 规则进第一轮 user 消息 | 401 | 中文写手规划，含"结构：1. 2. 3." |

- 规则块买到的是**正文形态**（乒乓链收敛、`名字：`标签与 `---` 分隔线消失），代价付在思考层。
- **标签体是卡片排版造成的**：卡里用 `名字：` 标说话人，正文就抄出同款标签。
- `complete: true` **遮不掉宿主部署层的段落**；只用 preset 是 3624，加 overlay 覆盖后才降到 401。

## 未决

- 规则块伤 thinking，尚未找到"既保正文形态又不伤 thinking"的表达。
- 没有闭环验收脚本（读 session log 打分 + 失败重掷）。
- `actor` 零工具在真实多 agent 局里的收敛方式未验。

## 教训（操作层）

2026-10-13 曾把本目录的 git 仓库与 `.intent/` 当作"用户不要的多余物"删除。用户的实际意思并非如此，已在同月按原提交信息重建仓库与状态包。**删除版本控制或状态包之前必须直接确认，不得从一句话里推断"不要"。**


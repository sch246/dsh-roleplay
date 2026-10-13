# STATE · dsh-roleplay

## 目标

把 2026-10-13 一轮关于"角色扮演提示词"的实测结论固化成一个可复用的 DSH 组件。

## 现状

- `cordis.patch.yml` 声明两个 preset：`roleplay`（交互式，frame + 文件记忆）、`actor`（零框架演员，只有 persona 一行）。
- **已装进 live profile 并热挂生效**（未重启）。
- `actor` 的 persona 默认值**留空**；人物卡由调用方用 `persona` 传，规则走 user 消息——frame 放系统提示词会伤思考层。frame 文本只保留在 `roleplay` 段供单人模式用。
- 本目录是 git 仓库（`git init -b main`，初始提交）；`.intent/` 为 meta-intent 0.2 状态包。

## 已验证

- 探针：安装、bundles、`--dump-config`、冷启动无 diagnostic。
- **live 热挂**：`plugin --profile web add` 后 bundles/deps 生效，正在跑的进程当场能用 `preset: "actor"`（端到端跑通两拍）。live 3082 全程 200。
- **上下文**：只用 preset 时系统提示词 3624；带 `overlay.sections` 覆盖三段后 **401**（宿主身份 48 + 卡 342 + 占位）。
- **正文形态**：`名字：` 标签、`---` 分隔线、括号内心戏、问答乒乓链在带规则时都消失；卡改成连贯人话后，不加规则也不再出现标签。

## 未验证（风险）

- `actor` 的零工具在真实多 agent 局里的表现（没人掷骰、没人写账本时的收敛方式）。

## 已知缺陷 / 待改

- **规则块伤 thinking**：无规则时 thinking 是角色的中文内心独白（约 6/7），加规则后退成写手规划（英文或中文带"结构：1. 2. 3."）。
- 没有闭环验收：没做"读 session log 判 thinking 是否入戏、问答是否超过两拍、有无标签体与禁用词"，也没有失败重掷。
- 每拍不重申 marker 时，thinking 会漂回英文或规划。

## 下一手

- 写验收脚本（读 `session.v4.jsonl.zstd` → 打分 → 不合格重掷同一拍），把"概率触发"变成可控。
- 把"正文优先 / 思考优先"做成两个具名 preset（正文优先为默认），而不是只写在文档里的调用配方。
- GM 侧拍模板对齐：一拍只抛一个钩子，且必须包含"眼下要办的事"。

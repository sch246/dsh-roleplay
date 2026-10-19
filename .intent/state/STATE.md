# STATE · dsh-roleplay

## 目标

把 2026-10-13 一轮关于"角色扮演提示词"的实测结论固化成一个可复用的 DSH 组件。

## 现状

- `cordis.patch.yml` 声明两个 preset：`roleplay`（交互式，frame + 文件记忆）、`actor`（零框架演员，只有 persona 一行）。
- 当前 Bundle peers 为 Harness 0.2.1-rc.2；旧版 live 热挂记录属于历史验证，不代表当前候选启用。
- `actor` 的 persona 默认值**留空**；人物卡由调用方用 `persona` 传。
- 规则块文本的权威副本在 `rules/prose-form.md`，沉浸 marker 在 `rules/immersive-marker.md`——**加不加规则由调用方决定**（这就是"正文优先 / 沉浸"的开关）。
- 本目录是 git 仓库（`git init -b main`）；`.intent/` 为 meta-intent 0.2 状态包。

## 已验证

- 探针：安装、bundles、`--dump-config`、冷启动无 diagnostic。
- **live 热挂**：`plugin --profile web add` 后 bundles/deps 生效，正在跑的进程当场能用 `preset: "actor"`。live 3082 全程 200。
- **上下文**：只用 preset 时系统提示词 3624；`actor` 带卡 + 三段占位 = **404**。
- **思考层消融（n=25）**：有规则块 → 正文 15/16、思考入戏 2/16；无规则块 → 正文 6/9、思考入戏 7/9。位置的差别**不显著**，精简到三条也无效。详见 `logs/2026-10-13-thinking-ablation.md`。
- **卡片语域**：连贯人话的卡不加规则也不出 `名字：` 标签、`---` 分隔线。
- **机制**：`overlay.sections` 自定义段能活过 `complete: true`；`spawn_agent.persona` 会顶掉 preset 的 persona 段。

## 未验证（风险）

- 真实模型在多 agent 局里的文学表现；`actor` 本身不移除全局工具，工具选择由调用方通过 native 子组合接口提供。
- 沉浸模式下"想完就写"的补丁只有 3 个样本（正文 2/3）。

## 已知缺陷 / 待改

- 规则块必然伤思考层，**目前无解**（不是位置或长度问题）。
- 沉浸模式有"只想不写"的失败：正文 3/9 为空、其余偏短。
- 已见到两次极端失败：正文为空（D、O2、O3、P1）与 `<think>` 标签漏进正文（M6）。
- 每拍不重申 marker 时，thinking 会漂回英文或规划。

## 下一手

- **验收脚本**（最高优先）：读 `session.v4.jsonl.zstd`，判 thinking 入戏 / 正文非空 / 长度 / 标签体 / 禁用词，不合格就重掷同一拍。沉浸模式没有它不可用。
- GM 侧拍模板对齐：一拍只抛一个钩子，且必须含"眼下要办的事"。
- 多拍长局（≥5 拍）看漂移和后置的 marker 补给。

## 升级与数据保留

Bundle 不拥有记忆存储；`.roleplay-memory/` 位于会话有效工作目录，由原生文件工具读写。迁移时保留工作目录和原文件；保留子 Session、v5 captured preset/persona/toolFilter，以及 spawn 插件拥有的 overlay sidecar。通过唯一 native manager 续接，不增加驱动器。安装使用选定目标的 `dsh plugin` 和独立 Home 先验证，正式 profile 与服务启用由部署负责人统一处理。可运行 Agent Games 的合成 profile 探针复查两种 preset、文件记忆与冷恢复；它不判定真实模型的创作质量。

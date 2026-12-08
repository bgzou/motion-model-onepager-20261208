# AS2-W 运控模型 · 一页 PPT 输入包（2026-12-08）

这是一个**给网页版 GPT 的输入仓库**：让它基于这些材料，产出一页技术汇报 PPT 的**文案底稿 + 一个好看的 HTML**。

主题：**AS2-W 轮足机器人需要哪些运控模型、每个模型用什么方案、核心模型固定了哪些参数、开发走到哪、下一步靠什么拉开差距。**

## 先读什么

1. [`00_READ_ME_FIRST.md`](00_READ_ME_FIRST.md) — 边界、三态定义、阅读顺序
2. [`01_PROMPT_FOR_GPT.md`](01_PROMPT_FOR_GPT.md) — 完整任务书（复制给 GPT 的就是它）
3. [`02_CONTEXT_BRIEF.md`](02_CONTEXT_BRIEF.md) — 机器人 / 需求 / 现役策略 / 同行
4. [`03_WHAT_MODELS_WE_NEED.md`](03_WHAT_MODELS_WE_NEED.md) — 4 族 9 个模型位置与方案
5. [`04_FIXED_PARAMS_AND_PROGRESS.md`](04_FIXED_PARAMS_AND_PROGRESS.md) — 参数表 + 九道闸门
6. [`05_COMPETITIVENESS.md`](05_COMPETITIVENESS.md) — 感知 / 落点 / MoE 三个方向
7. [`06_OUTPUT_SPEC_HTML.md`](06_OUTPUT_SPEC_HTML.md) — HTML 交付规格（文案优先）
8. [`07_EVIDENCE_MAP.md`](07_EVIDENCE_MAP.md) — 论断 → 证据 → 强度
9. [`08_OPEN_QUESTIONS.md`](08_OPEN_QUESTIONS.md) — 15 个必须裁决的问题

## 数据与证据

- `data/`：4 个 `deploy.yaml`、`glide_contract.json`、ONNX 导出/parity/sim2sim 结果、判定与增益表、57 条运控相关需求抽取。
- `docs/`：模型架构设计、Action Graph / 切换设计、1207 四合一归档说明、摔倒恢复归档说明。
- `reference/`：同行技术交流纪要（纯文本）、双目 RGB 楼梯运控方案、统一仿真平台方案、T1 策略矩阵、外部论文锚点。

## 口径与边界

- 内容基于 **AS2-W 轮足平台**（16 轴、约 26 kg）的现役进展；产品目标规格只作能力参照，不写成已达成。
- 三态：**已部署 / 已训 / 待建**；摔倒恢复属"已训、真机未通过"。
- 外部论文（DreamWaQ / CTS / RoboGauge / SSR）只作"外部锚点"，不是本项目的成绩。
- 归档类文档是原文快照，部分证据文件（日志、npy/mp4、逐 run parity）未随仓库提交，原路径见 `07_EVIDENCE_MAP.md`。

## 敏感信息

仓库为公开评审用途：不含账号、密钥、ONNX 权重、真机日志。若发现不应公开的内容，请指出，不要外传。

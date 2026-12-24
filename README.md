# codeplan · ultracodeplan

面向 AI coding agent 的结构化规划技能：用 `spec.md` / `findings.md` / `checklist.md` / `tasks.md` 四件套把"想清楚 → 确认 → 执行 → 验证闭环 → 下一轮预备"固化为可检查的流程。

两套技能共享同一套产物规范与安全围栏，区别在规划阶段的深度：

| 技能 | 阶段 | 适用场景 |
| --- | --- | --- |
| [codeplan](codeplan/SKILL.md) | 5 阶段：需求澄清 → 生成产物 → 确认 → 执行闭环 → 下一轮预备 | 中等复杂度任务的结构化规划 |
| [ultracodeplan](ultracodeplan/SKILL.md) | 7 阶段：初始化 → 并行分析（架构 / 性能 / 风险三视角）→ 评审与综合 → 生成产物 → 确认 → 执行闭环 → 下一轮预备 | 大型、高风险或需要多视角深度规划的任务 |

## 安装

把两个目录放进 agent 的技能目录即可（目录结构保持 `codeplan/` 与 `ultracodeplan/` 平级，`ultracodeplan` 中的相对链接 `../codeplan/SKILL.md` 依赖这一布局）：

```bash
git clone https://github.com/drscrewdriver/codeplan-ultracodeplan.git
cp -r codeplan-ultracodeplan/codeplan codeplan-ultracodeplan/ultracodeplan ~/.agents/skills/
```

## 核心约定

- **产物目录**：`<workspace>/.agents/plans/<计划名>/`，按计划名子目录隔离；只写四个固定文件名：`spec.md`、`findings.md`、`checklist.md`、`tasks.md`。
- **确认前不执行**：需求澄清与计划确认完成前不改代码、不落盘实现。
- **内容隔离**：外部来源内容（搜索、抓取、子代理原始输出）只进 `findings.md`；经评审综合后的决策才进 `spec.md`。
- **证据闭环**：tasks / checklist 只在验证通过后勾选 `- [x]` 并追加可复现证据；skip、阻塞项不得预勾或删除。
- **下一轮预备**：收尾时在 `findings.md` 末尾写 `## Next / 下一轮预备`，带触发条件、第一动作与验收；没有遗留就写"无"。

完整规则见各技能目录下的 `SKILL.md`，冲突时以 `SKILL.md` 为准。

## License

MIT

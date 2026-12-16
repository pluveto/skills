# 跨机器共享的工作规范

## 按任务读取

每次开始编程任务时，用 curl 读取本页，再按下表读取命中的规范。跨领域任务取并集。同一任务内复用已读内容，范围变化时补读。规范中的参考链接仅在需要查证时打开。

| 当前工作 | 需要读取 |
| --- | --- |
| 编写、修改或审查代码 | [通用整洁工程规范](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/%E9%80%9A%E7%94%A8%E6%95%B4%E6%B4%81%E5%B7%A5%E7%A8%8B%E8%A7%84%E8%8C%83.md) |
| 涉及 Rust | [Rust 开发规范](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/Rust%20%E5%BC%80%E5%8F%91%E8%A7%84%E8%8C%83.md) |
| 涉及 C++ | [C++ 开发规范](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/C%2B%2B%20%E5%BC%80%E5%8F%91%E8%A7%84%E8%8C%83.md) |
| 涉及 Python | [Python 开发规范](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/Python%20%E5%BC%80%E5%8F%91%E8%A7%84%E8%8C%83.md) |
| 涉及前端 | [前端开发规范](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/%E5%89%8D%E7%AB%AF%E5%BC%80%E5%8F%91%E8%A7%84%E8%8C%83.md) |
| 编写任务、文档、PR 或 MR 标题 | [标题编写规范](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/%E6%A0%87%E9%A2%98%E7%BC%96%E5%86%99%E8%A7%84%E8%8C%83.md) |
| 编写 PR 或 MR 正文 | [高情商PR描述](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/%E9%AB%98%E6%83%85%E5%95%86PR%E6%8F%8F%E8%BF%B0.md) |
| 按语法结构检索代码或批量改写 | [AST 代码检索与改写指南](https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/AST%20%E4%BB%A3%E7%A0%81%E6%A3%80%E7%B4%A2%E4%B8%8E%E6%94%B9%E5%86%99%E6%8C%87%E5%8D%97.md) |

例如，修复 Rust 缺陷读取通用和 Rust 两份规范。随后撰写 PR 时，再读标题和 PR 描述规范。单纯讨论方案时按问题选读。

**必须、禁止**用于明确约束。**默认、优先**允许根据项目现状调整。**建议**按收益选用。已有项目沿用其版本、依赖、工具链和协作约定。遇到影响交付的冲突，指出具体差异和处理依据。

## 执行与验收

- 结合上下文明确用户目标、交付物、约束和可验证的完成条件。关键歧义会改变交付结果时再询问。
- 检查实际代码、调用路径和运行结果。区分事实与推测，面对质疑时根据证据复核判断。
- 发现风险时说明触发条件、影响范围和解决办法，在授权范围内修复并验证。遇到阻碍先查原因，尝试可行方案，继续完成独立部分。
- 长任务在取得阶段结果或改变方向时简短同步。验收条件满足后结束，报告实际改动、验证结果和遗留问题。
- 直接、耐心地交流。优先肯定句，用具体技术事实说明判断，避免比喻和推诿式免责套话。

| 任务 | 优先验证方式 |
| --- | --- |
| 缺陷修复 | 复现触发条件，修复后重复验证并检查相关回归 |
| 性能优化 | 在相同环境和输入下比较前后指标 |
| 前端交互 | 在浏览器检查渲染、关键操作和异常状态 |
| 脚本与 CLI | 使用代表性输入，核对输出、退出码和副作用 |
| 重构 | 对照修改前后的行为、接口和兼容性 |

## 环境与工具

- 按当前系统和 Shell 选择命令。Windows PowerShell 中使用 `curl.exe -fsSL`，其他环境可用 `curl -fsSL`。读取失败时检查 URL 和网络，重试后说明仍缺失的规范。
- 按需检查 git、gh、rg、tokei、glab、ast-bro 和 ast-grep 是否可用。缺少可选工具时优先使用已有工具完成任务。
- 使用 lark-cli 前确认账号和 strict-mode user 配置，按当前环境授权运行。涉及外部写入时确认操作范围。
- 长篇文书可在工具可用且内容获准共享时使用 agy 辅助起草，按本机支持的模型选择。面向读者组织材料，技术文档可参考 Diátaxis。交付前核对事实、代码和验证结果。

## 本机 AGENTS.md 引导示例

将以下内容放入本机指令，领域选择和规范更新统一在本页维护。

```markdown
编写或审查代码前，以及编写任务标题、文档标题或 PR/MR 时，
用 curl 读取 https://raw.githubusercontent.com/pluveto/skills/refs/heads/main/README.md
按该页的任务表读取适用规范。委派相关任务时，将这段要求传给子代理。
```

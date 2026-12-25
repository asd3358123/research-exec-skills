[English](README.md) | 简体中文

# research-exec-skills

一套 [Claude Code](https://docs.claude.com/en/docs/claude-code) skill，把「凭感觉改代码」变成 **计划 → 执行 → 验证** 的流程：计划是一份*冻结的交接文件*，出口处的每一条 finding 都经过*对抗式验证*。

一共两个 skill：`research-exec` 在本仓库；`verified-audit` 连同它的 benchmark 在[自己的仓库](https://github.com/asd3358123/verified-audit)。两者设计为配合使用，但各自也能独立工作。

## Skills

### `research-exec` — 两阶段开发
把计划变成一份**可交接、可验收、不能偷改目标**的文件。

- **Phase 1 · Research** — 扫描项目、对比方案，写出 `research.md`（Goal + 可运行的验收条件 + 文件范围）。你审阅*全文*后，它**冻结**。
- **Phase 2 · Execution** — **全新 session** 只凭 `research.md` 开工（这就是交接测试：干净的上下文如果凭这份文件做不下去，说明文件不合格）。改代码直到验收全绿，全程守三条纪律：*冻结*（不准悄悄改验收条件）、*范围锁*（动到清单外的文件 = 研究不完整的信号）、*偏离日志*（所有偏离计划的决策都记进唯一的交接文件）。
- **Phase 3 · 双 gate** — **Gate A** 逐条真实执行每个验收条件并贴出实际输出（living proof，不是 dry-run；只有人能验的项会用真实提问交给你，不会被静默跳过）。**Gate B** 对最终文件范围跑 `verified-audit`，确认改动没有引入新问题。

### [`verified-audit`](https://github.com/asd3358123/verified-audit) — 每条 finding 都经过验证的审计
产出一份每条 finding 都通过「确定性 + 对抗式」双重验证的审计报告，**无需人工逐条复核**即可信任——足以无人值守运行（CI gate、定时 triage、批量扫多个仓库）。默认**单个强 agent + 验证**，*而不是*多 agent fan-out（证据，包括验证这一步的不足，见[该仓库](https://github.com/asd3358123/verified-audit)）。

## 两者如何配合

```
research-exec  Phase 3  Gate B  ──调用──▶  verified-audit
```

`research-exec` 不复制审计逻辑——它的 Gate B **调用** `verified-audit`。本仓库以前自带一份 `verified-audit`，后来两份内容分叉了；现在只保留 `verified-audit` 仓库里的那一份。`verified-audit` 也完全可以单独使用。

## 使用流程

1. **起手**：说 *“run the research flow — task: 给 API server 加一个 `/export` 端点”*。（中文也行：「走 research 流程：…」——skill 是给模型读的，你用任何语言对话都能触发。）
2. Claude 扫描项目、对比方案（其中必须有一案是「最小做法 / 不做」）、写出 `research.md`，并把**全文贴进对话**给你审。
3. 你回复「冻结」（或先要求修改）。Claude 在文件头写入 `✅ Reviewed & frozen <date>`。Goal 和验收条件从此锁定。
4. **打开新 session**，说 *“execute research.md”*（或「照 research.md 执行」）。新 session 先验证冻结标记和锚点（commit hash / md5），然后只凭这份文件实现——这就是交接测试：干净上下文做不下去 = 文件不合格，先回补再继续。
5. 出口 gate：**Gate A** 逐条真实运行验收条件并贴出实际输出；标了 `[human]` 的项会以明确提问的形式来找你（绝不静默跳过）。**Gate B** 对所有动过的文件跑 `verified-audit`。
6. 全绿后，Claude 默认**删除** `research.md`——它是交接文件，不是文档。想保留或 commit 请明说。

## 安装

Claude Code 从 `~/.claude/skills/` 加载 skill。把两个 skill 拷过去：

```sh
git clone https://github.com/asd3358123/research-exec-skills.git
git clone https://github.com/asd3358123/verified-audit.git
mkdir -p ~/.claude/skills/verified-audit
cp -R research-exec-skills/research-exec ~/.claude/skills/
cp verified-audit/skill/SKILL.md ~/.claude/skills/verified-audit/
```

然后在 Claude Code 里，说 “run the research flow” /「走 research 流程」（或直接 `/research-exec`）触发 `research-exec`；说 “verified audit” / “audit this for CI” 触发 `verified-audit`。

## 来源与致谢

- `verified-audit` 内化（改编而非复制）了以下设计层：`anthropics/defending-code-reference-harness`（排除规则、`--fp-rules` 项目先例、验证前去重、按推导可利用性排序）与 `alibaba/open-code-review`（确定性管线包裹 LLM：行号边界 + 内容锚定、信任边界优先的 scoping）。完整出处见[该 skill](https://github.com/asd3358123/verified-audit/blob/main/skill/SKILL.md) 的 Provenance 章节。
- `research-exec` 的「开工前对齐」与「系统化 debug 循环」理念受 [mattpocock/skills](https://github.com/mattpocock/skills) 方法论启发。

## 许可证

MIT — 见 [LICENSE](LICENSE)。

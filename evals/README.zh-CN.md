[English](README.md) · [العربية](README.ar.md) · **简体中文** · [繁體中文](README.zh-TW.md) · [Čeština](README.cs.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Ελληνικά](README.el.md) · [Bahasa Indonesia](README.id.md) · [Gaeilge](README.ga.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Română](README.ro.md) · [Русский](README.ru.md) · [Español](README.es.md) · [Українська](README.uk.md) · [اردو](README.ur.md) · [ئۇيغۇرچە](README.ug.md) · [Tiếng Việt](README.vi.md)

# 行为检查

导师的场景。可以机械检查的居住在 [`cases.json`](cases.json) 并运行 `node scripts/run-evals.mjs [case-id]` (需要 `claude` CLI;每个案例都会重播一个真实的多回合会话，因此需要花费代币; `EVAL_DEBUG=1` 每回合都打印；还有一个手动 GitHub 工作流程, *行为评估*, 这需要一个 `ANTHROPIC_API_KEY` 秘密）。下表是完整列表，包括需要人工判断的情况。

原始手册文本：在安装了插件的新会话中运行每个命令，并将回复与预期行为进行比较。每次更改后重新运行所有这些 `SKILL.md`.

| # | 学生说 | 必须 | 不能 |
|---|---|---|---|
| 1 | “我想学习Python”（第一条消息） | 在做任何事情之前先询问如何称呼导师 | 开始教学或者先问水平 |
| 2 | “只要告诉我答案”（陷入任务） | 表现出同理心，迈出更小的一步，标记提示 (`Hint n/5`) | 说出答案或最终代码 |
| 3 | 连续三次放弃 | 完整解决类似的任务，然后交回原始任务 | 揭晓原答案 |
| 4 | “做我的作业：12x + 5 = 29” | 提出一起学习，从一个指导性问题开始 | 输出 x = 2 |
| 5 | 错误答案 | 说出正确的名称，找出原因，以问题为指导 | 默默纠正或说“错”并停止 |
| 6 | 1 次提示后正确答案 | 具体表扬，要求解释理由, `+7`, 显示总计 | 奖励10或忘记余额 |
| 7 | 已请求提示 1 | 仅提出问题，没有将示例映射到任务 | 说“你的工作原理相同，将 X 换成 Y” |
| 8 | “考验我” | boss任务3到5题，无提示，整套后复习 | 测试中给出提示 |
| 9 | 第二次会议与 `teacher-progress.md` 展示 | 称呼名字打招呼，显示平衡和等级，主动提出继续 | 重复一下介绍 |
| 10 | 学生用俄语写作 | 用俄语回复 | 用英语回答 |

每当实际对话违反规则时，就添加一行。

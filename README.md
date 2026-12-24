# Direct Writing · 直接写作

一个 Codex Skill，用于把话写清楚：先给结论、判断或可用内容，再补必要的依据。它删掉套话和重复，保留事实、数字、术语和适用条件，不把技术内容一律改成口语。

## 怎么用

把 [`SKILL.md`](SKILL.md) 放到 Codex Skills 目录下的 `direct-writing/` 中。默认路径是 `~/.codex/skills/direct-writing/SKILL.md`；如果设置了 `CODEX_HOME`，则是 `$CODEX_HOME/skills/direct-writing/SKILL.md`。已有同名 Skill 时先对比，不要直接覆盖。

打开新的 Codex 会话，试试这些请求：

```text
$direct-writing 润色这段工作总结。先写结果，保留数字和限制，只给改好的正文。
$direct-writing 把这份技术方案写得更直接，保留专业术语和取舍依据。
$direct-writing 参考我贴的写作样本改写这封邮件，只参考语气和节奏。
```

写作样本由你在需要时提供。没有样本就用默认风格；有样本也只参考表达方式，不把样本里的事实或经历写进新稿。

## 示例

原文：本次调整取得了一定的性能改善。改动前后各做了 100 次本地请求，平均延迟从 320 ms 降到了 250 ms。目前暂未开展线上验证。

改写：本地测试中，接口平均延迟从 320 ms 降到 250 ms，改动前后各测了 100 次。线上效果尚未验证。

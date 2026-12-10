[English](README.en-US.md)

# gpt-style-output

给 DeepSeek 的中文答复技能。开头给结论或建议，随后说明依据、执行顺序和影响决策的条件。

## 安装

克隆仓库，并让目录名与技能名一致：

```bash
git clone https://github.com/GT-610/skill-gpt-style-output.git gpt-style-output
```

在 `gpt-style-output` 目录的上一级执行对应命令。

| 宿主 | 命令 |
|---|---|
| DeepSeek Harness | `mkdir -p ~/.dsh/skills && cp -R gpt-style-output ~/.dsh/skills/` |
| Codex | `mkdir -p ~/.codex/skills && cp -R gpt-style-output ~/.codex/skills/` |
| Claude Code | `mkdir -p ~/.claude/skills && cp -R gpt-style-output ~/.claude/skills/` |

## 使用

在请求里指定技能，例如「用 `gpt-style-output` 解释接口 P99 为什么升高」。技能加载后，用户指定的语气、体裁和输出格式优先。

[SKILL.md](SKILL.md) 包含完整指令和一组虚构的发布进度示例。[改写示例](references/patterns.md) 另有方案排序与验收、按规则填表、尾延迟解释、分阶段上线、纠错和交付。研究范围与来源见[规则依据](references/evidence.md)。

## 许可

[CC BY-SA 4.0](LICENSE)

# Code-Right Skill

一键生成软件著作权申报材料的 Agent Skill。

支持 Hermes Agent / OpenClaw / Claude Code 等 agent 生态。

## 安装

```bash
# 通过 skills.sh
npx skills add ziyiyu/code-right-skill

# 通过 ClawHub
clawhub install code-right-skill
```

## 使用

告诉你的 agent：

> 帮我的"智慧仓储管理系统"生成软著材料，发到 admin@example.com

或者用脚本：

```bash
python scripts/create_task.py \
  --system-name "项目名称" \
  --notify-email "your@email.com"
```

## License

MIT-0

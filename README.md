# 🌅 Morning Assistant / 晨间助手

AI-powered morning briefing that combines email, news, and task management.

![OpenClaw](https://img.shields.io/badge/Platform-OpenClaw-blue)
![Version](https://img.shields.io/badge/Version-1.0.0-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Features

- 📧 **Email Briefing** - 获取过去24小时内的重要邮件，按客户分类
- 📰 **News Summary** - 全球宏观经济 + 中国市场 + 加密货币 + 地缘政治
- ✅ **Todo Review** - 检查今日待办，标记优先级

## Quick Start

```bash
# Install via ClawHub
clawhub install morning-assistant

# Or manually
git clone https://github.com/YOUR_USERNAME/morning-assistant.git ~/.openclaw/skills/morning-assistant
```

## Configuration

1. **Email**: Configure himalaya CLI
2. **News**: Set up Brave Search API
3. **Todo**: Install remindctl for Apple Reminders

See [SKILL.md](./SKILL.md) for details.

## Usage

```bash
# Manual run
# (integrated into OpenClaw workflow)

# Set up daily cron
openclaw cron add --schedule "0 7 * * *" --message "晨间助手" --session isolated
```

## Output Example

```
🌅 晨间简报 - 2026-03-19
━━━━━━━━━━━━━━━━━━━━━━
📧 邮件 (5 封新邮件)
├── [Upper] UC DEV: Store Shelf Project
├── [Lidl] Sustainability Policy V3.0
└── 待处理: 2 封

📰 今日要闻
├── 🌍 全球: ...
├── 🇨🇳 中国: ...
└── ...

✅ 待办 (3 / 12)
├── 🔴 紧急: ...
└── ...
━━━━━━━━━━━━━━━━━━━━━━
```

## Author

- King (OpenClaw User)

## License

MIT

---

*Built with ❤️ on OpenClaw*

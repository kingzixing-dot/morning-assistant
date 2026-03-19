---
name: morning-assistant
description: "🌅 AI Morning Assistant - 晨间助手. Combines email briefing, news aggregation, and todo management into one seamless morning routine. Use when: user wants a complete morning briefing with emails, news, and tasks."
version: 1.0.0
author: King (OpenClaw User)
tags: [morning, email, news, productivity, todo]
homepage: https://github.com/openclaw/morning-assistant
---

# 🌅 Morning Assistant / 晨间助手

AI-powered morning briefing that combines email, news, and task management.

## What It Does

This meta-skill orchestrates multiple capabilities into one seamless morning experience:

1. **📧 Email Briefing** - 获取过去24小时内的重要邮件
2. **📰 News Summary** - 全球宏观经济 + 中国市场 + 加密货币
3. **✅ Todo Review** - 检查待办事项，标记优先级

## When to Use

- 每天早上的例行简报
- 用户说 "早安" / "morning" / "早上好"
- 用户请求 "给我一个早报"

## Dependencies

This skill combines:

| Component | Skill/Tool |
|-----------|------------|
| Email | himalaya CLI |
| News | web_search (Brave) |
| Todo | Apple Reminders (remindctl) |

## Workflow

### Morning Briefing Sequence

```python
# 1. Email Check (过去24小时)
himalaya envelope list --folder INBOX --since "24h"
# 过滤未读邮件
# 按客户分类 (Upper, Lidl, IBS, Argos)

# 2. News Aggregation
# - 全球宏观经济 (Reuters, Bloomberg)
# - 中国市场 (财新, 澎湃)
# - 加密货币 (CoinDesk)
# - 战争/地缘政治

# 3. Todo Review
remindctl show today --list "邮件待办"
remindctl show overdue --list "邮件待办"

# 4. 输出格式化报告
```

## Output Format / 输出格式

```
🌅 晨间简报 - {日期}
━━━━━━━━━━━━━━━━━━━━━━

📧 邮件 ({未读数} 封新邮件)
├── [客户A] 主题1
├── [客户B] 主题2
└── 待处理: X 封

📰 今日要闻
├── 🌍 全球: ...
├── 🇨🇳 中国: ...
├── 💰 加密: ...
└── ⚔️ 地缘: ...

✅ 待办 ({今日} / {本周})
├── 🔴 紧急: ...
├── 🟡 本周: ...
└── 📋 常规: ...

━━━━━━━━━━━━━━━━━━━━━━
```

## Configuration

### Required Setup

1. **Email**: himalaya CLI + 配置 (见 skill: himalaya)
2. **News**: Brave Search API (见 openclaw configure --section web)
3. **Todo**: Apple Reminders + remindctl CLI

### Optional: Cron Automation

```bash
# 每天 7:00 自动执行
openclaw cron add --schedule "0 7 * * *" \
  --message "执行晨间助手：运行 morning-assistant 技能" \
  --session isolated
```

## Customization

### Add Custom News Sources

编辑 `references/news-sources.md` 添加你关注的新闻源:

```markdown
## My Custom Sources
- 行业: [你的行业媒体]
- 地区: [目标市场]
```

### Add Custom Clients

编辑 `references/clients.md` 添加客户分类:

```markdown
## My Clients
- Upper Canada: uppercanadasoap.com
- Lidl: lidl.com.hk
```

## File Structure

```
morning-assistant/
├── SKILL.md              # 本文件
├── references/
│   ├── news-sources.md   # 新闻源配置
│   └── clients.md        # 客户列表
└── scripts/
    └── morning-briefing.sh  # (可选) 快速脚本
```

## Notes

- 默认时区: Asia/Shanghai
- 语言: 中英双语输出
- 邮件范围: 过去24小时
- 新闻范围: 过去24小时

---

*Built with ❤️ on OpenClaw*

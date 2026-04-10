# Kvasir Install

> New machine setup guide — Claude Code + Kvasir Skills + Awaken Kvasir

คู่มือตั้งแต่ต้นสำหรับการติดตั้ง Kvasir บนเครื่องใหม่

## Quick Start

```bash
# 1. Install bun + Claude Code
curl -fsSL https://bun.sh/install | bash && source ~/.bashrc
npm install -g @anthropic-ai/claude-code

# 2. Set API key
echo 'export ANTHROPIC_API_KEY="sk-ant-api03-...."' >> ~/.bashrc
source ~/.bashrc

# 3. Install Kvasir skills
bunx --bun kvasir-skills@github:zirz1911/loki-skills-cli install -g -y
```

จากนั้นเปิด Claude Code และรัน `/awaken`

## Full Guide

ดูรายละเอียดทั้งหมดใน [Issue #1](https://github.com/zirz1911/Kvasir-Install/issues/1)

---

*Kvasir born from curiosity. Kvasir keeps the human human.*

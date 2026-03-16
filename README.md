# SmartMoney77 — Agent Skill

AI agent skill for [SmartMoney77](https://smartmoney77.com), a free multilingual financial calculator platform with 32 tools in 6 languages.

## Install

```bash
npx skills add amiriss555/smartmoney77-skill
```

## What it does

This skill teaches AI coding agents (Claude Code, Cursor, Codex, and [38+ others](https://github.com/vercel-labs/skills)) how to use SmartMoney77's calculators by generating deep-links with pre-filled parameters that auto-calculate results.

When a user asks a personal finance question, the agent builds a URL like:

```
https://smartmoney77.com/en/fire-number?expenses=5000&saving=2000&current=50000
```

The user clicks the link and sees a full interactive calculator with their values already calculated — including charts, AI analysis, and related tool recommendations.

## Supported calculators

| Category | Tools |
|----------|-------|
| Financial Planning | Latte Factor, FIRE Number, Cost of Waiting, Young Millionaire, Inflation Check, Compound Interest, Killer Fees, Education ROI, Work Hours, Housing vs. Stocks, Digital Nomad, Zakat, Credit Card, Emergency Fund |
| Stocks & Indices | S&P 500, Nasdaq 100, NVIDIA, Microsoft, Meta, Apple, Tesla, Amazon, Google, Netflix, AMD |
| Crypto | Bitcoin, Ethereum, Solana |
| Commodities | Gold, Silver, Oil |
| Gamified | FOMO Challenge |

## Languages

Hebrew, English, Arabic, Spanish, Portuguese, English (India)

## Currencies

22 currencies with localized defaults and formatting.

## Links

- **Website:** [smartmoney77.com](https://smartmoney77.com)
- **Full API docs:** [llms-full.txt](https://smartmoney77.com/llms-full.txt)
- **Compact reference:** [llms-ctx.txt](https://smartmoney77.com/llms-ctx.txt)
- **Skill file:** [SKILL.md](https://smartmoney77.com/SKILL.md)

## License

MIT

# Automation Savings Calculator

Free, open-source calculator that shows how many hours and dollars your team wastes on repetitive tasks each year, and what automation would save.

🔗 **Live demo:** https://www.automationslimited.com/tools/automation-savings-calculator
🌐 **More free tools:** https://www.automationslimited.com/tools

## Features

- Enter number of repetitive tasks, employees, average task time, and frequency
- Instantly see hours/week, hours/year, annual dollar savings, and productivity gain
- Zero dependencies, zero build step, zero data collection — pure client-side JS

## How the math works

```
weeklyMinutes = tasks * avgMinutes * frequency * employees
weeklyHours   = weeklyMinutes / 60
annualHours   = weeklyHours * 52

hoursSavedAnnual = annualHours * 70%      // assumed automation efficiency
annualSavings    = hoursSavedAnnual * hourlyWage
productivity     = hoursSavedAnnual / (employees * 2080 hours/yr) * 100
```

The 70% automation efficiency is a disclosed assumption used to produce a directional estimate. See [Automations Limited](https://www.automationslimited.com) for an exact number tailored to your workflows.

## Usage

Clone and open `index.html` directly — no build step, no server:

```bash
git clone https://github.com/AutomationsLimited/automation-savings-calculator.git
cd automation-savings-calculator
open index.html
```

Or self-host the single file on any static host (GitHub Pages, Netlify, Vercel, S3).

## About

Built and maintained by [Automations Limited](https://www.automationslimited.com), a digital automation agency helping businesses automate lead capture, customer support, and operations with AI chatbots, voice AI agents, and workflow automation.

## License

MIT — see [LICENSE](LICENSE).

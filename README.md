# Free skills for consumer brands

Two free skills by [Biju Nambiar](https://www.linkedin.com/in/biju-nambiar/), co-founder of Comsense. They run in your own Claude or ChatGPT account. You upload your data to your own AI, and no customer data comes to me.

| Skill | What you upload | What you get |
|---|---|---|
| [Hidden Revenue Audit](skills/hidden-revenue-audit) | An order export (CSV or Excel) | Your second-purchase rate, cohort retention, customer segments, the revenue sitting in lapsed and one-time buyers, a 30-day plan and a holdout test |
| [DPDP Consent Check](skills/dpdp-consent-readiness-check) | Screenshots of your sign-up forms, opt-ins, cookie banners and preference centre | A readiness score out of 100 across 30 checks, each gap marked Law or Good practice, rewritten consent wording, and a plan to 13 May 2027 |

More on each: [bijunambiar.com/free-tools](https://bijunambiar.com/free-tools)

## Install

**Claude (claude.ai or the desktop app)**
1. Download this repo (green **Code** button → **Download ZIP**), or grab a single skill's zip from [Releases](https://github.com/bijuname/free-skills-for-consumer-brands/releases/latest).
2. Zip the skill's folder on its own if you downloaded the whole repo, so `SKILL.md` sits at the top of the zip.
3. Go to Settings → Capabilities → Skills, and upload the zip.
4. Start a chat and say "Run the Hidden Revenue Audit" or "Run the DPDP Consent Check".

**Claude Code**
```bash
git clone https://github.com/bijuname/free-skills-for-consumer-brands.git
cp -r free-skills-for-consumer-brands/skills/* ~/.claude/skills/
```

**ChatGPT**
Create a custom GPT. Paste the skill's `SKILL.md` into the instructions and upload the files in its `references/` folder (and `scripts/` for the Hidden Revenue Audit) as knowledge. Turn on Code Interpreter for the Hidden Revenue Audit.

## Privacy

The Hidden Revenue Audit turns customer emails and phone numbers into anonymous IDs before it calculates anything, and its report contains no customer details. The DPDP Consent Check only looks at screenshots of your forms.

## Not legal advice

The DPDP Consent Check is a readiness check based on the Digital Personal Data Protection Act 2023 and the DPDP Rules 2025. It is not legal advice. Have your lawyer review anything you change.

## Want more like this?

[Marty](https://marty.bijunambiar.com/?utm_source=github&utm_medium=readme&utm_campaign=free-tools) is my calm, free weekly martech newsletter. Five minutes, every Sunday.

## Licence

MIT. See [LICENSE](LICENSE).

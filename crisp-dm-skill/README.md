# CRISP-DM Skill for Claude

A [Claude skill](https://github.com/anthropics/skills) that has Claude run data science, analytics and ML projects through the **CRISP-DM** lifecycle:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation
6. Deployment

With this skill, Claude:

- figures out which phase your project is in and backs up to scoping if the objective or success criteria are missing
- works one phase at a time and checks a **phase gate** before moving on
- starts with a **thin end-to-end slice** (small data, a baseline model, a rough deployment), then improves it in later cycles
- lays out **trade-offs** at each decision point (what data to drop, which model, deploy vs. iterate)
- keeps a short `CRISP_LOG.md` of decisions and their reasons
- applies practical ML rules: always include a baseline, fit transforms on training data only, and use grouped or time-aware splits when records aren't independent

## Installation

### Claude.ai / Claude Desktop

1. Download `crisp-dm.zip` from the [latest release](../../releases/latest), or zip the `crisp-dm/` folder yourself.
2. In Claude, open the **Plugins** page, select **Add → Upload plugin**, and choose the ZIP.
3. Make sure the skill is turned on.

### Claude Code

Copy the skill folder into your skills directory:

```bash
# Personal (all projects)
cp -r crisp-dm ~/.claude/skills/

# Or project-only
cp -r crisp-dm .claude/skills/
```

## Usage

Once installed, Claude picks the skill up automatically for data projects. You can also call it directly:

```
/crisp-dm  I have 2 years of machine sensor logs and want to predict failures a week ahead.
```

Example prompts:

- "Help me scope a churn model for our subscription data."
- "I've cleaned the data. What's the right test design for repeated measurements per subject?"
- "Evaluate these three models against our business criteria and tell me whether to deploy."

## Repository layout

```
crisp-dm-skill/
├── README.md
├── LICENSE
└── crisp-dm/
    └── SKILL.md
```

## Credits

The skill's content summarizes and adapts publicly available descriptions of CRISP-DM:

- [CRISP-DM — Data Science Process Alliance](https://www.datascience-pm.com/crisp-dm-2/)
- [CRISP-DM — ML Wiki](https://mlwiki.org/CRISP-DM)

CRISP-DM was originally developed in the late 1990s by a consortium including SPSS, NCR and Daimler-Benz. This project is not affiliated with Anthropic or with any of those organizations.

## License

[MIT](LICENSE)

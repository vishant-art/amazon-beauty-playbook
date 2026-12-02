# amazon-beauty-playbook

Grows a beauty brand on Amazon India: listing fixes, reviews, ads set from unit costs, weekly routine.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/amazon-beauty-playbook ~/.claude/skills/amazon-beauty-playbook
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

Nothing to install. The skill is a written method; it runs no scripts and makes no API calls.

- Seller Central access on amazon.in, or the brand team sharing reports and screens.
- The product's price, cost of goods and Amazon fees, so the break-even ACoS can be worked out.
- Items marked [check] in the skill must be confirmed in Seller Central before you rely on them.

## First run

In Claude Code, say "make an Amazon India launch plan for our skincare serum: price 600, 4 reviews, self-fulfilled".

You should get the 7-point diagnosis with a number for each check and the break-even ACoS, the listing fixes in order, a Sponsored Products launch table with bids worked out from price and conversion rate, and the list of [check] items to confirm.

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).

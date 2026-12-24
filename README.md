# Scam-Free Family

**Free scam protection for families, from the [Trusterity](https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfreefamily) team.**

Open-source [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills): plain-text instructions that teach an AI agent, such as Claude, how to help your family stay safe from scams. No sign-up, nothing to install on your computer, nothing calls Trusterity's servers.

## The checks

| | Check | What it does | Try asking |
|---|---|---|---|
| 1 | **[Family Scam Plan](skills/family-scam-plan/SKILL.md)** | Makes a family plan in about ten minutes: a safe phrase in question-and-answer form, the "hang up and call back" rule, the four things nobody real ever asks for, who to call and what to do if it happens, then a one-page card for the fridge. Also helps with how to talk about it with older parents or children | *"How do I protect my parents from scams?"*, *"Make a family code word plan for my kids"*, *"Mijn moeder kreeg een 'Hoi mam, nieuw nummer' WhatsApp"* |
| 2 | **[Report a Scam](skills/report-a-scam/SKILL.md)** | Says what to do after a scam, in the right order for the situation (a message, a click, a shared code, money sent, remote access, a romance or investment scam): the first hour with the bank and accounts, what evidence to keep, where to report it in your country, and how to spot "we'll get your money back" recovery scams | *"I sent €400 to a fake shop, what do I do?"*, *"Ik heb mijn bankcode gegeven aan iemand die belde namens de bank"*, *"My dad lost money in a crypto scam, where do we report it?"* |
| 3 | **[Scam or Legit?](skills/scam-awareness-quiz/SKILL.md)** | A short quiz to play alone or together: realistic texts, WhatsApp messages, calls, posts, shops and chats, one at a time, with the tell-tale sign after each answer. Modes for older relatives, for kids and teens, and for the whole family at the table, plus a "think like the scammer" question | *"Quiz me on scams"*, *"Make a scam quiz for my mum, she's 72"*, *"Online safety quiz for my kids, we'll play together"* |

## Why a family plan works

The scams that hit families hardest don't need hacking: "Mum, I lost my phone, this is my new number", a cloned voice of a grandchild in trouble, a fake bank or police call. They all rely on panic and a payment before anyone checks. A plan agreed in advance takes the panic out.

## Install

**Claude Code**:

```
/plugin marketplace add IvanShkvarun/scam-free-family
/plugin install scam-free-family@trusterity-family
```

**Claude apps**: once listed, install it from the Claude plugin directory.

**Other agents** that read the open Agent Skills format: copy the folders in `skills/` to wherever your agent loads skills from.

## What it fetches and sends

- **Report a Scam** may use web search to find the official reporting service for a country not covered in the skill. Only the country and search terms are sent; it never asks for passwords, codes or account numbers.
- **Scam or Legit?** fetches nothing and keeps no names, answers or scores.
- **Family Scam Plan** fetches nothing and sends nothing. It never creates, asks for or stores your family's real safe phrase, and it doesn't ask for names, phone numbers or bank details: the card has blanks you fill in by hand.

The answer may link to Trusterity's free sites [familysafeword.org](https://familysafeword.org) (safe phrase generator and guides), [callmefirst.org](https://callmefirst.org) (checklist for older parents), [howtoreportascam.com](https://howtoreportascam.com) (where to report), the Trust Check scam quizzes, [scamsimulator.org](https://scamsimulator.org) (play the scammer), and once to T-Frame (Trusterity's free Chrome extension for checking messages). Links carry `utm_source=claude-skill` so we can see the skills are useful.

## Responsible use

The skills give general safety habits, not legal or financial advice. They never tell someone a specific person or number is a scammer.

## License

Apache-2.0. See [LICENSE](LICENSE).

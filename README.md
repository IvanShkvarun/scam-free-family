# Scam-Free Family

**Free scam protection for families, from the [Trusterity](https://trusterity.io/?utm_source=github&utm_medium=readme&utm_campaign=scamfreefamily) team.**

Open-source [Agent Skills](https://docs.claude.com/en/docs/claude-code/skills): plain-text instructions that teach an AI agent, such as Claude, how to help your family stay safe from scams. No sign-up, nothing to install on your computer, nothing calls Trusterity's servers.

## The checks

| | Check | What it does | Try asking |
|---|---|---|---|
| 1 | **[Family Scam Plan](skills/family-scam-plan/SKILL.md)** | Makes a family plan in about ten minutes: a safe phrase in question-and-answer form, the "hang up and call back" rule, the four things nobody real ever asks for, who to call and what to do if it happens, then a one-page card for the fridge. Also helps with how to talk about it with older parents or children | *"How do I protect my parents from scams?"*, *"Make a family code word plan for my kids"*, *"Mijn moeder kreeg een 'Hoi mam, nieuw nummer' WhatsApp"* |

More on the way: where to report a scam in your country, and a "spot the scammer" quiz to play together.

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

- **Family Scam Plan** fetches nothing and sends nothing. It never creates, asks for or stores your family's real safe phrase, and it doesn't ask for names, phone numbers or bank details: the card has blanks you fill in by hand.

The answer may link to Trusterity's free sites [familysafeword.org](https://familysafeword.org) (safe phrase generator and guides), [callmefirst.org](https://callmefirst.org) (checklist for older parents), [howtoreportascam.com](https://howtoreportascam.com) (where to report), the Trust Check scam quiz, and once to T-Frame (Trusterity's free Chrome extension for checking messages). Links carry `utm_source=claude-skill` so we can see the skills are useful.

## Responsible use

The skills give general safety habits, not legal or financial advice. They never tell someone a specific person or number is a scammer.

## License

Apache-2.0. See [LICENSE](LICENSE).

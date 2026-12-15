![a1 b2. Say less.](assets/banner.png)

# a1b2

*[Leggi in italiano](README.it.md)*

Claude Code asks one thing at a time, with numbered options. You answer `a1 b2`, and the work goes on.

![Claude reports on a finished change in a few short lines, then asks two decisions with numbered options. The answer typed below is "a1 b2", and the two chosen options light up.](assets/demo.svg)

## Install

In Claude Code:

```
/plugin marketplace add alessio1783/a1b2
/plugin install a1b2@a1b2
```

Start a new session and run `/a1b2:setup`. It saves your choices as one line in your own `CLAUDE.md`, after you approve it. If you skip the setup, you get the defaults.

## Why it exists

It comes from months of daily work on a large business application. Claude was rarely wrong about the code. It was often wrong about how to say things, and one reply kept coming back: "I don't get it".

So these are rules about the conversation, not about the code. You direct and Claude executes. You always know what changed, what you have to do and what is still open.

## With and without

Same three requests, same small project, same model, two runs each.

| Request | Without a1b2 | With a1b2 |
|---|---|---|
| A vague idea: "customers should return products online" | 4 questions at once, about 365 words | 1 question with three options, about 230 words |
| A small feature: "add a low stock warning" | The limit of 5 is a guess, mentioned in the text, about 95 words | The limit of 5 is a decision with options, about 145 words |
| A bug fix | A clear report, about 105 words | A clear report, about 115 words |

So it does not always write less. You are the one who says less. The full answers are in [EXAMPLES.md](EXAMPLES.md), unedited.

## Always on

- One question at a time, with the recommended answer first and a concrete example.
- "I don't get it" makes Claude start again in plain words instead of repeating itself.
- "You decide" gets you two to four options, not a silent choice.
- Work stops after each step, so you review one small diff at a time.
- Nothing is committed, merged or pushed unless you say so.
- When you correct how Claude works, the correction is saved as a rule.

## Commands

| Command | What it does |
|---|---|
| `/a1b2:setup` | Five questions about how you like to work |
| `/a1b2:ask` | Interviews you about an idea until nothing important is open |
| `/a1b2:mock` | Shows full-screen variants with realistic data, before any code |
| `/a1b2:plan` | Writes a plan, then has it attacked by a reviewer, a devil's advocate and a judge |
| `/a1b2:build` | Carries out the plan step by step and tries each step in the real program |

A big piece of work usually goes `ask`, `mock`, `plan`, `build`. Small things need none of them. Claude also picks these up on its own when they fit, except for `setup`.

## Your way, not mine

`/a1b2:setup` lets you change the rules people disagree about:

| Choice | Default | Other values |
|---|---|---|
| Ask which tools to use before big work | `ask` | `never` |
| Stop for your review | `each-step` | `at-the-end` |
| Commit | `on-order` | `each-step` |
| Reports | `short` | `normal` |
| Reviews | `full` (three agents) | `single`, `none` |

Your CLAUDE.md and what you say in the chat always win over the plugin. A project can have its own `a1b2:` line, and it wins over your personal one. If you uninstall the plugin, delete the line.

## Cost

The always-on rules add about 1,800 tokens to each session. Full reviews start three agents and use a noticeable amount of your plan. Choose `single` or `none` if that matters to you.

## Credits

`ask` grew out of the "grilling" skill by [Matt Pocock](https://github.com/mattpocock/skills). The short report style is inspired by Simplified Technical English, the controlled language used in aircraft manuals.

This is an independent project. It is not made or endorsed by Anthropic.

MIT License.

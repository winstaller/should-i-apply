# Should I apply? A free job-ad checker for Claude

A Claude skill that reads a job ad against your CV and tells you, in under 200 words, whether to apply: how many hard requirements you meet, the deal-breakers (quoted from the ad, with where they sit), whether the role manages people, and one line you could use in a cover note.

Most deal-breakers sit in the last paragraphs of an ad: a language, an office rule, a licence. This reads to the end so you don't spend an evening on an application you were never going to get.

It only reads and advises. It never applies, sends or submits anything.

## Install

**Claude Code**

```
/plugin marketplace add winstaller/should-i-apply
/plugin install should-i-apply@job-search-kit
```

or with the skills CLI:

```
npx skills add winstaller/should-i-apply
```

**Claude.ai and the Claude desktop app**

Download `skills/should-i-apply/` as a zip and upload it under Settings → Capabilities → Skills.

**ChatGPT, Gemini, Grok, or Claude without skills**

Open [`prompt.md`](prompt.md), copy everything below "Copy from here" into a new chat, then paste your CV and a job ad.

## Use

Paste a job ad and ask "Should I apply?". The first time, it asks for your CV and three short questions (where you can work, what you won't accept, what you want next). After that, paste ads one after another. After three, it tells you what the ads you're skipping have in common.

What you get for each ad:

- **Verdict:** Apply / Stretch / Skip
- **Requirements met:** X of Y, with what's missing
- **The role:** manages people or individual, with the line that shows it
- **Where and how:** location, remote or office, travel
- **Deal-breakers** and **red flags**, quoted
- **Your best angle** and **one question to ask them**

It uses only what's in your CV and what you tell it. If something isn't clear, it says "unclear from your CV" and asks.

## Privacy

The skill is a text file. It sends nothing anywhere; your CV stays in your own Claude conversation.

## Who made it

[Job Search Kit](https://getjobsearchkit.com/), from a job search where about 200 ads were checked and close to 100 applications sent. The full kit does this check for every ad, fills in applications in your own browser, writes in your voice and preps you for interviews. This checker is free and works on its own. Questions: hello@getjobsearchkit.com

MIT licensed. Not made or endorsed by Anthropic.

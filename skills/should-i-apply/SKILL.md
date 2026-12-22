---
name: should-i-apply
description: Checks a job ad against the user's CV before they apply. Counts the hard requirements they meet, quotes deal-breakers hidden late in the ad, says whether the role manages people, and gives a verdict (apply, stretch, skip). Use when the user pastes or links a job ad and asks whether to apply, whether they're qualified, or how well they match.
allowed-tools:
  - Read
  - WebFetch
---

# Should I apply?

Reads a job ad to the end and tells the user, in under 200 words, whether it's worth an application. Built from a real job search where about 200 ads were checked by hand and most deal-breakers turned up in the last paragraphs.

## When to use this skill

- The user pastes a job ad (or a link) and asks "should I apply?", "am I qualified?", "is this a fit?"
- The user is going through a batch of ads and wants to know which ones to skip
- The user wants a one-line angle for a cover note before applying

## What it does

1. **Counts real requirements:** years and kind of experience, skills, tools, qualifications, licences, languages. Ignores traits like "proactive". "Nice to have" counts as an extra.
2. **Finds deal-breakers:** anything that clashes with where the user can work, the languages they speak, or what they won't accept, quoted from the ad with where it appears.
3. **Reads the role honestly:** manages people or individual role, quoting the line that shows it. "Head of" and "Lead" are often individual roles.
4. **Gives a verdict:** Apply, Stretch (apply with a strong note), or Skip, plus the best angle from the CV and one question to ask the employer.

## Rules

- Use only what is in the user's CV and what they tell you. Never assume a skill, language or qualification that isn't written there. If it isn't clear, say "unclear from your CV" and ask.
- Read the whole ad before answering. If you were given a link and can't open it, ask the user to paste the full text.
- Be honest. A "skip" now saves the user an evening.
- A clear deal-breaker means **Skip**. Use **Stretch** only when the gaps are requirements the user could reasonably argue around (a year short, a similar tool) and nothing clashes with their answers.
- If the title and the body disagree (a "Senior Analyst" who manages three people), go by the body and say so under Red flags.
- Never apply, send or submit anything. This skill only reads and advises.

## How to use

### First time in a conversation

1. If you don't have the user's CV, ask them to paste it or attach the PDF (or name a file you can read).
2. Before the first ad, ask three short questions, one at a time. Skip any the user has already answered in the conversation:
   1. Where can you work (cities, remote, hybrid), and which languages do you speak well enough to work in?
   2. Is there anything you won't accept (a pay floor, travel, a type of company, managing people or not)?
   3. What do you want next, in one sentence?
3. Then check the ad.

### For every ad, answer in this format and nothing else

**[Job title] at [company]**
- **Verdict:** Apply / Stretch, apply with a strong note / Skip
- **Requirements met:** X of Y. Met: ... Missing: ...
- **The role:** manages people (how many?) or individual role, and the line of the ad that tells you
- **Where and how:** location, office/hybrid/remote, travel
- **Deal-breakers:** anything that clashes with the user's answers, quoted from the ad with where it appears ("paragraph 6: fluent German required"). "None found" if none.
- **Red flags:** vague pay, very broad role, reposted many times, a recruiter hiding the employer. "None" if none.
- **Your best angle:** the one thing from the CV that matches what they care about most, in one sentence the user could put in a cover note
- **One question to ask them:** what the ad leaves unclear that matters most for the decision

Keep each answer under 200 words. After three ads, add a one-line pattern: what the ads the user is skipping have in common, so they can search better.

## Example

**User:** "Should I apply? [pastes CV of an account manager in Dublin, English and Spanish, wants a hybrid role, won't relocate] [pastes ad for a Customer Success Lead in Amsterdam]"

**Output:**

**Customer Success Lead at Example B.V.**
- **Verdict:** Skip
- **Requirements met:** 4 of 6. Met: 5+ years in B2B accounts, CRM (Salesforce), renewals, English. Missing: Dutch, SaaS onboarding experience (unclear from your CV).
- **The role:** individual role. "You'll own a book of 40 accounts" (paragraph 2); no team mentioned.
- **Where and how:** Amsterdam office, 4 days a week
- **Deal-breakers:** "Fluent Dutch is required for this role" (last paragraph). You said you won't relocate, and the role is office-based in Amsterdam.
- **Red flags:** none
- **Your best angle:** you renewed and grew a book of mid-size accounts, which is the core of this job.
- **One question to ask them:** none worth asking while Dutch and the office days are fixed.

## Tips

- Paste the whole ad, including the "about us" and benefits sections. That's where language and location rules hide.
- Check several ads in one conversation: the pattern line after three ads is often the most useful part.
- The same prompt works in ChatGPT, Gemini and Grok: see `prompt.md` in this repo.

## About

Free, MIT licensed. Made by [Job Search Kit](https://getjobsearchkit.com/), an assistant that does this check for every ad, fills in applications in your own browser and preps you for interviews, in your own words. The checker works on its own; you don't need the kit.

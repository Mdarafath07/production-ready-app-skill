# Production Ready App

![Production Ready App banner](assets/banner.webp)

A practical skill for app developers and the AI agents they work with.

**Version:** v1.4.0
**Release date:** 1 January 2027
**License:** MIT
**Works with:** Flutter, React, React Native, native mobile, and web apps

## Description

Production Ready App is a step by step skill that helps you and your AI agent check an app before real users use it. It covers security, backups, error tracking, speed, scaling, and UI polish, in that order. Version 1.4.0 adds liquid glass and physical motion: ten patterns written as agent guidance with numbers, guardrails, and verification. A clear glass lens pill that bends icons as it slides. Progressive header blur from 0 to about 20px. Search button morphing into a search bar while tabs shrink to one. Momentum projection, where flick speed decides the landing card. Rubber banding past the edge at about half speed, then spring back. Specular highlight tracking phone tilt, with a finished look when permission is denied. Menus that grow out of the tapped button and close back into it. A toggle knob that squashes and stretches like a drop. Hold to confirm extended with a liquid glass fill that drains on early release, building on the version 1.2.0 pattern instead of duplicating it. An island that grows into a live status card after booking, then shrinks back. The first rule comes before all of them: glass only looks like glass with something behind it, so put it over a photo, map, colour, or scrolling content, never a plain white page. Contrast, blur performance cost, reduced motion, reduced transparency, sensor permission, plain alternatives, and truthful booking status are checked for every pattern. Version 1.3.0 adds designer methods: seven ways to stop a website or app looking like a generic AI template, written as rules an agent can follow. Lock a design system of colour roles, fonts, spacing, radius, and icons before building screens. Put every gap on an 8 point grid. Use a type scale with a big headline, calm 16 pixel body, and clear labels. Split colour near 60-30-10 so the accent means act here. Use a Three.js hero only where real 3D earns its place, with a poster fallback, performance limits, and a still version under reduced motion. Use GSAP ScrollTrigger scroll storytelling only where content stays readable with JavaScript off and reduced motion on. Make every click answer, using the micro-interaction patterns from version 1.2.0. Each method includes exact values, steps, things not to do, guardrails, and a verification checklist. Version 1.2.0 adds premium micro-interactions: ten named patterns with exact numbers, like a 200ms skeleton crossfade, a 300ms tab pill glide, liquid heart, shared element photo transition, velocity tilt, haptic detents, number roll, stack recede to 0.92, 1 second hold to confirm, and button to progress, plus the rule behind them. Do not ask an agent to make it premium. Name the pattern, give a number, and say when it runs. Version 1.1.0 added senior developer sections: architecture, state management, offline behaviour, auth flows, validation, API versioning, caching rules, performance budgets, testing, CI/CD, store release, analytics and crash privacy, accessibility, localization, security headers, logging privacy, feature flags, rollback and incident readiness, notifications, and code quality. It also sets clear boundaries, so the agent checks your real app first and does not add heavy things your app does not need yet.

You can download the files, install the skill in your agent, or just use it as a checklist yourself. No account, no payment, and no special tool is needed. It is plain text and code examples, so it works with almost any AI agent.

Most apps work fine on the developer's own phone. Production is a different place. Real users double tap the pay button. Networks drop in the middle of a request. Someone uploads a file that is not really a photo. A list that had 20 items in testing now has 20,000. This skill is a checklist for those moments, written so an AI agent can follow it step by step and a human can understand why each step matters.

## Why use this skill

AI coding tools are fast at building screens and features. They are weaker at remembering the boring parts that keep an app safe after release: backups, rate limits, error tracking, safe uploads, payments that never charge twice. Those parts rarely show up in a demo, so they get skipped. Then the first real user finds them.

This skill fixes that gap in three ways:

1. **It gives the agent a fixed order of work.** Security and backups first, then error tracking, then speed, then UI polish, and scaling only when users actually grow. The agent does not start with fancy animations while passwords are stored in plain text.
2. **It explains the why, not only the what.** Every item says what can go wrong without it. An agent that understands the reason makes better choices in code you did not show it.
3. **It sets boundaries.** The agent must check the real app first, report what is done, what is missing, and what is not needed yet. It must not add everything in one day, and it must not force a payment rule into an app that has no payments.

## Who it is for

- Flutter, React Native, native mobile, and web app developers
- Students and freshers shipping their first real app
- Freelancers handing a project to a client
- Anyone building with an AI agent and wanting a production review before release

You do not need a big app to use it. A college project needs a small part of this list. A public app with payments needs much more. The skill teaches the agent to tell the difference.

## What is inside

| File | What it does |
| --- | --- |
| `SKILL.md` | The main skill. The agent reads this and follows it. |
| `references/checklist.md` | The full checklist in one place, grouped by Secure, Reliable, Fast, Scalable, and Looks Good. |
| `references/boundaries.md` | Rules the agent must not cross, and questions it must ask before changing code. |
| `examples/idempotency.md` | Step by step example: a payment that can never charge twice. |
| `examples/safe-upload.md` | Step by step example: file upload that can never run code. |
| `examples/flutter-notes.md` | How to translate web ideas (cookies, browser cache, error boundaries) into Flutter. |
| `assets/banner.webp` | The banner image at the top of this file. |

## How to download

Download the zip file from the releases or from the project folder, then unzip it:

```bash
unzip production-ready-app-skill.zip
cd production-ready-app-skill
```

Or clone it with Git:

```bash
git clone <your-repo-url>/production-ready-app-skill.git
cd production-ready-app-skill
```

Current version is **v1.4.0**, released on **1 January 2027**. Check the version line at the top of this file after downloading, so you know you have the latest copy.

## How to install

### Option 1: Use it as an agent skill

Copy the skill into your agent skills folder:

```bash
# Example, change the folder to match your agent
mkdir -p ~/.agent/skills/production-ready-app
cp SKILL.md ~/.agent/skills/production-ready-app/
cp -r references examples ~/.agent/skills/production-ready-app/
```

If your agent does not have a skills folder, paste the content of `SKILL.md` into your agent instructions instead. Then ask:

```text
Use the Production Ready App skill. Review my app before release.
Tell me what is already done, what is missing and important,
and what is not needed yet. Do not change code yet.
```

After the report, pick one item at a time:

```text
Now fix only the first missing security item.
Explain the problem in simple words, make the change, and test it.
```

### Option 2: Use it as a human checklist

Open `references/checklist.md` and go through it before every release. Mark each item as done, missing, or not needed for your app. Be honest about the third group. Skipping an item on purpose is fine. Skipping it because nobody remembered is how apps break.

## Benefits

- Fewer bad surprises after release, like double payments, broken uploads, or lost data with no backup.
- The agent works in a safe order, so important things are fixed before fancy things.
- You get a clear report: done, missing, and not needed yet. No guessing.
- It works for small student projects and for public apps. You only apply what fits.
- It saves review time, because the same checks are written down and reused every release.

## Disadvantages and limits

Be honest about these before you use it:

- This is a checklist and guide, not a magic tool. It does not fix your app by itself. You or your agent still write and test the code.
- It cannot replace real testing, a security review, or legal advice for payments and user data.
- Some items need a server or a paid service, like object storage, error tracking, or backups. The skill says when to ask first, but the cost decision is yours.
- Adding everything at once will slow you down and can break a working app. That is why the order and the "not needed yet" group matter.
- AI agents can still make mistakes. Always read the change, test the bad case, and keep a backup before release.

## The order that matters

Do not try to add everything in one day. That advice repeats through this whole skill because it is the part people ignore.

1. **Secure and back up first.** Passwords, API keys, access control, safe uploads, automated backups.
2. **Then error tracking.** So crashes reach you before users complain.
3. **Then make it fast.** Caching, pagination, indexes, smaller images.
4. **Then polish the UI.** Loading states, empty states, error states, dark mode.
5. **Scale last, only when users grow.** Load balancing, read replicas, multi region. These cost money and time. A small app does not need them yet.

## Two stories to remember

**The double payment.** A user pressed Pay once and money was cut twice. The payment reached the server, but the "done" reply got stuck in the network. The app thought it failed and retried. The server treated the retry as a new payment. The fix is one unique key per payment, reused on retry, so the server can say "I already did this one" and return the old result. Full example in `examples/idempotency.md`.

**The photo that took the server.** A user uploaded a file named `photo.jpg`. Inside the file was code, not a photo. The app saved it in a public folder, the link was opened, and the code ran. The fix is checking the real file type, renaming files, storing them where code cannot run, and rebuilding images on the server. Full example in `examples/safe-upload.md`.

If your app takes payments or accepts uploads, read those two files before your next release.

## Contributing

Found a missing item, or a better way to explain one? Open an issue or send a pull request. Keep explanations simple. Every new item should say what to do, why it matters, and how to check it is done.

## License

MIT. Use it in your own projects, share it with your team, and build on it.

# Production Ready App

![Production Ready App banner](assets/banner.webp)

A practical skill for app developers and the AI agents they work with.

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

## How to install

### Option 1: Use it as an agent skill

Copy the `SKILL.md` file into your agent's skills folder, or paste its content into your agent instructions. Then ask:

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

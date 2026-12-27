---
name: production-ready-app
description: Review and improve an app before production release. Use when a developer asks to make an app production ready, secure an app, prepare for launch, fix payments that charge twice, make file uploads safe, speed up an app, or check what is missing before real users arrive. Covers security, reliability, speed, scaling, and UI polish, in that order, with boundaries so the agent checks first and changes one item at a time.
---

# Production Ready App

## What this skill is for

Use this skill when a developer wants an app ready for real users, or wants a review of an app built with AI help. It works for mobile apps, web apps, and the backends behind them.

An app that works on the developer's phone is not production ready. Production means real users, bad networks, double taps, large lists, and people who will try to misuse the app. This skill is the checklist for that world.

The core rule: **do not add everything in one day.** Work in this order:

1. Secure the app and set up backups.
2. Add error tracking, so problems reach the developer first.
3. Make it fast.
4. Polish the UI.
5. Add scaling parts only when real users actually grow.

Check every item against the real app before changing code. If an item does not fit the app, say so and skip it. A student app with no payments does not need payment rules. A public app with payments cannot skip them.

## Boundaries the agent must respect

Read `references/boundaries.md` for the full list. The short version:

- **Check first, change later.** Start with a review report. Do not edit code until the developer picks an item, unless they clearly asked you to fix things directly.
- **One item at a time.** Finish it, test it, show the result, then move to the next. Never change security, database, and UI in one giant step.
- **Never invent facts about the app.** Read the code, config, and database rules. If you cannot see something, say you could not check it. Do not claim an item is done because it is probably done.
- **Never weaken security to make something work.** Do not turn off access rules, expose API keys, or open database permissions as a quick fix. If a fix needs a secret, ask the developer to add it. Never write real secrets into code or chat.
- **Ask before risky or costly changes.** Database migrations, deleting data, changing payment flow, adding paid services, and changing login rules need the developer's clear yes first.
- **Explain in simple words.** For each fix, tell the problem story first, then the change, then how you tested it. The developer should learn the idea, not only receive code.
- **Translate ideas to the developer's stack.** A web item like secure cookies becomes secure token storage in Flutter. Browser caching becomes local cache. Say the translation plainly.

## Step by step workflow

### Step 1: Understand the app

Ask or find out:

- What does the app do, and who uses it?
- Is it a college project, a client app, or a public app?
- Does it have login? Payments? File uploads? An admin area?
- Where is data stored, and who can read or write it?
- How many users are expected at launch?

These answers decide which checklist items matter. Do not skip this step.

### Step 2: Review against the checklist

Go through `references/checklist.md` and sort every item into three groups:

- **Already done:** you saw it in the code or config, and it looks correct.
- **Missing and important:** not present, and this app needs it.
- **Not needed yet:** does not fit this app, or only matters at a larger scale.

Keep the report short and plain. Put the most dangerous missing item first. A plain text password is more urgent than a missing dark mode.

### Step 3: Fix in priority order

Fix missing items in this order: security holes and backups, error tracking, speed, UI polish, scaling. Within security, fix anything that can lose money, leak data, or let a stranger take over accounts before anything else.

### Step 4: Test each fix like a real user

For every change, test the bad case, not only the good case:

- Payment: retry the same payment and confirm money moves once.
- Upload: try a fake image file and confirm it is rejected.
- Login: try wrong passwords and confirm the error reveals nothing.
- List screen: load it with many items and confirm it stays smooth.
- Offline: turn off the network mid action and confirm the app recovers.

### Step 5: Report what changed

After each item, report three things: what was wrong, what you changed, and how you tested it. Then name the next item. Stop there and let the developer decide, unless they asked you to continue.

## First priority: payments must never charge twice

The story: a user pressed Pay once, and money was cut twice. The payment reached the server and the money was taken, but the "done" reply got stuck in the network. The app thought the payment failed and retried by itself. The server took the retry as a new payment.

Why this matters: networks fail in the middle of requests every day. A timeout does not mean the server did nothing. It often means the server finished and the reply was lost. Any action that must happen only once (payment, order, money transfer, booking) needs protection against retries.

Rules:

1. Create one unique key (a UUID) for each payment, before sending the first request. This is the idempotency key.
2. On retry, send the same key. Create a new key only for a truly new payment.
3. On the server, save the key together with its result, and put a unique constraint on the key in the database.
4. If the same key arrives again, do not charge again. Return the saved result.
5. A timeout does not mean "failed". First ask the server for the payment status, then decide what to show.
6. If a payment gateway is used, search its docs for the word "idempotency" and use the gateway's own support for it.
7. Disable the pay button while a payment is in progress, so a double tap cannot start two payments. This helps, but it is not a replacement for the key. The key protects against network retries too.

See `examples/idempotency.md` for code shaped examples.

## First priority: file upload must never run code

The story: one photo was uploaded and the server became the attacker's. The app only read the name, `photo.jpg`, but code was hidden inside the file. The file was saved in a public folder, the link was opened, and the code ran.

Why this matters: a file name proves nothing. Anyone can rename a script to `photo.jpg`. If uploaded files live where the server can execute them, one upload can take over the whole app and every user's data.

Rules for any app with an upload button:

1. Check the real file type from the file content, not only the name or extension.
2. Give every uploaded file a new random name. Never keep the user's file name.
3. Keep files in separate object storage, like S3 or R2, where code does not run at all. Never keep uploads in a public folder of the app server.
4. Re-encode photos, meaning rebuild the image on the server. Hidden code inside the file is removed this way.
5. Set a file size limit, and reject files above it on the server.
6. Keep the image library updated. In the GitLab case CVE-2021-22205, the bug was in ExifTool, the tool that reads photos. The fix came in April 2021, but thousands of servers stayed unpatched and were attacked through uploaded images.
7. Check upload type and size on the server, never only in the app screen. The screen can be bypassed. The server is the real gate.

See `examples/safe-upload.md` for code shaped examples.

## Secure: do these before anything else

### Accounts and passwords

- **Hash passwords with Argon2id.** Why: if the database leaks, plain or weakly hashed passwords let attackers log in as your users, often on other sites too, because people reuse passwords. Verify: search the code and database for any stored plain password. There must be none. If the app uses a managed auth service, confirm it hashes properly and do not build your own password storage.
- **Add two factor login where accounts matter.** Why: a stolen password alone should not open an account that holds money or private data. At minimum, offer it for admin accounts.
- **Make password reset links work only once, and expire them.** Why: an old reset link in an inbox should not be a permanent key to the account.
- **Give every login error one same text.** Why: "email not found" versus "wrong password" tells an attacker which emails have accounts. Use one message like "Email or password is incorrect" for both.
- **Rotate refresh tokens.** Why: if a token is stolen, rotation limits how long it stays useful, and reuse of an old token can be detected and blocked.
- **Show all logged in devices.** Why: users should see unknown sessions and remove them. This also helps support when an account looks compromised.

### Keys, access, and data

- **Keep API keys on the server.** Why: keys inside a mobile app or web page can be extracted by anyone who downloads the app. A public key meant for client use is fine. A secret key is not. Verify: search the app code and the built app for secret keys.
- **Implement RBAC (role based access control).** Why: "logged in" is not the same as "allowed". Decide by role (admin, teacher, student, customer) who can read, create, change, and delete each thing. Enforce it on the server, not only by hiding buttons.
- **Turn on row level security.** Why: a user should read only their own rows. Without it, changing an ID in a request can expose another user's data. Test with two accounts and try to read each other's data.
- **Encrypt sensitive data fields.** Why: some data (national IDs, bank details, health notes) should stay protected even if a database copy leaks. Encrypt at rest, and keep keys separate from the database.
- **Use signed URLs that expire for private files.** Why: a private file link that never expires will eventually be shared or leaked. Short lived links limit the damage.
- **Keep a tamper proof audit log of important actions.** Why: when money or permissions change, you need a record of who did it and when, that the actor cannot quietly edit.

### Requests and the network

- **Prevent SQL injection.** Why: joining user text into a query by hand lets an attacker change the query itself. Use prepared queries or the framework's safe query method, always.
- **Validate inputs on the server.** Why: checks in the app screen are for user experience. Attackers skip the screen and call the API directly. The server must check type, length, range, and permission for every input.
- **Add rate limiting.** Why: one user or bot should not hit login, search, or payment endpoints thousands of times. Rate limits slow down password guessing and abuse, and protect your server bill.
- **Force HTTPS everywhere.** Why: without it, passwords and tokens travel in plain text on public Wi-Fi. Redirect HTTP to HTTPS and never send tokens over HTTP.
- **Configure secure cookies** (web apps). Why: flags like HttpOnly, Secure, and SameSite stop common cookie theft and cross site tricks. In mobile apps, the same idea is storing tokens in secure storage, never plain preferences.
- **Add CSRF protection** (web apps). Why: without it, a malicious site can make a logged in browser send requests the user never intended.
- **Set up CSP headers** (web apps). Why: a content security policy limits where scripts can load from, which reduces damage if an injection bug slips through.
- **Verify webhook signatures.** Why: payment and event webhooks are just HTTP requests. Without signature checks, anyone can fake a "payment successful" call.
- **Block SSRF in link requests.** Why: if your server fetches URLs users provide, an attacker can point it at internal addresses and reach services that were never meant to be public. Allow only safe destinations.
- **Keep dependencies updated.** Why: most real attacks use known bugs in old libraries. The upload story above is one example. Check for updates regularly, and test after updating.

### Bigger apps, add when the app grows

- **Firewall (WAF) and DDoS protection.** Filters attack traffic before it reaches your server.
- **mTLS between services.** Services prove their identity to each other, not only users to the app.
- **Access gateway on admin areas.** Extra checks before anyone reaches admin tools.
- **Restrict outgoing traffic from the server.** If the server is compromised, it should not be free to call anywhere.

## Reliable: so the app does not break silently

- **Add automated backups, and test restoring one.** Why: backups that were never restored are a hope, not a backup. This goes with security at the very start. A deleted database with no backup ends the app. Verify: restore a backup to a test place and open the data.
- **Add error tracking.** Why: crashes should reach you before users complain. Order matters: secure first, then error tracking, the rest slowly. Include app version and device info with each report, but never passwords or tokens.
- **Implement structured logging.** Why: plain text logs are hard to search at 2 AM during an incident. Structured logs (fields for user, action, result, time) can be filtered and counted. Never log secrets.
- **Add OpenTelemetry tracing** when there is more than one service. Why: it shows where a slow or failing request spent its time across services.
- **Set API timeouts.** Why: without timeouts, one stuck request can hang screens and pile up work until the app feels frozen. Every network call needs a limit and a clear failure path.
- **Add integration tests for the important flows.** Why: login, payment, upload, and the main user journey should be tested automatically, so a change today does not quietly break them tomorrow.
- **Implement automated rollbacks.** Why: a bad release will happen someday. The question is whether you can take it back in minutes or hours.
- **Monitor p95 API latency.** Why: average speed hides pain. p95 means the slowest normal requests, the ones real users remember. Watch it after every release.
- **Add feature flags.** Why: a new feature can be turned off without a new release or app store review. This turns a risky launch into a switch you control.
- **Add health checks.** Why: your system should know by itself when a part is down, before users report it.
- **Set up a staging site.** Why: changes should meet a test copy of the app, with test data, before they meet real users and real money.
- **Add graceful shutdown.** Why: when the server stops for a deploy, running work should finish or fail cleanly, not vanish halfway through a payment.
- **Add error boundaries in the UI.** Why: one broken widget should show a safe error screen with a retry option, not crash the whole app. In Flutter, catch widget errors and show a fallback screen.
- **Add a dead letter queue for jobs that keep failing.** Why: failed background jobs (emails, receipts, syncs) should be saved and visible, not lost silently.
- **Add uptime alerts.** Why: you should learn the app is down from your own alert, in minutes, not from angry messages hours later.
- **Version database migrations.** Why: every schema change should be recorded, repeatable, and reversible where possible. Hand edited production databases cause fear and mistakes.
- **Load test before many users come.** Why: launch day is the worst day to discover the app falls over at 500 users. Test with more load than you expect.

### Bigger apps, add when the app grows

- **Run in many regions** only when users really grow and distance makes the app slow.
- **Set a limit for each customer** so one heavy customer cannot slow everyone else.
- **Prevent cache stampedes,** where many requests rebuild the same expired cache at once and crush the database.
- **Give background jobs a priority,** so password reset emails do not wait behind report generation.
- **Add event streaming** only when the volume of events truly needs it.
- **Archive old data automatically,** so main tables stay small and fast.
- **Add service discovery** only when there are many services to find each other.
- **Give each job type its own pool,** so one slow job type cannot block the rest.
- **Use materialized views for heavy reports,** so dashboards do not rerun huge queries on every open.

## Fast: after secure and backups

- **Add Redis caching** for data that is read often and changes rarely. Why: the fastest database query is the one you do not run. Cache with a clear expiry, and know how stale data is allowed to be.
- **Debounce the search box.** Why: sending a request on every key press wastes server work and makes results flicker. Wait a short moment after typing stops.
- **Lazy load images.** Why: load images when they come on screen, not all at once. First screen appears faster and data cost drops.
- **Convert photos to WebP.** Why: much smaller files at similar quality. Smaller images mean faster screens, especially on slow networks.
- **Paginate API results.** Why: never send the whole list at once. A list of 20 in testing becomes 20,000 in production. Load in pages as the user scrolls.
- **Fix N+1 queries.** Why: one screen making hundreds of small database calls is slow and expensive. Fetch related data together in a few queries.
- **Enable Brotli compression.** Why: compressed responses travel faster and cost less data for users.
- **Put the app on a CDN.** Why: static files served near the user load faster than files served from one far away server.
- **Add database indexes on columns searched often.** Why: without an index, the database reads the whole table to find one row. With one, it jumps straight there. Check slow queries before adding indexes blindly.
- **Split code by page** (web apps). Why: users should download only the part they opened first, not the whole app.
- **Add connection pooling for the database.** Why: opening a new database connection per request is slow and can exhaust the database under load.
- **Add browser caching** (web) or local caching (mobile). Why: data and files already on the device should not be downloaded again every visit. Set clear expiry rules.
- **Run API calls in parallel** when they do not depend on each other. Why: three calls one after another take three times as long as three calls together.
- **Add virtual scrolling to long lists.** Why: building thousands of list items at once makes scrolling jank and memory spike. Build only what is on screen. In Flutter, use builder based lists.
- **Prevent duplicate API requests** for the same data at the same time. Why: double taps and rebuilt screens often fire the same request twice. Reuse the in flight request instead.

## Scalable: only when users actually grow

Scaling work costs money and adds complexity. Add it when measurements show the need, not before. A correct small app beats a complicated empty one.

- **Move heavy work to a job queue.** Why: sending emails, processing images, and generating reports should not block the user's request. Queue them and answer fast.
- **Keep servers stateless.** Why: if any server can handle any request, you can add servers freely. Session data belongs in a shared store, not in one server's memory.
- **Implement horizontal scaling and load balancing.** Why: more servers sharing work survive traffic and single server failures better than one bigger server.
- **Implement circuit breakers.** Why: when a service you depend on is failing, stop calling it for a while instead of piling up slow failures. Fail fast and recover gracefully.
- **Use idempotency keys** for every action that must happen once. See the payment section above. This is also a scaling tool, because retries are normal in distributed systems.
- **Retry with exponential backoff.** Why: retrying instantly and repeatedly can knock over a struggling service. Wait longer after each failed try, with some randomness.
- **Store files in object storage.** Why: app servers should not hold user files. Object storage is cheaper, safer, and scales without effort. Same rule as the upload section.
- **Add autoscaling** when traffic has real peaks. Why: pay for capacity during the rush, not all night.
- **Add database read replicas** when reads overwhelm the main database. Why: most apps read far more than they write.
- **Partition the big tables** when one table grows so large that queries and maintenance suffer.
- **Add backpressure.** Why: when work arrives faster than the system can handle, slow down new work in a controlled way instead of falling over completely.

## Looks good and premium UI

Polish is not decoration. These items decide whether users trust the app and stay.

- **Add skeleton loaders** while data loads. Why: a screen shaped placeholder feels faster and calmer than a blank screen or a lone spinner.
- **Add optimistic UI** for safe actions like likes and toggles. Why: show the result at once, then fix it if the server says no. The app feels instant. Do not use this for payments or anything where a false success harms the user.
- **Prevent layout shifts.** Why: screens that jump while loading cause wrong taps and feel broken. Reserve space for images and loading content.
- **Make layouts responsive** for different screen sizes. Why: users have small phones, big phones, tablets, and split screens. Test on the smallest size you support.
- **Create proper empty states.** Why: "no data yet" should be a clear screen that explains what to do next, not a blank page that looks like a bug.
- **Add smooth page transitions.** Why: small, consistent motion helps users understand where they went. Keep it fast. Slow animation is worse than none.
- **Add dark mode.** Why: many users expect it, and it is kinder at night. Test contrast in both modes, not only the default.
- **Add toast messages** for small confirmations. Why: "Saved" should be visible, brief, and not block the screen.
- **Show clear form errors near the field that is wrong.** Why: "something went wrong" at the top forces hunting. Put the message beside the field, in plain words, and keep the user's typed input.
- **Add an undo button** for actions users may regret, like delete. Why: undo is friendlier than a confirmation dialog for every small action, and it prevents support tickets.
- **Add error states with retry.** Why: a failed screen should explain what happened and offer a try again button. Never leave a dead screen.
- **Add feedback on button clicks.** Why: the user must know the tap worked, especially when the result takes a moment. Disable repeat taps while work is running.
- **Use shared design tokens.** Why: one place for colours, spacing, and text sizes keeps the app consistent and makes changes cheap.
- **Improve colour contrast.** Why: light grey text on white fails real users in sunlight and users with weak vision. Check contrast ratios for body text.
- **Add keyboard navigation** (web and desktop). Why: some users cannot or prefer not to use a mouse or touch. Focus states must be visible.
- **Respect reduced motion settings.** Why: some users get dizzy or sick from animation. Honor the system setting.
- **Keep the scroll position** when the user comes back to a list. Why: losing your place in a long list is one of the most annoying small bugs in apps.
- **Add a Ctrl+K command palette** (web and desktop power users). Why: fast search and actions in one place make a big app feel small.
- **Add an onboarding tour for new users,** short and skippable. Why: first run confusion loses users before they see value. Teach by doing, not by long text.
- **Hide advanced options until they are needed.** Why: most users need the simple path. Advanced settings should exist without crowding the main screen.
- **Autosave and restore drafts.** Why: typed work should survive a crash, a call, or an accidental back press.
- **Break long forms into steps.** Why: one question group at a time feels doable. Show progress, and let users go back without losing answers.
- **Add filters to search.** Why: search without filters fails as soon as data grows.
- **Add deep links to every screen.** Why: notifications, shares, and support messages should open the exact screen, not the home page.
- **Add tooltips to buttons,** especially icon only buttons. Why: an icon nobody understands is a feature nobody uses.
- **Add bulk actions.** Why: selecting many items and acting once saves real time in admin and list heavy apps.
- **Show dates and money by country format.** Why: 01/02/2026 and currency placement mean different things in different places. Format for the user's locale, store values in a neutral format.

## Final check before release

Before calling an app production ready, confirm these with evidence, not memory:

1. Backups run automatically, and one restore has been tested.
2. Error tracking receives a test crash.
3. No secret keys inside the app. No plain passwords anywhere.
4. A second account cannot read the first account's data.
5. Payment retry charges once. Upload of a fake file is rejected.
6. The app behaves on a slow network and with the network off.
7. Long lists scroll smoothly with realistic data volume.
8. A rollback path exists if the release goes bad.
9. The developer knows which checklist items were skipped on purpose, and why.

If any answer is "probably", it is not checked yet. Go and check it.

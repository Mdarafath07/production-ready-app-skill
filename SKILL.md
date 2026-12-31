---
name: production-ready-app
description: Review and improve an app before production release. Use when a developer asks to make an app production ready, secure an app, prepare for launch, fix payments that charge twice, make file uploads safe, speed up an app, or check what is missing before real users arrive. Covers security, reliability, speed, scaling, UI polish, and premium micro-interactions with exact timings, in that order, with boundaries so the agent checks first and changes one item at a time.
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

## Senior developer additions

The sections below are the parts experienced developers check even when nobody asked for them. They are not extra decoration. Each one prevents a real class of failure: an app that cannot be changed safely, a release nobody can undo, a crash nobody can reproduce, a user who cannot read the screen, or a support question nobody can answer.

Apply them with the same order rule. Security and data safety first. Then the ability to see problems. Then speed and polish. Scaling and fancy architecture last, and only when the app size justifies it.

### Architecture: keep the app changeable

What: separate the app into clear layers. Screens show data and take input. State or view model code decides what the screen should show. Service or repository code talks to the API, database, and local storage. Model code defines the shape of data. Business rules live in one place, not copied into five screens.

Why: AI built apps often put network calls, validation, formatting, and navigation inside one huge screen file. It works in a demo. Then one small change breaks three other screens, and nobody can tell where a bug lives.

How to do it:
- One feature folder per feature, for example `features/orders/` with screen, state, and service files inside, or a shared `data/`, `domain/`, `presentation/` split if the project already uses it. Follow the existing structure. Do not restructure a working app just to match a diagram.
- Screens never call the database or HTTP client directly. They call a service or repository.
- The repository returns clean models, not raw JSON maps. Parsing errors happen in one place.
- Keep a single source of truth for each piece of data. If orders live in a store, screens read from the store. Do not keep a second copy in a screen that can drift out of sync.
- Name things by what they do for the user, not by technology. `OrderRepository` ages better than `FirebaseHelper2`.
- Delete dead code. Commented out blocks and unused files confuse the next developer and the next agent.

Verify: pick one feature and trace a tap from screen to API and back. Each step should be in the layer that owns it. Search for direct database or HTTP calls inside screen files. There should be none, or a written reason.

Keywords: clean architecture, feature first folders, repository pattern, separation of concerns, single source of truth, dependency injection, loose coupling.

### State management

What: decide how screen state, app state, and server data are stored and updated, and use one approach consistently. In Flutter that may be Provider, Riverpod, Bloc, or plain setState for a truly local toggle. In React it may be component state, context, or a store library. The library matters less than the discipline.

Why: most "app shows old data" and "screen did not update" bugs are state bugs. Two copies of the same list, a loading flag that never resets, or a rebuild that fires a network call again.

Rules:
- Local state (a checkbox, a tab index) stays in the widget or component.
- Shared state (logged in user, cart, theme) lives in one store that screens read from.
- Server data is cached data. Treat it as a copy that can go stale. Know when it refreshes: on open, on pull to refresh, after a write, or on a timer.
- Every async state has four faces: loading, success with data, success empty, and error with retry. If a screen only handles success, it is not finished.
- Never trigger network calls inside a build or render function. Load data in an init, effect, or state holder, so rebuilds do not refetch.
- After a write succeeds, update or invalidate the cached copy. The user should not need to restart the app to see their own change.
- Guard against use after dispose. A request that finishes after the user left the screen must not crash or update a dead screen.

Verify: rotate the device, switch tabs and come back, kill and reopen the app, and do the main action twice in a row. Data stays correct and no duplicate requests fire.

Keywords: state management, unidirectional data flow, cache invalidation, loading state, empty state, error state, stale data, rebuild.

### Offline behaviour and poor networks

What: decide, screen by screen, what works with no network. At minimum the app opens, shows cached data with a clear "you are offline" note, and does not lose work the user typed.

Why: users ride lifts, enter basements, and run out of data. An app that shows a spinner forever or eats a half written form feels broken, even if the server is fine.

How:
- Cache the last successful response for main read screens, with a timestamp. Show it offline and label it as possibly old.
- Queue safe writes (a note, a draft, a like) and send them when the network returns. For money or booking writes, do not queue silently. Tell the user it did not go through and let them retry, with idempotency protection from the payment section.
- Detect connectivity changes and refresh stale screens when the network comes back, instead of waiting for a restart.
- Set request timeouts and show a human message with a retry button. Never an endless spinner.
- Keep drafts locally. Autosave form input so a crash, call, or dead battery does not erase it.

Verify: airplane mode on, open every main screen, try the main action, turn network back on. Nothing crashes, nothing typed is lost, and queued items send once, not twice.

Keywords: offline first, local cache, sync queue, conflict resolution, connectivity listener, draft autosave, retry with backoff.

### Error handling that helps the user

What: every failure path ends in a clear message, a safe state, and a next step. Errors are caught at the layer that can do something about them, logged with context, and shown in plain words.

Why: "Something went wrong" with no retry and no log entry helps nobody. The user leaves, and the developer cannot reproduce it.

Rules:
- Catch errors where they happen. Convert technical failures into a small set of app errors: network, timeout, unauthorized, validation, server, unknown.
- Show the user what happened and what to do: "No connection. Check your internet and try again." Keep the technical detail in logs, not on screen.
- Never show stack traces, SQL text, or server file paths to users. They leak internals and scare people.
- A failed action must not leave half done state. If saving an order fails after the photo uploaded, either clean up or mark it clearly for retry.
- Log errors with context: screen, action, app version, user role, and a request id if the server gives one. No passwords, tokens, or full payment data in logs, ever.
- Global error handler for uncaught errors, so one bad widget shows a fallback screen instead of killing the app. This is the error boundary rule from the reliable section, applied everywhere.

Verify: force failures on purpose. Wrong password, server error response, timeout, malformed data. Each one shows a calm message and a working retry or back path.

Keywords: error boundary, global error handler, typed errors, fallback UI, retry, request id, correlation id.

### Auth flows done properly

What: sign up, login, logout, password reset, email or phone verification, session expiry, and account deletion. All of them, not only the happy login.

Why: auth is where attackers start and where real users get locked out. Half built auth causes both security holes and support tickets.

Checklist for the agent:
- Login errors use one same text, from the secure section. Rate limit login attempts.
- Tokens stored in secure storage on mobile, HttpOnly secure cookies on web. Never plain local storage for refresh tokens on web if a safer option exists.
- Access tokens short lived, refresh tokens rotated, logout actually invalidates the session on the server where possible.
- Password reset links single use and expiring. After reset, old sessions are signed out.
- Verification (email link, OTP) has expiry, attempt limits, and a resend cooldown. OTP codes are hashed or compared safely on the server, never trusted from the client.
- Session expiry mid use sends the user to login with a clear message and returns them to where they were after login, without losing typed work.
- Account deletion exists if the app holds personal data, and it really deletes or anonymizes data, including files in storage. App stores require this for many apps.
- Social login (Google, Apple) handled with the same session rules. Apple sign in is required on iOS if other social logins are offered.
- Deep links into auth screens (reset link, verify link) open the right screen even when the app was closed.

Verify: reset a password with an old link, reuse a reset link, log in on two devices and log out one, let a session expire while typing. Each case behaves safely.

Keywords: session management, token rotation, OTP, magic link, social login, account deletion, deep link auth.

### Data validation, client and server

What: the same rules checked in the app for fast feedback, and again on the server because the server is the real gate.

Why: client only validation is a suggestion. Anyone can call the API directly with bad data: negative prices, 10 MB of text in a name field, a date in the year 3000.

Rules:
- Define limits for every field: type, required or optional, min and max length, numeric range, allowed values, format (email, phone, date).
- Reject unknown or extra fields on sensitive endpoints instead of silently saving them. This blocks mass assignment attacks, where a user adds `isAdmin: true` to a request.
- Sanitize text that will be shown to other users. Escape HTML on web to prevent stored XSS. In mobile, render user text as text, never as markup.
- Money stored as integer minor units (poisha, cents) or a decimal type, never float. Dates stored in UTC, shown in local time.
- File uploads follow the safe upload section. Validation includes real type and size on the server.

Verify: send bad data straight to the API with a tool like Postman: missing fields, wrong types, huge strings, negative amounts, extra admin fields. The server rejects each one with a clear error.

Keywords: input validation, sanitization, mass assignment, XSS, schema validation, boundary values.

### API design: versioning, pagination, and contracts

What: APIs that can change without breaking old app versions already on user phones.

Why: you cannot force every user to update today. An API change that breaks last month's app version creates a support wave.

Rules:
- Version the API (`/v1/`) or use backward compatible changes only: add fields, do not rename or remove fields old clients read.
- Every list endpoint paginates. Cursor pagination for feeds that change often, page numbers for stable admin lists. Return total count only if it is cheap to compute.
- Consistent response shape: data, error with a code and message, and pagination info. Clients should not guess.
- Consistent status codes: 200 success, 201 created, 400 validation, 401 not logged in, 403 logged in but not allowed, 404 not found, 409 conflict, 429 rate limited, 500 server fault.
- Idempotency keys on once only actions, from the payment section. This applies to orders and bookings too.
- Document the API where the team will find it, and update the doc in the same change as the code.

Verify: run the previous app version against the new API. Main flows still work. Fetch page 2 of every list and confirm no duplicates or gaps.

Keywords: API versioning, backward compatibility, cursor pagination, status codes, API contract, deprecation.

### Caching strategy, with rules

What: caching is a decision per data type, not a switch you flip once. For each cached thing, write down: where it is cached, how long it lives, and what makes it refresh.

Why: stale cache causes "I updated it but the app shows the old price" bugs. No cache causes slow screens and high server bills. The fix is explicit rules.

Guide:
- Static assets and images: CDN plus long cache, with versioned file names so updates are picked up.
- Reference data that rarely changes (categories, settings): cache minutes to hours, refresh in background.
- User data (profile, orders): short cache or fetch fresh on screen open. Invalidate right after a write.
- Never cache private responses in shared caches. Mark them private, or do not cache at all.
- Cache keys include user id and language where the answer differs per user. A shared key serving one user's data to another is a privacy incident.
- Prevent cache stampedes on hot keys, from the reliable section: one rebuild at a time, others wait or serve slightly stale data.

Verify: change data on the server, open the app, and confirm the new value appears within the rule you wrote. Log out and log in as another user. No trace of the first user remains.

Keywords: cache invalidation, TTL, stale while revalidate, private cache, cache key, CDN cache headers.

### Performance budgets

What: numbers the app must stay under, checked before release. Pick budgets that fit the app, then measure against them.

Why: "Feels slow" arguments go nowhere. A budget turns speed into a test that passes or fails.

Example budgets to adapt:
- App opens to first useful screen in under 2 seconds on a mid range phone.
- Main list scrolls at a steady frame rate with 500 items. No visible jank.
- API p95 under 500 ms for main endpoints, watched after release, from the reliable section.
- Images served at display size, WebP where possible, lazy loaded below the fold.
- App download size kept lean. Remove unused assets, fonts, and libraries. Large apps get uninstalled on low storage phones.
- No screen makes the same request twice on open. Duplicate request prevention from the fast section is part of the budget.

How: profile on a real mid range device, not only an emulator or flagship. Test on slow network throttling. Fix the biggest cost first: usually images, then list rendering, then chatty APIs.

Keywords: performance budget, frame rate, jank, cold start, app size, image optimization, profiling.

### Testing that earns its keep

What: automated tests for the flows that must never break, plus a short manual test script for release day.

Why: untested changes break login and payment quietly. Tests are how a small team moves fast without fear.

Layers, in order of value:
- Unit tests for pure logic: price calculation, validation, date handling, state transitions. Fast and cheap.
- Widget or component tests for key screens: empty state, error state, form validation messages.
- Integration tests for main journeys: sign up, login, create, pay in test mode, upload, logout.
- Contract checks between app and API, so a renamed field fails in testing, not in production.
- Test bad cases on purpose: offline, timeout, wrong password, fake upload, double tap pay. The workflow step 4 list is the minimum.

Rules: tests run in CI on every push. A failing test blocks merge. Flaky tests get fixed or removed, never ignored forever. Test data is fake data. Never test against production user data.

Keywords: unit test, widget test, integration test, end to end test, test coverage, regression test, mock, fake data.

### CI/CD and release process

What: every change is built, tested, and released the same way, by a pipeline, not by memory.

Why: manual releases forget steps: wrong version number, debug build shipped, signing key on one laptop. A pipeline makes releases boring, which is the goal.

Minimum pipeline:
- On push: install dependencies, run lint or analyzer, run tests, build.
- Version number and build number bumped by rule, not by hand waving. Semantic versioning for the app, monotonic build numbers for stores.
- Signing keys and store credentials in CI secrets, never in the repo. Rotate them if exposed.
- Staging build goes to testers first (internal track, TestFlight, or a staging site). Production release is a deliberate step after staging passes.
- Release notes written for users in plain words, and an internal changelog for the team.
- Rollback plan known before release: previous version ready, feature flags for risky parts, database changes backward compatible so old code can run on new schema.

Verify: a new team member can ship a test build by following the written steps, without asking where keys live.

Keywords: CI/CD, pipeline, semantic versioning, code signing, staged rollout, release notes, changelog.

### Store release checklist

What: the app store rules that reject builds at the worst moment.

Check before submitting:
- Privacy policy URL live, and data safety or privacy labels matching what the app really collects.
- Account deletion path inside the app if accounts exist.
- Permissions asked only when needed, each with a clear reason. No permission grab on first launch.
- Test account credentials provided for reviewers if login is required, with demo data that works.
- Screenshots and description match the current app. No placeholder text, no lorem ipsum, no broken links.
- Payments follow store rules. Digital goods use store billing where required. Do not steer users around it in the app.
- Crash free on a fresh install, first launch, and upgrade from the previous version. Test the upgrade path with real old data.
- Target API level and SDK requirements current for the store.

Keywords: app store review, privacy labels, data safety, permissions, staged rollout, phased release.

### Analytics and crash reporting, with privacy

What: know how the app is used and where it crashes, without collecting data you do not need.

Why: without analytics, product decisions are guesses. Without crash reports, the reliable section error tracking has nothing to work with. With careless analytics, you create a privacy and legal problem.

Rules:
- Track a small set of events that answer real questions: sign up completed, main action done, payment success, payment failure reason. Not every tap.
- No personal data in event names or properties. No emails, names, or free text typed by users.
- Crash reports include app version, device, OS, and the screen or action. Strip tokens and personal data before sending.
- Respect consent and platform rules. Offer opt out where required, and honor it in code, not only in settings text.
- Watch dashboards after each release: crash free rate, p95 latency, payment failure rate. A spike means rollback or flag off, fast.

Keywords: analytics events, funnel, crash free rate, retention, consent, data minimization.

### Accessibility

What: the app works for users with low vision, motor difficulties, and screen readers, and for everyone in bright sunlight with one hand free.

Why: accessibility is not charity work. It is reach, store quality signals, and often a legal requirement. It also makes the app better for all users.

Checklist:
- Touch targets at least about 44 to 48 pixels. Small targets cause wrong taps for everyone.
- Contrast ratios pass for body text in light and dark mode, from the looks good section.
- Every icon button has a label a screen reader can speak. Images that carry meaning have descriptions. Decorative images are marked decorative.
- Text scales with system font size without breaking layout. Test at the largest size.
- Focus order makes sense for keyboard and switch users. Focus is visible.
- Colour is never the only signal. Error fields also have text. Success also has an icon or words.
- Reduced motion respected, from the looks good section.

Verify: turn on the screen reader and complete the main flow. Increase system font size and open every main screen.

Keywords: accessibility, a11y, screen reader, semantics label, touch target, contrast ratio, dynamic type.

### Internationalization and localization

What: the app can speak more than one language and format dates, numbers, and money per country, from the looks good section.

Why: adding a second language later is painful if text is scattered through code. A little structure early saves a rewrite.

Rules:
- No hard coded user facing strings in screens. Text lives in language files with keys.
- Dates and times stored in UTC, shown in the user timezone and format. Money stored as amount plus currency, shown per locale.
- Plural rules handled by the localization system, not by adding an "s".
- Layouts survive longer words. German and Bangla text can be much longer than English. Test with a long language or pseudo localization.
- Right to left languages considered if the audience needs them. Icons that imply direction flip where appropriate.
- Phone numbers stored in international format with country code.

Keywords: i18n, l10n, locale, timezone, currency format, pluralization, RTL.

### Security headers and transport, the details

What: the web and API response headers that close common holes. Mobile apps benefit through the API and any web views they open.

Set and verify:
- HTTPS everywhere with HSTS on web, so browsers refuse plain HTTP after first visit.
- CSP limiting script sources, from the secure section. Start in report only mode if unsure, then enforce.
- X-Content-Type-Options nosniff, so browsers do not guess file types. This supports the safe upload rules.
- Frame protection (X-Frame-Options or CSP frame ancestors) so your pages cannot be framed for clickjacking.
- Referrer policy that does not leak private URLs to other sites.
- CORS allowlist with exact origins. Never reflect any origin with credentials allowed.
- Cookies HttpOnly, Secure, SameSite, from the secure section.
- Certificate pinning in mobile apps only with a rotation plan. Pinning without a plan locks users out when the certificate changes.

Verify: scan the site or API with a header checker and read the report. Fix findings one at a time and retest login and payment after header changes.

Keywords: HSTS, CSP, CORS, clickjacking, security headers, TLS, certificate pinning.

### Logging and privacy

What: logs that help debugging at 2 AM and never become a data leak.

Rules:
- Structured logs with time, level, service, request id, user id (internal id, not email), action, and result.
- Never log passwords, tokens, OTP codes, full card numbers, or private message content.
- Log levels used honestly. Errors are things that need attention. Debug logs off or sampled in production.
- Retention set on purpose. Logs kept forever cost money and hold personal data longer than needed.
- Access to production logs limited to people who need it, with audit of who looked.
- Error tracking and analytics follow the same rule: context yes, secrets never.

Keywords: structured logging, log retention, PII, redaction, audit log, request id.

### Feature flags and safe launches

What: new or risky features ship behind a flag that can be turned off without a release, from the reliable section. Here is how to run them well.

Rules:
- Flag per risky feature, with an owner and a removal date. Old flags are deleted after launch. A flag nobody owns is a bug waiting.
- Default state is the safe state. If the flag service is unreachable, the app behaves like the old version.
- Roll out in steps: team, small percent of users, then everyone. Watch crash and error rates at each step.
- Kill switch tested before launch. Turning it off must actually restore old behaviour, including data written by the new feature.
- Server side flags for anything security or money related. Client only flags can be tampered with.

Keywords: feature flag, gradual rollout, kill switch, A/B test, remote config.

### Rollback and incident readiness

What: when a release goes bad, the team can return to the last good state quickly and calmly.

Prepare before you need it:
- Previous app and server versions kept deployable. Database migrations backward compatible, or paired with a tested restore.
- Backups tested by restoring, from the reliable section. Know how long a restore takes. That number is your real recovery time.
- A short incident runbook: who decides, how users are informed, where status is posted, how rollback is triggered.
- Alerts that reach a human, from the reliable section, with thresholds that mean something. Alert fatigue makes people ignore real incidents.
- After an incident, write what happened, what fixed it, and one change that prevents the same class of failure. Blame the system, not the person.

Keywords: rollback, incident response, runbook, RTO, RPO, postmortem, status page.

### Code quality and documentation

What: the next developer, often future you or an agent, can read the code and understand intent without guessing.

Rules:
- Linter and formatter run in CI. Style arguments end. The tool decides.
- Names say intent. Comments explain why, not what the code already says. A comment that repeats the code will rot.
- README for the project: what it is, how to run it, how to test it, where config lives, how to release. Setup steps tested on a clean machine or clean checkout.
- Environment variables documented with example values in an example env file. Real secrets never committed.
- Architecture decisions that were expensive to make get a short note: context, decision, consequence. One paragraph each is enough.
- TODO comments carry an owner or an issue reference. Orphan TODOs are deleted or turned into issues.
- Dependencies reviewed before adding: maintained, licensed suitably, size acceptable. Every dependency is code you ship and must update, from the secure section.

Keywords: lint, formatter, static analysis, README, ADR, env example, technical debt.

### Notifications, done with respect

What: push notifications, email, and SMS that users actually want, delivered reliably.

Rules:
- Ask permission at a moment of value, not on first launch. Explain what the user gains.
- Every notification deep links to the exact screen, from the looks good section.
- Transactional messages (receipt, reset, security alert) separate from marketing. Marketing has opt out, honoured immediately.
- Delivery through a queue with retries and a dead letter queue, from the reliable section. A failed receipt email is retried, not lost.
- Respect quiet hours and rate limits per user. Ten pushes a day gets the app uninstalled or muted.
- Tokens refreshed and cleaned. Dead device tokens removed so sends do not fail silently.

Keywords: push notification, FCM, APNs, deep link, opt in, transactional email, delivery queue.

### Search, lists, and data heavy screens

What: screens that stay fast and correct when data grows from demo size to real size.

Rules:
- Pagination everywhere, from the fast section, with stable ordering. Sort by a field that does not change under the user, or use cursor pagination.
- Search debounced, with filters, from the looks good section. Search runs on the server for large data, with indexes on searched columns.
- Empty, loading, and error states for every list. Pull to refresh where users expect it.
- Images thumbnailed for lists, full size only on detail screens. Lazy load, WebP, fixed aspect boxes to prevent layout shift.
- Bulk actions confirm destructive operations and report partial failures honestly: "8 deleted, 2 failed" beats a false "Done".

Keywords: pagination, cursor, indexing, debounce, thumbnail, pull to refresh.

### Payments beyond idempotency

What: the rest of money handling, for apps that take payments.

Rules:
- Amounts calculated on the server from server data. Never trust a total sent by the client.
- Webhook signatures verified, from the secure section. Webhook handlers idempotent too, because gateways retry webhooks.
- Payment states explicit: pending, paid, failed, refunded, disputed. The app shows the state from the server, not from local hope.
- Refunds and cancellations follow the same audit log rule. Who refunded, when, why.
- Test mode end to end before live keys: success, failure, timeout, webhook retry, refund.
- Receipts and invoices generated from stored records, so they can be resent months later.
- Store billing rules followed for digital goods, from the store checklist.

Keywords: payment state machine, webhook idempotency, refund, dispute, reconciliation, test mode.


### Premium micro-interactions: name it, number it, time it

What: small motion and touch feedback that makes an app feel carefully made instead of generated. This builds on the skeleton, transition, optimistic UI, and button feedback rules in the Looks good section. It does not replace them, and it never comes before security, backups, and error tracking.

The core trick: do not tell an agent to "make it premium". That word gives the agent nothing to build. Name the interaction, give a number, and say when it should happen. For example, name the pattern, then give the duration, scale, or hold time, then give the trigger. Add one pattern at a time, test it on a real device, and keep it only if it still feels good at normal speed.

Rules for every pattern below:
- Motion must be interruptible. If the user taps, scrolls, or goes back mid animation, the app responds at once. Never lock the screen for decoration.
- Respect reduced motion and haptics settings. With reduced motion on, use a short fade or no movement. With haptics off, stay silent.
- Keep it smooth on a mid range phone. Animate transform and opacity where possible, not layout size on every frame. Test with a long list and slow network, not only on a flagship.
- Feedback must tell the truth. A success animation runs only after the server confirms, for anything involving money, orders, or saved data. Optimistic motion is only for safe, reversible actions.
- Every gesture needs a plain alternative. Hold, swipe, and tilt cannot be the only way to do an important action. Screen reader and switch users need a normal button path.

The ten patterns:

1. **Skeleton handoff.** Show skeleton placeholders in the exact shape and size of the real cards, then crossfade to real content in about 200ms when data arrives. Why: the screen keeps its shape, so nothing jumps and the wait feels shorter. How: build the skeleton from the same layout as the card, reserve image boxes at final aspect ratio, and crossfade opacity only. Do not show a skeleton for data that arrives instantly, and do not leave one spinning forever. After a timeout, show the error state with retry. Verify: throttle the network, open the screen, and confirm no layout shift when content lands.

2. **Tab pill glide.** One selected pill or underline slides between tabs on a spring, about 300ms, instead of jumping. Why: the eye follows where selection went, so navigation feels connected. How: animate the indicator position and width together, let a fast second tap retarget the spring from its current place, and keep the tab labels readable during the move. Verify: tap tabs quickly in a row. The pill follows without lag, flicker, or blocking the tap.

3. **Liquid heart.** When a user likes something, the heart fills from the bottom like liquid, then gives one soft bounce. Why: a like is a small emotional action, and a plain colour swap feels dead. How: clip the fill inside the heart shape, animate fill height up, then one small scale bounce. Unliking should reverse calmly, not bounce. Keep the tap target at least 44 to 48 pixels even if the icon is small. Verify: like and unlike repeatedly. State, count, and icon always agree, and a failed server call rolls the heart back with a quiet message.

4. **Shared element transition.** The photo or card the user taps morphs into the large photo or header on the next screen. Why: the user sees it is the same item, so they never feel lost between screens. How: use the platform shared element or hero transition with one stable tag per item, keep the same image crop logic on both screens, and fade the rest of the new screen in around it. If the detail image fails to load, keep the thumbnail visible instead of a blank box. Verify: open and close the detail screen several times, including with slow network. No jump, no stretched image, back gesture still works.

5. **Velocity tilt.** A photo or card tilts slightly with the speed of the finger dragging it, then springs back when released. Why: the surface feels physical, like it has weight. How: map drag velocity to a small rotation, clamp it to a few degrees so text stays readable, and spring back with no overshoot wobble that lasts. Do not use tilt on screens where precise reading matters, like forms or payment details. Verify: drag fast and slow. Fast drag tilts a little more, release always settles flat, and taps still register.

6. **Haptic detents.** In a picker, slider, or size selector, the value snaps to each step with one light haptic tick per step. Why: the finger feels the steps, so choosing a size or quantity is accurate without staring at the screen. How: fire one light tick only when the snapped value actually changes, never on every frame, and stop at the ends with a slightly firmer tick or none. Respect the system haptics setting. Verify: slide slowly and fast. Ticks match value changes one to one, with no buzzing stream.

7. **Number roll.** When a price, total, or count changes, only the digits that changed roll to their new value. Unchanged digits stay still. Why: the user sees exactly what changed, which builds trust on money screens. How: split the formatted number into characters, animate changed digits vertically, keep currency symbol, commas, and decimal point fixed, and keep the final value readable for screen readers as one number. If the value changes many times per second, skip the roll and show the number plainly. Verify: change quantity in a cart. Only changed digits move, the total is correct, and rapid taps never show a wrong intermediate total as final.

8. **Stack recede.** When a bag, cart, or menu opens as a sheet, the screen behind scales down to about 0.92 and dims. Closing the sheet restores it. Why: the user understands the sheet sits on top of their place, and closing returns them to it. How: animate scale and dim together with the sheet, keep the behind screen non interactive while the sheet is open, and restore scroll position exactly on close. On small screens, make sure the scaled screen does not reveal ugly empty edges. Verify: open and close the sheet from a scrolled list. Position, selection, and typed input survive.

9. **Hold to confirm.** For a serious action like Pay, the user presses and holds for about 1 second, with visible progress filling the button. Letting go early cancels. Why: it prevents accidental money actions better than a plain tap, without a clumsy dialog. How: show progress during the hold, cancel cleanly on release, and only then start the payment, still with the idempotency key from the payment section. Hold to confirm is not a security feature and never replaces server checks. Provide an accessible alternative, for example a confirm dialog with a normal button, for users who cannot hold. Verify: release at half hold and confirm nothing was charged. Complete the hold and confirm exactly one charge, even with a network retry.

10. **Button to progress.** The action button becomes its own loader while work runs, then draws a checkmark on success, or shows a clear error state on failure. Why: feedback stays where the finger already is, so the user never hunts for a spinner. How: keep the button width stable so layout does not jump, disable repeat taps while running, and draw the checkmark only after real confirmation for money or saved data. On failure, return the button to its label with a plain error message near it and a retry path. Verify: run success, failure, and timeout cases. The button never shows success for work that did not finish.

How to ask an agent for these: one line per pattern, with name, number, and trigger. Say the pattern name, the duration or scale, and the moment it runs. Then ask for one pattern, test it on device, and only then ask for the next. Asking for all ten at once usually produces ten half broken animations.

Verify the set: reduced motion on, haptics off, screen reader main flow, mid range device, slow network, rapid repeated taps. Premium that breaks any of these is not premium.

Keywords: micro-interactions, skeleton crossfade, spring animation, shared element transition, hero transition, haptic feedback, hold to confirm, number roll, sheet presentation, motion design.

### Final check, extended

Add these to the release check at the end of this skill:

10. Main flows tested offline and on slow network. Typed work survives.
11. Previous app version works against the new API.
12. CI pipeline green: lint, tests, build. Version and build numbers correct.
13. Staging tested by a human, not only by automation. Rollback path named.
14. Crash reporting receives a test crash from the release build, with correct version.
15. Accessibility pass done: screen reader main flow, largest font size, contrast.
16. Store listing, privacy labels, and permissions match reality. Reviewer test account works.
17. Logs and analytics checked for secrets and personal data. None present.
18. Feature flags for risky parts tested in both states. Kill switch works.
19. README setup steps followed once from a clean checkout. They worked.
20. The developer can explain, in simple words, what changed in this release and how to undo it.

If an item does not fit the app, mark it not needed yet with a reason. That is a decision. Skipping it silently is an accident.

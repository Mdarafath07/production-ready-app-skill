---
name: production-ready-app
description: Review and improve an app before production release. Use when a developer asks to make an app production ready, secure an app, prepare for launch, fix payments that charge twice, make file uploads safe, speed up an app, or check what is missing before real users arrive. Covers security, reliability, speed, scaling, UI polish, designer methods (design system, 8 point grid, type scale, 60-30-10 colour, Three.js hero, GSAP ScrollTrigger), premium micro-interactions with exact timings, and liquid glass and physical motion patterns (glass pill, progressive blur, search morph, momentum, rubber banding, specular tracking, origin aware menu, toggle squash, island morph), in that order, with boundaries so the agent checks first and changes one item at a time.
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


### Designer methods: stop asking for premium, give the system

What: seven design methods that stop an AI built website or app from looking like every other AI built site, usually a purple gradient, random spacing, one font size everywhere, and decoration with no system behind it. The fix is not the word premium. The fix is a small set of locked decisions made before screens are built, then followed on every screen.

When to use this section: at the start of a new website, landing page, portfolio, dashboard, or app redesign, and again when a finished UI looks generic, crowded, or inconsistent. Do not use it to repaint a working product before security, backups, and error tracking. Design polish still comes after those, in the order this skill sets.

Anti-generic-AI check: the default AI look is a purple gradient, glass cards everywhere, random spacing, and one font size doing every job. If the first draft could belong to any product, it is not designed yet. Before and after example: a travel site called raasta started as that generic purple template, then became designed once the system was locked, three colours in 60-30-10 proportions, spacing on the 8 point grid, a real type scale, a Three.js hero with purpose, scroll moving from night to day, and buttons that answer. Judge your draft the same way: name the locked system, or admit it is still the template. Note that violet used deliberately as the 30 percent support colour in Method 4 is a choice with a job, which is different from an unexamined purple gradient covering everything.

How the agent must work with these methods:

1. Lock the system first, in writing, before building screens. Colours, fonts, spacing, type sizes, radius, and shadow go into named tokens in one place. No screen invents its own values.
2. Build one real screen with the tokens. Check it on a small phone and a desktop width. Fix the tokens, not the screen, when something feels off everywhere.
3. Only then build the remaining screens from the same tokens. A new value is allowed only when the system truly lacks one, and then it is added to the system with a name, not pasted into one screen.
4. Add motion last, one pattern at a time, using the micro-interactions section below. Motion on top of a broken layout only makes the breakage move.

#### Method 1: Design system, lock colours, fonts, and spacing first

Prompt template to give the agent, adapted from a verified on-screen example: "Lock 3 colours, 2 fonts and 1 spacing scale. Use only these." Name the three colour swatches by role, for example Ink for text, Accent for action, and Surface for cards and background, then add the support roles below only where the product needs them. The locked spacing scale in that example was 8, 16, 24, 32, 48. Treat those as the default steps, and add a step only through the system, never inside one screen.

What it means: before any screen, decide the full visual vocabulary and write it as tokens, for example CSS variables, a Tailwind theme, a Flutter ThemeData with extensions, or a tokens file the whole project imports.

Lock these groups, with names by role, not by look:

- Colour roles: `bg`, `surface`, `surface-raised`, `text`, `text-muted`, `border`, `accent`, `accent-text` (text that sits on accent), `success`, `warning`, `danger`. Role names survive a rebrand. Names like `purple-500` scattered in screens do not.
- Font roles: `font-display` for headlines, `font-body` for reading text, and `font-mono` only if numbers, code, or data need it. Two families is enough for almost every product. A third family needs a written reason.
- Spacing scale: see Method 2. Radius scale: for example `radius-sm 8`, `radius-md 12`, `radius-lg 16`, `radius-full 999`. Pick one corner personality and keep it. Mixing sharp cards, pill buttons, and huge rounded modals on one screen reads as generated.
- Shadow or elevation: at most three levels, for example resting card, raised card or dropdown, modal. On dark themes, prefer a lighter surface and a border over heavy shadow.
- Icon style: one icon set, one stroke weight, one size grid, for example 20 or 24. Do not mix filled, outline, and emoji icons in one interface.

Steps for the agent:

1. Ask what the product is, who uses it, and what feeling fits: calm bank, playful learning app, serious developer tool. Derive the palette and fonts from that answer, not from a default purple gradient.
2. Write the tokens file first and show it. Include a light and a dark value for every colour role if dark mode is supported.
3. Check every text and background pair for contrast before building. Body text needs at least 4.5 to 1. Large headlines need at least 3 to 1. Fix the token, not each screen.
4. Build components from tokens only: button, input, card, badge, modal, toast. If a component needs a value that is not a token, stop and add the token properly.

Do not: hardcode hex colours inside screens, load five Google Fonts because each section wanted one, or copy a palette from a screenshot without checking contrast. Do not use a purple to blue gradient as the brand unless the brand truly is that. It is the most recognised sign of an untouched AI template.

Verify: search the codebase for raw hex values and raw pixel spacing outside the tokens file. The count should be near zero, and every exception should have a comment saying why. Change the accent token once and confirm the whole app follows.

#### Method 2: Eight point grid, every spacing a multiple of 8

Prompt template: "Put every gap on an 8px grid: 8, 16, 24, 32, 48." Use those five steps for normal gaps, padding, and section rhythm. The 4 and 12 steps below are tight-place exceptions for icon to label and similar micro gaps, not a licence to invent 13, 17, or 22.

What it means: all spacing, padding, margins, gaps, and component heights come from one scale built on 8: 4, 8, 12, 16, 24, 32, 40, 48, 64, 80, 96. The 4 and 12 steps exist for tight places like icon to label gaps. Everything else steps by 8 or more.

Give the steps names so screens stop guessing: `space-1 4`, `space-2 8`, `space-3 12`, `space-4 16`, `space-6 24`, `space-8 32`, `space-12 48`, `space-16 64`, `space-24 96`.

Practical defaults that work on most products:

- Screen edge padding: 16 on phones, 24 on tablets, 32 or more on desktop, with a max content width so lines do not stretch forever. Reading content usually caps near 640 to 720. Dashboards and marketing pages cap wider, near 1120 to 1280.
- Inside a card: 16 padding for compact cards, 24 for roomy cards. Gap between stacked cards: 12 or 16. Gap between page sections: 48 to 96, bigger than any gap inside a section, so grouping is visible without lines everywhere.
- Button height: 40 compact, 48 default, 56 large or primary mobile action. Touch targets stay at least 44 to 48 tall even when the visible button is smaller.
- Icon to label gap: 8. Label to input gap: 8. Input to helper or error text gap: 4 or 8, used the same way in every form.

Why it works: related things sit close, unrelated things sit far, and the eye reads the grouping before it reads the words. Random values like 13, 17, and 22 destroy that signal quietly.

Do not: nudge one element by 3 pixels to make a screenshot look right. If alignment is wrong, the layout or the token is wrong. Do not use spacing to push content into place where a proper layout, flex, grid, or alignment, belongs.

Verify: turn on layout guides or inspect three screens. Every gap should be a named step. Squint at the page from far away. Groups should still read as groups.

#### Method 3: Type scale, big headline, calm body, clear labels

Prompt template from the verified example: "Use 3 text sizes: 124px headline, 30px body, 26px label." Those exact numbers suit a large desktop hero, not a phone screen. Keep the ratio and the three clear jobs, then scale down responsively: headline largest by far, body calm and readable, label smaller and quiet. On mobile that usually lands near the scale below. Never ship 124px, 30px, and 26px literally on a small screen, and never flatten them until headline, body, and label look the same.

What it means: text sizes come from a fixed scale with clear jobs, instead of every heading being a slightly different size. A scale that works for most web and app products:

- Display or hero headline: 40 to 56 on desktop, 32 to 40 on phones, line height 1.05 to 1.15, weight 700 or 800, letter spacing slightly tight, for example -0.02em.
- Page title, H1: 28 to 32, line height 1.2, weight 700.
- Section title, H2: 22 to 24, line height 1.25, weight 600 or 700.
- Card or block title, H3: 17 to 18, line height 1.35, weight 600.
- Body: 16, line height 1.5 to 1.65, weight 400. Never set long reading text below 15 on phones. Small body, where space is tight: 14, line height 1.5.
- Label and caption: 12 to 13, line height 1.4, weight 500 or 600. Uppercase labels get letter spacing near 0.04em to 0.08em and are used sparingly, for eyebrows and table headers, not whole paragraphs.
- Button text: 15 or 16, weight 600. Money and data numbers: tabular figures if the font supports them, so columns and totals do not wobble when digits change.

Rules that make it feel designed:

1. One headline per screen or section. If everything is bold and large, nothing is the headline.
2. Hierarchy comes from size, weight, and colour together. A muted 14 label above a 28 title reads clearly. Three bold lines in a row do not.
3. Keep line length readable: about 45 to 75 characters for paragraphs. Full width text on a wide monitor is a layout bug, not a style.
4. Left align body text in left to right languages. Centre only short hero lines, empty states, and single messages. Never centre long paragraphs or form labels.
5. Use real text, never text baked into images. Baked text breaks zoom, translation, search, and screen readers.

Do not: use light grey 12 pixel text for important information, italic for long passages, or more than two font weights per family without a reason. Do not shrink text to fit a crowded screen. Cut content or fix the layout.

Verify: zoom the browser or set the phone font to its largest size. Layout survives, nothing clips, headlines wrap cleanly. Read the screen in greyscale. Hierarchy should still be obvious from size and weight alone.

#### Method 4: 60-30-10 rule, three colours in the right amounts

Prompt template from the verified example: "Colour it 60-30-10: dusk sky, deep violet, orange button." Read it as proportions with jobs: 60 percent base, here the dusk sky background; 30 percent support, here deep violet surfaces and regions; 10 percent button and accent, here orange reserved for the primary action. Copy the structure, not the palette. Choose base, support, and accent from the product, then hold the proportions.

What it means: divide the visible colour of a screen roughly into 60 percent neutral base, 30 percent supporting colour, and 10 percent accent. It is a proportion guide for the eye, not a pixel counting exercise.

- 60, the base: background and large surfaces. Usually a quiet neutral, off white, warm grey, deep charcoal, or a very desaturated brand tint. This is what makes the product feel calm.
- 30, the support: cards, sidebars, headers, secondary buttons, borders, muted text areas. A related neutral or a soft version of the brand colour. It separates regions without shouting.
- 10, the accent: the one colour that means act here. Primary buttons, active tab, links, selected state, key numbers, small highlights. Because it is rare, the eye trusts it.

Steps for the agent:

1. Pick the accent from the brand or product feeling, then build the neutrals to sit well with it, warm neutrals with warm accents, cool neutrals with cool accents.
2. Assign each colour role from Method 1 to one of the three bands. If a colour does not fit a band, it probably does not belong on the screen.
3. Reserve success, warning, and danger colours for meaning only. A red button that is not destructive teaches users to ignore red.
4. Check the screen at a glance. If five elements compete in accent colour, demote four of them to support or neutral. One primary action per view is the usual answer.

Do not: give every card its own bright colour, use accent for body text, or put accent text on an accent tint without checking contrast. Do not add a second accent because a section felt boring. Fix spacing and type first, Methods 2 and 3.

Verify: screenshot the main screens and blur them or shrink them small. One colour should clearly dominate, one should support, and small pops of accent should mark the actions. If the thumbnail looks like confetti, the proportions are wrong.

#### Method 5: Three.js hero, real 3D that earns its place

Prompt template: "Make a Three.js hero: 3D glass cards that follow my cursor." Glass cards are one subject, not a requirement. Whatever the subject, cursor following means a small eased tilt or parallax of a few degrees, with the poster fallback, pause off screen, mobile calm version, and reduced motion still described below.

What it means: a hero section with a real 3D scene, for example product cards, a device, or abstract shapes rendered with Three.js or an equivalent, that respond gently to the cursor or device tilt. Done well, it signals craft in the first second. Done badly, it is a slow, battery hungry decoration that hides the headline.

Use it only when all of these are true: the page is a marketing, portfolio, or product landing page; the 3D subject is the product or clearly supports the story; and the team can afford the performance work below. Do not put a 3D hero inside a banking flow, a form, a dashboard people use all day, or an app where users came to finish a task.

Build rules:

1. The headline, subtext, and primary action render as normal HTML above or beside the canvas, readable before the 3D loads and if it never loads. The canvas is decoration or product display, never the only place information lives.
2. Ship a static poster image or CSS fallback first, then enhance to 3D after load. If WebGL is unavailable, blocked, or too slow, the poster stays and nothing looks broken.
3. Keep the scene small: few objects, reused geometry and materials, compressed textures, no giant model files. A hero that downloads several megabytes before the headline is readable has failed, however pretty it spins.
4. Cursor response stays subtle: small rotation or parallax, eased, clamped to a few degrees. The scene must never chase the cursor wildly, block clicks, or steal scroll. Set pointer events so text and buttons stay clickable.
5. Pause rendering when the hero is off screen or the tab is hidden. Cap pixel ratio, for example at 2, and lower it on weak devices. Watch frame rate on a mid range phone, not only a desktop GPU.
6. Mobile gets a calmer version or the poster. Touch drag on the hero must not fight page scroll. If the user cannot scroll past the hero comfortably, the hero is wrong.
7. Respect reduced motion: no auto rotation, no cursor following, show the still composition. Provide the same message in text for screen readers, and mark the canvas as decorative when it carries no unique information.

Do not: autoplay sound, trap the user in a full screen canvas with no visible way down, or use 3D to hide weak copy. If removing the 3D makes the page say nothing, fix the words first.

Verify: load on a throttled connection and a mid range phone. Headline and action are usable fast, scrolling is smooth, battery and heat stay normal for a minute of viewing, reduced motion shows a still hero, and disabling WebGL still leaves a good looking page.

#### Method 6: GSAP ScrollTrigger, scroll tells the story

Prompt template: "With GSAP ScrollTrigger, scroll moves me from night to day." Build it as named states on one scrubbed timeline, for example night, then morning, then journey, where background, light, and content change together as scroll progresses. Each state must still read as complete content on its own, and reduced motion or no JavaScript must show the content without the journey.

What it means: scroll driven animation, commonly with GSAP and its ScrollTrigger plugin, where sections reveal, pin, or transform as the user scrolls. The classic example is a scene that changes as you scroll, night turning to morning, a product rotating through its features, or steps building one by one. The scroll position becomes the timeline.

Use it on marketing pages, product stories, portfolios, and onboarding style explainers. Do not use scroll hijacking inside task flows, settings, checkout, or long reading pages where users need find in page, anchors, and predictable position.

Build rules:

1. Content first, animation second. Every section must be readable and complete with JavaScript off, animation libraries blocked, or reduced motion on. Animation reveals content, it never gates it.
2. Animate transform and opacity. Avoid animating width, height, top, and left on scroll, which forces layout work and causes jank. Use scrub only where the motion truly should follow scroll position, and keep scrub smoothing gentle.
3. Pin sparingly. One pinned storytelling section per page is usually enough. While pinned, show progress or a clear sense of how much remains, and make sure the user can always scroll through and out. A pin that feels stuck is a bug users report as a broken page.
4. Trigger points must survive real content: different screen heights, font scaling, translated text, and images loading late. Refresh trigger positions after fonts and images load, and reserve image space so layout does not shift under the animation.
5. Keep each reveal short and purposeful: fade and rise a small distance, draw a line, count a number once. Repeating the same long reveal on every card makes the page feel slow, not premium.
6. Mobile gets fewer, lighter effects. Test scroll on a real mid range phone. If frames drop, cut effects before cutting content. Never block or reverse the user's scroll direction.
7. Respect reduced motion fully: no scrubbed movement, no pinning theatrics, content simply present. Keyboard users must reach every link and button in order, and focus must never land on invisible animated content.

Do not: hide content until an animation fires and then fail to fire it, animate the scrollbar itself, or make the user scroll three screens to read one sentence. Storytelling that delays the price, the form, or the answer loses customers.

Verify: scroll fast, scroll slow, jump with anchor links, resize the window, turn reduced motion on, and disable JavaScript. Content is always reachable, nothing overlaps, nothing stays invisible, and the back button and scroll restoration behave.

#### Method 7: Micro-interactions, every click gets an answer

Prompt template: "Give every button a hover, a press and a success state." Add the failure and loading states below to that trio, because a button that can succeed can also fail or wait. Hover is for pointer devices only, so tap and keyboard focus need the same clarity.

What it means: every tap and click gives immediate, truthful feedback, so the user never wonders whether the app heard them. This is the summary method. The full pattern library, with exact timings, lives in the next section, Premium micro-interactions: name it, number it, time it. Use that section to implement. Do not invent a second, conflicting set of timings here.

The minimum bar on every product, before any fancy pattern:

1. Pressed state on every button and tappable card, visible within a frame or two: colour, scale, or ripple, consistent across the app.
2. Loading state where work takes time, on the element the user touched where possible, with repeat taps blocked. See button to progress in the next section.
3. Success and failure feedback near the action: toast, inline message, or state change. Failure always says what to do next and keeps the user's input.
4. Hover and focus states on web and desktop, with a visible focus ring for keyboard users. Hover only information must also be reachable by tap and keyboard.
5. Transitions that explain where things went: sheet rises from the bottom, detail grows from the tapped card, deleted item collapses or offers undo. Movement should answer a question, not perform.

Guardrails, repeated because they decide whether this feels premium or broken: feedback tells the truth, so success motion waits for server confirmation on money and saved data. Motion is interruptible. Reduced motion and haptics settings are respected. Everything stays smooth on a mid range phone.

Verify: tap every primary action with a slow network. Each one answers at once, blocks double submission where it matters, and ends in a clear success or a clear, recoverable failure.

#### Designer methods verification checklist

Before calling a design done, confirm with evidence:

1. Tokens file exists. Search finds no stray hex colours or random spacing values in screens.
2. Every gap on three sample screens is a named step from the 8 point scale.
3. Type scale followed: one headline per section, body at least 15 to 16, labels clear, largest font size tested.
4. Colour proportions near 60-30-10 on main screens. One primary action stands out per view.
5. Contrast passes: body text at least 4.5 to 1, large text at least 3 to 1, in light and dark mode.
6. No generic AI look: no default purple gradient brand, no mixed icon styles, no random radius and shadow on every card.
7. 3D hero, if present: poster fallback, WebGL off still looks good, headline usable before 3D loads, paused off screen, calm on mobile, still under reduced motion.
8. Scroll animation, if present: content readable with JavaScript off and reduced motion on, no stuck pin, no invisible content, smooth on a mid range phone.
9. Every click answers: pressed, loading, success, and failure states present, repeat taps blocked, feedback truthful.
10. Keyboard path works on web: visible focus, logical order, nothing reachable only by hover or gesture.

Keywords: design system, design tokens, 8 point grid, spacing scale, type scale, typography hierarchy, 60-30-10 colour rule, Three.js hero, WebGL fallback, GSAP ScrollTrigger, scroll driven animation, reduced motion, generic AI design.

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

### Liquid glass and physical motion: glass needs something behind it

What: a glass like material for tab bars, headers, search, menus, switches, and live status cards, plus the physical motion that makes it feel real instead of like a grey transparent box. This builds on the premium micro-interactions above. The tab pill glide, hold to confirm, and button to progress patterns stay as they are. This section extends them where glass changes the behaviour. Do not build a second copy of a pattern that already exists.

The first rule, before any code: glass only looks like glass when there is something behind it. Put glass over a photo, a map, a colour field, a gradient with real variation, or content scrolling underneath. Do not put it on a plain white or plain black page. On a flat page there is nothing to bend, blur, or shine through, so the result reads as a dirty grey panel, and the agent will keep adding opacity and borders trying to fix a problem that is really the background. If the screen background must stay flat, use a normal solid surface with the design tokens instead, and skip glass on that screen. Say that choice plainly rather than forcing the effect.

How to ask an agent for these: same rule as micro-interactions. Name the pattern, give a number, say when it runs. One pattern at a time, tested on a real device over a real photo or scrolling content, not over an empty preview page. A glass effect approved on a white canvas will disappoint on the real screen, and the reverse is also true.

Rules for every pattern below:

- **Contrast is not optional.** Glass sits over unknown content. A bright photo can wash out white text, and a dark photo can swallow dark text. Put a soft scrim or tint inside the glass, keep text and icons at a contrast ratio of at least 4.5 to 1 for body text and 3 to 1 for large text and essential icons, and test over the brightest and darkest background the screen can show. If contrast cannot hold over every background, raise the tint opacity until it does, even if the glass looks less clear. Readable beats clear.
- **Blur is expensive.** Backdrop blur re-renders everything behind the glass every frame it moves. One tab bar is fine. A full screen of stacked blurred cards on a mid range phone will drop frames and heat the device. Limit live blur to a few small surfaces, prefer a smaller blur radius with a tint, cache or freeze the backdrop when the content behind is not moving, and provide a solid surface fallback for low end devices and battery saver mode. Measure frame rate on a mid range phone with the real background, not an emulator.
- **Reduced motion changes the motion, not the meaning.** With reduced motion on, replace springs, morphs, squash, and tilt with a short fade or an instant state change. The user must still see what changed and where they are. Never remove the feedback entirely.
- **Reduced transparency and high contrast settings win.** If the system asks for reduced transparency or increased contrast, swap glass for a solid token surface. That setting exists because glass failed that user.
- **Every gesture and sensor needs a plain alternative.** Tilt, flick, hold, and drag cannot be the only way to do an important action. A normal tap, button, or menu path must always exist, and screen reader users must get the same result with clear labels and state announcements.
- **Feedback tells the truth, especially for booking.** A filled button, a live card, or a success island means the server confirmed. If the request is still running, show a pending state. If it failed, show the failure and a retry. Never let a beautiful morph announce a booking that does not exist.
- **Interruptible, always.** A tap, scroll, back gesture, or second flick mid animation retargets or cancels cleanly. Glass that locks the screen while it finishes a spring is a bug, however pretty.

The ten patterns:

1. **Liquid glass pill.** The selected tab indicator is a clear glass lens that slides over the tab bar, and the icons under it bend and magnify slightly as it passes, like looking through a drop of water. Why: the selection feels like a physical object moving over the bar, so the eye tracks it without effort, and the bar itself can stay quiet. How: keep the tab bar as the glass surface over scrolling content or colour, animate the lens position on a spring of about 300ms (the tab pill glide timing), and apply a small scale, about 1.05 to 1.15, plus a slight blur or refraction shift only to the icon currently under the lens centre. Icons outside the lens stay normal size and full contrast. The lens edge needs a faint bright rim and a soft shadow so it reads as a raised drop, not a smudge. Do not distort labels until they are unreadable, and never let the lens cover the tap target feedback. Verify: slide across every tab over a photo background and over scrolling text. The icon under the lens bends, neighbours do not, labels stay readable, and fast repeated taps retarget the spring without lag or flicker.

2. **Progressive blur header.** The header blurs content passing under it, with blur strength rising from 0 to about 20px toward the top edge, so content dissolves into the header instead of hitting a hard line. Why: a hard header edge over a photo or list looks cut out. A gradient blur keeps the title readable while the screen feels like one continuous surface. How: use a masked backdrop blur, strongest at the top edge and fading to none at the header bottom, over roughly the header height. Add a light tint gradient with it, because blur alone over a bright photo still leaves title text low contrast. Keep the blur area as small as the design allows, and freeze or reduce it while fast scrolling on low end devices if frames drop. Do not blur so much that content under the header becomes a coloured smear that distracts from the title. Verify: scroll a photo list under the header slowly and fast. Title contrast holds at every scroll position, there is no visible hard edge, and scrolling stays smooth on a mid range phone.

3. **Search expand morph.** Tapping the search button morphs that button into the full search bar, and the tab bar shrinks down to a single remaining tab or a compact pill to make room, instead of the search bar appearing as a separate screen. Why: the user sees where search came from and where it will go back to, so cancelling feels safe and nothing on screen jumps. How: animate the button bounds into the bar bounds over about 250 to 350ms with a spring, fade the placeholder and cursor in after the shape is mostly open, and shrink the tabs to one compact item at the same time so total width stays stable. Focus the keyboard only once the morph is underway, so the keyboard does not cover the animation. Closing reverses the same path and restores the tabs and scroll position. Keep a visible cancel or close control, and make sure the shrunken tab is still a real tap target of at least 44 to 48 pixels. Verify: open and close search repeatedly, type, cancel with text present, and rotate or resize. No layout jump, keyboard never hides the field, and screen reader focus lands in the search field on open and back on the button on close.

4. **Momentum projection.** In a card carousel or pager, where the card lands is decided by the speed of the flick, not only by where the finger lifted. A fast flick travels several cards. A slow drag settles on the nearest card. Why: this is how physical objects behave, and users flick expecting distance. Snapping to the nearest card after a hard flick feels like the app ignored them. How: on release, take the flick velocity and project the resting position with a deceleration curve, then snap to the card nearest that projected position, animating with a spring that starts at the release velocity so there is no speed jump. Clamp the projection so one wild flick cannot skip the whole list, and always land exactly on a card boundary with the current card announced. Do not use momentum projection where precise selection matters, like a date or amount picker. There, haptic detents from the micro-interactions section are the right pattern. Verify: flick hard, flick soft, and drag slowly past halfway. Hard flick moves several cards and settles cleanly, soft flick moves one, slow drag follows the finger, and a second touch mid flight catches the cards without a jump.

5. **Rubber banding.** When the user pulls a list or card past its edge, it moves at about half the finger speed, resisting more the further it goes, then springs back to the edge on release. Why: the resistance tells the finger, without words, that there is no more content, and the spring back confirms the boundary. A hard stop feels like a freeze. How: past the edge, apply roughly 0.5 resistance to the overscroll distance, easing toward stronger resistance as distance grows, and cap total overscroll so content never leaves the screen. On release, spring back to the edge in about 300 to 400ms with no bounce past the resting position. Pull to refresh, if present, triggers from a clear threshold during this pull and shows its own indicator, so refresh and rubber banding never fight. Respect reduced motion with a short, plain return. Verify: pull past the top and bottom edges slowly and hard. Movement resists, release always returns to the exact edge, refresh fires once when intended and never by accident, and normal scrolling inside the list is unaffected.

6. **Specular tracking.** The bright highlight on a glass surface moves as the phone tilts, like light sliding across real glass, driven by the device tilt sensor. Why: a moving highlight is the strongest signal that a surface is glass and not a flat translucent rectangle, and it costs no layout change. How: read device orientation, map a small tilt range, about plus or minus 15 degrees, to the highlight position and angle, smooth the sensor values so the highlight glides instead of jittering, and keep the highlight subtle, a soft sheen at low opacity that never crosses text at full strength. Ask for motion sensor permission only where the platform requires it, explain in one plain line why, and if permission is denied or the sensor is absent, fall back to a fixed highlight or a slow highlight shift on scroll. The screen must look finished with the sensor off. Tilt is decoration only. It must never be required to read, tap, or complete anything, and it stops under reduced motion. Verify: tilt the phone in every direction, deny the permission, and test on a device without the sensor. Highlight moves smoothly, text stays readable at every angle, and the denied path still looks designed.

7. **Origin aware menu.** A menu grows out of the exact button that was tapped, expanding from that button position and size, and closes back into the same button. Why: the user sees where the menu came from, so it never feels like a random panel, and closing returns their eye to the button they started from. How: record the tapped button bounds, animate the menu container from those bounds to its final bounds over about 250 to 350ms with a spring, fade menu items in slightly after the container opens, and reverse the same animation on close, including on outside tap and back gesture. Keep the menu inside the safe area, flipping its growth direction near screen edges instead of overflowing. Focus moves into the menu on open and back to the button on close for keyboard and screen reader users, and the button reports its expanded state. Do not grow a menu so large or slow that it feels like a screen change. Verify: open the menu from buttons at the top, bottom, and corners. It grows from the right place every time, never clips off screen, and close always lands back on the origin button.

8. **Toggle squash.** A switch knob squashes and stretches like a drop of liquid while it slides, stretching along the direction of travel, then settling round at the other end. Why: the knob feels soft and physical, so a small control carries the same material language as the glass tab pill and island. How: during the slide, about 200 to 300ms, scale the knob wider along the track, roughly 1.2 to 1.4 times, and slightly shorter across it, then ease back to round with one small settle. The track colour changes with the state, and the state must also be readable without motion: knob position, track colour, and an on or off label or icon where space allows. Colour alone never carries the state. Rapid toggling retargets from the current shape without snapping. Under reduced motion, the knob simply moves or crossfades. Verify: toggle slowly and rapidly, in light and dark mode. The knob stretches, settles round, state is obvious at rest, and the screen reader announces the new state once per change.

9. **Hold to confirm, glass fill extension.** This extends pattern 9 in the premium micro-interactions section. It is the same hold, with glass behaviour added. Do not build a second hold system. While the user holds Book for about 1 second, a liquid fill rises or sweeps through the glass button, and letting go early drains the fill back out instead of resetting instantly. Why: the drain shows the action cancelling, so the user understands nothing was booked, and the fill level shows exactly how much hold remains. How: fill progress follows hold time directly, drain runs a little faster than fill, about 300ms from full, and the booking request starts only when the fill completes, with the idempotency key from the payment section, because a booking must happen once. While the request runs, the button shows a pending state, not a completed fill. Success and failure follow the truth rule above. The accessible alternative from the original pattern stays required: a normal confirm dialog or button path for users who cannot hold, with the same booking result. Verify: release at a quarter, half, and just before full. The fill drains, no booking exists, and the button returns to Book. Complete the hold with a slow network and confirm one booking only, with pending shown until the server answers.

10. **Island morph.** After a booking or similar live event starts, a small island pill, for example at the top of the screen, grows into a live card showing the real status, such as driver arriving, order preparing, or time remaining, then shrinks back to the pill when the user dismisses it or the event ends. Why: live status stays visible without stealing the screen, and growing from the island keeps it connected to the action that created it. How: animate the island bounds into the card bounds with a spring, about 350 to 450ms, crossfade the compact content into the card content as it grows, and shrink back along the same path. The card shows only true, current data from the server, with a stale or offline note if updates stop. It must never invent a countdown or status to look alive. Tapping the island opens the full detail screen, and there is always a plain way to dismiss it and to reach the same information from a normal screen, because the island cannot be the only place live status exists. Keep the island clear of the notch, status bar, and primary actions, and pause its animations when the app is in the background. Verify: start a booking, watch the island grow, background and reopen the app, kill the network mid event, and dismiss the card. Status stays truthful in every case, shrink returns to the pill, and no action is hidden behind the island.

Verify the set: real photo and scrolling backgrounds, brightest and darkest background contrast, reduced motion on, reduced transparency on, sensor permission denied, screen reader main flow, mid range device frame rate with blur active, slow network during booking, rapid repeated taps and flicks. Glass that fails any of these is a grey box with extra cost. Fix it or use a solid surface.

Keywords: liquid glass, glassmorphism with refraction, backdrop blur, progressive blur, specular highlight, device orientation, momentum projection, rubber banding, overscroll, origin aware menu, morph transition, dynamic island, squash and stretch, hold to confirm, reduced transparency.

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

# Production checklist

Use this list before a release. Mark each item as done, missing, or not needed yet for this app. Work top to bottom. Security and backups first, scaling last.

## Secure

- [ ] Passwords hashed with Argon2id, never stored plain
- [ ] API keys kept on the server, no secrets inside the app
- [ ] RBAC: roles decide who can do what, enforced on the server
- [ ] SQL injection prevented with prepared or safe queries
- [ ] Rate limiting on login, search, payment, and other sensitive endpoints
- [ ] Secure cookies configured (web) or secure token storage (mobile)
- [ ] Two factor login available where accounts matter
- [ ] Row level security: users read only their own data
- [ ] Webhook signatures verified
- [ ] Dependencies kept updated
- [ ] CSRF protection (web)
- [ ] CSP headers set (web)
- [ ] Inputs validated on the server, not only in the screen
- [ ] Refresh tokens rotated
- [ ] Upload type and size checked on the server
- [ ] Password reset links single use and expiring
- [ ] HTTPS forced everywhere
- [ ] Firewall (WAF) and DDoS protection (bigger apps)
- [ ] SSRF blocked in link fetching
- [ ] Sensitive fields encrypted
- [ ] mTLS between services (bigger apps)
- [ ] Signed URLs that expire for private files
- [ ] One same text for every login error
- [ ] Logged in devices list with session removal
- [ ] Access gateway on admin areas
- [ ] Outgoing traffic from the server restricted
- [ ] Tamper proof audit log for important actions
- [ ] Payments protected with idempotency keys
- [ ] Uploads renamed, re-encoded, and stored outside the app server

## Reliable

- [ ] Automated backups, with a tested restore
- [ ] Error tracking connected and receiving reports
- [ ] Structured logging, no secrets in logs
- [ ] OpenTelemetry tracing (multi service apps)
- [ ] API timeouts on every network call
- [ ] Integration tests for login, payment, upload, main flow
- [ ] Automated rollbacks ready
- [ ] p95 API latency monitored
- [ ] Feature flags for risky new features
- [ ] Health checks running
- [ ] Staging site for testing before release
- [ ] Graceful shutdown on deploy
- [ ] Error boundaries with a safe fallback screen
- [ ] Dead letter queue for failing background jobs
- [ ] Uptime alerts reaching a human
- [ ] Database migrations versioned
- [ ] Load test done before expected traffic
- [ ] Multi region (only when users grow)
- [ ] Per customer limits (bigger apps)
- [ ] Cache stampede prevention
- [ ] Background job priorities
- [ ] Event streaming (only when volume needs it)
- [ ] Old data archived automatically
- [ ] Service discovery (many services only)
- [ ] Separate pools per job type
- [ ] Materialized views for heavy reports

## Fast

- [ ] Redis caching for hot data
- [ ] Search box debounced
- [ ] Images lazy loaded
- [ ] Photos converted to WebP
- [ ] API results paginated
- [ ] N+1 queries fixed
- [ ] Brotli compression enabled
- [ ] CDN serving static files
- [ ] Database indexes on searched columns
- [ ] Code split by page (web)
- [ ] Database connection pooling
- [ ] Browser caching (web) or local caching (mobile)
- [ ] Independent API calls run in parallel
- [ ] Virtual scrolling on long lists
- [ ] Duplicate API requests prevented

## Scalable (only when users actually grow)

- [ ] Heavy work moved to a job queue
- [ ] Servers stateless
- [ ] Horizontal scaling with load balancing
- [ ] Circuit breakers on failing dependencies
- [ ] Idempotency keys on once only actions
- [ ] Retries with exponential backoff
- [ ] Files in object storage
- [ ] Autoscaling for traffic peaks
- [ ] Database read replicas
- [ ] Big tables partitioned
- [ ] Backpressure under overload

## Looks good

- [ ] Skeleton loaders while data loads
- [ ] Optimistic UI for safe actions
- [ ] No layout shifts while loading
- [ ] Responsive layouts on supported screen sizes
- [ ] Proper empty states with a next step
- [ ] Smooth, fast page transitions
- [ ] Dark mode with checked contrast
- [ ] Toast messages for small confirmations
- [ ] Form errors beside the wrong field
- [ ] Undo for actions users may regret
- [ ] Error states with retry
- [ ] Feedback on button clicks, repeat taps blocked
- [ ] Shared design tokens for colour, spacing, text
- [ ] Colour contrast readable in real light
- [ ] Keyboard navigation with visible focus (web, desktop)
- [ ] Reduced motion setting respected
- [ ] Scroll position kept when returning to a list
- [ ] Ctrl+K command palette (web, desktop)
- [ ] Short, skippable onboarding tour
- [ ] Advanced options hidden until needed
- [ ] Drafts autosaved and restored
- [ ] Long forms broken into steps
- [ ] Search filters
- [ ] Deep links to every screen
- [ ] Tooltips on icon buttons
- [ ] Bulk actions on lists
- [ ] Dates and money formatted by country

## Architecture and state
- [ ] Screens, state, services, and models separated; screens do not call API or database directly
- [ ] Single source of truth per data type; no drifting copies
- [ ] One state management approach used consistently
- [ ] Every async screen handles loading, data, empty, and error with retry
- [ ] No network calls inside build or render; no use after dispose crashes
- [ ] Dead code and commented out blocks removed

## Offline and errors
- [ ] Main screens open offline with cached data labelled as possibly old
- [ ] Safe writes queue and sync once; money writes never queue silently
- [ ] Drafts autosaved and restored after crash or back press
- [ ] Timeouts on all requests with human message and retry
- [ ] Errors converted to plain messages; no stack traces shown to users
- [ ] Failed actions leave no half done state

## Auth and validation
- [ ] Sign up, login, logout, reset, verification, expiry, account deletion all work
- [ ] Reset links single use and expiring; old sessions signed out after reset
- [ ] OTP expiry, attempt limits, resend cooldown
- [ ] Session expiry returns user to where they were, work preserved
- [ ] Server validation for type, length, range, allowed values on every field
- [ ] Extra fields rejected on sensitive endpoints (no mass assignment)
- [ ] Money as integer minor units or decimal; dates stored in UTC
- [ ] User text escaped or rendered as text (no stored XSS)

## API and caching
- [ ] API versioned or backward compatible; old app version tested against new API
- [ ] All lists paginated with stable ordering
- [ ] Consistent response shape and status codes
- [ ] Cache rules written per data type: where, how long, what refreshes
- [ ] Private responses never in shared cache; cache keys include user where needed
- [ ] Logout and login as another user shows no previous user data

## Performance
- [ ] Performance budgets set and measured on a mid range device
- [ ] Cold start, list scrolling, and p95 latency within budget
- [ ] Images at display size, WebP, lazy loaded, thumbnails in lists
- [ ] App size reviewed; unused assets and libraries removed
- [ ] Tested on slow network throttling

## Testing, CI/CD, release
- [ ] Unit tests for logic, widget or component tests for key screens
- [ ] Integration tests for sign up, login, main action, payment test mode, upload
- [ ] Bad cases tested: offline, timeout, wrong password, fake upload, double tap
- [ ] CI runs lint, tests, build on every push; failing test blocks merge
- [ ] Version and build numbers bumped by rule; signing keys in CI secrets
- [ ] Staging build tested by a human before production
- [ ] Release notes and internal changelog written
- [ ] Rollback path ready and named; migrations backward compatible

## Store release
- [ ] Privacy policy live; privacy labels match real data collection
- [ ] Account deletion inside the app
- [ ] Permissions minimal, asked in context, with reasons
- [ ] Reviewer test account works with demo data
- [ ] Screenshots and description match current app; no placeholder text
- [ ] Upgrade from previous version tested with old data
- [ ] Store billing rules followed for digital goods

## Analytics, accessibility, i18n
- [ ] Small set of analytics events; no personal data in events
- [ ] Crash reports include version and device, no secrets or personal data
- [ ] Consent and opt out honoured in code
- [ ] Touch targets about 44 to 48 pixels; contrast passes both modes
- [ ] Icon buttons labelled for screen readers; meaning images described
- [ ] Largest system font size tested; colour never the only signal
- [ ] No hard coded user facing strings; language files used
- [ ] Dates, money, phone numbers formatted per locale; stored neutrally
- [ ] Layouts survive long words; RTL considered if audience needs it

## Security headers, logging, flags, incidents
- [ ] HSTS, CSP, nosniff, frame protection, referrer policy set (web and API)
- [ ] CORS allowlist exact; no reflected origin with credentials
- [ ] Structured logs with request id; no passwords, tokens, OTP, card data
- [ ] Log retention and access limits set
- [ ] Feature flags have owner and removal date; default is safe state
- [ ] Kill switch tested; gradual rollout watched at each step
- [ ] Incident runbook written; alerts reach a human
- [ ] Restore time known from a real restore test

## Code quality and docs
- [ ] Linter and formatter in CI
- [ ] README setup, test, config, release steps tested from clean checkout
- [ ] Example env file with dummy values; no real secrets committed
- [ ] Expensive decisions noted briefly (context, decision, consequence)
- [ ] Dependencies reviewed: maintained, licensed, size acceptable
- [ ] Notifications deep link correctly; marketing opt out honoured

## Designer methods
- [ ] Tokens locked first: colour roles, two font families, spacing, radius, shadow, one icon style, all in one place
- [ ] No stray hex colours or random spacing in screens; changing one token updates the whole app
- [ ] Every gap is a step on the 8 point scale (4, 8, 12, 16, 24, 32, 48, 64, 96); touch targets at least 44 to 48
- [ ] Type scale followed: one headline per section, body 15 to 16, clear 12 to 13 labels, largest font size tested
- [ ] Colour near 60-30-10: calm base, supporting surfaces, accent reserved for action, one primary action per view
- [ ] Contrast passes in light and dark: body text at least 4.5 to 1, large text at least 3 to 1
- [ ] No generic AI look: no default purple gradient brand, no mixed icons, radius, or shadows
- [ ] Three.js hero only where it earns its place: poster fallback, WebGL off still good, paused off screen, calm on mobile, still under reduced motion
- [ ] GSAP ScrollTrigger storytelling: content readable with JavaScript off and reduced motion on, no stuck pin, no invisible content, smooth on mid range phone
- [ ] Every click answers with pressed, loading, success, and failure states; repeat taps blocked; feedback truthful

## Premium micro-interactions
- [ ] Each animation asked for by name, number, and trigger, added one at a time and tested on device
- [ ] Skeleton placeholders match real card shape, crossfade about 200ms, no layout shift, timeout shows error with retry
- [ ] Tab indicator glides on a spring about 300ms and retargets cleanly on fast taps
- [ ] Like heart fills like liquid with one soft bounce, rolls back if the server call fails
- [ ] Tapped photo morphs into detail screen photo, back gesture and slow network still behave
- [ ] Drag tilt follows finger speed, clamps small, springs back flat, taps still register
- [ ] Picker or slider snaps per step with one light haptic tick per value change, system haptics setting respected
- [ ] Price or count rolls only changed digits, final total always correct and readable as one number
- [ ] Sheet opening scales screen behind to about 0.92 and dims it, close restores scroll and input
- [ ] Serious actions like Pay use about 1 second hold to confirm, early release cancels, accessible alternative exists
- [ ] Action button becomes its own loader, checkmark only after real confirmation, failure returns label with retry
- [ ] Reduced motion, haptics off, screen reader, mid range device, and rapid taps all tested

## Liquid glass and physical motion
- [ ] Glass only over photo, map, colour, or scrolling content, never a plain white or black page; flat screens use a solid token surface
- [ ] Contrast holds over brightest and darkest background: body text at least 4.5 to 1, large text and essential icons at least 3 to 1, scrim or tint added where needed
- [ ] Live blur limited to a few small surfaces, frame rate measured on a mid range phone, solid fallback for low end devices, battery saver, and reduced transparency
- [ ] Liquid glass pill lens slides on a spring about 300ms, icon under lens bends slightly, labels stay readable, fast taps retarget cleanly
- [ ] Progressive blur header rises from 0 to about 20px toward the top edge, no hard edge, title contrast holds while scrolling
- [ ] Search button morphs into search bar about 250 to 350ms, tabs shrink to one compact target, close restores tabs, scroll, and focus
- [ ] Momentum projection uses flick speed to choose the landing card, clamped, always lands on a boundary, precise pickers use detents instead
- [ ] Rubber banding past the edge resists at about half speed, caps overscroll, springs back about 300 to 400ms, pull to refresh fires once
- [ ] Specular highlight follows tilt within about plus or minus 15 degrees, smoothed and subtle, permission denied and no sensor paths still look finished, tilt never required
- [ ] Menu grows from the tapped button and closes back into it, stays in safe area at edges, focus and expanded state handled
- [ ] Toggle knob squashes and stretches like a drop while sliding, settles round, state readable without colour or motion alone
- [ ] Hold to confirm glass fill extends the existing hold pattern: about 1 second fill, early release drains in about 300ms, booking starts only on complete fill with idempotency, accessible alternative exists
- [ ] Island morph grows into a live card with true server status only, stale or offline state shown, dismiss and normal screen path exist, shrinks back to pill
- [ ] Reduced motion, reduced transparency, screen reader, rapid taps and flicks, and slow network during booking all tested; success shown only after real confirmation

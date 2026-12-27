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

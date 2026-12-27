# Flutter notes: translating web ideas to mobile

Many production checklists are written for web apps. The ideas still apply to Flutter. The names change. Use this table when reviewing a Flutter app, and say the translation out loud so the developer learns the idea.

| Web item | Flutter meaning | Why |
| --- | --- | --- |
| Secure cookies | Store tokens in secure storage (Keychain, Keystore), never plain shared preferences | Plain storage can be read from a stolen or rooted device backup |
| Browser caching | Local cache with expiry, for data and images | Screens open fast and work on weak networks |
| React error boundaries | Catch widget errors and show a safe fallback screen with retry | One broken widget should not crash the whole app |
| Code splitting by page | Deferred loading and small first screen work | App starts fast, heavy parts load when needed |
| Virtual scrolling | Builder based lists that build only visible items | Long lists stay smooth and memory stays low |
| Layout shifts | Reserve fixed space for images and loading content | Screens do not jump and cause wrong taps |
| CSRF protection | Not a browser problem in a native app. The matching duty is server side validation and permission checks on every request | The API must never trust the client |
| CSP headers | Not applicable in app. The matching duty is safe handling of deep links and web views | Links from outside should open only intended screens |
| Ctrl+K palette | A search first screen or quick action sheet | Power users move fast without hunting menus |
| Keyboard navigation | Focus order and visible focus for keyboard, TV, and desktop builds | Not every user touches the screen |

## Flutter specific checks

- **Secrets in the app:** anything inside the APK or IPA can be extracted. Secret API keys belong on a server you control. Public client keys are fine when the provider designed them for that use, with rules that limit what they can do.
- **Database rules:** if the app talks directly to a cloud database, the security rules are your server. Test them with two accounts. One user must never read or write another user's data by changing an ID.
- **Offline behaviour:** decide what happens with no network on each main screen. Show cached data with a clear note, queue safe actions, and never pretend a payment succeeded offline.
- **Button double taps:** disable action buttons while work runs, and still protect once only actions on the server with idempotency keys. The button is manners. The key is safety.
- **Image handling:** compress and resize before upload, show placeholders with fixed size, and cache network images with limits so storage does not grow forever.
- **Release build checks:** test the release build, not only debug. Check app size, start time on a low end phone, and behaviour after an update with old local data.
- **Crash reporting:** connect error tracking before launch and send a test crash from a release build. A crash tool that only works in debug helps nobody.
- **Permissions:** ask for camera, photos, and notifications at the moment of use, with a plain reason. Asking for everything at first launch scares users away.

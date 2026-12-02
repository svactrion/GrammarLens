# Build Log

Chronological record of what happened after [`prd.md`](prd.md), during MVP
build-out. Two records merged into one timeline: engineering work done in
this Claude Code session, and product decisions made in a separate advisory
Claude session Ahmet uses for product calls — each entry is tagged
`[Engineering]` or `[Product]`.

## 2026-07-20

- **[Product]** Model choice: Opus → Sonnet, decided right after the initial
  scaffold proposal, before the first commit. Practice-item generation and
  scoring don't need Opus-level capability; Sonnet is materially cheaper and
  faster, and per-session cost matters for an LLM-native product.
- **[Engineering]** Scaffolded the app and integrated the Claude API
  (Sonnet) for practice-set generation and answer scoring — first running
  build.

## 2026-07-21

- **[Engineering]** Fixed CORS: browser calls to the Anthropic API were
  blocked. Added the `anthropic-dangerous-direct-browser-access` header —
  web-prototype-only, not needed for mobile builds.
- **[Engineering]** Fixed a 401 "invalid API key" error right after the CORS
  fix — `flutter run` had been restarted without `--dart-define`, so the key
  never reached the build. Fixed by exporting the key in the shell and
  passing it explicitly.
- **[Engineering]** Fixed the Review tab hanging on a loading spinner
  forever: `sqflite` has no web driver, so every DB read/write threw
  silently on web, and the `FutureBuilder` only checked `snapshot.hasData` —
  never `hasError` — so it never left the spinner. Added
  `sqflite_common_ffi_web` with a `kIsWeb` factory switch, and gave Review
  proper empty / error / retry states.
- **[Engineering]** That fix introduced a follow-on crash:
  `setState(() => _weakSpots = future)`'s arrow body returns the value of
  its expression — the assignment's value, i.e. the `Future` itself — which
  Flutter's `setState` rejects at runtime ("callback argument returned a
  Future"). Fixed with a block body. Also noticed Home and Review each had
  their own copy of "generate → navigate → handle errors"; unified both into
  one shared helper so this class of bug can't diverge between the two
  paths again.
- **[Product]** UX finding from testing: tapping a weak spot jumps straight
  into freshly generated practice questions, but the expected flow was to
  first see a summary of the past mistakes being targeted. Decision: add an
  error-summary screen before targeted practice — **P0 for Iteration 1**.

## 2026-07-24

- **[Engineering]** Iteration 2 shipped, driven by the four interview
  findings in [`prd.md`](prd.md) §2.1: question mix rebalanced toward
  production (2 sentence-writing, 2 error-correction, 1 fill-in-blank per
  set); feedback and Review now lead with a plain-language explanation and
  demote the rule name to a secondary caption; Review shows prominent
  count/recency stats ("N times · last seen ...") with a Recent/Most
  frequent sort persisted locally; Results shows the user's own answer next
  to the correction; and practice items render `context` and `instruction`
  as two distinct blocks instead of one paragraph.
- **[Product]** Skipped ≠ wrong. Found during my own testing of the app: an
  unanswered item was being scored red/incorrect and counted against the
  score, and the model's `errorType` for a blank answer varies every run
  ("You left this one blank", "Nothing was written here", ...), so matching
  against it to detect skips was unreliable. Decision: detect "skipped"
  deterministically in our own code from the raw answer text
  (empty/whitespace), never from the model's output — skipped items get a
  neutral color, are excluded from the correct/incorrect count, and are
  never written to the error profile.
- **[Product]** Error-correction items are graded on the grammar fix, not
  on format. Found during my own testing: writing just the corrected
  word/phrase instead of rewriting the full sentence was marked wrong even
  when the grammar fix itself was right. Decision: mark it correct if the
  target mistake is genuinely fixed, regardless of whether the full
  sentence was rewritten, with a short explanation note encouraging the
  full-sentence habit — only mark it "Needs work" when the grammatical
  correction itself is wrong, incomplete, or introduces a new mistake.
- **[Product]** Context and instruction are separate fields, not one
  string. Found during my own testing: the scenario setup and the actual
  task ran together as one long paragraph, making items look longer and
  more intimidating than they are. Decision: have generation return
  `context` and `instruction` as separate JSON fields so the UI can render
  them as two visually distinct blocks (plain-text context, then a bold
  instruction line).

## 2026-07-25

- **[Engineering]** Visual identity pass: adopted Material 3 with a
  hand-built orange/royal-blue `ColorScheme` (`lib/theme.dart`), an animated
  `google_nav_bar` bottom nav, full-screen animated loading states for
  generation/scoring, semantic (soft green/rose/cream) result colors via a
  `ThemeExtension`, and centered screen headers throughout. Iterated live on
  the iOS simulator against Ahmet's feedback each round. Light mode uses a
  vivid orange page background with blue accents; dark mode intentionally
  diverges to a neutral dark surface with orange/blue accents rather than a
  dark-orange background, which read as harsh/muddy in early passes.

## 2026-08-07

- **[Product]** Empty states, roadmap item 1. Reviewed every screen that
  renders from a list that can be zero-length. Review's "no weak spots"
  state already existed but was a dead end; gave it a CTA that jumps to the
  Practice tab. Weak-spot detail's empty mistake list was a bare `Text`
  inconsistent with Review's icon+text treatment; brought it in line.
  Deliberately left two screens alone: Results' feedback list can't
  actually render empty (minimum session length is 3, never 0), and Home
  already degrades gracefully per-card ("Not started yet") on first run
  rather than showing a blank page — neither reads as broken, so no
  speculative empty-state code was added for them.
- **[Engineering]** Extracted the icon+title/description+CTA pattern into a
  shared `EmptyState` widget (`lib/widgets/empty_state.dart`) instead of
  copy-pasting it a second time, with a `dense` inline variant for empty
  states that sit inside a screen that already has its own CTA elsewhere.

## 2026-08-24

- **[Product]** Typo vs. grammar-error distinction verified, no issue found.
  `docs/prd.md` §2.2 Theme 4 flagged an unconfirmed, single-participant
  concern (T2 worried a typo might get misread as a grammar mistake).
  Deliberately tested with a misspelled word in an otherwise grammatically
  correct sentence — scoring did not misclassify it. No prompt change made;
  removed from the Iteration 3 candidate list in `docs/roadmap.md`.
- **[Engineering]** Shipped v2 Phase 1 (`docs/prd-v2.md` §4, §5, §10) in
  three commits, one per screen group: (1) Welcome + two-field onboarding
  (name + learning goal, guest-first — no signup, profile save doubles as
  the "onboarding complete" flag), (2) Home rewritten from topic list to
  mode selection with a personalized greeting, old topic list moved
  unchanged into its own `TopicPracticeScreen`, (3) Settings screen built
  from scratch (proper light/dark/system theme picker, name edit, optional
  age/occupation, scoped "reset progress" that keeps the guest identity).
  `StorageService` gets a `user_profile` table (schema bump to v6, same
  drop/recreate-on-upgrade convention as the rest of the schema) and
  `resetProgressData()`. Existing Topic Practice and Review flows untouched
  — this phase only added navigation and new screens around them, per
  scope. Verified per-commit on an iOS simulator in both themes; tap
  automation in this sandboxed environment turned out unreliable enough
  (intermittent Accessibility-permission failures, no working mechanism to
  reliably synthesize touches) that verification leaned on a temporary
  debug-harness entry point (render a target screen directly, no taps
  needed) plus one genuine end-to-end run whose saved profile was checked
  directly in the on-device sqlite file.
- **[Engineering]** v2 Phase 1 revision round, three fixes found testing the
  above on a real device, each its own commit: (1) onboarding text/labels
  centered, and the learning-goal option cards fixed in light mode only —
  their unselected fill was transparent, invisible against light mode's
  vivid orange page background (dark mode's near-black page happened to
  make the same transparent fill look fine, which is presumably how this
  shipped unnoticed); (2) Streak/Voice "coming soon" messaging moved from
  `ScaffoldMessenger`'s app-wide SnackBar to a screen-scoped `showDialog` —
  the SnackBar bug (stacked on repeat taps, kept showing after navigating
  away) traced to that messenger living above the Navigator, shared by
  every Scaffold in the tree rather than scoped to Home; a same-frame
  double-tap test pins the fix down alongside the existing barrier-modality
  behavior; (3) Home's mode cards moved from a vertical list to a
  2-column `GridView`. Verified in both themes via the same debug-harness
  technique as the initial Phase 1 build.
- **[Product]** Shipped v2 Phase 2 — Premium / early-access screen
  (`docs/prd-v2.md` §6, `docs/roadmap.md` "What's next" item 1, now closed).
  New `PremiumScreen`, reached from a fourth Home mode card ("Early
  Access") that fills out the mode grid to a full 2x2 alongside Topic
  Practice, Streak Mode, and Voice Practice. Informational only, exactly
  per §6's scope: no payment flow, no price, no buy button, no credit-card
  field anywhere on the screen — a new `premium_screen_test.dart` asserts
  that directly (no `TextField`, no `FilledButton`/`ElevatedButton`, no
  `$`, no "Buy"/"Subscribe"/"Upgrade" text) rather than relying on a human
  catching a regression later. Content: the required framing line verbatim
  ("You're one of our first users — everything is free while we're in
  early access"), plus two feature tiles — unlimited Streak Mode, AI Voice
  Practice — each carrying its own "Coming soon" badge since neither
  feature is built yet either; a closing line makes that explicit.
  Deliberately avoided "free forever" or unqualified "free" per §6's
  reasoning: an unbounded promise made now becomes a constraint the moment
  real pricing ships. Verified in both light and dark mode on the iOS
  simulator via the same temporary, untracked debug-harness technique used
  for Phase 1 (direct-render entry point, no tap automation — deleted
  after use, never committed).
- **[Product]** Five independent pre-launch/polish items shipped, each its
  own commit (`docs/prd-v2.md` §10.1, §11):
  1. **Daily session cap.** `docs/prd-v2.md` §10.1's cost guardrail.
     `StorageService` gets a `daily_session_usage` table keyed by local
     calendar day (schema v7) and `getSessionCountForToday()` /
     `recordSessionStarted()`. `launchPracticeSet` — the single choke point
     both TopicPracticeScreen and Review's "Practice this" already funnel
     through — checks the count before the length picker even opens, so a
     session at the cap never reaches `generatePracticeSet` at all; a
     session only counts once generation actually succeeds, and both the
     check and the write fail open on a storage error rather than blocking
     practice over it (same posture as `app.dart`'s profile/theme loads).
     Covered by a real-sqlite (ffi) test for the storage layer and a
     fake-`StorageService` widget test for the UI gate — a first attempt at
     the widget test against the real ffi-backed store reliably hung
     `flutter test` (real I/O doesn't play well inside `testWidgets`' fake-
     async zone), so it was rebuilt against an in-memory fake instead,
     matching how the rest of the suite already treats StorageService in a
     `testWidgets` context.
  2. **Onboarding privacy note.** One line under the goal options stating
     the collected name/goal stay on-device only — closes §10.1's privacy-
     note item, aimed at strangers hitting onboarding pre-launch who
     (unlike the in-person testers earlier rounds had) haven't seen the app
     do anything yet.
  3. **Firebase Analytics + Crashlytics — code scaffold, no project
     connected.** New `AnalyticsService` (`firebase_analytics`) with three
     custom events — `onboarding_completed`, `mode_selected` (topic/streak/
     voice/early_access), `session_completed` — threaded through
     `FirstLaunchFlow`, `HomeScreen`, and the full practice-launch →
     `PracticeScreen` → `ResultsScreen` chain (both the Home and Review
     entry points). `main.dart` wires Crashlytics's global
     `FlutterError`/`PlatformDispatcher` hooks. Connecting an actual
     Firebase project needs an interactive `flutterfire configure` run
     against a real Google/Firebase account — not something a coding
     session can do — so `Firebase.initializeApp()` (no explicit `options`,
     relying on native config files that don't exist yet) is wrapped in
     try/catch and every `AnalyticsService` method is a safe no-op until a
     project exists. Verified by actually building and running the app on
     the iOS simulator with the packages present but unconfigured: native
     Firebase CocoaPods resolve and build fine, Dart-side init fails
     silently with no console noise, nothing else about the app changes.
     Also excluded `build/` from `flutter analyze` (adding the packages
     made an SPM/CocoaPods checkout vendor the flutterfire monorepo's own
     internal test suite underneath it, which the analyzer had started
     trying to lint) and gitignored Xcode's shared-workspace SPM
     resolution state (`Package.resolved`, machine-specific, regenerates on
     any build).
  4. **Early Access given a distinct look on Home.** Found while building
     the above: as a fourth tile in the 2×2 mode grid, Early Access (a
     commercial framing per §6) looked identical to Topic/Streak/Voice
     (actual practice modes), implying it was one. Pulled it out of the
     grid entirely into its own full-width banner below — outlined/tinted
     fill instead of the grid tiles' solid card look, horizontal
     icon+text+chevron instead of their icon-on-top layout — so it reads as
     a different category of thing on sight.
  5. **Avatar picker, §11 promoted from the parking lot.** Eight local
     stock emoji avatars on fixed background colors (`lib/models/avatar.dart`,
     `lib/widgets/avatar_circle.dart`) — no upload pipeline, no image
     assets. `Avatar` itself stays free of any Flutter dependency, same
     reasoning as `AppThemeMode`; the emoji/color mapping lives in the
     UI-layer `AvatarCircle` widget. Picker placed in Settings rather than
     onboarding — onboarding's own doc comment already argues every field
     asked before the user has seen value costs completions, and age/
     occupation already established the pattern of optional profile
     embellishments living in Settings instead. The chosen avatar (or a
     generic placeholder icon) shows next to Home's personalized greeting.
     `UserProfile` gains a nullable `avatar` field, `StorageService`'s
     `user_profile` table gets an `avatar` column (schema v8).

  All five verified in both light and dark mode via the same temporary,
  untracked debug-harness technique as Phase 1/2 (deleted after use, never
  committed); full test suite (47 tests across 9 files) and `flutter
  analyze` clean after each commit.
- **[Product]** Home + nav bar revision round, referencing Kick/Instagram's
  nav design, four independent commits:
  1. **Floating, frosted-glass nav bar.** `app.dart`'s `bottomNavigationBar`
     rebuilt: margins from all three screen edges, `BorderRadius.circular(32)`
     pill shape, `ClipRRect` + `BackdropFilter(ImageFilter.blur(...))` +
     a translucent `colorScheme.surfaceContainerLow` container (alpha 0.55
     dark / 0.68 light) with a soft border and shadow. `GNav` itself goes
     transparent so it doesn't paint a second opaque surface on top —
     existing active-tab styling (icon+label, selected pill) untouched.
     First attempt also set `extendBody: true` so screen content would draw
     (and visibly blur) behind the bar; this reliably hid the last row of
     Home's mode grid underneath the bar on the unscrolled, resting screen
     — content there simply isn't behind glass, it's behind an
     opaque-looking pill with nothing readable through it. Chased two fix
     attempts (reserving clearance as trailing `ListView` padding, then as
     an outer `Padding` shrinking the scroll viewport — the latter
     triggered `SliverList`'s cache-extent virtualization to skip building
     the now out-of-viewport banner entirely on the first frame, so it just
     never appeared) before concluding the "blur reveals scrolled content"
     effect wasn't worth the risk class it opened up. Dropped
     `extendBody`; Scaffold's default behavior (reserving the bar's
     reported height above `body`) costs nothing and can't overlap by
     construction.
  2. **Early Access banner contrast.** Found while re-screenshotting the
     new nav bar in light mode: the banner's outlined/tinted treatment (10%
     secondary alpha fill, thin border) read as washed out against the
     vivid orange page — confirms the exact complaint that prompted this
     task. Solid `colorScheme.secondary` fill + `onSecondary` text/icons
     (the same pairing `FilledButton` uses) fixed it in both themes.
  3. **Avatar moved to the trailing edge.** Row order swapped (greeting
     first, avatar last), `mainAxisAlignment: MainAxisAlignment.spaceBetween`
     with a `Flexible` (not `Expanded`) greeting `Text` so the avatar lands
     flush against the trailing edge regardless of greeting length, and a
     long name truncates instead of pushing the avatar off-screen.
  4. **Avatar tap → Settings.** New nullable `HomeScreen.onAvatarTap`,
     wrapped around `AvatarCircle` with an `InkWell(customBorder:
     CircleBorder())` for a circular ripple; `app.dart` wires it to
     `setState(() => _tabIndex = 2)`, the same pattern `ReviewScreen`'s
     `onGoToPractice` already uses to switch tabs from inside a screen that
     doesn't own the bottom-nav state itself.

  All four verified in both light and dark mode via the same temporary,
  untracked debug-harness technique as earlier phases (deleted after use,
  never committed) — light-mode verification needed a temporary, also-
  reverted-before-commit `themeMode: ThemeMode.light` override in
  `app.dart`, since the simulator's `simctl ui appearance` toggle doesn't
  reliably propagate to an already-running debug build's system-brightness
  detection. Full test suite (48 tests) and `flutter analyze` clean after
  each commit.
- **[Product]** Nav bar revision round 2 + avatar shape, three independent
  commits — the previous round's nav bar rewrite didn't actually hit the
  target Ahmet was pointing at:
  1. **Genuinely floating nav bar.** Ahmet's report: the pill shape had
     changed, but there was still an opaque/solid background spanning the
     entire bottom of the screen behind it, so on Settings the Save button
     stacked ugly against it. Root cause: the previous rewrite still used
     Scaffold's `bottomNavigationBar` slot — that slot wraps its child in
     an opaque `Material` sized to the full width of the screen's bottom
     *regardless* of what's inside it, so even a transparent, rounded pill
     sitting inside that slot left a solid strip painted behind it and
     across its margins. Fixed by dropping the slot entirely: `body`
     becomes a `Stack` with the tab content filling it and the pill as a
     `Positioned` overlay near the bottom, wrapped in `SafeArea(top: false)`
     for the home-indicator inset. Nothing paints anything outside the
     pill's own rounded bounds now. Re-added `navBarClearance`
     (`lib/utils/layout_constants.dart`, same name/value class as the
     previous round's abandoned attempt, this time actually landed) as
     each tab screen's own trailing `ListView` padding — deliberately
     *not* an outer `Padding` shrinking the scroll viewport, which is what
     caused last round's `SliverList` cache-extent bug (content built
     outside the visible frame just never rendering). Padding inside the
     scrollable, with the viewport left full height, has no such issue:
     content sits behind the bar at rest (confirmed via screenshot — the
     Save button and "Data" section label were visibly readable through/
     around the pill, not blocked by a wall), and can be scrolled fully
     clear of it.
  2. **Active tab: translucent highlight instead of solid fill.** Solid
     `colorScheme.secondary` + white text swapped for a 30%-alpha tint of
     the same color, with the accent carried by icon/text
     (`activeColor`/`textStyle`) instead of a filled block. Confirmed via
     `google_nav_bar`'s source that `tabBackgroundColor` already only
     paints for the currently-active tab (inactive tabs animate their fill
     to fully transparent internally) — no per-tab conditional needed,
     just a lower-alpha color. (The package also exposes a per-tab
     `shadow`/`tabShadow` prop, considered for the "or a subtle shadow"
     half of the ask, but `GNav` applies `tabShadow` to *every* tab
     uniformly regardless of active state, which would have put a faint
     shadow silhouette behind inactive icons too — skipped in favor of the
     translucency-only approach, which the ask named as sufficient on its
     own.)
  3. **Avatar shape: circle → rounded square.** `AvatarCircle` renamed to
     `AvatarTile` (`lib/widgets/avatar_circle.dart` →
     `lib/widgets/avatar_tile.dart`) since the old name would be actively
     misleading post-change. `radius` kept as the sizing parameter (half
     the tile's side) so call sites in Home and Settings didn't need
     other changes; corner radius is `radius * 0.6` (scales with size
     rather than a fixed pixel value). Selection ring switched from a
     circular border to a matching rounded-rect border; Home's avatar tap
     `InkWell` switched from `CircleBorder` to a matching
     `RoundedRectangleBorder` so the ripple doesn't visibly mismatch the
     new tile shape.

  All three verified on Home, Review, and Settings in both themes via the
  same temporary, untracked debug-harness technique as earlier rounds
  (deleted after use). Full test suite (48 tests) and `flutter analyze`
  clean after each commit.

## 2026-09-02

- **[Product]** v2.1 pivot: free/trial/paid split, replacing "everything free
  during early access" — full reasoning in `docs/prd-v2.md` §12. Short
  version: Topic Practice triggers a real Sonnet API call every session
  regardless of payment status, and a permanently free, unlimited Topic
  Practice scales cost directly with user count (~$90-270/mo at 100 DAU,
  ~$900-2,700/mo at 1,000 DAU on rough estimates — real token measurement
  still pending, §7.1). Ruled out a hard paywall in front of all value —
  would have meant nobody ever experiences the plain-language feedback 3/3
  usability testers praised, undercutting the one thing v2 launch is
  supposed to measure (§9). Landed on: a free, deterministic, no-LLM-eval
  "Daily Test" everyone gets forever, plus a time-boxed free trial of real
  Topic Practice for new users, converting to paid via standard App Store
  auto-renewable subscription mechanics.
- **[Product]** RevenueCat chosen over hand-rolling receipt validation/
  entitlement tracking — free under $2,500 tracked monthly revenue, well
  within reach for a while; also gives trial-to-paid conversion/churn
  reporting for free, which App Store Connect's own reporting doesn't do
  well and a solo PM needs.
- **[Product]** 3-day trial length, Ahmet's call after weighing the
  trade-off: shorter trials are a known "user forgets to cancel" growth
  lever (the ethically grayer reason 3-day trials are popular industry-
  wide), 7 days gives a fuller habit-formation window for what's meant to
  be a daily habit product. Chose 3.
- **[Product]** Daily Test's "why was this wrong" commentary designed to
  stay clear of multiple-choice: literal "you picked B, correct was A"
  framing requires closed-option UI, which `docs/prd.md` §2.2 Theme 1
  already closed out (5 of 7 users across two research rounds rejected
  MC). Landed on: free-text answer types stay (fill-in-the-blank/error-
  correction), with 2-3 predicted common-wrong-answers and pre-written
  comments generated alongside the question at generation time, matched
  by normalized string comparison at check time — feels personal, costs
  nothing extra since it rides on the one generation call.
- **[Product]** Correction made mid-session: the original "cohort/bucket"
  plan to make Daily Test generation scale-independent assumed a shared
  backend that doesn't exist — GrammarLens is guest-first/local-only
  (`prd-v2.md` §5) by deliberate design, so there's no server to generate
  once and serve to every device. Every device generates its own Daily
  Test regardless, which makes cohort-bucketing pointless (it saves
  nothing without sharing) but also means direct per-device
  personalization against the user's own local error profile is
  effectively free — simplified to that instead. The real cost lever is
  generation-once-per-day-per-device plus zero eval calls, not sharing.
- **[Engineering]** Nav bar: removed the `google_nav_bar` active-tab
  background block (two prior revision rounds tried to fix its alignment/
  padding against the floating pill and didn't land) in favor of icon-fill
  + accent color + bold label only, no background shape. A small active-
  state dot was added then removed the same day per feedback (over-
  decorated once seen on-device).
- **[Engineering]** Home cleanup: Streak Mode / Voice Practice tiles
  removed entirely (App Store 2.1 completeness risk for "coming soon"
  tiles that read as core features, plus redundant with the Premium
  screen's existing coming-soon list). Topic Practice became a single
  full-width card.
- **[Engineering]** RevenueCat scaffold: added `purchases_flutter`, new
  `SubscriptionService` mirroring `AnalyticsService`'s safe-no-op-until-
  configured pattern (the Firebase precedent) — `hasFullAccess`,
  `purchasePackage()`, `restorePurchases()`, all fail closed to `false`/
  an error state rather than crash with no RevenueCat account connected.
  Entitlement id `premium`, product id `grammarlens_premium_monthly` —
  placeholders until a real App Store Connect product exists.
- **[Engineering]** Daily Test data layer: new model + once-per-calendar-
  day-per-device generation (cached locally, new schema version),
  deterministic checking against the correct answer / common-wrong-answer
  set / generic fallback, unit-tested. `DailyTestScreen` +
  `DailyTestResultScreen` built reusing Topic Practice's existing UI
  patterns (keyboard-aware bottom button, header/answer-field kept in
  separate scroll regions, empty-answer ≠ wrong handling) rather than
  reinventing them; the result screen left an explicit extension slot for
  the paywall CTA, filled in later rather than rewritten. Wired into Home
  as a second real card. (Hit the already-known `ANTHROPIC_API_KEY` via
  `--dart-define` requirement here too — not a new issue, just newly hit
  testing this flow.)
- **[Engineering]** `PaywallScreen`: price/trial terms pulled live from
  RevenueCat's offering (not hardcoded), Restore Purchases, Privacy
  Policy/Terms links wired to empty `AppLinks` constants (no hosted pages
  exist yet — a real gap, not a placeholder standing in for one). First
  commit shipped without Restore Purchases or the legal links visible
  (caught from a review screenshot); a follow-up commit added both and
  tightened the layout. Premium/"Early Access" screen copy revised from
  "everything free during early access" to the actual free/trial/paid
  matrix.
- **[Engineering]** Full flow wiring: Home's Topic Practice card now
  reactively checks `SubscriptionService.hasFullAccess` via new
  `addAccessListener`/`removeAccessListener`, so a trial starting or
  expiring updates the card without an app restart; locked state reuses
  the old Voice Practice tile's lock-icon treatment and routes to
  `PaywallScreen`. `PaywallScreen` gained a "Maybe later" skip action and
  a context-dependent `onDone` callback. The first-launch Day-0 flow
  (Welcome → Onboarding → Daily Test → result-with-paywall-pitch → Home)
  required extending `FirstLaunchFlow`'s existing widget-swap state
  machine rather than using `Navigator.push`, to avoid breaking the
  reactive `home:` swap the app relies on — both exit paths (trial start
  or skip) land on Home; returning launches are unaffected. Bug found and
  fixed along the way: `sqflite_common_ffi` hangs indefinitely inside
  `testWidgets()`'s fake-async binding (works fine under plain `test()`)
  — worked around with an in-memory fake `StorageService` for the new
  integration test. 85 tests green, including a new
  `first_launch_flow_test.dart` driving the full Day-0 flow through both
  exits.
- **[Product]** Result: v2.1's free/trial/paid flow is functionally
  complete end-to-end. Three concrete pre-launch blockers remain, none of
  them code: no real RevenueCat/App Store Connect product connected, no
  Privacy Policy/Terms of Service pages exist yet, and a dedicated
  visual-polish pass across Daily Test/Paywall/Premium is still pending
  (deliberately deferred until the flow was functionally done).

## 2026-09-05

- **[Engineering]** Build-time config centralized, decided ahead of the
  planned Cloudflare Workers proxy migration (API key moving out of the
  client entirely, not yet started): rather than fix the immediate
  symptom (Daily Test throwing `ANTHROPIC_API_KEY is not set` on every IDE
  run) with a one-off workaround, consolidated all `String.fromEnvironment`
  reads behind a new `AppConfig` (`lib/config/app_config.dart`) so the
  proxy migration later only touches one file, not every call site. Four
  independent commits: (1) `AppConfig` itself (`anthropicApiKey`,
  `isConfigured`), `ClaudeService` reads through it instead of calling
  `String.fromEnvironment` directly, small new test; (2)
  `--dart-define-from-file` scheme — `config/dev.example.json` committed
  as the template, real `config/dev.json` gitignored, `.vscode/launch.json`
  committed wiring VS Code's Run/Debug to it (`.vscode/` itself stays
  gitignored via a `.vscode/*` / `!.vscode/launch.json` pair, since the
  rest of that folder is editor-local state); (3) the missing-key
  exception message rewritten to name the actual fix (copy
  `config/dev.example.json`, see README) instead of just repeating the
  bare `--dart-define` flag it already required; (4) a short README
  "Local setup" section, including the Xcode caveat found while checking
  this — a direct Xcode Run doesn't pass `--dart-define`/
  `--dart-define-from-file` flags at all, so the key still needs
  `flutter run` or the VS Code config. `subscription_service.dart`'s
  separate `REVENUECAT_API_KEY` read was deliberately left untouched —
  out of scope for this batch, and not a secrecy concern the way the
  Anthropic key is (RevenueCat's SDK key is meant to be public). `flutter
  analyze` and the full test suite (88 tests) clean after every commit.
- **[Product]** Ran a git-history secret scan as a standalone check (no
  code change): searched all 79 commits across all refs for the `sk-ant`
  pattern and for any committed file with an env/config/secret-like name.
  No real Anthropic API key has ever been committed — the only `sk-ant`
  hit is the placeholder string in this batch's own new README section,
  and the only env-like filename ever added is `config/dev.example.json`
  (this batch), which has only ever held an empty placeholder value.

## 2026-09-05 (continued)

- **[Engineering]** Bug found the first time Daily Test actually reached a
  real API call (the previous entry's config fix is what finally let it
  get that far): every generation crashed after a long loading spinner
  with `type 'Null' is not a subtype of type 'Map<String, dynamic>' in
  type cast`. Diagnosed by tracing the full generate → parse → save →
  read chain rather than guessing — root cause was a **schema mismatch
  in our own code**, not bad API data or a half-written cache row (the
  two hypotheses considered and ruled out in turn):
  - `ClaudeService.generateDailyTestQuestions`'s JSON schema asks the API
    for `id`/`type`/`context`/`instruction`/`hint` as flat sibling fields
    on each question, alongside `topicId`/`correctAnswer`/
    `commonWrongAnswers`. The API was returning exactly that shape.
  - `DailyTestQuestion.fromJson` (`lib/models/daily_test_question.dart`),
    however, expected those five fields nested under an `item` key —
    a shape the schema never asked for and the API never sent.
    `json['item']` was therefore always `null`, and casting it to
    `Map<String, dynamic>` crashed on every real generation call. Topic
    Practice's own generation never hit this: `PracticeItem.fromJson`
    there already reads the same flat shape directly, no wrapper
    assumed.
  - Confirmed hypothesis (b) — a half-generated set cached and read back
    broken — did not apply: `DailyTestService.getTodaysSet` awaits
    `generateDailyTestQuestions` fully before ever calling
    `saveDailyTestSet`, so the thrown parse exception propagated before
    anything reached storage. Nothing partial was ever written; this
    already held before the fix, and a new regression test
    (`daily_test_service_test.dart`) now locks it down explicitly with a
    `ClaudeService` fake that fails partway through generation, plus a
    doc comment on `getTodaysSet` stating the invariant so a future
    save-as-you-go refactor doesn't quietly reintroduce it.
  - Why the existing test suite missed this: `daily_test_service_test.dart`
    stubs `ClaudeService` entirely, so it never exercised the real
    `generateDailyTestQuestions` parsing path — the only path the bug
    lived in.

  Fixed across four commits: (1) made `DailyTestQuestion.fromJson`/
  `toJson` use the same flat shape as the actual request schema and the
  local cache — one schema instead of two silently drifting apart, no
  storage schema bump needed since the cache is a pure daily-regenerated
  cache, not data worth preserving across an update; (2) added
  `requireJsonField<T>` (`lib/utils/json_parsing.dart`), which fails with
  a message naming the missing/wrong-typed field instead of an opaque
  cast error, applied to `PracticeItem` and
  `DailyTestQuestion`/`CommonWrongAnswer`'s required fields — the parse
  chain this bug lived in; (3) a regression test
  (`daily_test_question_parsing_test.dart`) feeding a fixed JSON object
  shaped exactly like the real request schema straight into the parser,
  no network involved, plus a missing-field case and a round-trip check;
  (4) the failed-generation-never-cached invariant test and doc comment
  above. `flutter analyze` and the full test suite (92 tests) clean
  after each commit.

## 2026-09-05 (terminal ergonomics + debug entitlement override)

- **[Engineering]** Terminal-first completion of A1's config batch.
  `.vscode/launch.json` solved this for VS Code, but development on this
  project actually happens from the terminal / Claude Code, and retyping
  `--dart-define-from-file=config/dev.json` by hand every run isn't
  sustainable. Added `scripts/dev.sh` (executable, resolves the repo root
  from its own location so it works from any cwd, forwards extra args to
  `flutter run`) and rewrote README's "Local setup" section to lead with
  it — VS Code's launch config is now the documented *alternative*, not
  the only path. Also added an explicit note that release/TestFlight
  builds need the same flag (`flutter build ipa
  --dart-define-from-file=...`), which `flutter build ipa` alone won't
  warn about; the same class of mistake already happened once for a
  plain `flutter run` (2026-07-21 above).
- **[Product]** Debug-only entitlement override, decided ahead of doing
  any visual work on Topic Practice/Daily Test/Paywall: as a real free
  user by default, the developer couldn't reach or preview any gated
  screen without an actual RevenueCat subscription (none exists), and
  had no easy way to check what a free user actually sees either.
  Deliberately scoped to mirror what `SubscriptionService.hasFullAccess`
  already distinguishes — **exactly two states, not three**: RevenueCat
  entitlements are active or they aren't, and an active trial and a paid
  subscriber already collapse into the same boolean there (see
  `hasFullAccess`'s own doc comment) — there is no separate "trial" state
  anywhere in the app to preview. So the override is `bool?`
  (`null`/`false`/`true` → Real/Free/Full access), not a three-way enum
  invented for this.
- **[Engineering]** Implemented across four commits, smallest-first:
  1. `StorageService`: new `debug_settings` table (schema v10, same
     drop/recreate-on-upgrade convention as the rest of the schema),
     `get`/`setDebugAccessOverride` mirroring `getThemeMode`/
     `setThemeMode`'s single-row-table pattern exactly — no new storage
     dependency.
  2. `SubscriptionService`: `hasFullAccess` now checks
     `debugAccessOverride` first, so the override goes through the exact
     path every gated screen (Home's Topic Practice card, the paywall)
     already calls — no gating logic duplicated anywhere new.
     `setDebugAccessOverride` notifies every listener already registered
     via `addAccessListener` with the resulting value, the same thing a
     real RevenueCat entitlement change already does — reused, not
     reimplemented. Gated on a new `debugModeForTesting` static
     (`@visibleForTesting`, defaults to `kDebugMode`) rather than
     checking `kDebugMode` inline: every debug-override method checks
     this instead, so a test can flip it to simulate "as if this were a
     release build" and prove the override is a complete no-op —
     `flutter test` can't compile an actual release binary, so this is
     the seam that makes that guarantee testable at all. The real
     release-safety mechanism is still `kDebugMode` itself, a
     compile-time constant that folds to `false` in an actual release
     build and lets the Dart compiler eliminate everything behind it —
     this seam only lets the *logic* of that gate be exercised from a
     test, it doesn't replace the compile-time elimination.
  3. `SettingsScreen`: new "Developer" section, rendered only
     `if (kDebugMode)`, a `SegmentedButton` (Real/Free/Full access)
     mapped onto the `bool?` override. The initial selection reads
     `subscriptionService.debugAccessOverride` directly (not storage
     again) so it can never show something SubscriptionService isn't
     actually enforcing.
  4. `app.dart`: loads the persisted override into `SubscriptionService`
     at startup (debug builds only, same fail-open-on-storage-error
     posture as the existing theme/profile loads) so a developer's prior
     choice takes effect before Home ever checks `hasFullAccess` — not
     only after Settings happens to be reopened.

  With the override off, `hasFullAccess` is bit-for-bit the same code
  path as before this batch. `flutter analyze` and the full test suite
  (109 tests, including a dedicated `subscription_service_debug_override_test.dart`
  covering the release-simulation case) clean after every commit.

## 2026-09-05 (message/error behavior — visual polish is a separate, later pass)

- **[Engineering]** Messages that never went away, across the whole app:
  SnackBars stuck on screen, their own Dismiss action not working, and
  surviving navigation to a different screen. Two distinct root causes,
  both real, not one:
  1. **A SnackBar with an action defaults `persist` to `true`**
     (`SnackBar`'s own doc comment / `snack_bar.dart` source: `persist =
     persist ?? action != null`) — meaning `error_banner.dart`'s original
     "add a Dismiss action so a 10s-duration error is actually readable"
     fix silently disabled auto-dismiss entirely, regardless of the
     duration set. This is the real reason messages never went away on
     their own — not a queuing artifact, the duration was never honored
     to begin with. Found by reading Flutter's own scaffold.dart/
     snack_bar.dart source after a widget test kept failing in a way that
     made no sense otherwise (a plain `pump(duration)` + `pumpAndSettle()`
     worked with no action attached, and stopped working the moment one
     was added — regardless of what that action's `onPressed` did).
  2. `MaterialApp` provides exactly one `ScaffoldMessenger` for the whole
     app (every `Scaffold` below it shares that same one), so a message
     shown on one screen visually survives navigating to another (no
     per-route scoping) and a repeated `showSnackBar` call enqueues
     rather than replaces. The same failure mode had already forced one
     call site (Streak/Voice's "coming soon" message) off SnackBar
     entirely once before, onto a dialog (2026-08-24 above) — this fixes
     it generally instead of moving each offending call site one at a
     time.

  Fixed with a single `AppMessenger` helper (`lib/utils/app_messenger.dart`)
  that every existing call site now routes through — `error_banner.dart`
  retired, no parallel path left: a `scaffoldMessengerKey` +
  `NavigatorObserver` wired into `MaterialApp` (`app.dart`) so a route
  change clears a lingering message; `AppMessenger.show` always clears
  before showing so a repeat call replaces rather than stacks; and
  `persist: false` set explicitly so the fixed duration is actually
  honored despite the Dismiss action. Bottom-nav tab switches aren't
  Navigator routes (an `IndexedStack` swap), so app.dart's new
  `_switchTab` clears directly before flipping `_tabIndex`, rather than
  relying on the `NavigatorObserver`, which would never see it. New
  `app_messenger_test.dart` covers all four guarantees (auto-dismiss,
  Dismiss actually closing it, a Navigator push/pop clearing a lingering
  message, and a repeat trigger replacing rather than queuing) end to
  end through a real `MaterialApp`/`Navigator`, not by inspecting
  internals.
- **[Product]** Daily Test's load failure used to surface as a raw
  SnackBar (a type-cast error, an API-key message — whatever the
  underlying exception happened to say) and then leave the screen
  entirely, via the same `_leave()` call every other exit path used —
  hitting a first-time user mid-Day-0-flow with a scary error and no way
  to retry. Given its own in-screen error state instead: reuses
  `EmptyState`'s existing icon+title/description+CTA pattern (deliberately
  not a new visual treatment — a dedicated visual-polish pass is planned
  separately and this batch is explicitly behavior-only) with one human
  sentence and a "Try again" button that calls `_load()` again. The raw
  exception string is shown only `if (kDebugMode)`, directly below the
  human sentence — never in a release build. AppBar title/progress-bar
  conditions switched from checking `!_loading` to checking
  `_dailyTestSet != null`, since the error state also has `_loading ==
  false` but nothing to read `.questions.length` from. New
  `daily_test_screen_test.dart` (an in-memory fake `StorageService`, same
  shape as `first_launch_flow_test.dart`'s own — real
  `sqflite_common_ffi` hangs inside `testWidgets()`'s fake-async binding,
  a landmine that file already hit and documented) drives a flaky fake
  `ClaudeService` through: the error state itself, "Try again" actually
  re-invoking generation, a second failure not crashing, the debug-only
  detail text, and — the invariant locked down last batch — that a
  failed attempt is never cached as today's test, only a real success is.
- **[Engineering]** `StorageService.resetOnboarding` (debug-only): deletes
  the saved profile so `getUserProfile()` is null again — the app's only
  "onboarding complete" signal — without touching practice history,
  theme, or daily caches. Deliberately the opposite scope of the
  existing `resetProgressData` (keeps identity, clears history; this one
  clears only identity). Wired into Settings' "Developer" section
  (alongside A2's entitlement override) as a "Reset first-launch state"
  button, `if (kDebugMode)`-gated the same way — needed to re-trigger the
  Day-0 flow for the upcoming visual-polish pass without reinstalling the
  app each time. Deliberately no confirmation dialog, unlike "Reset
  progress data" right below it: this is a fast, repeatable developer
  action expected to get tapped a lot during that pass, not a real user
  giving up real progress. `app.dart` wires the callback to
  `setState(() => _profile = null)`, the same signal a null profile
  already means everywhere else in the app.
- **[Product]** `flutter analyze` and the full test suite (126 tests)
  clean after every commit in this batch.

## 2026-09-05 (rename: "AI Voice Practice" → "AI Practice Partner")

- **[Product]** Renamed the not-yet-built speaking-mode feature from "AI
  Voice Practice" to "AI Practice Partner" everywhere it's still a live,
  current-state name: the Premium/Early Access screen's coming-soon tile
  (`lib/screens/premium_screen.dart`), its test
  (`premium_screen_test.dart`), and every place `docs/prd-v2.md`/
  `docs/roadmap.md` describe it as a current or still-planned feature.
  Decision: a benefit-focused name ("a practice partner") reads better
  for a coming-soon marketing tile than a name that just states the
  underlying tech ("voice"). The feature itself is still not built — the
  "Coming soon" badge is untouched, nothing about scope or timeline
  changed here, only the label.
  - Deliberately left alone: `docs/build-log.md`'s own past entries
    (this file is a chronological record, not rewritten after the fact —
    they correctly describe what the feature was called *at the time*),
    and a handful of code comments/tests in `home_screen.dart`,
    `analytics_service.dart`, and `home_screen_test.dart` that explicitly
    describe the *old, already-removed* Home grid tile named "Voice
    Practice" (see 2026-09-02 above) — renaming those would misdescribe
    history the same way editing build-log would.
  - Also left alone: the "Streak/Voice" shorthand used in a few places
    in `docs/prd-v2.md`/`docs/roadmap.md` as a compact stand-in for
    "Streak Mode and [this feature]" — not a literal instance of the
    feature's own name, and "Streak/AI Practice Partner" wouldn't read
    as a shorthand at all.

## 2026-09-05 (v2.2 structure batch: Premium screen merge, 7-day trial,
two-plan pricing, disclosure gate)

- **[Product]** `docs/design-audit.md` (new) and `docs/prd-v2.md` §13
  were authored outside this session, ahead of this batch — a
  screen-by-screen review of the app as it looked on device, split into
  system-level causes, screen-specific defects, and taste (only the
  first two justify code changes), plus the decisions it produced.
  Committed as written, not rewritten. This batch implements §13's
  **B-structure** half only (§10.1/roadmap.md's own split): the Premium
  screen merge, the 7-day trial, two-plan pricing, the disclosure gate,
  and pulling unbuilt features off the purchase surface. Home's "today"
  screen rework, the nav-bar overlap fix, the Review duplicate-label
  bug, and demoting Skip on Daily Test are **not** in this batch —
  separate work, tracked in `docs/roadmap.md`.
- **[Engineering]** Merged the Early Access and Paywall screens into one
  `PremiumScreen` (PRD v2 §13.1) across two commits: the free/trial/paid
  table (Early Access's content) followed by the purchase block, price,
  and required disclosure (Paywall's content), initially still a single
  package the way Paywall always worked, then upgraded to a real
  monthly/annual picker. `PaywallScreen` is deleted; every caller (Home's
  locked Topic Practice card and its own Premium row, the Day-0 pitch in
  `first_launch_flow.dart`) now pushes `PremiumScreen`. "Early Access" is
  retired everywhere it named this screen — the AppBar title (now
  "Premium", also fixing Paywall's own AppBar bug where it read "Topic
  Practice"), Home's banner (renamed `_PremiumBanner`),
  `AnalyticsService.modeEarlyAccess` (now `modePremium`, value
  `"premium"`) — while deliberately left alone wherever it names the
  *already-removed* Home grid tile from 2026-09-02, the same
  don't-rewrite-history reasoning as the rename batch above. New
  `PremiumScreen.sourceContext` (nullable): mechanism for a future caller
  to open this screen already naming what prompted it (a specific weak
  spot, per PRD v2 §13.5) — no caller passes a value yet, mechanism only.
- **[Engineering]** Replaced the 3-day trial with 7 days from a single
  source: `SubscriptionService.trialLengthDays`, read by Home's locked
  card, the free/trial/paid table, and the Day-0 pitch — the one place
  "7" is written by hand, so it can't drift between them. The
  purchase/disclosure block itself still prefers the *live* package's
  own `introductoryPrice` over this constant wherever a real product
  exists (unchanged behavior, already correct) — the constant is
  specifically the fallback for copy that has no package to read from.
  A mismatch between what's displayed and what's actually configured on
  App Store Connect is a review rejection reason, not a preference.
- **[Product]** Two-plan pricing (PRD v2 §13.3): monthly and annual,
  annual preselected, the annual plan's big figure showing its
  per-month equivalent with the real annual total underneath and a
  "Save X%" badge. Every figure is read from the two real
  `Package.storeProduct`s — the per-month equivalent is
  `StoreProduct.pricePerMonth`/`pricePerMonthString`, which RevenueCat/
  StoreKit itself computes and formats in the viewer's currency from the
  real annual price (used directly rather than reimplementing currency
  formatting, which risks assuming a "$" prefix that breaks for every
  other currency); the savings percentage compares that figure against
  the real monthly product's price. An offering with only one of the two
  plans configured is treated the same as no offering at all — the
  existing honest "unavailable" state, not a picker with one dead
  option. No invented social proof anywhere on the screen.
- **[Product]** Nothing unbuilt is sold (PRD v2 §13.4): "Unlimited Streak
  Mode" and "AI Practice Partner", both still just "Coming soon" tags on
  the old Early Access screen, are gone from the merged Premium screen
  entirely — that screen now takes money, and Apple expects advertised
  subscription features to actually exist.
- **[Engineering]** The required App Store disclosure block (trial
  length, price after it, renewal period, auto-renews-unless-cancelled,
  Privacy/Terms links) already existed on the old Paywall screen,
  generated from real product data — ported unchanged. Added a real
  pre-submission gate for the one known gap it can't close on its own
  (`AppLinks`' Privacy Policy/Terms URLs still being empty, a known
  launch blocker): `test/app_links_test.dart` is a `skip()`'d test
  asserting those URLs are non-empty, with a loud reason printed on
  every test run, so it can't be silently forgotten without permanently
  turning the suite red (which just trains everyone to ignore red);
  `scripts/preflight.sh` is the actual gate, run right before
  `flutter build ipa` per README's updated Local setup section, exiting
  non-zero naming exactly what's still missing. The existing green
  regression test (legal links render disabled, not dead-but-clickable,
  while the URLs are empty) stays as a separate, permanent test.
- **[Product]** `flutter analyze` and the full test suite (130 passing,
  1 deliberately skipped with a printed reason) clean after every
  commit in this batch.

## 2026-09-05 (Home rebuilt as a "today" screen, PRD v2 §13.5)

- **[Product]** Verified from code, before writing anything, per the
  task's own request: does Daily Test feed the error profile the same
  way Topic Practice does? No.
  `StorageService.insertErrors` — the only write path into
  `error_entries`, which `getWeakSpots` reads — is called from exactly
  one place in the whole codebase, `ResultsScreen._saveErrors` (Topic
  Practice's results screen). `DailyTestService`/
  `DailyTestResultScreen` only ever *read* `getWeakSpots` (to bias
  which topics Daily Test generates), never write to it. Consequence: a
  user who has never had Topic Practice access will never accumulate
  weak spots — Topic Practice is the sole source. Home's weak-spots
  section (item 4 below) genuinely won't render for such a user, not
  "locked", just empty, per its own no-empty-state rule. It *is* real
  and reachable for a user whose trial has since expired but who
  generated weak spots while it was active — that's the actual case
  the "locked row → Premium naming it" behavior serves.
- **[Engineering]** A second, related gap found while tracing this, not
  asked but directly blocking item 2 as written: `daily_test_sets`
  persisted only the question set and a completion timestamp, never
  the user's answers or a score — `DailyTestResultScreen` computed
  everything from an in-memory answers map that vanished once the
  session ended. "Existing data" alone could say whether today's test
  was done, but not what the score was, and there was nothing to
  reconstruct "view the result again" from. Fixed with the minimal
  addition actually needed, not a new tracking system: one nullable
  `answers_json` column on the same `daily_test_sets` row (schema
  v10 → v11, same drop/recreate convention as the rest of the schema).
  `StorageService.markDailyTestCompleted`/`DailyTestService.markCompleted`
  now take the answers map alongside the timestamp;
  `DailyTestResultScreen` skips re-marking completion when reopened
  against an already-completed set (a view-again, not a fresh finish)
  instead of re-writing the same data every time it's viewed. New
  `computeDailyTestScore` (`answer_matching.dart`) gives Home's summary
  an aggregate-only score without duplicating
  `DailyTestResultScreen`'s own per-item detail logic.
- **[Engineering]** Onboarding now assigns `Avatar.random()` when
  building the profile, instead of leaving it null — every new user
  used to see the generic placeholder glyph on Home despite eight
  stock avatars existing, since nobody saw one of them until they
  visited Settings. No schema change: `user_profile.avatar` has been
  nullable since schema v8; this only changes what gets written into
  it. Settings' existing picker still changes it any time.
  `Avatar.random([Random?])` takes an injectable `Random` for
  deterministic tests.
- **[Product]** Home rebuilt from a mode-selection menu into a "today"
  screen (PRD v2 §13.5): two practice cards and a banner, half the
  screen empty since Streak Mode/Voice Practice were removed. Not
  fixed by restoring those cards — they were removed for being dead
  coming-soon tiles, and refilling that space with cards for features
  that don't exist would repeat exactly the mistake removing them
  fixed (`docs/design-audit.md`). The actual gap: Home already had real
  data (today's Daily Test state, the error profile) and showed none
  of it.
  - **Today** (largest, topmost block): Daily Test's real state, read
    directly from `StorageService.getDailyTestSetForToday()` — never
    triggers generation itself. Not solved: an invitation, tapping
    opens Daily Test. Solved: the score plus "new test tomorrow" and a
    tap that replays the existing `DailyTestResultScreen` with the
    persisted answers (see the schema addition above) rather than a
    new screen.
  - **Topic Practice**: unchanged behavior, locked/unlocked as before.
  - **Your weak spots**: the 2-3 most frequent
    (`getWeakSpots(limit: 3, sortOrder: frequent)`, same aggregation
    Review's own "Most frequent" sort already uses). No empty state —
    Review already covers "no weak spots yet", so the section simply
    doesn't render when there are none, per the finding above. Locked
    for a free user; tapping a locked row opens `PremiumScreen` naming
    that weak spot via `sourceContext` — the first real caller of the
    mechanism added in the Premium-screen-merge batch, unused until
    now.
  - **Premium row**: shown only to a free user, demoted from a
    solid-fill banner to a single quiet line (no Card, no fill, no
    elevation) — that treatment made sense when Premium was one of
    only three things on the screen, not once Home leads with real
    data above it.
  - Entitlement transitions still flow through the existing
    `addAccessListener` mechanism, untouched — Topic Practice, the
    weak-spot rows, and the Premium row's visibility all still update
    live without a restart.
  - Noted, not fixed, out of scope for this batch: Review's own
    weak-spot → "Practice this" flow (`practice_launch.dart`) has no
    entitlement check at all — a free user can already reach a real,
    billed Topic Practice generation through Review today, bounded
    only by the daily session cap, not by `hasFullAccess`. Home's new
    weak-spot row is correctly gated per this batch's spec; Review's
    equivalent path predates it and isn't touched here.
- **[Product]** `flutter analyze` and the full test suite (142 passing,
  1 deliberately skipped with a printed reason) clean after every
  commit in this batch.

## 2026-09-05 (Daily Test now feeds the error profile)

- **[Product]** Pre-check, per the task's own request: is "Daily Test
  mistakes don't feed the error profile" a conscious, documented
  decision? Searched `build-log.md`, `prd.md`, and `prd-v2.md` for any
  written rationale. None exists — the gap was found and *noted* in
  the entry directly above this one ("Consequence: a user who has
  never had Topic Practice access will never accumulate weak
  spots... `DailyTestService`/`DailyTestResultScreen` only ever *read*
  `getWeakSpots`, never write to it"), but noting a gap is not the
  same as deciding it should stay a gap, and nothing in any doc argues
  for that. So: not a conscious decision, proceeding to fix it.
  Decision made now, to close that gap: the free tier diagnoses, the
  paid tier treats. Daily Test is free and accumulates the user's weak
  spots; targeted practice on those weak spots is Topic Practice,
  which is subscription-gated. This way the user sees their own
  mistakes before paying, rather than a free tier that produces a
  score with no lasting record and a paid tier that's the only thing
  that ever populates Review.
- **[Engineering]** Implementation, deliberately not a second
  parallel-write path: `ErrorEntry` gained a `source` field
  (`ErrorSource.topicPractice` / `.dailyTest`, schema v11 → v12,
  `DEFAULT 'topic_practice'` since every row written before this
  column existed really was one) so a stored mistake's origin is
  distinguishable — not used by any reader yet, but the task
  anticipated needing it later. `DailyTestResultScreen` now writes
  wrong (never skipped — the existing empty-answer-isn't-an-error rule
  is unchanged) answers through the exact same
  `StorageService.insertErrors` call `ResultsScreen._saveErrors`
  already uses (via a new `DailyTestService.recordErrors` passthrough),
  not a second write path — `getWeakSpots`' aggregation was already
  source-agnostic (`GROUP BY topic_id, error_type`) and stays that way,
  so both flows feed one unified weak-spot view. Guarded on the same
  "is this a fresh finish, not a re-view" check `_markCompleted`
  already had, so reopening an already-completed set (Home's "view
  result again") doesn't re-log the same mistakes and inflate their
  frequency.
  Daily Test has no LLM scoring call, so its records are honestly
  thinner than Topic Practice's, not padded to look equivalent:
  `explanation` is set to `AnswerMatchResult.comment` exactly —
  non-null only when the wrong answer matched a predicted common
  mistake with a real pre-written comment, null otherwise. Never the
  screen's own generic "Not quite — here's the correct answer." display
  fallback, and never an invented explanation from an extra LLM call
  made just to fill the field. `errorType` falls back to the
  question's `topicId`, since Daily Test has no finer per-mistake
  classification the way Topic Practice's LLM scoring produces one —
  the coarsest true category available, not a fabricated finer one.
  Tests: a wrong Daily Test answer is written and tagged
  `ErrorSource.dailyTest`; a skipped one is not; a match with a real
  comment keeps it; a match with none stays null (and is asserted to
  not contain the UI's own fallback text); reopening a completed set
  writes nothing a second time; both sources aggregate into the same
  `WeakSpot` when topic and error type match.
- **[Product]** `flutter analyze` and the full test suite (154
  passing, 1 deliberately skipped) clean after every commit in this
  batch.

## 2026-09-05 (Home's Premium row: readable contrast + benefit line)

- **[Engineering]** Fixed: Home's Premium row was near-invisible —
  pale gray text on the orange page background, the same contrast
  defect `docs/design-audit.md` already flagged elsewhere. Root cause:
  the row uses `colorScheme.onSurfaceVariant`, a muted gray meant for
  text on a neutral surface (a Card), but this row deliberately has no
  Card of its own and sits directly on the scaffold — which in light
  mode is the vivid orange `primary` (see `theme.dart`'s role
  mapping). That pairing measures ~3.6:1, failing AA for body text.
  Fixed by switching to `theme.appBarTheme.foregroundColor` — the
  color the app bar already uses for content on this same background
  (`onPrimary` in light mode, contrast-checked in `theme.dart`;
  `onSurface` in dark mode, where the scaffold isn't orange) — rather
  than inventing a third color role.
  Also now states what Premium actually offers ("Unlock targeted
  practice on your weak spots") instead of just the word "Premium",
  matching `PremiumScreen`'s own pitch-copy tone. Still a plain row —
  no Card, no fill, no elevation — so it stays quieter than the Today
  card above it. This is a readability fix only; the row gets a fuller
  visual-polish pass later.
- **[Product]** `flutter analyze` and the full test suite (156
  passing, 1 deliberately skipped) clean after this commit.

## 2026-09-05 (B-structure batch: nav bar clipping, duplicate weak-spot
label, wrong-field card title, Skip demotion)

Four items from `docs/design-audit.md`'s B-structure list
(`docs/roadmap.md` §2), one shared mechanism/widget per item rather than
per-screen patches, each landed as its own commit.

- **[Engineering] Nav bar overlapping scrollable content (S4).** Every
  tab screen (Home, Review, Settings) padded its scroll view by a fixed
  guessed constant (`navBarClearance = 110`,
  `lib/utils/layout_constants.dart`) meant to clear the floating nav
  bar. The guess didn't actually match the bar's real footprint — its
  own visual chrome plus the device's bottom safe-area inset, which
  varies by device — closely enough, so on some devices content stayed
  clipped behind the bar even scrolled all the way to the end: Home's
  Premium row's bottom half, Settings' Save button and "Data" heading.
  Fixed with one mechanism instead of three guesses: extracted the
  floating nav bar (previously built inline in `app.dart`) into
  `FloatingNavShell` (`lib/widgets/floating_nav_shell.dart`), which
  measures the bar's actual laid-out height via a `GlobalKey` after
  every frame that could change it and publishes that number through a
  `NavBarClearance` `InheritedWidget`. The three tab screens now read
  `NavBarClearance.of(context)` instead of the old constant, which is
  removed along with `layout_constants.dart`. Tests scroll a tab's
  content to its absolute end on a simulated device with a real
  safe-area inset and assert nothing is left behind the bar — the exact
  case the old fixed guess got wrong.

- **[Engineering] Duplicated topic label and wrong-field card title on
  weak spots.** Reported before changing anything, per the task:
  `home_screen.dart`'s `_WeakSpotRow` and `review_screen.dart`'s inline
  card were two separate, already-drifted copies of the same layout,
  both building the subtitle as `'${topic.title} ·
  ${humanizeSlug(spot.errorType)}'`. For a Daily Test-sourced weak spot,
  `spot.errorType` *is* `topic.id.name` (Daily Test has no finer
  per-mistake classification than its topic — see `ErrorSource`'s doc
  comment, 2026-09-05 batch above), and `humanizeSlug` is specifically
  built (its "vs" → "vs." rule) to turn that id back into the exact same
  string as `topic.title` — so for such a record the two halves of that
  label were never two different facts; printing both printed the same
  fact twice ("Gerund vs. Infinitive · Gerund vs. Infinitive"). The
  card's title had a related bug: `spot.latestExplanation ??
  humanizeSlug(spot.errorType)` meant a Topic Practice record (real
  explanation) showed a truncated mid-sentence fragment of that
  explanation as its title, while a Daily Test record showed the
  topic/error-type name only because that branch happened to be the
  fallback, not by design.
  Fixed both by extracting the shared `WeakSpotCard`
  (`lib/widgets/weak_spot_card.dart`) — the duplication is exactly how
  the two copies drifted in the first place — and changing what each
  part shows: title is always `humanizeSlug(spot.errorType)`, which is
  never less specific than the topic (Topic Practice's errorType is a
  finer classification under it; Daily Test's errorType is the topic id
  itself), with the explanation moved to its own line in the body,
  never standing in for the title. The topic-name subtitle renders only
  when it differs from the title, so a Daily Test record's card shows
  the topic name once, not twice. Tested with a record shaped like each
  source.

- **[Product] Skip demoted from primary on question screens (D3).** On
  both `DailyTestScreen` and `PracticeScreen`, the single primary
  `FilledButton` doubled as "Skip" whenever the answer field was empty —
  the biggest, most filled control on the screen invited abandoning the
  question (`docs/design-audit.md`: two consecutive audit runs on Daily
  Test finished 0/5 correct, 5 skipped). Fixed with one shared widget,
  `PracticeStepFooter` (`lib/widgets/practice_step_footer.dart`, the
  bottom-button row was previously identical inline code in both
  screens): the primary button is always Submit/Next/Finish, never
  "Skip", and disabled while the field is empty — including on the last
  question, which previously stayed a big enabled Submit/Finish even
  unanswered. Skip is its own quiet `TextButton` below the primary row,
  always present rather than conditionally shown, reachable but not
  inviting. The disabled primary button uses an explicit
  `surfaceContainerHighest`/`onSurfaceVariant` pairing (the same one
  `_PracticeModeCard`'s locked state already uses) instead of Material's
  default translucent disabled treatment, which — composited over this
  app's orange scaffold — is exactly what made onboarding's disabled
  "Continue" nearly invisible; an unstyled Skip `TextButton` would have
  repeated the Restore Purchases orange-on-orange bug the same way, so
  both are explicit. Confirmed the same bug pattern existed verbatim on
  Topic Practice's question screen (identical `_primaryLabel`/
  `_currentHasAnswer`/`_advance` shape) and applied the same fix there,
  per the task's own instruction to check before assuming Daily Test was
  the only place it applied.

- **[Product]** `flutter analyze` and the full test suite (176 passing,
  1 deliberately skipped) clean after every commit in this batch.

## 2026-09-06 (Anthropic API key moved behind a Cloudflare Workers proxy)

Closes the "API key safety" pre-launch blocker (`docs/roadmap.md`,
decision taken 2026-09-05): the key compiled into the shipped binary via
`--dart-define` is extractable from any built app. Cloudflare account
created, `wrangler login` done, this batch builds and deploys the proxy
and rewires the client to it.

- **[Product] Why operation-based, not a forwarding proxy — the actual
  design decision here.** A forwarding proxy (client sends the same
  Anthropic-shaped request, proxy just reattaches the key) would have
  been far less code, but it wouldn't have closed the blocker it exists
  to close: the request today (model, system prompt, JSON schema,
  `max_tokens`) is built entirely client-side, so a forwarding proxy
  still lets anything holding the app token send an arbitrary system
  prompt and arbitrary `max_tokens` through a real API key — the key
  would be safe from static extraction but not from a client that's been
  decompiled or simply reverse-engineered by watching its traffic. It
  also can't validate anything meaningful (a "request" is just an opaque
  blob to forward) and can't reason about cost per operation, since it
  has no concept of what operation is even happening.
  Operation-based means the client sends a named operation
  (`generate_practice_set` / `generate_daily_test` / `score_answers`)
  and a small structured payload — a topic id, a count, a device id, a
  list of weak-spot `{topicId, frequency}` pairs, or already-extracted
  item `{id, type, prompt, userAnswer}` fields — and the proxy itself
  owns the model, every system prompt, every JSON schema, and
  `max_tokens`, all ported as-is from `ClaudeService` (scanned the
  actual call sites first, per the task's own instruction — these three
  are the complete list; all three went through one `_post` method).
  This is what actually makes the rest of the design possible: strict
  per-operation field validation (unexpected fields rejected, not
  ignored), a fixed known topic-id list so the client can never inject
  its own title/description text into a prompt, and a quota that means
  something (bounding real operations, not opaque bytes). A forwarding
  proxy could do none of that.

- **[Engineering] The proxy itself** (`proxy/`, its own `wrangler.jsonc`/
  `package.json`, not part of the Flutter build):
  - `src/auth.ts`: a build-time app token in an `x-grammarlens-token`
    header, constant-time compared. Known extractable from a shipped
    binary like any client-side value — filters casual/automated
    scanning, explicitly not the sole defense.
  - `src/validation.ts`: strict allowlist per operation, string/array
    size caps, topic ids checked against `src/topics.ts` (mirrors
    `lib/data/topics.dart` — duplicated on purpose, not shared, since
    this is a separate deployable with no access to the Dart source).
  - `src/quota.ts`: per-device and global daily caps in Workers KV,
    reserved *before* the Anthropic call (counts the attempt, not just
    a success — that's what actually bounds spend). Documented
    non-atomic tradeoff (`proxy/README.md`): two near-simultaneous
    requests can both read the same pre-increment count. Accepted at
    this project's traffic scale, not a Durable Object problem yet.
  - `src/anthropic.ts`: never forwards Anthropic's raw error body to the
    client — every failure maps to a generic `upstream_error`, with
    detail logged server-side only (`wrangler tail`).
  - Tested with `@cloudflare/vitest-pool-workers` (real Workers runtime
    via Miniflare, not a Node approximation): auth, per-operation
    validation, quota (device cap, global cap, UTC-day reset), and the
    full fetch handler with Anthropic's own call mocked — including a
    test asserting the client's `deviceId` and app token never leak
    into the request Anthropic actually receives. 39 tests, `tsc
    --noEmit` clean.

- **[Engineering] The Flutter side.** `AppConfig` no longer holds an API
  key at all — just `proxyBaseUrl`/`appToken`. `ClaudeService` is now a
  thin client: build the small payload, POST to the proxy, parse the
  same `{items}`/`{questions}`/`{feedback}` shape Anthropic always
  returned (the proxy forwards that shape verbatim on success, so this
  parsing code didn't need to change at all). `ClaudeApiException`
  gained a `kind` (`ClaudeApiErrorKind`) so a screen can special-case
  what it needs without knowing the proxy's error-code strings;
  `DailyTestScreen`'s error state now shows accurate copy for
  quota-exceeded specifically (no "check your connection" — nothing is
  wrong with the connection and retrying can't succeed until tomorrow;
  no "Try again" CTA for the same reason). Added
  `StorageService.getOrCreateDeviceId` (schema v13): a random,
  app-generated id, never a real device attribute — anonymous by
  construction, not just by policy — deliberately *not* dropped on a
  future schema bump the way every other table here is, since losing it
  on an unrelated change would reset a real install's quota identity
  more often than intended.

- **[Engineering] Dev workflow.** No second Anthropic key went back into
  the app for local development. `scripts/dev.sh` now starts the proxy
  locally too (`wrangler dev`, backgrounded, skipped if something's
  already listening on its port) before running `flutter run` — one
  command for both halves. A developer's own Anthropic key now only
  ever needs to exist in one place on a dev machine:
  `proxy/.dev.vars`. `scripts/preflight.sh` gained the requested check:
  a release build's `config/prod.json` must exist with a non-empty
  `PROXY_BASE_URL` and `APP_TOKEN`, same "missing this silently breaks
  every API call in the shipped build" reasoning the existing AppLinks
  check already used.

- **[Product] Deployed and verified end-to-end on-device**, with one
  environment-specific wrinkle worth recording honestly: this sandbox's
  network egress blocks Cloudflare's Workers anycast IP range outright
  (confirmed by DNS resolving `grammarlens-proxy.aetayfur78.workers.dev`
  correctly but a raw TCP connect to the resolved IP on 443 timing out,
  from both `curl` in this shell and the iOS Simulator itself — not a
  DNS or app-level problem, a network-level one specific to this
  sandbox). Cloudflare's own control-plane API (a different host) was
  reachable throughout, so `wrangler secret put`
  `ANTHROPIC_API_KEY`/`APP_TOKEN`, `wrangler deploy`, and `wrangler
  deployments list` all completed and confirm the Worker is live.
  For the actual on-device round trip, verified instead against
  `wrangler dev` running locally with the real Anthropic key (same
  source `wrangler deploy` just shipped, exercised on localhost instead
  of the blocked `workers.dev` hostname) from the real iOS Simulator
  app, via a temporary hook in `main()` calling the three real
  `ClaudeService` methods directly with real `StorageService`/
  `AppConfig` — deliberately not a fake harness screen, the actual
  production call sites, removed after this verification (no diff left
  in `lib/main.dart`). Confirmed on-device: `generatePracticeSet`,
  `scoreAnswers`, and `generateDailyTestQuestions` all round-tripped
  successfully; then, with `DEVICE_DAILY_LIMIT` temporarily overridden
  to 2 (via `wrangler dev --var`, never touching the committed
  `wrangler.jsonc`) and that device's count already past it from the
  successful run above, the next call correctly threw
  `ClaudeApiException` with `kind: ClaudeApiErrorKind.quotaExceeded` and
  the clean "You've reached today's practice limit..." message — proving
  the real device → real Worker → real KV quota path end-to-end. The
  corresponding UI (`DailyTestScreen`'s quota-specific empty state) is
  covered by its own widget tests rather than an interactive screenshot
  here, since this environment has no tap-automation path into a real
  running simulator (the same constraint noted in earlier "temporary
  debug harness" entries above).

- **[Product]** `flutter analyze` and the full test suite (191 passing,
  1 deliberately skipped) clean; proxy `npm test` (39 passing) and `npm
  run typecheck` clean.

## 2026-09-07 (proxy on a permanent custom domain; AppLinks filled in; legal
links actually open)

Ahmet bought `ahmettayfur.com` through Cloudflare Registrar (same
Cloudflare account, same DNS zone) specifically so the proxy could sit on
a permanent hostname instead of the `workers.dev` subdomain the previous
batch shipped with. The Cloudflare dashboard couldn't attach the domain
yet (zone too new for the UI to find it), so this was done via
`wrangler` directly, per explicit instruction not to attempt any
workaround (a manual DNS record, a different hostname) if that hit the
same "zone not found" wall — it didn't.

- **[Engineering] `api.ahmettayfur.com` is now the proxy's permanent
  address.** `proxy/wrangler.jsonc` gained a `routes` entry
  (`{ "pattern": "api.ahmettayfur.com", "custom_domain": true }`) —
  `custom_domain: true` is what makes Cloudflare provision the DNS
  record and SSL cert itself on deploy, rather than a plain route
  pattern that expects the record to already exist. `wrangler deploy`
  completed with no zone error and the domain confirmed live
  (`curl https://api.ahmettayfur.com/health` → `ok`). Deliberately
  scoped to only the `api` subdomain, never the apex or `www` — both
  independently re-confirmed still serving Ahmet's existing site
  (200/301) after the deploy, untouched.
- **[Engineering] A side effect the deploy itself surfaced, not
  something planned going in:** adding a `routes` entry makes Wrangler
  default `workers_dev` to disabled unless explicitly set to `true` —
  so the previous `grammarlens-proxy.aetayfur78.workers.dev` address
  (confirmed dead by a timed-out `curl` right after) stopped working
  the moment the custom domain went live. `config/prod.json` was still
  pointing at that address, so it — and its template
  `config/prod.example.json` — were updated to `api.ahmettayfur.com`
  too, even though the task only named the dev configs: leaving prod
  on a dead route was a real regression, not a scope judgment call.
- **[Product/Engineering] `config/dev.json`, `config/dev.example.json`,
  and README's "Local setup" now point at the live proxy by default**,
  not `wrangler dev` on localhost — the permanent domain makes that the
  simpler default, and this task's own verification step asked for
  exactly that ("test against the live address, not `wrangler dev`").
  Consequence traced through and fixed rather than left half-done:
  `config/dev.json`'s `APP_TOKEN` had to become the real deployed
  secret (confirmed working with a manual `curl` — wrong token → 401,
  real token → a normal validation `400`, never 401) since "any string"
  only ever worked against a locally-configured `wrangler dev`.
  `scripts/dev.sh` no longer unconditionally starts a local proxy: it
  reads `PROXY_BASE_URL` out of `config/dev.json` first and only spins
  up `wrangler dev` when that's still a `localhost` address, so pointing
  `dev.json` back at `localhost:8787` (fully offline proxy development,
  still supported) keeps behaving exactly as before.
- **[Product] `AppLinks` filled in** (`lib/utils/app_links.dart`):
  `privacyPolicyUrl`, `termsUrl`, and a new `supportUrl` (not consumed by
  any screen yet — reserved the same way `PremiumScreen.sourceContext`
  was added ahead of its first caller) now point at
  `ahmettayfur.com/products/grammarlens/{privacy,terms,support}/`. The
  URLs are permanent; the pages themselves currently carry placeholder
  copy being written separately — confirmed by actually opening the
  live Privacy Policy page (below), which visibly still reads as a
  drafting template. `test/app_links_test.dart` lost its `skip:` and is
  now a real, permanent assertion instead of a loud reminder;
  `scripts/preflight.sh`'s `check_app_link` was fixed alongside it — its
  single-line grep pattern stopped matching once `dart format` wrapped
  the now-long `static const String ... = '...'` declarations across
  two lines, so it was rewritten to join the declaration line with the
  one after it before extracting the value. Re-ran preflight after: both
  checks now pass for real, not just by coincidence of short URLs.
- **[Engineering] The Premium screen's Privacy Policy/Terms buttons
  actually open something now.** They previously carried a `// TODO:
  launch url once AppLinks has a real value` and an empty `() {}`
  `onPressed` — correct at the time (no `url_launcher` dependency, no
  real URL to launch to), but exactly the gap this batch's own
  verification step was asked to close. Added `url_launcher`
  (`pubspec.yaml`), wired `_LegalLink._open` to
  `launchUrl(uri, mode: LaunchMode.externalApplication)` with an
  `AppMessenger.show` fallback if the platform can't open it.
  `premium_screen_test.dart`'s legal-links regression test was flipped
  from asserting `onPressed` is null (true while `AppLinks` was empty)
  to asserting it's non-null now that the URLs are real — kept as a
  permanent regression test either way, per its own original comment's
  intent.
- **[Product] Verified on the real iOS Simulator against the live
  `api.ahmettayfur.com` proxy** (not `wrangler dev`): the full Day-0
  flow — Welcome → onboarding → a real `generate-daily-test` call
  against the live proxy → 5 real questions rendered and answered →
  real deterministic grading ("1/5 correct · 1 skipped", individual
  correct/needs-work/skipped cards) → the paywall pitch → Premium
  screen. Screenshotted at each step. Tapping **Privacy Policy** on the
  Premium screen genuinely opened Safari to the real, live
  `ahmettayfur.com/products/grammarlens/privacy/` page (confirmed by
  screenshot — visibly placeholder/drafting-note content, as expected).
  One incidental content-quality observation from a live-generated Daily
  Test question, noted here but **not investigated or fixed** (out of
  this batch's scope — a possible LLM content-generation issue, not
  confirmed as a client/proxy bug): a fill-in-the-blank item's "YOU
  WROTE" and "CORRECTED" fields both read `cooking` yet were marked
  "Needs work."
  - **Correction to the 2026-09-06 entry above**, found while doing
    this: that entry states "this environment has no tap-automation
    path into a real running simulator." This session found one that
    worked for a good stretch — `osascript`'s `System Events "click at
    {x,y}"`, invoked from a script **file** rather than an inline `-e`
    string (the inline form errored where the file form didn't, cause
    not fully understood), plus `cliclick`-driven drags for scrolling.
    One real mistake made getting there: a `cliclick` drag issued
    without first explicitly reactivating the Simulator app moved the
    whole Simulator *window* across the screen instead of scrolling its
    content — corrected by always sending `tell application "Simulator"
    to activate` immediately before any click or drag, after which
    scrolling worked correctly and repeatably. This let onboarding, the
    Daily Test question flow, and Premium-screen navigation all be
    driven by genuine synthesized taps rather than a debug harness.
    It stopped being reliable partway through this same session,
    though: `System Events` began refusing every further click with
    "osascript için yardımcı erişime izin verilmiyor" (-25211,
    accessibility access denied) and didn't recover on retry or after
    explicitly re-activating Simulator — cause also not fully
    understood (a permission that silently lapsed mid-session, not one
    that was ever explicitly revoked). So: a real, better-than-previously-
    documented mechanism exists, but it is not yet a *reliable* one —
    worth a future session re-establishing rather than assuming either
    "impossible" (the old entry) or "solved" (what this entry might
    otherwise imply) going in.
  - **Topic Practice's real generation + scoring were verified**, but
    not by tapping through the UI, since the above permission failure
    happened before reaching that screen: a temporary test file
    (`test/_tmp_live_e2e_verification_test.dart`, same technique as the
    2026-09-06 entry's temporary `main()` hook — real production
    `ClaudeService` methods, deleted after use, never committed) called
    `generatePracticeSet` then `scoreAnswers` against the live proxy
    directly. Both round-tripped successfully: 3 real generated items
    for the Articles topic, 3 real scored feedback entries back.
    Terms of Service specifically (as opposed to Privacy Policy) was not
    independently re-tapped after the permission failure — the identical
    `_LegalLink` code path makes a different result very unlikely, but
    it genuinely wasn't re-confirmed, so this is recorded as not done
    rather than assumed.
- **[Product]** `flutter analyze` and the full test suite (192 passing,
  0 skipped — `app_links_test.dart` losing its `skip:` moved the count
  from 191+1 to a plain 192) clean; proxy `npm test` (39 passing) and
  `npm run typecheck` clean; `scripts/preflight.sh` passes.

## 2026-09-07 (dev config reverted to local-by-default; Turkish-keyboard
letter variants no longer scored as grammar mistakes)

Two unrelated fixes, both surfaced by using the previous batch's live-proxy
work: the dev config default it left in place was actively costing real
money on every local run, and the live verification itself typed a Turkish-
keyboard character into a Daily Test answer and got marked wrong for it.

- **[Product] Dev config default reverted to local `wrangler dev`.**
  Pointing `config/dev.json` at the live proxy by default was correct for
  that batch's one-off verification step but was never meant to be the
  ongoing default — left as-is, every local `./scripts/dev.sh` run spends
  a real Anthropic request and eats into production's shared daily quota.
  `config/dev.json` and `config/dev.example.json` are back to
  `http://localhost:8787` / a local dev token; `config/prod.json` and
  `config/prod.example.json` are untouched (still the permanent
  `api.ahmettayfur.com`, correctly). `scripts/dev.sh` itself needed no
  logic change — it already only skips starting a local proxy when
  `dev.json` points somewhere other than localhost, so reverting the
  config alone restored its original "start `wrangler dev` for me"
  behavior; only its own header comment (which had started describing the
  live URL as the default) was corrected back. README's "Local setup"
  reverted to leading with local dev, with one added paragraph — not a
  mechanism — on temporarily pointing `dev.json` at the live proxy for a
  one-off test, explicit that both values must be reverted afterward and
  why (real spend, real quota).
- **[Product] Typos-vs-grammar-errors reopened** (`docs/roadmap.md`
  "Carried over", already updated separately): the 2026-08-24 check found
  no issue, but never tested the actual failure mode — a Turkish keyboard.
  Confirmed live during the previous batch's own on-device verification:
  "cookıng" (dotless ı) against expected "cooking" was marked "Needs
  work" with no explanation, and — since Daily Test now feeds the error
  profile (2026-09-05) — would have written a gerund/infinitive weak spot
  the user doesn't actually have. Scoring was working exactly as
  designed; the gap was that "same word, different keyboard" was never a
  case the design considered.
- **[Engineering] Why a fixed letter-substitution table, and specifically
  not a general fuzzy-match/edit-distance rule** — the actual design
  decision here, spelled out because the tempting simpler fix is the
  wrong one. "Allow answers within one edit of the correct answer" would
  also catch this case, with far less code. It was rejected: GrammarLens's
  entire question mix is built around production tasks where a single
  character *is* the grammar point being tested — "stay" vs. "stays"
  (agreement), "go" vs. "went" is two characters but "hope" vs. "hoped"
  is one, "a" vs. "an" is one. A generic small-edit-distance tolerance
  would silently mark those correct too, forgiving the exact mistake the
  question exists to catch. The fix instead folds a closed, named set of
  seven Latin-letter pairs — ı/i, İ/I, ş/s, ğ/g, ç/c, ö/o, ü/u — that are
  never a grammatical distinction in English under any circumstance, so
  folding them can never rescue a real grammar error; it can only equate
  two spellings of the same word. Locked down with an explicit regression
  test (`stay` vs. `stays` still scores wrong) sitting right next to the
  keyboard-variant tests, specifically so a future "just use Levenshtein
  distance" refactor has to look at it and fails loudly if it would
  change that result.
- **[Engineering] Client-side (Daily Test's deterministic grading).**
  `lib/utils/answer_matching.dart`: new `foldKeyboardVariants` (the
  six-letter fold table above — case is already handled by
  `normalizeAnswer`'s own `toLowerCase()`, which was verified to already
  collapse İ/I to plain `i` in Dart specifically, so the table only needs
  the lowercase Turkish letters that survive that step) and a new
  `AnswerMatchKind.keyboardVariant`, checked in `checkDailyTestAnswer`
  against the correct answer specifically — before the predicted
  common-wrong-answer loop, so a fold-match against the *correct* answer
  always wins over incidentally resembling a wrong prediction.
  `AnswerMatchResult.comment` carries a short note naming the specific
  differing letter(s) (built from a genuine character-by-character diff,
  not a canned string, so "değişik" typed as "degisik" names both ğ/g and
  ş/s). `computeDailyTestScore` (Home's aggregate summary) counts this
  kind as correct, matching the per-item screen.
  `DailyTestResultScreen`: `_QuestionResult.isCorrect` now includes
  `keyboardVariant` — this alone makes it count toward the score, never
  show "Needs work", and never reach `_saveErrors`' error-profile write
  (which filters on `!isCorrect`) — no separate exclusion list to keep in
  sync. The one behavior that needed its own branch: a keyboard-variant
  match is correct but must still show its note (per the task: "doğru
  sayılsın ama sessizce geçilmesin"), so `_QuestionResultCard`'s
  explanation logic checks for it before falling back to "no commentary
  on a correct answer."
- **[Engineering] LLM-side (Topic Practice's free-sentence scoring).**
  Checked first, per the task's own instruction, before assuming the
  client-side function applied: confirmed by reading the code path, not
  guessed. Topic Practice has no local deterministic comparison at all —
  `ResultsScreen` sends the raw answer straight to
  `ClaudeService.scoreAnswers`, which is a real Claude call
  (`proxy/src/anthropic.ts`'s `SCORING_SYSTEM_PROMPT`) that judges
  correctness itself; `answer_matching.dart` is Daily-Test-only code and
  was never on this path. So the fix here is a prompt change, not a
  shared function: `SCORING_SYSTEM_PROMPT` gained an explicit paragraph
  naming the same seven-letter set and the same two rules the client
  enforces — mark `isCorrect: true` for a letter-substitution-only
  difference, mention it briefly in the explanation rather than staying
  silent, and (mirroring the "stay" vs. "stays" carve-out) explicitly
  telling the model this does not excuse a real one-character grammar
  difference. A new proxy test
  (`test/index.test.ts`, "instructs the model not to score Turkish-
  keyboard letter variants as grammar mistakes") asserts the actual
  request body sent to Anthropic contains both the letter-set instruction
  and the real-mistake carve-out — the only thing verifiable without a
  live model call, but enough to catch the prompt text being silently
  edited away later.
- **[Product] Tests**: `answer_matching_test.dart` — identical answer
  (plain correct, not a variant), the exact reported ı/i case, a
  case-only difference (still plain `correct`, confirming the two paths
  don't overlap), leading/trailing whitespace around a variant answer,
  a genuinely wrong answer, a skipped answer, the "stay"/"stays"
  real-mistake carve-out, and a multi-letter-difference case naming both
  pairs. `daily_test_result_screen_test.dart` — a keyboard-variant answer
  writes nothing to the error profile, and renders as "Correct" (never
  "Needs work") with its note visible. Proxy: the system-prompt content
  assertion above. `flutter analyze` and the full test suite (204
  passing, 0 skipped) clean; proxy `npm test` (40 passing) and `npm run
  typecheck` clean.

## 2026-09-08 (visual polish tour: brand mark, session-length picker,
Premium comparison table + reorder + pricing states, question-screen
buttons)

Start of the B-polish work `docs/roadmap.md` §2 scoped after B-structure
(above). Several independent decisions, each recorded here because none of
them were written down anywhere before this entry.

- **[Product] Brand mark: sparkle → hand-drawn loupe.** The generic
  `Icons.auto_awesome_rounded` sparkle used as a placeholder identity mark
  since early on is replaced by `BrandMark` (`lib/widgets/brand_mark.dart`),
  a hand-drawn magnifying glass painted with `CustomPainter` in a fixed
  100x100 space and scaled to any requested size — no new dependency, no
  image asset. Deliberately meant to become the single source app-icon
  generation draws from later, not just a Welcome-screen decoration. Rim
  color follows `colorScheme.secondary` (the D2 single-blue role below); the
  glass fill/glint are fixed brand-identity colors, not theme roles, defined
  as named constants in `theme.dart`. Checked before writing this: the old
  sparkle icon closed `docs/design-audit.md`'s "brand mark reused as a
  feature icon" complaint by disappearing outright — `Icons.auto_awesome`
  no longer appears anywhere in `lib/`.
- **[Product] Session-length dialog → draggable bottom sheet.** Closes
  `docs/design-audit.md`'s "muddy scrim" finding, but the actual redesign
  reason is interaction, not color: three tappable cards in an `AlertDialog`
  became a single 3-stop `Slider` in a modal bottom sheet, because a
  selection you can't clearly see how to make counts as not being there —
  the stock `Slider` thumb (a plain filled circle) doesn't read as
  draggable on its own, which matters specifically here since dragging is
  the screen's entire interaction. Replaced with a custom thumb (a filled
  circle with two small chevron strokes pointing left/right) that visibly
  signals "drag me." Dragging live-previews the choice in a big selection
  card; a full-width "Start N questions" button confirms it. Scrim tinted
  off `colorScheme.onSurface` at 42% instead of black, fixing the "muddy
  brown over orange" complaint as a side effect of the redesign, not the
  goal of it. `PracticeLength` itself and the picker's public contract
  (`Future<PracticeLength?>`, null on cancel) are unchanged.
- **[Product] Selection card's number → fill-ratio dial.** The card's big
  number became an 84px ring whose filled fraction is
  `questionCount / (the largest questionCount across PracticeLength.values)`
  — derived from the enum, never a hardcoded ratio per option (unit-tested
  directly via the extracted `practiceLengthDialRatio()`). Two decisions
  made alongside it, neither written down before now:
  - **Rejected: coloring the card itself per option** (e.g. green for the
    shortest/3-question option, red for the longest/10-question option).
    Green and red already carry a fixed meaning throughout this app —
    correct and incorrect (`SemanticColors`, used on every results screen).
    Reusing them here to mean "short" and "long" would contradict that
    meaning the first time a user reaches a results screen after picking
    the "red" session length. The card's background stays
    `secondaryContainer` regardless of which option is selected.
  - **The dial shows no duration.** Nothing in this product measures how
    long a 3/5/10-question session actually takes (no per-session timing is
    recorded anywhere in `StorageService`), so a minutes label on the dial
    would be invented, not measured. The ring encodes question count only —
    stated directly in the widget's own doc comment so a future change
    doesn't add a duration guess without noticing this was deliberate.
- **[Product] Premium's benefit list → a Free/Premium comparison table.**
  Closes `docs/design-audit.md` S3 (the same component — icon circles —
  carrying two different color languages across screens): the two-tile
  "Everything in Free, plus" icon-circle list is replaced by a table
  reading the same five real features PRD v2 §13.4 already allows, nothing
  invented. Purely a layout change — purchase logic, price/product
  sourcing, the disclosure block, and the restore flow are all untouched,
  same classes and code paths.
- **[Product] Premium reordered so price is reachable without scrolling —
  diagnosis before the change, not after.** Measured against the layout
  this replaced, at a 390x844 viewport (the size this app already tests
  against elsewhere): reaching "Start free trial" required scrolling
  **1357px past an 844px viewport** — more than the entire viewport height
  again, after two long description cards and the comparison table above
  them. That number is the actual reason for the reorder below, not an
  aesthetic call. Three hypotheses were tested for why the price section
  was unreachable: (H1) the expected two-card plan picker didn't exist yet
  (it was a `SegmentedButton`) — confirmed; (H2) an empty product list was
  silently hiding the section — not the cause, the section still rendered,
  just poorly; (H3) the section existed but sat far below the fold with no
  scroll affordance — confirmed as the dominant cause by the 1357px figure
  above. Fix: reordered to title → headline → comparison table → two
  side-by-side plan cards (Annual preselected, a computed "Save N%" badge,
  never hardcoded) → a compact one-sentence trial/renewal disclosure →
  "Start free trial" → "Maybe later" → legal links, with the two long
  description cards removed entirely (the table already carries the
  free/premium difference). At 390x844 with pricing loaded, everything
  from the title bar through the primary button now fits without
  scrolling.
- **[Product] The three pricing-area states, closing a real launch
  blocker, not just a nicety.** Reachable via H2 above: a paywall that
  can't fetch its products and silently shows nothing is a real App Review
  rejection reason, not a hypothetical one. The price-card slot now has
  three explicit states — loading (a static skeleton shaped like the two
  cards, not an unrelated spinner), loaded (the real cards), and
  unavailable (a compact one-row message with an inline "Try again" that
  re-triggers the fetch) — replacing a slot that previously either showed
  a generic spinner or nothing distinguishable from "loaded with zero
  options."
- **[Product] Question screens: Back/Close moved to the app bar; Skip
  demoted beside Next, not below it.** On both `DailyTestScreen` and
  `PracticeScreen`: Back moves from the bottom footer to the app bar's
  top-left as a 40x40 bordered circle icon button in the on-band
  foreground color; Close takes the equivalent top-right slot. The
  progress bar now shares a row with the "N / M" counter instead of
  stacking separately. Skip moves from a quiet text link below the primary
  button to an `OutlinedButton` beside it, at a fixed width clearly
  narrower than the primary `FilledButton` (52 tall, 12px gap) — still
  demoted per D3 (docs/design-audit.md), just no longer text-only, since a
  bare text link was reading as too easy to miss entirely on real devices.
  The one structural requirement this needed solving: on question 1, where
  there is no valid Back destination, the button's 40x40 footprint is
  preserved as an invisible placeholder (`HeaderCircleIconButton`'s
  `visible` flag) rather than the button being omitted — omitting it would
  shrink the app bar's leading slot and shift the centered title sideways
  the moment Back appears on question 2. Verified directly: a widget test
  asserts the title's on-screen center x is identical on question 1 (Back
  hidden) and question 2 (Back visible).
- **[Engineering]** `lib/spacing.dart` (a named 4/8/12/16/24/32/48 scale)
  landed alongside the D2 color fix, but this is a foundation only —
  adopted in the screens touched this round (Welcome, the length picker,
  the debug-only Theme Preview screen) and not migrated across the rest of
  the app. Recorded as open in `docs/roadmap.md`'s B-polish list, not as
  done.
- **[Engineering] Known debts surfaced this round, left open rather than
  quietly fixed or silently ignored:**
  - **The FittedBox(scaleDown) fix on the comparison table's "PREMIUM"/
    "FREE" headers works against Dynamic Type.** It was added to solve a
    real overflow (the label wrapped to two lines at the specified
    12px/w700/tracked size in a 56px column on-device) by treating that
    size as a maximum rather than a fixed value — correct for the overflow
    case, but the same mechanism silently shrinks the label back down
    whenever a user's own larger accessibility text size would otherwise
    make it grow, defeating that preference specifically on this label.
    Not fixed here — needs a real column-width fix, not another scale-down
    layer.
  - **Light theme's disabled `FilledButton` is still hard to read on the
    orange scaffold.** `theme.dart`'s `filledButtonTheme` sets explicit
    enabled colors but no explicit disabled ones, so a disabled
    `FilledButton` without its own override (onboarding's "Continue" is the
    concrete case — confirmed unfixed by reading `onboarding_screen.dart`)
    still falls back to Material's default translucent-disabled treatment,
    which reads as dark-orange-on-orange. This is expected to be resolved
    by D1 (orange stops being the page background almost everywhere), not
    patched button-by-button ahead of it.
  - **The widget-test suite's animated screens are only ever exercised with
    reduced motion, never their real animation path.** Not because it's set
    globally and never cleared — checked directly: every file that sets
    `accessibilityFeaturesTestValue` (`widget_test.dart`,
    `first_launch_flow_test.dart`, `practice_length_picker_test.dart`)
    already clears it via `tearDown`/`addTearDown`, correctly scoped to
    that file. The real gap is narrower: any test that reaches Welcome or
    the length picker *has* to force reduced motion first, or
    `pumpAndSettle()` hangs against their infinite ambient animations — so
    the suite has no test anywhere that runs those two screens' real,
    non-reduced animation code path (the breathing mark, the sonar rings,
    the dial's 200ms tween) at all.
  - **flutter analyze and the full test suite (227 passing) are clean as
    of this entry** (verified directly, not carried over from a commit
    message) — this covers the state of the repo as of this documentation
    pass, not a claim about every individual commit above having been
    re-verified.

## 2026-09-09 (D1 Batch 3: question screens, Onboarding, Loading)

- **[Engineering] `BrandScaffold` gained a fully custom `appBar` slot.**
  The question screens' `QuestionAppBar` (Back/Close/progress row) has
  nothing in common with a plain title bar, so forcing it through
  `title`/`leading`/`actions` wasn't an option — `appBar` replaces the
  whole built-in `AppBar` when set, mutually exclusive with `title` and
  enforced by the same kind of constructor assertion as `children`/`body`
  (passing both, or neither, fails immediately rather than picking one
  silently). `QuestionAppBar` sets its own `scrolledUnderElevation: 0` to
  match the same call `BrandScaffold`'s own app bar makes, since it's now
  building its `AppBar` independently.
- **[Product] Keyboard-open layout verified on-device, in both themes, for
  both question screens — this batch's actual risk, not assumed.**
  `docs/design-audit.md` §4 recorded this as an explicit gap ("the
  question screen wasn't captured with the keyboard open; the keyboard-
  aware layout has a history of issues there"), and `BrandScaffold` is now
  the single owner of padding/scroll for every migrated screen — exactly
  where a regression would land if one existed. Confirmed by screenshot in
  all four combinations (DailyTestScreen/PracticeScreen × light/dark) with
  the keyboard genuinely open (not simulated): the band stays pinned, the
  answer field sits directly above the keyboard, Skip/Next stay reachable,
  and the layout correctly returns to its resting state once the keyboard
  closes. Verifying this needed two unrelated workarounds, recorded here
  since they're likely to recur: (1) cliclick-driven taps on the simulator
  were unreliable again this session (a calibration tap on a large,
  unambiguous target — Skip — produced no state change at all after
  several coordinate-mapping attempts), so focus was driven
  programmatically instead (`FocusScope.of(context).nextFocus()`, traced
  via debug prints first to find the right call count rather than
  guessed — PracticeScreen's app bar Close button takes the first call and
  the answer field's `EditableText` the second; DailyTestScreen's pushed
  route absorbs one additional call into its own modal focus scope first,
  so it takes three); (2) genuinely focusing the field didn't show a
  software keyboard at all until "Connect Hardware Keyboard" was found
  checked in the Simulator's own I/O ▸ Keyboard menu (a `defaults write`
  toggle plus an app restart did not clear this — only unchecking the menu
  item directly did) — reverted back to its original state afterward,
  since it's a machine-level preference outside the repo, not something
  this batch should leave changed.
- **[Product] Onboarding's disabled "Continue" button — the audit's worst-
  rated contrast finding — closed, measured rather than assumed fixed.**
  Migrating onto `BrandScaffold` put the button on the neutral body
  instead of the vivid orange page, with no button-level change at all
  (`onboarding_screen.dart`'s `FilledButton` is untouched). Pixel-sampled
  the actual rendered label/background colors on-device rather than
  trusting the theory: light mode's disabled fill/label render as
  `#DFD9D3`/`#94918F` (~2.24:1), dark mode's as `#343337`/`#77767A`
  (~2.78:1). Both sit below WCAG's 4.5:1 normal-text threshold, but WCAG
  1.4.3 explicitly exempts inactive/disabled controls from contrast
  requirements, and this is Material 3's own standard disabled-button
  convention (`onSurface` at reduced opacity over the surface it sits on),
  not a residual defect introduced or left by this batch. The actual
  complaint — a button that read as blank because its label and
  background shared the same hue — is gone; no follow-up patch is needed
  for this specific button.
- **[Engineering] `LoadingView` no longer paints its own background.**
  Previously `ColoredBox(color: theme.scaffoldBackgroundColor)` — always
  redundant (every `Scaffold` it sits in already paints that color behind
  `body` on its own) and actively wrong the moment a host `Scaffold`'s
  background diverges from the ambient theme default, which
  `BrandScaffold` does deliberately (neutral body vs. the old band color).
  Left inside a `BrandScaffold` body unchanged, it would have silently
  repainted the pre-D1 band color under itself, erasing the neutral look
  specifically during loading. Fixed by removing the `ColoredBox` and
  trusting the host's own fill — correct in both the migrated and
  not-yet-migrated case, no special-casing. Scope was deliberately not
  extended past this: the audit's separate "no real progress signal"
  finding for Loading stays out of scope, exactly as asked — this batch
  only moves the widget, it doesn't add one.
- **[Engineering]** `test/practice_screen_keyboard_test.dart`'s "tapping
  outside the text field dismisses the keyboard" test tapped the question
  header's `Card` as a stand-in for "somewhere away from the field" —
  that `Card` is gone (this batch's kart kuralı removal, see the D1 status
  entry in `docs/roadmap.md`), so the test now taps the instruction text
  instead; the same ancestor `GestureDetector` still owns the dismiss.
- **[Product]** `flutter analyze` and the full test suite (227 passing)
  clean.

## 2026-09-09 (D1 Batch 4: results screens, Premium, cardTheme retirement — D1 closed)

- **[Product] Daily Test Results, Topic Practice Results, and Premium
  migrated onto `BrandScaffold`** — the last three screens D1's rollout
  needed. Welcome remains the one deliberate exception.
- **[Engineering] New `ResultScoreBand` (`lib/widgets/result_score_band.dart`)
  is the first real use of `BrandScaffold`'s `bandBottom` slot**, reserved
  for exactly this since Batch 1. Both result screens now show their score
  the same way — in the band, not the body — because they share one widget,
  not because two screens independently chose to agree. Verified on-device,
  both screens, both themes: the band carries "N/M correct" (plus "· K
  skipped" when applicable) in identical position and type style on Daily
  Test Results and Topic Practice Results alike.
- **[Engineering] `BrandScaffold` gained `automaticallyImplyLeading`**, a
  plain pass-through to the built-in `AppBar`'s own field — Premium needs
  it `false` to suppress the automatic back chevron a pushed route would
  otherwise get, since its own Close action already covers dismissal.
- **[Product] Scope held exactly where asked** — none of the following were
  touched this batch, all recorded as separate future work: the skipped-
  answer "CORRECTED" box's green tint (a candidate for the same
  neutral-conversion D1 gave other components), Premium's
  `FittedBox(scaleDown)` header's Dynamic Type debt, a second exit path
  from Topic Practice Results.

### Scoped `cardTheme` override retired — D1's exit plan, executed

This was committed to in Batch 1/2 (`docs/roadmap.md`) as D1's mandatory
last step, precisely because leaving it undone would let
`docs/design-audit.md` S3's "the same component carries two color
languages" pattern reappear permanently for cards: a `BrandScaffold` card
using `surfaceContainerHigh` via a local `Theme` override while any
not-yet-migrated screen's card still read `cardTheme`'s app-wide
`surfaceContainerLow` default. Once Batch 4 left every screen except
Welcome on `BrandScaffold`, that split had nothing left to be scoped
against.

- **[Engineering] `lib/theme.dart`'s app-wide `cardTheme` now carries the
  values directly** — `color: colorScheme.surfaceContainerHigh`,
  `elevation: 1`, `shape: RoundedRectangleBorder(... side:
  BorderSide(color: colorScheme.outline))` — the same three values
  `BrandScaffold`'s local override used, with their measured reasoning
  moved into this file's own comments rather than left in a widget that no
  longer needs to state them: the previous `elevation: 6` reasoning was
  written for the pre-D1 all-orange scaffold and is now stale (superseded
  by the border as the primary signal, per the `elevation: 1` decision
  earlier this round); the `outline` vs. `outlineVariant` measurement
  (~3.11:1/~2.72:1 light, ~5.05:1/~4.20:1 dark vs. ~1.34:1) is repeated
  here since this is now the values' permanent home.
- **[Engineering] `lib/widgets/brand_scaffold.dart`'s local `Theme(data:
  theme.copyWith(cardTheme: ...))` wrapper is deleted outright**, not left
  as a no-op — `body` now renders directly under the ambient theme. Four
  stale doc comments referencing the removed override or the "migrates one
  batch at a time" framing were also updated (class-level, the
  `backgroundColor` inline comment, and the `body`/`appBar` field docs).
- **[Product] Every card-bearing screen from all four batches re-verified
  on-device, both themes, against the app-wide default — not sampled.**
  Home, Topic list, Review, Weak-spot detail, Settings, Daily Test Results,
  Topic Practice Results: 14 screenshots (7 screens × 2 themes) via a
  temporary `SCREEN=`-switched debug harness, deleted before committing.
  All fourteen show the same border+reduced-elevation card treatment as
  before the retirement, now sourced from the shared default instead of
  the widget-local one — no regression on any screen.
- **[Product]** `flutter analyze` and the full test suite (227 passing)
  clean after the retirement. Committed separately from the screen
  migration, per plan (`db6e039`), since the two are independently
  revertible changes.

### D1 closed

Four batches, `docs/design-audit.md` §5 and `docs/roadmap.md` both updated
to reflect it. One item D1's own work surfaced is deliberately left open
rather than folded into this closure: Onboarding's disabled "Continue"
button's label readability. D1 fixed the bug the audit actually described
(label and background sharing one hue, reading as blank) but the resulting
~2.24:1/~2.78:1 contrast, while a real improvement and within Material 3's
disabled-control convention, is still under WCAG AA's normal-text
threshold — whether that's worth addressing further is a separate,
still-open design question, recorded as such in both docs rather than
silently marked done alongside D1.

## 2026-09-10 (App icon; Batch 0 — contrast/states + consistency; D1's test gap)

Three independent commits, each verified on-device in both themes via a
temporary, untracked debug harness (`lib/main_debug_harness.dart`, a
separate entry point — never touches `main.dart`/`app.dart`), deleted before
committing. `flutter analyze` and the full test suite clean throughout.

### App icon

- **[Engineering] `flutter_launcher_icons` generates every iOS icon size
  from one source (`assets/icon/app_icon.png`).** A real 1024px icon (a
  loupe/magnifying glass on navy, matching `BrandMark`'s identity) had been
  dropped into `ios/Runner/Assets.xcassets/AppIcon.appiconset/` but
  `Contents.json` still referenced Flutter's default placeholder filenames —
  the new icon was never actually wired up. Two options were on the table:
  hand-convert `Contents.json` to a single-size (1024-only, Xcode
  auto-generates the rest) format, or use `flutter_launcher_icons` to
  generate every explicit size. Chose the generator: this app's
  `IPHONEOS_DEPLOYMENT_TARGET` is 13.0, and the single-size format's actual
  minimum-OS requirements weren't worth the risk of getting wrong on a
  pre-launch app with a real (if old) deployment floor. *(Superseded
  2026-09-16 — the floor is 15.0 now, forced by the Xcode toolchain no
  longer supporting a simulator build below it. See that date's own
  entry.)* `ios: true,
  android: false` — no Android release track exists, so `android/`'s icon
  is deliberately untouched. `remove_alpha_ios: true` matches the source,
  which already has no alpha channel (confirmed: `file` reports "8-bit/color
  RGB", not RGBA) and no baked-in corner rounding — both are App Store
  requirements, Apple applies its own mask.
- **[Engineering] Reverted one unintended side effect of running the
  generator.** `flutter_launcher_icons`' icon-name patcher
  (`ios.dart:changeIosLauncherIcon`) matches any Xcode build setting whose
  name contains `ASSETCATALOG`, not just the one it means to set
  (`ASSETCATALOG_COMPILER_APPICON_NAME`) — it also clobbered
  `ASSETCATALOG_COMPILER_GENERATE_SWIFT_ASSET_SYMBOL_EXTENSIONS` from `YES`
  to `AppIcon` in two of the three build configurations. Caught by diffing
  `project.pbxproj` after running the tool rather than assuming a clean
  generator run; reverted that one setting back to `YES`, unrelated to app
  icon naming. `ASSETCATALOG_COMPILER_APPICON_NAME` itself was already
  correctly `AppIcon` before and after — confirmed the final diff against
  `project.pbxproj` is empty.
- **[Product] Verified with a clean build, not assumed.** `flutter clean`
  (which also surfaced and required fixing an unrelated stale Swift Package
  Manager artifact-cache reference — a known issue after `flutter clean` on
  a project with Firebase's SPM-based pods; resolved by letting Xcode
  re-resolve packages with network access rather than reusing a now-missing
  local cache path) then a real run on the iOS simulator: returned to the
  home screen and screenshotted it — the actual generated icon (not the
  Flutter default) is what's installed.
- Deleted the now-orphaned original `AppIcon-1024.png` from inside the
  appiconset folder (not referenced by the regenerated `Contents.json`,
  redundant with the new canonical `assets/icon/app_icon.png` source).

### Batch 0 — contrast/states + consistency (`docs/design-audit.md` D5)

Nine decisions, four with a correction applied before implementing — full
review and reasoning in `docs/design-audit.md`'s own per-finding status
notes and D5 summary; `docs/roadmap.md`'s B-polish checklist has the
consolidated list. Implementation detail not already covered there:

- **[Product] `MistakeBreakdown`'s skipped-answer fix derives skippedness,
  never takes it as a parameter.** The correction to this item's original
  proposal: passing `isSkipped` as a bool would require both result screens
  (Topic Practice's `ResultsScreen`, `DailyTestResultScreen`) to pass the
  right value every time, and one forgetting would silently reintroduce the
  exact bug being fixed. Checked whether the fact is already derivable
  before accepting the correction: `ClaudeService.scoreAnswers` computes
  `ItemFeedback.isSkipped` from the same "is the trimmed answer empty" check
  `DailyTestResultScreen`'s own `_QuestionResult.from` uses, and that's
  exactly the condition `MistakeBreakdown`'s existing `hasAnswer` local
  already computed for a different reason (whether to show the "YOU WROTE"
  box at all) — so `isSkipped = hasCorrection && !hasAnswer` is the same
  fact, not a new one, and can't drift from what each screen actually did.
  Weak-spot detail's call is provably unaffected: every `ErrorEntry` it
  reads is filtered to `!isSkipped` before being written by both screens'
  own `_saveErrors`, so `hasAnswer` is always true there.
- **[Product] Avatar palette redesigned as a named exception, not derived
  from `ColorScheme`.** The correction: avatar colors reading as semantic
  (a green avatar next to this app's actual green "correct" color) would be
  worse than the original problem. Eight hues spaced roughly evenly (35°,
  70°, 105°, 145°, 185°, 240°, 280°, 310° — computed to keep pairwise
  separation ≥30° and stay ≥18° clear of this app's correct-green (~123°)
  and error-red (~0°) hues) at one fixed saturation/lightness (60%/56%),
  replacing a set where fox/lion shared one hue and panda/koala shared
  another. Named constants in `theme.dart` (`avatarFoxBackground` etc.),
  same pattern as the existing `brandMarkGlass`/`brandMarkGlint` precedent,
  referenced from `avatar_tile.dart` rather than inlined as raw hex there.
  Verified on-device in both themes, at the actual 22-radius tile size used
  by both Settings' picker grid and Home's greeting tile, glyph contrast
  included (each avatar's emoji renders in its own colors regardless of
  tile background, so the actual risk was tile-vs-tile distinctness and
  tile-vs-surface visibility, not glyph legibility).
- **[Product] `LockedPremiumPill` replaces a 16px lock glyph, in the same
  trailing slot both `_PracticeModeCard` and `WeakSpotCard` already used for
  a plain chevron.** The correction: before removing the chevron, checked
  what tapping a locked card actually does today — the whole `Card` is
  already one `InkWell` opening `PremiumScreen`, on both card types, so the
  chevron was the only visible "this goes somewhere" signal for an
  already-real conversion path. The pill keeps that signal built into
  itself (a chevron drawn inside the pill, after the "Premium" label)
  rather than requiring a second icon alongside it, so dropping the old
  standalone chevron doesn't remove what it was for.
- **[Product] Back button: direction chosen after review, not decided
  unilaterally.** Built both candidate directions as real, on-device
  mockups — Direction A (spread `HeaderCircleIconButton`'s bordered circle
  to every screen's back button) and Direction B (drop it, plain chevron
  everywhere) — each showing a question screen and a normal screen
  (Results), in both themes, and sent all four screenshots before
  implementing either. Direction B chosen. `HeaderCircleIconButton` renamed
  to `HeaderIconButton` (the old name would be actively misleading now) with
  the `CircleBorder`/border-color styling dropped; the footprint-reservation
  behavior it exists for (a constant 40x40 box whether or not Back is
  usable, so question 1→ question 2's title never shifts) is unchanged and
  still covered by its existing regression test. `DailyTestScreen`'s
  pre-load Close button (shown before a question set exists, styled to
  match `QuestionAppBar`'s own Close per that call site's own doc comment)
  updated to match.
- **[Product] Daily Test's progress bar removed from `QuestionAppBar`
  (shared by both question screens).** Kept the "N / total" counter, which
  told the same story more precisely for this app's small fixed session
  lengths (3/5/10). `_bottomHeight` reduced 40→28 to match the now-simpler
  single-line content, closing the audit's "header stacks three signals"
  complaint as a side effect of removing one of the three.
- **[Engineering] Settings' Profile/Data `Card` wrap removed**, matching
  Appearance's already-cardless layout — flagged but deliberately left open
  in the 2026-09-09 D1 Batch 4 entry above ("a third, not-yet-named
  justification... revisit once every screen has migrated"); revisited now
  since D1 finished migrating every screen. Surfaced a real, unrelated test-
  layout bug while verifying: four `settings_screen_test.dart` cases scrolled
  with a fixed pixel `drag()` amount calibrated against the old, taller,
  card-wrapped layout. `ListView`'s `Sliver` machinery estimates the extent
  of not-yet-built off-screen children and corrects that estimate (grows it)
  once more items get built during a scroll; the shorter post-fix layout
  changed where that correction landed relative to a fixed drag amount,
  leaving the target below the fold. Diagnosed with a throwaway probe test
  printing `ScrollPosition.maxScrollExtent`/`pixels` before and after the
  drag (deleted once understood, never committed) rather than guessing at
  a new magic number. Fixed by switching to `tester.dragUntilVisible`, which
  is robust to this regardless of exact content height.
- **[Product] Topic list's three-line cards top-align the leading icon**
  against the title (`CrossAxisAlignment.start` on the card's `Row`,
  previously the default `center`) instead of centering it against the
  whole title/description/stats block, where it read as sitting low. The
  trailing chevron is wrapped in its own 44-tall `SizedBox`+`Center` so it
  stays centered within the icon's own height band rather than inheriting
  the same low-against-three-lines problem the fix addresses.

### D1's test gap (`docs/roadmap.md`'s B-polish checklist)

- **[Engineering] `test/brand_scaffold_test.dart` (new).** Both
  constructor asserts (`body`/`children`, `title`/`appBar` — exactly one of
  each required) verified to actually throw, both violation directions each
  (both provided, neither provided). `isTabRoot: true` reads
  `NavBarClearance.of(context)`'s real value; `isTabRoot: false` (the
  default) uses `MediaQuery.paddingOf(context).bottom + 16` and ignores an
  ancestor `NavBarClearance` even when one happens to be present — both
  verified by inspecting the built `ListView`'s own `padding.bottom`.
- **[Engineering] `test/results_screen_test.dart` (new).** Topic Practice's
  own `ResultsScreen` had no test file at all before this. Added narrowly
  for this batch's actual ask — confirming it renders its score through the
  shared `ResultScoreBand`, the same widget `DailyTestResultScreen` uses —
  rather than building out a full test suite for the screen, which is a
  separate, larger gap not in this round's scope. Fixture deliberately has
  zero non-skipped-incorrect items, so `_saveErrors` returns before calling
  `StorageService.insertErrors`, letting the test use a real (non-fake)
  `StorageService`/`AnalyticsService` — both already fail safe with no
  platform channel under test.
- **[Engineering] `daily_test_result_screen_test.dart` gained the
  equivalent `ResultScoreBand` check**, reusing its existing four-outcome
  fixture (one correct, one wrong-matching-a-prediction, one wrong-matching-
  nothing, one skipped) rather than adding a new one.
- **[Engineering] `test/mistake_breakdown_test.dart` (new).** Direct
  regression coverage for the skipped-answer fix above: a skipped item's
  correction renders in the neutral box labeled "CORRECT ANSWER" (not the
  green "CORRECTED" a real mistake still gets), checked both by the
  rendered text and by reading back the actual `Container`'s `BoxDecoration`
  color against `colorScheme.surface`/`SemanticColors.correctBackground`.
- **[Product]** 237 tests passing (up from 227 throughout D1), `flutter
  analyze` clean.

## 2026-09-14

- **[Engineering]** First install and run on a physical iPhone — every prior
  verification in this log was simulator-only. Device: iPhone 14 Plus, iOS
  26.6.2, UDID `00008110-00064D5801B9401E`, signed with the paid team
  `37U9L67C2J`. Command: `flutter run
  --dart-define-from-file=config/prod.json -d <UDID>`.
- **[Product]** `scripts/dev.sh` doesn't work on a physical device: it points
  at `config/dev.json`, which targets `localhost` — on the phone, `localhost`
  means the phone itself, so every proxy call fails. Real-device testing has
  to go through `config/prod.json` (the live Cloudflare Worker), which spends
  a real `DEVICE_DAILY_LIMIT` unit against the real quota, unlike simulator
  runs against a dev config. Worth deciding later whether README's "Local
  setup" section should call this out explicitly — not done as part of this
  entry, flagged for a separate decision.
- **[Engineering]** Two misleading Xcode 26 errors hit during signing/first
  launch, both with a root cause other than what the error text suggests:
  1. Signing panel: "Communication with Apple failed" / "your team has no
     devices". Not an account problem — the run destination was still set to
     "Any iOS Device (arm64)". Switching the destination to the actual
     connected iPhone let Xcode generate a real provisioning profile.
  2. After a successful build: "Timed out waiting for
     CONFIGURATION_BUILD_DIR to update". The app had already installed; iOS
     was refusing to launch it until the device verified the signing
     certificate online. Resolved by giving the phone internet access and
     opening the app once by hand.
- **[Engineering]** No extra setup needed for wireless debugging: Xcode 26
  has dropped the "Connect via network" checkbox, and an iOS 17+ device
  connects automatically over Wi-Fi once paired — `flutter devices` lists it
  as `(wireless)` on the same network with no prior pairing step in this
  session.
- **[Product]** This was a `flutter run` install, not a TestFlight build —
  `docs/prd-v2.md` §10.1's real-device/TestFlight verification is still
  open, nothing has been uploaded to TestFlight yet.

## 2026-09-15 (free-tier "Practice this" leak — diagnosis + fix)

- **[Product]** A device-verified bug reported: a free user completes
  onboarding's Daily Test, sees the paywall, taps "Maybe later" — and Home
  correctly locks Topic Practice behind it. But Review's weak-spot →
  `WeakSpotDetailScreen` → "Practice this" button had no entitlement or
  quota check at all, so a free user could trigger real, billed Topic
  Practice-grade generation from there indefinitely (bounded only by the
  generic `dailySessionLimit` cost cap shared by everyone, 10/day). This
  wasn't a fresh regression — it was noted and explicitly deferred in this
  file's 2026-09-05 entry ("Home rebuilt as a 'today' screen": *"Review's
  own weak-spot → 'Practice this' flow has no entitlement check at all ...
  Home's new weak-spot row is correctly gated per this batch's spec;
  Review's equivalent path predates it and isn't touched here"*). This
  batch closes it.
- **[Engineering] Root cause, diagnosed before any code changed.**
  `launchPracticeSet` (`lib/screens/practice_launch.dart`) is the single
  function every real practice-set generation goes through — its own doc
  comment already called it the shared choke point. It checked exactly one
  thing: the blanket `dailySessionLimit` cap, applied regardless of
  entitlement. Entitlement (`SubscriptionService.hasFullAccess`) was only
  ever checked inside `HomeScreen`'s own tap handlers, as a *navigation
  guard* ("should I let you open this screen"), never inside the function
  that actually starts generation ("should I let this generation happen").
  `ReviewScreen._openWeakSpot` pushes `WeakSpotDetailScreen` unconditionally
  — no `SubscriptionService` even in scope there before this batch — so its
  "Practice this" button inherited zero protection. Confirmed by grep: only
  two call sites of `launchPracticeSet` exist in the whole codebase
  (`TopicPracticeScreen`, `WeakSpotDetailScreen`); Daily Test's own
  generation is a separate, already-correctly-capped path
  (`DailyTestService.getTodaysSet` caches by local calendar day, confirmed
  a failed attempt is never cached); no other entry point (a results
  screen "try again", a deep link) exists to audit. Also confirmed: no test
  file existed for either `review_screen.dart` or
  `weak_spot_detail_screen.dart` at all — the only reason this shipped
  unnoticed for as long as it did.
- **[Product] Fix policy, decided ahead of writing code:**
  - The check moves *into* `launchPracticeSet` itself as required, shared
    logic — a new required `subscriptionService` parameter, not a boolean
    either caller could pass to skip it. Both real callers now go through
    the identical check.
  - `hasFullAccess == true`: unchanged, only `dailySessionLimit` applies —
    no new limit for premium.
  - `hasFullAccess == false`: checked against a new, named constant,
    `StorageService.freeDailyPracticeLimit = 1` — the free tier's one real
    "Practice this" session per day. Limit reached routes to the same
    `PremiumScreen` Home's locked card already opens (no separate "limit
    reached" dialog invented for this — the ask was explicitly for the same
    feel as Home's existing lock).
  - Free session length: no picker, generates `PracticeLength.quick`
    (3 questions) directly. Before this fix a free session reaching this
    path could pick the most expensive length (10 questions) for free —
    closed alongside the entitlement gate itself, not left for later.
  - Storage: a new, independent `free_practice_usage(day, session_count)`
    table — deliberately not sharing `daily_session_usage` (the blanket
    cost cap) or `daily_test_sets` (Daily Test's own cache), matching PRD
    v2 §12.2's three structurally separate tiers. Same local-calendar-day
    reset convention as both of those (`StorageService._todayKey()`).
  - Quota is spent on generation *success*, at the exact moment
    `recordSessionStarted()` already fires — a failed generation (network,
    parse error) never burns the day's one free session.
  - Onboarding's Day-0 Daily Test never touches this counter — confirmed by
    a new test asserting the fake storage's `getFreePracticeCountForToday`/
    `recordFreePracticeStarted` are never called during that flow, not just
    assumed from reading the code.
  - Review's weak-spot list itself stays visually unlocked
    (`WeakSpotCard(locked: ...)` still defaults to `false` there) —
    reading your own past mistakes is genuinely free; only the practice
    action on the detail screen is gated. Home's own list is unaffected.
  - **Copy check, done before writing new copy:** grepped `lib/` and
    `PremiumScreen`/the old paywall specifically for any existing
    "unlimited" claim — found none. New copy for this batch (the caption
    naming the remaining free count, and the exhausted-state subtitle)
    also avoids the word deliberately: premium is bounded by
    `dailySessionLimit` (10/day), so "unlimited" would be a false
    subscription claim (both a "no fake it" violation and a real App
    Review risk).
- **[Engineering] Implementation, one small piece at a time:**
  1. `StorageService`: `freeDailyPracticeLimit` constant,
     `free_practice_usage` table (schema v13 → v14, same drop/recreate
     convention as `daily_session_usage`/`daily_test_sets`),
     `getFreePracticeCountForToday`/`recordFreePracticeStarted` mirroring
     the existing session-cap methods exactly. Also added
     `StorageService.clockForTesting` (`@visibleForTesting`, same seam
     pattern as `SubscriptionService.debugModeForTesting`) — `_todayKey()`
     now reads through it, letting a test prove a day-keyed counter
     actually resets on a new calendar day without waiting for one; no
     existing day-keyed counter had a test for this before.
  2. `AnalyticsService`: two new events, `free_practice_used` and
     `free_practice_quota_exhausted` — without them there's no way to tell
     after launch whether `freeDailyPracticeLimit = 1` is the right number,
     or whether the quota is actually converting anyone.
  3. `launchPracticeSet`: the entitlement + quota gate, ordered before the
     existing `dailySessionLimit` check (the free quota is the smaller,
     more specific boundary); the length-picker branch now depends on
     `hasFullAccess`. `TopicPracticeScreen` and `WeakSpotDetailScreen` both
     gained a required `subscriptionService` field, threaded from
     `HomeScreen`/`ReviewScreen`. `app.dart` now holds one shared
     `SubscriptionService` instance passed to both `HomeScreen` and
     `ReviewScreen`, instead of `ReviewScreen` having none at all and
     `HomeScreen` defaulting to its own.
  4. `WeakSpotDetailScreen`'s bottom action gained two states: unchanged
     enabled button plus a caption naming the remaining free count when
     quota is available (nothing shown for a premium user — no quota to
     name); a locked row when exhausted, in the *exact* visual language
     `HomeScreen`'s locked Topic Practice card already uses — same muted
     icon-avatar treatment, and the existing `LockedPremiumPill` widget
     reused verbatim, not reimplemented. Tapping it opens `PremiumScreen`
     with `sourceContext` naming the weak spot, the same mechanism
     `HomeScreen._openWeakSpot` already uses.
- **[Product] Tests: 14 new, 251 passing overall (up from 237),
  `flutter analyze` clean.** New coverage: the choke point proven through
  *both* real callers with identical fakes (quota available → generates
  the shortest set directly, skips the picker; quota exhausted →
  generation is never called, routes to Premium instead) —
  `TopicPracticeScreen`'s case proves `launchPracticeSet`'s own internal
  gate fires even without a screen-level lock UI in front of it (defense in
  depth, the actual point of moving the check into the shared function);
  premium unaffected even with the free counter already over its limit (a
  new-check-is-a-no-op-for-premium test); the free-practice table's own
  day rollover via the new clock seam, real ffi-backed
  (`storage_service_free_practice_test.dart`); the onboarding-independence
  invariant above; and `WeakSpotDetailScreen`'s own visual states (enabled
  button + caption, locked row + `LockedPremiumPill`, premium shows no
  caption, "unlimited" never appears in any of it).
- **[Product] Not done in this batch, recorded as an open decision:**
  found while tracing proxy quota math for the free tier (1 Daily Test +
  1 free practice session = 3 proxy units/day, comfortably under
  `DEVICE_DAILY_LIMIT`'s 15) that a *premium* user's existing
  `dailySessionLimit` (10 sessions/day × 2 proxy units each = up to 20) can
  already exceed that same 15-unit device limit — independent of anything
  in this batch, not fixed here. Recorded in `docs/roadmap.md`'s pre-launch
  checklist as an open pre-launch decision (raise `DEVICE_DAILY_LIMIT` to
  ~25, or lower `dailySessionLimit` to 7).

## 2026-09-15 (avatar picker: layout-bug diagnosis, carousel replacement,
illustrated avatar set)

- **[Product] Bug report, device-verified:** picking the last avatar in
  the first row of Settings' avatar grid made the grid itself visibly
  reflow — everything below it jumped down. Diagnosis done and confirmed
  before any code changed, one paragraph, per the task's own request:
  `AvatarTile` (`lib/widgets/avatar_tile.dart`) rendered a fixed
  `side × side` box for the unselected state, but wrapped that same box
  in an *additional* `Container` with `padding: EdgeInsets.all(2.5)` and
  a 2.5px `border` whenever `selected == true` — and since that outer
  `Container` had no explicit `width`/`height` of its own, it sized
  itself to "child + padding," making the selected tile's footprint
  `side + 5` logical pixels in both dimensions instead of `side`. The
  picker laid these out in a `Wrap` (not a `GridView`), which greedily
  fills each row up to the available width and only breaks to a new line
  once a tile no longer fits; growing one tile by 5px exactly at a row
  boundary was enough to push it (and everything after it) over that
  width threshold, so tapping the last tile in a row made the `Wrap`
  recompute where lines break and visibly reflow everything below it.
  Confirmed exactly as hypothesized — no surprises once traced.
- **[Product] The fix is structural, decided before writing the
  replacement:** selection state must never change a widget's own layout
  footprint — a ring/scale/pop is drawn *inside* a slot whose outer size
  is already fixed regardless of selection, never added around it via
  border+padding. Closing this the "same shape as the bug" way (a
  smaller border, a max-width clamp) would have just made the threshold
  harder to hit, not removed it — the actual fix is architectural: no
  code that draws a selection state may report a different size for the
  same content.
- **[Engineering] Picker replaced with a carousel, not just patched.**
  `AvatarCarousel` (`lib/widgets/avatar_carousel.dart`): a `PageView`
  (`viewportFraction: 0.45`) where the centered avatar *is* the selection
  — no separate confirm button. Neighbors continuously track drag
  position (scale ~0.8, opacity ~0.5 at one page away, computed from
  `pageController.page`, not a binary snapped state) so dragging feels
  smooth. Settling (via `NotificationListener<ScrollEndNotification>`,
  not `onPageChanged`, which fires mid-drag) fires
  `HapticFeedback.selectionClick()`, a one-shot ~180ms pop
  (`TweenSequence<double>` 1.0→1.06→1.0) on the settled tile, and
  `onSettled(avatar)`. Selection itself is a *separate* ring layer — one
  `AnimatedContainer` behind the `PageView` in a `Stack`, fixed
  width/height, recolored (never resized) whenever the settled avatar
  changes. This is the actual fix, not a different picker shape wearing
  the same bug: nothing about selecting an avatar here can change any
  widget's own size, because the thing that changes (the ring's fill
  color) lives in a box whose size was never a function of selection to
  begin with.
  - `AvatarTile` lost its `selected` parameter entirely instead of
    keeping a fixed-but-dead knob that already caused one real bug —
    after the ring moved into the carousel's own layer, nothing
    anywhere in the app still needed `AvatarTile` to draw a selection
    state itself. Confirmed by grep before removing it.
  - Reduced-motion (`MediaQuery.disableAnimationsOf`) zeroes both the
    pop's and the ring's animation duration, same pattern
    `practice_length_picker.dart` already established — not a new
    convention.
  - Reused, both inline: `OnboardingScreen` embeds `AvatarCarousel`
    directly above the name field ("face + name" as one identity screen,
    no new onboarding step — a random avatar is selected on mount, per
    the existing "no empty state" rule this app already applies
    elsewhere); `AvatarPickerScreen` (`lib/screens/avatar_picker_screen.dart`)
    pushes it from Settings, autosaving on settle (debounced 500ms so a
    fast multi-swipe writes once, not once per settle along the way; a
    pending debounce is flushed on `dispose()` so leaving mid-window
    doesn't lose the change) and `Hero`-flying the centered tile back to
    Settings' own preview row on pop. The carousel widget itself stays
    `Hero`-agnostic — an optional `centerTileBuilder` hook lets
    `AvatarPickerScreen` wrap just the settled tile in a `Hero`, without
    `OnboardingScreen` (which has no push/pop boundary to animate across)
    needing to know `Hero` exists at all.
- **[Product] The avatar set itself is illustrated now, not emoji.**
  Twelve pre-existing assets (`assets/avatars/avatar_01.webp`–
  `avatar_12.webp`, already in the repo, 508×508, transparent, ~360KB
  total — not created or renamed this batch), registered in `pubspec.yaml`
  as a folder (`assets/avatars/`), not listed file-by-file. `Avatar`
  (`lib/models/avatar.dart`) is rewritten as a plain class generated from
  one `count` constant (12) rather than the previous 8-case `enum` —
  `values` holds `count` singleton instances built once, so every
  accessor (`random`, `fromJson`, iterating `values` itself) returns an
  existing instance and `==` is plain reference equality, the same
  guarantee an enum gives for free. Adding avatar_13 later is "drop the
  file, add its character label, bump `count`" — no new switch case
  anywhere. Character labels (Koala, Snail, Elephant, Bee, Frog, Chick,
  Dinosaur, Cat, Turtle, Penguin, Giraffe, Hedgehog) were hand-matched to
  each asset (the task's own instruction — images aren't visible to the
  model building this) and read aloud via `Semantics` for VoiceOver/
  TalkBack, since the English-only UI convention already established
  elsewhere in this app (`docs/roadmap.md`'s backlog) means an English
  label, not a literal transliteration of "Kirpi."
- **[Product] Migration: an old id falls back silently, confirmed on a
  real device, not just in a unit test.** `Avatar.fromJson` returns
  `null` for anything that doesn't parse as `avatar_NN` with `NN` in
  range — including every id from the previous emoji-based set ('fox',
  'owl', 'lion', ...). Running the actual app against its own real,
  pre-existing sqlite profile (which still carried an old-scheme avatar
  id) showed Home's greeting fall back to the generic person-glyph
  placeholder exactly as designed — no crash, confirmed by screenshot,
  not assumed from reading the code.
- **[Product] The ring-color palette (docs/design-audit.md's "named
  exception") carried forward, renamed and expanded to ten — see that
  file's own updated status note under the Settings section for the
  full reasoning, including why the eight original hex values are
  unchanged and only two new ones were added.** `avatarRingColor(Avatar)`
  cycles the ten colors by index (`(avatar.index - 1) % 10`) rather than
  a hand-written 12-entry table — checked, not assumed, that this
  cycling doesn't accidentally land a green-ish ring on Frog (05),
  Dinosaur (07), or Turtle (09): it doesn't, and
  `avatar_ring_color_test.dart` pins that down as a regression test
  rather than trusting the coincidence as the set grows.
- **[Engineering] `UserProfile.copyWith` lost its `clearAvatar` flag** —
  dead after this batch (the carousel has no "clear back to nothing"
  gesture the way the old grid's tap-to-deselect did), confirmed by grep
  before removing it rather than left as an unused, previously-buggy knob
  sitting next to `clearAge`/`clearOccupation`, which stay legitimately
  used.
- **[Engineering] A test-only clock/seam and a real flake, both worth
  recording:**
  - `StorageService.clockForTesting` already existed from the previous
    batch; this one needed no equivalent for the carousel itself — the
    settle detection is driven by real scroll notifications, not a wall
    clock.
  - `tester.fling` on the carousel's `PageView` turned out genuinely
    flaky in this suite (velocity-based physics occasionally settling on
    a different page — or not moving at all — than intended); switched
    every carousel-driving test to `tester.drag` + `pumpAndSettle`, the
    more deterministic pattern for this kind of gesture. A second, real
    flake survived that switch: `OnboardingScreen`'s carousel starts on a
    genuinely random avatar with no injectable seam, so a test asserting
    "swiping changes the selection" could occasionally start already at
    the end of the list, where a forward drag has nowhere to go
    (`PageView` clamps, it doesn't wrap) and settles right back where it
    started. Fixed in the test, not the app: retry the opposite drag
    direction when the first one didn't move anything, rather than
    forcing a deterministic seed into `OnboardingScreen` just to make one
    test convenient.
- **[Product] Verified on-device in both themes** (Settings' preview row,
  the picker's carousel — including the Frog/cyan-ring case specifically,
  to see the green-avoidance rule with real eyes, not just the regression
  test — and onboarding's embedded carousel) via a temporary, untracked
  debug harness (`main.dart` swapped to directly render one target
  screen at a time, forcing `themeMode` explicitly rather than relying on
  the simulator's own appearance toggle — same technique and same
  reason earlier batches recorded this doesn't reliably propagate),
  deleted before commit; confirmed identical to the last-committed
  `main.dart` by `git diff` after reverting. `flutter analyze` and the
  full test suite (277 tests, up from 251) are clean.

## 2026-09-15 (Home: time-of-day greeting, bigger avatar, one leftover
check from the previous batch)

- **[Product] Fixed "Welcome back" copy, checked what it combined with
  before changing anything:** `HomeScreen`'s greeting was a fixed string,
  `'Welcome back, ${widget.userName}'` — `userName` is a required, non-
  nullable `String`, so there was never actually an empty-name case in
  practice (onboarding requires non-empty text), but nothing in the type
  system prevents one either. Replaced with `timeOfDayGreeting`
  (`lib/utils/greeting.dart`), a pure function over a `DateTime` returning
  exactly three words — "Good morning" (05:00–11:59), "Good afternoon"
  (12:00–17:59), "Good evening" (18:00–04:59, wrapping past midnight) —
  deliberately no fourth "night" slice and never "Good night": that
  phrase is an English farewell, not a greeting, and this app teaches
  English, so getting it backwards would be a real, visible mistake on
  the app's own home screen, not a style nit. The "$word, $name" shape is
  the same interpolation the old copy always used, generalized rather
  than reinvented; the one new case ("yoksa sadece") — an empty name
  rendering the greeting word alone, no dangling comma — was added
  because the task asked for it, not because a real profile can produce
  one today.
- **[Engineering] Clock seam, not `DateTime.now()` inline:** `HomeScreen`
  gained an injectable `clock` field (`DateTime Function()`, defaulting to
  `DateTime.now`), matching the class of seam
  `StorageService.clockForTesting` already established in this codebase
  (2026-09-15) — a boundary test constructing an exact `04:59`/`05:00`
  instant needs to control the clock directly, not depend on when the
  suite happens to run. `timeOfDayGreeting` itself doesn't need its own
  clock at all: it's a pure function over a concrete `DateTime`, which is
  what actually makes the four required boundary pairs
  (04:59/05:00, 11:59/12:00, 17:59/18:00, 23:59/00:00) trivial to assert
  directly, no fake clock required for that half of the tests.
- **[Product] Refresh-on-resume: checked before building anything, per
  the task's own instruction not to invent a second mechanism.** Grepped
  the app for `AppLifecycleState`/`WidgetsBindingObserver` — neither
  exists anywhere in this codebase. Per instruction, that means no new
  lifecycle hook and no polling `Timer` for the greeting alone; it
  recomputes on whatever rebuilds Home already does for other reasons
  (Daily Test/weak-spot loads, entitlement changes) and is accepted as
  not refreshing purely from time passing with nothing else happening.
  **The more important finding this surfaced:** `HomeScreen._loadTodaysDailyTest`
  has the identical gap for Daily Test's own day-rollover — it only runs
  from `initState`, so a device left open across local midnight won't
  show a new day's test as available until the next full rebuild either.
  Not fixed in this batch (out of scope, and a real `WidgetsBindingObserver`
  is the right fix, not something to bolt on as a side effect of a copy
  change) — recorded as an open bug in `docs/roadmap.md`'s pre-launch
  checklist instead.
- **[Product] Avatar enlarged, measured first:** the greeting-row avatar
  was `radius: 22` (a 44pt tile — exactly, not approximately, today's
  `≥44pt` touch-target minimum), confirmed by reading the code before
  changing it. Grown to `radius: 30` (60pt). Checked, not assumed, before
  touching it: `BrandScaffold` (`lib/widgets/brand_scaffold.dart`) builds
  its "band" as a plain `AppBar` from `title`/`appBar`; Home's greeting
  row is the first item of `children` (the scrollable body `ListView`),
  not part of the band at all — so growing the avatar has no effect on
  band height, nothing to report there. Also checked: Settings' own
  avatar row (the one wearing the `Hero` to `AvatarPickerScreen`,
  2026-09-15's avatar-carousel batch) is an independent call site of the
  same `AvatarTile` widget
  at its own `radius: 26` — untouched by this change, so that `Hero`
  pairing is unaffected. Verified on-device at 2.2× text scale with a
  deliberately long name: the row's existing `Flexible` +
  `maxLines: 1` + `TextOverflow.ellipsis` treatment (already there before
  this batch, for the old fixed copy) still does its job unmodified —
  text ellipsizes, the avatar keeps its own fixed size, nothing overflows
  or clips vertically.
- **[Product] Leftover check from the previous batch, confirmed
  intentional, left unchanged:** `avatarRingColor` cycles 10 named ring
  colors across 12 avatars (`(avatar.index - 1) % 10`), so avatar 11
  (Giraffe) and avatar 1 (Koala) share a ring color, and avatar 12
  (Hedgehog) and avatar 2 (Snail) share another. This is not a bug or an
  oversight — the previous batch's own instruction was explicitly to
  expand the palette "to 10" colors, not to 12, and the cycling formula
  was written and documented with that constraint in mind (see
  `theme.dart`'s own comment on `avatarRingColor`, 2026-09-15's
  avatar-carousel batch). Per this batch's own instruction to leave an
  intentional decision as-is, no code changed here.
- **[Engineering] A real test flake found and fixed while verifying this
  batch, in a test this batch didn't otherwise touch:**
  `settings_screen_test.dart`'s avatar-autosave test used the plain
  `profile` const (no avatar set), so the picker it opens falls back to
  `Avatar.random()` — the exact same unseeded-random class of flake
  already found and fixed in `onboarding_screen_test.dart` the previous
  batch, just not caught there because that fix didn't audit every other
  call site for the same pattern. Fixed the same way: started the test
  from an explicit `Avatar.values[3]`, safely clear of either end of the
  list, instead of a value that occasionally lands at the boundary a
  fixed-direction drag can't move past. Confirmed by five consecutive
  clean full-suite runs after the fix (it had failed roughly one run in
  nine before).
- **[Product] Verified on-device in both themes** (morning/dark,
  evening/light, plus a 2.2× text-scale + long-name stress check) via a
  temporary, untracked debug harness, deleted before commit; confirmed
  identical to the last-committed `main.dart` by `git diff` after
  reverting. `flutter analyze` and the full test suite (285 tests, up
  from 277) are clean.

## 2026-09-15 (Avatar picker screen: Done button, warmer copy, bigger
avatars — scoped to Settings' full-screen picker only)

- **[Product] Scope boundary honored, checked by inspection before and
  after:** the task named exactly what must stay untouched — transition
  animations, pop, haptic, ring-color transition, `Hero`, `PageView`
  physics, and `OnboardingScreen`'s embedded carousel — and all of it
  lives in the one shared `AvatarCarousel` widget both screens use.
  Rather than fork the widget or special-case Settings inside it, the
  two geometry values that needed to change (center radius,
  `viewportFraction`) became optional constructor parameters defaulting
  to the exact values already shipped, so `OnboardingScreen`'s call site
  (which doesn't pass either) is provably unaffected — not just
  unmodified source, confirmed by re-screenshotting onboarding
  side-by-side with before and finding it pixel-identical.
- **[Engineering] A "Done" button, and specifically *not* a second save
  path.** `AvatarPickerScreen` previously had no completion affordance at
  all — the app bar's back chevron was the only way out. Added a
  `FilledButton` reading "Done", pinned at the bottom via the same
  `SafeArea(top: false) + Padding` pattern `OnboardingScreen`'s own
  "Continue" button already uses — no new button style, and the app's
  `filledButtonTheme` already sets `minimumSize: Size.fromHeight(52)`,
  so the ≥44pt touch-target requirement is met by construction, not by
  anything added here.

  The explicit instruction was to *not* remove the existing autosave and
  *not* make Done into a second, competing save action — the worry named
  outright was a user who picks an avatar, leaves via the back button
  instead of Done, and loses the choice because it was never persisted.
  Traced the existing code before writing anything: `AvatarPickerScreen`
  already autosaves on every settle (debounced 500ms) and its `dispose()`
  already flushes any pending debounced write before the widget goes
  away, specifically so a fast "swipe then immediately leave" doesn't
  lose the change — this was built for the back button in the previous
  batch (2026-09-15's avatar-carousel batch) but is exit-path-agnostic by
  construction: it fires
  on `dispose()`, which *any* pop reaches, Done's included. So Done's
  entire handler is `Navigator.of(context).pop()` — nothing else. Back
  and Done are equivalent exit paths not because they were special-cased
  to agree, but because they both funnel through the one flush that
  already existed. Confirmed with a dedicated test that tapping Done
  immediately after a swipe (still inside the debounce window) still
  saves exactly once, a second test that Done after the autosave already
  fired does *not* write again, and a third that both exit paths land on
  the identical saved avatar.
- **[Product] Copy and typography, checked before touching either.** The
  task's own card rule (docs/design-audit.md, 2026-09-10: a container is
  only justified around a single tap target or something carrying
  semantic color, never just "for readability") turned out not to apply
  here at all — read the actual widget tree first rather than assuming:
  "Swipe to choose your avatar" was already plain `Text`, no
  card/box/frame around it to remove. The real complaint was the
  typography (`bodyMedium`, a caption-weight role) reading as an
  afterthought instead of the screen's actual instruction. Changed the
  copy to "Pick your study buddy" and the style to
  `textTheme.titleMedium` at `FontWeight.w700` — the same role/weight
  pair `OnboardingScreen`'s own "What should we call you?" /
  "Why are you learning English?" prompts already use, so this screen's
  one line of instructional text now reads with the same voice the rest
  of the app already established, not a new one. No new color or font
  defined; both come straight off `Theme.of(context).textTheme`.
- **[Product] Avatar enlarged, measured first, and *reduced* from a first
  attempt once the actual constraint was checked numerically instead of
  by eye.** Current radius (56) and `viewportFraction` (0.45) confirmed
  by reading `avatar_carousel.dart` before changing anything. A first
  pass grew both together to 80/0.6, on the assumption that a bigger
  avatar needs a wider page slot — screenshotted on the 375pt iPhone SE
  simulator and found the neighbor avatars reduced to a barely-visible
  sliver of color at the screen edge, nowhere near "still recognizably an
  avatar," which is the task's own named critical constraint (swiping is
  the *only* selection method, so losing the "there's something to swipe
  to" signal is a real regression, not a nicety). Worked the geometry out
  numerically instead of guessing again: a wider `viewportFraction`
  shrinks how much of the *next* page's own width is exposed at the
  screen edge, which is what actually controls neighbor visibility —
  growing it alongside the radius was working against the goal, not
  toward it. Grid-searched center radius against `viewportFraction` for
  the largest radius that keeps a neighbor's own avatar at least
  half-visible at both 375pt and 320pt width while its ring stays
  strictly narrower than its own page (no overflow) at either size;
  landed on radius 64 / `viewportFraction` 0.5 — a real but modest
  enlargement (+14% over 56), deliberately smaller than the first
  attempt once neighbor visibility was treated as the binding constraint
  rather than "as big as possible."

  320pt verification is calculation-only, not on-device: tried creating a
  1st-generation iPhone SE (320pt) simulator against the currently
  installed iOS 26.5 runtime and Xcode refused it outright
  ("Incompatible device") — that hardware profile is no longer
  supported at all on current tooling, not something this session could
  work around.
- **[Product] Verified on-device in both themes, two widths:** the 375pt
  iPhone SE simulator (light and dark) and the larger iPhone 17 simulator
  (light), via a temporary, untracked debug harness rendering
  `AvatarPickerScreen` directly, deleted before commit; a separate pass
  of the same technique re-confirmed `OnboardingScreen`'s own screen is
  unchanged. `flutter analyze` and the full test suite (289 tests, up
  from 285) are clean, including three consecutive clean full-suite runs
  to rule out the gesture-based flakiness this exact test file has hit
  before (2026-09-15's Home greeting/avatar batch).

## 2026-09-15 (Avatar asset fix: the vertical-line bug, Dinosaur → Crab)

- **[Product] Diagnosed a vertical-line bug reported inside the
  onboarding carousel's selection ring, on the Dinosaur avatar
  specifically — root cause confirmed by inspecting real pixel data, not
  guessed from the widget tree.** Decoded all twelve bundled `.webp`
  files directly and found the defect in exactly one: `avatar_07.webp`'s
  columns x=1–3 carried a translucent light-gray stripe (alpha ~11–45%
  of full) running the asset's entire 508px height, while every other
  avatar's edge columns/rows were fully transparent (alpha 0). Two
  competing hypotheses were checked and ruled out rather than assumed
  away:
  - **Render-time filter bleed at scale-up** — ruled out because the
    stripe already exists at that opacity across 508 continuous rows in
    the *raw decoded pixels*, before `Image.asset`'s default filtering
    ever touches it. Filtering could soften it by a fraction of a pixel;
    it can't manufacture 508 rows of correlated alpha out of clean data.
  - **`PageView` neighbor-page bleed at the carousel's center slot** —
    ruled out on two grounds: `_CarouselPage`'s `Transform.scale` never
    scales the settled/center page past 1.0× its own slot (only a brief
    1.06× "pop"), so nothing has room to bleed in from an adjacent page;
    and, decisively, the line only ever appeared on Dinosaur, never on
    whichever avatar happened to be centered — a layout-level seam would
    show on any avatar sitting in that position, not one specific
    illustration.
  - Also confirmed, not assumed: the colored selection ring
    (`avatarRingColor`) was never the cause and removing it would not
    have fixed this on its own. `AvatarTile` (Home's greeting, Settings'
    preview row) already renders with **no background at all**, and the
    defect is in the asset's own pixels — it shows there too, just
    against whatever sits behind it instead of a ring.
  - No source PNG/PSD exists in the repo to compare against (only the
    final `.webp`s are ever committed), so which pipeline step
    introduced the defect is unknown — moot, since the fix is to the
    shipped file regardless of when it was introduced.
- **[Product] Dinosaur retired; a new Crab illustration takes the
  avatar_07 slot** — a manual asset replacement made outside this
  session, verified clean on-device beforehand. `Avatar`'s numbering is
  by asset slot (`avatar_07.webp`), not creature identity, so this needed
  no `count`/index change, only the semantic label
  (`_semanticLabels[6]`) VoiceOver/TalkBack reads aloud.
- **[Engineering] Closed out the manual swap properly instead of trusting
  it at face value.** The replacement file was a genuine WebP with a real
  alpha channel (confirmed by decoding it, not by trusting the `.webp`
  extension) — but 1024×1024 against every sibling avatar's 508×508, and
  121KB against the set's normal 25–43KB range. Resized to 508×508 and
  re-encoded lossy quality 90: read each sibling file's own RIFF/VP8
  header first to confirm the set's actual convention (lossy `VP8 ` +
  a separate `ALPH` alpha chunk, not lossless `VP8L`) rather than
  guessing at a format to match. Landed at 33KB, back in the normal
  range. The source file's own edges had a clean 10px fully-transparent
  margin before downscaling, checked explicitly so the resize filter had
  no hard alpha edge to ring against.
- **[Engineering] Writing the promised regression test surfaced two more,
  much smaller, unrelated pre-existing defects — fixed, not carved out as
  exceptions.** Running the same edge-alpha sweep across all twelve
  assets (not just avatar_07) found `avatar_01.webp` carrying 22 isolated
  pixels at alpha=1/255 on its top row and `avatar_03.webp` carrying 2 at
  alpha=1/255 on its bottom row — WebP lossy-compression noise at the
  boundary of an already-transparent region, invisible at that opacity
  and scattered rather than a contiguous line, so a materially different
  (and far less severe) defect than Dinosaur's.
  **Corrected after review, in a follow-up commit:** the first pass
  zeroed both rows and re-saved through the same lossy quality-90 path
  used for avatar_07, which re-compresses every pixel in the image, not
  just the ~1px sliver actually being fixed — the wrong tool for a
  targeted correction, even at a quality setting high enough that no
  difference was visible. Redone from each file's own pre-fix original
  (`git show` against the commit before this fix): decoded to raw RGBA,
  zeroed only the exact pixels found nonzero (confirmed programmatically
  — 22 on avatar_01, 2 on avatar_03, matching the counts above exactly),
  and re-saved as **lossless** WebP (`lossless=True, exact=True`) so
  every other pixel in each file is bit-for-bit identical to the
  original — verified directly, not assumed, by diffing the decoded
  arrays. This makes both files noticeably larger than the lossy set's
  normal 25–43KB range (avatar_01: 31.5KB → 84.1KB; avatar_03: 42.7KB →
  84.9KB) — an accepted, deliberate tradeoff: pixel-exact correctness on
  two files the pipeline otherwise wouldn't touch again, not a size
  target.
- **[Engineering] New `avatar_asset_edges_test.dart` decodes real asset
  bytes — the only path that could have caught the original bug.** Loads
  each of the twelve bundled `.webp` files via `rootBundle.load` (real
  bytes, not a mock or a widget-level check), decodes with `dart:ui`'s
  `instantiateImageCodec`, and asserts alpha is 0 on every pixel of the
  outermost edge on all four sides. A widget test on `AvatarTile`/
  `AvatarCarousel` could never have caught this class of bug — those
  widgets render whatever bytes the asset file contains, correctly; the
  defect was in the bytes themselves.
- **[Product] Textual "Dinosaur" references updated where they describe
  current behavior — `avatar_ring_color_test.dart`'s expectations and
  comments now read "Crab" for avatar_07, with a note that it stays in
  that test's coverage for the index/ring-color pairing, not because a
  crab is green.** Deliberately left alone: `docs/build-log.md`'s own
  2026-09-15 "avatar picker: layout-bug diagnosis, carousel replacement"
  entry and `docs/roadmap.md`'s matching passage, both of
  which correctly describe the app as it was named at the time — the
  same don't-rewrite-history call already made for the "AI Voice
  Practice" → "AI Practice Partner" rename (2026-09-05, this file).
- **[Product]** `flutter analyze` and the full test suite (290 tests, up
  from 289) clean.

## 2026-09-15 (Avatar presentation: dropped the colored ring, transparent
background + ground shadow)

- **[Product] Inventory before touching anything, per this batch's own
  request: where is the colored circle actually drawn?** Grepped every
  avatar render site (`avatar_tile.dart`, `avatar_carousel.dart`,
  `avatar_picker_screen.dart`, `settings_screen.dart`, `home_screen.dart`,
  `onboarding_screen.dart`) for `BoxShape.circle`/`CircleBorder`/
  `BoxDecoration`. Confirmed exactly the expected single location:
  `AvatarCarousel`'s own `AnimatedContainer` selection-ring layer, behind
  its `PageView`. `AvatarTile` itself — used bare on Home's greeting and
  Settings' preview row — already had no background circle at all (only
  its null-avatar placeholder branch draws a filled box, for an entirely
  different reason: a generic person-icon tile, not a per-avatar color).
  So "remove the ring" was scoped to one widget, confirmed rather than
  assumed before writing any code.
- **[Engineering] The ring layer and its color palette are deleted, not
  replaced by another named exception.** `AvatarCarousel`'s
  `AnimatedContainer`/`Key('avatarSelectionRing')` is gone; the carousel's
  outer `SizedBox` height is now `centerRadius * 2 * 1.12` (just enough
  slack for the settle "pop" animation's 1.06× scale and the new ground
  shadow's blur to paint without clipping), replacing the old
  `centerRadius * 2 + ringPadding * 2` ring-diameter formula.
  `avatarRingColor1`–`avatarRingColor10`, `_avatarRingColors`, and
  `avatarRingColor()` are deleted from `theme.dart`; `avatar_ring_color_
  test.dart` is deleted outright, not left disabled. `docs/design-audit.md`'s
  avatar named-exception section gets a new status block recording the
  removal and why nothing replaces it as a named exception (a ground
  shadow isn't a per-avatar identity color).
- **[Product] Selection indicator: unchanged mechanism, now doing the
  whole job on its own.** `_CarouselPage` already scaled the settled page
  to full size/opacity against neighbors at ~0.8 scale/~0.5 opacity,
  continuously interpolated by drag position (`Transform.scale`/`Opacity`
  reading `pageController.page`) — this was already implemented, just
  previously upstaged by the ring as the more obvious cue. No change to
  `radius`/`viewportFraction` on either call site (onboarding's embedded
  carousel or `AvatarPickerScreen`), so the existing "neighbor stays
  ≥50% visible at 375pt/320pt" geometry from the previous batch is
  untouched — confirmed by diff, not re-measured.
- **[Product] Semantics: `selected` added explicitly, not assumed to
  already exist.** Checked first: the carousel's `Semantics` wrapper on
  each page had no `selected` flag before this batch — nothing marked
  the centered avatar as selected for a screen reader beyond it being
  the widget currently in view. Added `selected: index == settledIndex`
  so a screen reader announces the change explicitly, independent of any
  visual cue (the ring no longer exists to lean on even implicitly). New
  test in `avatar_carousel_test.dart` drags the carousel and asserts the
  `SemanticsFlags.isSelected` tristate flips off the original avatar and
  onto whichever one actually settled.
- **[Engineering] Ground shadow: soft ellipse behind the illustration,
  inside `AvatarTile` itself so every render site gets it automatically.**
  A `Stack` inside `AvatarTile`'s existing `SizedBox` — the illustration
  on top, a blurred elliptical mark (`_AvatarGroundShadow`) positioned
  near the bottom, both scaled by `radius` so Home's 30, Settings' 26,
  and the carousel's 56/64 all get a proportionally sized mark with one
  formula, not four hand-tuned constants: ellipse width `radius * 1.3`,
  height `radius * 0.32`, blur sigma `radius * 0.16`, anchored `radius *
  0.12` above the tile's own bottom edge. Positioned by a fixed fraction
  of tile height rather than measured per illustration — the twelve
  assets share a consistent centered-character-with-headroom composition,
  so one general-purpose placement reads correctly across the set without
  tuning each individually. The null-avatar placeholder is deliberately
  excluded: it already reads as a filled UI element (a bordered icon
  tile), not a floating illustration, so grounding it the same way would
  be redundant, not consistent.
- **[Product] Theme-aware color, measured rather than guessed — one
  black shadow does not work in both themes.** `BrandScaffold`'s own body
  color is `colorScheme.surfaceContainerLow`: `#FAF3EC` (light) and
  `#1C1B1F` (dark, matching the task's own reference value). Computed
  WCAG contrast of a black shadow blended into each: light hits a good
  ~1.6–1.8 contrast at 20–25% alpha, but dark tops out at only ~1.16
  contrast even at 65% alpha — a black shadow is nearly invisible on a
  body that's already near-black. Landed on `avatarGroundShadowColor`/
  `avatarGroundShadowOpacity` (`theme.dart`): black at 20% alpha in
  light, **white** at 11% alpha in dark — matching Material 3's own
  dark-theme convention that grounded/elevated surfaces read lighter, not
  darker, against a near-black background. Both land at a comparable
  ~1.4–1.6 contrast against their own body.
- **[Engineering] A real bug found while adding the shadow's `Stack`,
  not by inspection — an image collapsing to zero size in a way that
  only a widget test surfaced.** Wrapping `Image.asset` in a `Stack`
  alongside the new shadow layer (previously it was the tile's sole,
  tightly-constrained `SizedBox` child) changed it from tightly
  constrained to loosely constrained: `Stack` gives a non-`Positioned`
  child loose constraints, and `RenderImage` with no explicit
  width/height falls back to `Size.zero` for any frame before the asset
  has actually decoded — a case the old tight `SizedBox` constraint never
  exposed, since tight constraints force a size regardless of decode
  state. Surfaced as a `tester.tap` hit-test warning in
  `settings_screen_test.dart` (only at that test's own custom 390pt
  viewport, which is what made it visible at all) — diagnosed by
  measuring the actual `Image` rect directly rather than guessing from
  the warning text, which showed a genuine `Rect.fromLTRB(43.5, 278.0,
  43.5, 278.0)`, i.e. a real zero-size collapse, not test flakiness.
  Fixed with explicit `width`/`height` on the `Image.asset` matching the
  tile's own side length — removes the ambiguity outright rather than
  working around Stack's sizing behavior. New regression test in
  `avatar_tile_test.dart` asserts the illustration's own rendered rect is
  exactly `radius * 2` on both axes, not just the outer tile's.
- **[Product] Legacy/unknown avatar ids:** unaffected by this batch,
  confirmed rather than assumed — `Avatar.fromJson`'s existing null
  fallback and `AvatarTile`'s existing null-avatar placeholder branch
  were not touched, and the full existing `avatar_test.dart` suite
  (including the previous-emoji-set-id fallback case) still passes
  unchanged.
- **[Product]** `flutter analyze` and the full test suite (291 tests, up
  from 290) clean.

## 2026-09-15 (Settings' avatar picker: bigger center avatar, second look
after the ring's removal)

- **[Product] Measured the actual "empty space" before touching anything,
  per this batch's own instruction — it isn't a layout gap.** The tile's
  own box is a square (`side × side`) and every avatar asset is a square
  508×508 canvas, so `BoxFit.contain` already fills the box edge to edge
  with no letterboxing — there's no slack in the *layout* to reclaim.
  What reads as empty space is padding baked into each illustration's own
  canvas, and it varies far more than expected across the set: computed
  each avatar's non-transparent bounding box directly. Fill ratio ranges
  from 63% width (Giraffe, avatar_11) to 99% height (Snail, avatar_03) —
  Snail in particular has almost zero margin (0.2–0.4% top/bottom).
  **Conclusion: a uniform crop/zoom into the illustrations themselves
  isn't safe** — any zoom factor large enough to meaningfully shrink the
  padding on the roomier avatars would clip Snail's already-tight
  canvas. Confirms this batch's own step 2 (grow the slot, not the
  image) is the right lever, not a fallback.
- **[Engineering] The previous batch's "64/0.5 is the largest radius that
  keeps the neighbor half-visible" belief doesn't survive being measured
  directly — corrected, not just accepted at face value.** Built a widget
  test that renders the real `AvatarCarousel` at a grid of `centerRadius`
  (56 through 88) and `viewportFraction` (0.4/0.45/0.5/0.55) values, at
  both 320pt and 375pt, and reads the neighbor avatar's own rendered rect
  to compute its actually-visible fraction (rather than trusting hand
  algebra, which this session also derived and cross-checked against the
  measurement — they agree). Result: **the visible fraction depends only
  on `viewportFraction`, not on `centerRadius` at all** — exactly 50% at
  vf 0.5 for every radius tested, at both widths. The previous batch's
  own reasoning had silently conflated two different constraints: peek
  visibility (radius-independent) and the *ring's* own diameter needing
  to stay narrower than its page (very much radius-dependent, and — with
  the ring now deleted — no longer a constraint that exists at all).
- **[Product] New binding constraint, found the same way: the settled
  tile's own diameter fitting inside its own page slot at the narrowest
  supported width.** `2 * centerRadius <= viewportFraction * screenWidth`
  at the tightest case (320pt, `viewportFraction` fixed at 0.5, the
  largest value that still keeps peek visibility at exactly half) gives
  `centerRadius <= 80`. Picked exactly 80: the settled tile fills its own
  page slot with zero overflow at 320pt, and has slack to spare at 375pt.
  `viewportFraction` itself is unchanged at 0.5 — the actual lever this
  batch pulls is `centerRadius` alone.
  - **Before → after:** center avatar diameter 128pt → 160pt (+25%,
    every avatar scales uniformly, so a 63%-fill avatar like Giraffe
    still shows proportionally the same character size increase as a
    99%-fill one like Snail). Neighbor's own rendered tile: 102.4pt →
    128pt diameter; visible peek width **51.2pt → 64pt, identical at
    320pt and 375pt** (the neighbor's own size depends only on `radius`
    and the fixed `neighborScale`, never on screen width — confirmed by
    the same measurement, and worth recording since the previous batch
    treated 320pt/375pt as needing separately-recomputed numbers, which
    they no longer do without the ring's width-vs-page constraint).
  - `AvatarCarousel`'s own `_neighborScale` (0.8) is untouched — reducing
    it further (offered as a fallback lever in this batch's own brief)
    turned out unnecessary once the actual binding constraint was
    corrected; the radius increase alone is a full, geometry-justified
    +25%.
- **[Product] Scoped to exactly the Settings full-screen picker, verified
  by diff, not just intent.** Only `avatar_picker_screen.dart`'s own
  `_centerRadius` constant changed; `AvatarCarousel`'s defaults (56/0.45,
  what `OnboardingScreen`'s embedded carousel still gets) are untouched,
  and `git status` after this batch shows exactly two files touched (the
  screen and its test) — nothing in `avatar_carousel.dart` itself needed
  to change, since `centerRadius`/`viewportFraction` were already
  per-instance constructor parameters from the previous enlargement
  batch (2026-09-18 originally, corrected to 2026-09-15 above).
- **[Engineering] New regression test group in
  `avatar_picker_screen_test.dart`** asserts the neighbor stays ≥50%
  visible at both 375pt and 320pt against the *real* `AvatarPickerScreen`
  (not a bare `AvatarCarousel` with hand-picked parameters) — written to
  hold regardless of whatever `centerRadius` is currently set to (it
  re-measures the actual rendered geometry each time), so a future change
  to either constant gets caught here rather than only on a real device.
- **[Product]** `flutter analyze` and the full test suite (293 tests, up
  from 291) clean.

## 2026-09-15 (Home avatar → Settings' avatar picker: a real transition,
after checking what "transition" could even mean here)

- **[Product] Checked the actual navigation mechanism before assuming a
  Hero flight was possible at all.** Home's avatar tap goes through
  `app.dart`'s `_switchTab(2)` — an `IndexedStack` index swap, not a
  `Navigator` route change. `Hero` only animates across a route push/pop
  transition; there is no such transition for a tab swap to hang one off
  of. Settings' own avatar preview row already wraps its `AvatarTile` in
  `Hero(tag: avatarHeroTag, ...)`, for the *existing* Settings → picker →
  back flight — a separate, already-working case.
- **[Product] Stopped and presented options rather than picking one**,
  per this batch's own instruction once the tab-switch finding came back.
  Landed on a third option beyond the two originally offered: keep the
  tab model itself untouched everywhere else, but change Home's avatar
  specifically to push the *existing* `AvatarPickerScreen` route directly
  (the same screen Settings' "Change avatar" already opens) instead of
  switching tabs — giving Home's avatar a real Hero flight to the
  carousel's centered avatar, without turning Settings into a differently
  -reached screen for every other path into it.
- **[Engineering] `AvatarPickerScreen` gained a required `heroTag`
  parameter** — `avatarHeroTag` (Settings' own, unchanged) and a new
  `homeAvatarHeroTag`, both defined in `avatar_picker_screen.dart`.
  Deliberately *not* the same tag reused for both entry points: Home and
  Settings are both permanently mounted inside `app.dart`'s
  `IndexedStack` (every tab stays alive, not just the visible one), so if
  Home's avatar and Settings' preview row shared one Hero tag, both would
  be mounted simultaneously the instant either one pushed this screen —
  Flutter throws on exactly that ("multiple heroes that share the same
  tag"). One tag per *entry point* avoids this by construction rather
  than by convention. `AvatarCarousel`'s own existing architecture already
  guarantees the tag lives on exactly one page at a time (`centerTileBuilder`
  only ever wraps the *settled* index, never a page mid-drag) — verified
  directly with a new test that checks the tagged-Hero count stays at
  exactly 1 through a drag, not just at rest.
- **[Product] `HomeScreen`'s own avatar wrapped in
  `Hero(tag: homeAvatarHeroTag, ...)`**; `app.dart`'s `onAvatarTap` now
  calls a new `_openAvatarPickerFromHome(context)` instead of
  `_switchTab(2)`, pushing `AvatarPickerScreen` with that tag and a
  `_changeAvatar` callback that mirrors `SettingsScreen._changeAvatar`
  (save via `StorageService`, update `_profile` via `setState`) — written
  again rather than shared, since the two call sites read from different
  state shapes and sharing would cost more indirection than the ~5 lines
  saved. A `late final Avatar _fallbackAvatarForPicker` mirrors
  `SettingsScreen`'s own fallback for the same edge case: a legacy
  profile with no avatar yet, computed once so it doesn't re-roll on
  every open.
- **[Engineering] A real, if subtle, flicker risk found and fixed while
  making sure the flight would actually look right, not assumed away.**
  `AvatarPickerScreen`'s pending-debounced-change flush used to live only
  in `dispose()` — fine for a plain pop, but `dispose()` doesn't run
  until *after* a pop's transition animation finishes, which is too late
  for a Hero flight: the destination avatar (Home's or Settings') needs
  to already show the new avatar *before* the flight starts, or it
  visibly arrives showing the old one and only then jumps to the new one.
  Fixed by wrapping the screen in `PopScope(canPop: false,
  onPopInvokedWithResult: ...)`, routing every exit path — Done, the
  AppBar back chevron, a system back gesture — through one `_popNow`
  that flushes synchronously *before* calling `Navigator.pop()` itself.
  This is a change to the *shared* `AvatarPickerScreen` widget, so it
  also fixes the same latent risk for Settings' existing flow, not just
  Home's new one — Settings' own entry point and destination are
  otherwise completely unchanged, confirmed by diff. New regression test
  pumps a single frame right after tapping Done (mid-transition, well
  before `dispose()` would ever run) and asserts the change has already
  been reported.
- **[Product] The ground shadow needed no special handling at all for the
  flight, checked rather than assumed.** It's painted inside `AvatarTile`
  itself, which is what `Hero` wraps on both ends — Flutter's default
  Hero shuttle flies one captured widget subtree (image + shadow
  together) and scales the whole thing between the two endpoint rects, so
  the shadow scales in lock-step with the illustration throughout, with
  no separate logic needed to keep it from breaking or duplicating.
- **[Product] `MediaQuery.disableAnimationsOf` branches the push itself**:
  a zero-`transitionDuration`/`reverseTransitionDuration` `PageRouteBuilder`
  when true, the normal `MaterialPageRoute` otherwise — the same
  manual-gating pattern this app already uses everywhere else motion
  appears, since Flutter route transitions don't automatically respect
  this setting on their own.
- **[Engineering] Tests, in `home_screen_test.dart` and
  `avatar_picker_screen_test.dart`**: tapping Home's avatar opens
  `AvatarPickerScreen` via a real push (Home itself is covered, not just
  hidden — confirming this isn't the old tab switch in disguise); Done
  pops back to `HomeScreen`; the pushed route's own `transitionDuration`
  is zero under `disableAnimations` and non-zero otherwise (checking the
  route's configuration directly, this suite's own established idiom,
  rather than racing partial animation frames); the mid-debounce flush
  timing fix above, and the exactly-one-tagged-Hero invariant through a
  drag. Reused the "minimal harness reproducing the real wiring" testing
  approach this file and `avatar_picker_screen_test.dart` already used
  (rather than driving the full `GrammarLensApp` through onboarding just
  to reach Home) — consistent with, not a new pattern for, this suite.
- **[Product]** `flutter analyze` and the full test suite (299 tests, up
  from 293) clean.

## 2026-09-15 (Premium screen redesign, Batch 0 — diagnosis, no code)

- **[Product]** A diagnosis-only batch, per its own instruction ("Kod yok.
  Ölçüm iste, izlenim değil"): every claim below is checked against real
  code or measured numerically, not eyeballed. Full report given to Ahmet
  in-conversation; recorded here so the reasoning survives past that
  message.
- **Comparison table had a real factual error**, not just stale copy:
  "Targeted weak-spot practice" showed free = "—", but
  `StorageService.freeDailyPracticeLimit = 1` and `launchPracticeSet`
  (lines 64–84) genuinely grant a free user one such session per day.
  "Questions from your own mistakes" turned out to be either describing
  the same capability redundantly, or Daily Test's own free error-profile
  personalization mislabeled as premium-only — either reading makes it
  wrong or redundant. Recommended merging both into one row, "Practice
  your weak spots", Free = "1 a day" (read from the constant, never
  retyped), Premium = ✓.
- **Premium strip color measured, not assumed.** D1's own rule (orange
  never becomes a surface in dark mode) rules out `primary`; the existing
  `secondaryContainer`/`onSecondaryContainer` pair (already used by the
  selected plan card) is the compliant choice. Contrast:
  `onSecondaryContainer` on `secondaryContainer` — **9.79:1 light, 7.13:1
  dark**, both comfortably clearing 4.5:1 (text) and 3:1 (icon). Checked
  what the *current* code actually uses for premium checkmarks
  (`colorScheme.secondary`) against that same background and found a real
  problem hiding there: **2.53:1 in dark mode — fails the 3:1 icon
  minimum outright.** Must switch to `onSecondaryContainer`, not just add
  a colored strip and leave the icon color alone.
- **FittedBox(scaleDown) on "PREMIUM"**: caused by a fixed 56px column
  plus letter-spacing pushing the word past it. Fix falls out of the
  redesign (the column becomes a real proportional width once it's a
  highlighted strip) plus dropping the tracking; needs a widget-test check
  at large `TextScaler` once built, since 12px literal font size still
  scales with the ambient text scaler by default.
- **Debug fixture pricing is concretely feasible, checked against the
  actual SDK source**, not assumed: `purchases_flutter`'s `Offering`/
  `Package`/`StoreProduct`/`IntroductoryPrice` all have public `const`
  constructors — a realistic fixture is buildable in pure Dart, no
  platform channel involved. Recommended mirroring
  `debugAccessOverride`'s exact release-safety shape (`kDebugMode`-gated,
  tree-shaken out of a release build) rather than inventing a new
  mechanism.
- **A real structural gap found for "sticky CTA"**: `PremiumScreen`
  currently uses `BrandScaffold`'s `children:` (an implicit `ListView`),
  so the CTA is *not* pinned today — it scrolls with everything else.
  Achieving a fixed footer needs the `body:` + manual
  `Column(Expanded scrollable + fixed footer)` shape
  `AvatarPickerScreen` already uses. Not cosmetic — a real layout change.
- **Analytics surface checked, found smaller than expected**: neither
  `PremiumScreen` nor `SubscriptionService` fire any event internally
  today (no `paywall_viewed`/`trial_started` instrumentation exists at
  all) — the only two events anywhere near this screen
  (`modeSelected(modePremium)`, `freePracticeQuotaExhausted()`) fire
  *before* `PremiumScreen` is even pushed, from Home and the weak-spot
  quota path respectively, and are untouched by an internal redesign.
- **Hero avatar data source**: `PremiumScreen` doesn't receive
  `avatar`/`UserProfile` today. All four push call sites
  (`HomeScreen`, `FirstLaunchFlow`, `practice_launch.dart`,
  `WeakSpotDetailScreen`) already hold a `StorageService` instance,
  confirmed by grep — recommended `PremiumScreen` take
  `required StorageService storageService` and read the profile itself
  in `initState`, rather than threading `Avatar?` through four
  inconsistent call sites (two of which are plain functions, not widgets
  with profile state already in scope).
- **X + "Maybe later"**: recommended keeping both, but moving "Maybe
  later" into the new fixed footer — today it can scroll out of view
  entirely on a long page, an existing latent gap the restructure
  incidentally closes.
- No code changed this batch.

## 2026-09-15 (Premium screen redesign, Batch 1 — debug-only pricing
fixture)

- **[Engineering] `SubscriptionService.getOfferings()` checks a new
  debug-only fixture first**, mirroring `debugAccessOverride`'s exact
  shape: `debugFixtureOffering` (getter, `debugModeForTesting`-gated) and
  `setDebugFixtureOffering({required bool enabled})` (setter, same gate).
  Release-safety is the same proven mechanism, not a new one —
  `kDebugMode` folds to `false` at compile time and the Dart compiler
  tree-shakes everything behind it out of a release binary; a new test
  file (`subscription_service_debug_fixture_offering_test.dart`) proves
  this the same way `subscription_service_debug_override_test.dart`
  already does for the entitlement override (simulate release via
  `debugModeForTesting = false`, assert the fixture is unreachable even
  if one was set beforehand).
- **`buildDebugFixtureOffering()` (public, top-level)** builds the
  fixture from PRD v2 §13.2's stated prices — $5.99/month, $49.99/year,
  a 7-day free trial on both — using `purchases_flutter`'s own `const`
  constructors (`Offering`/`Package`/`StoreProduct`/`IntroductoryPrice`),
  confirmed available by reading the installed package source directly
  rather than assuming. **Only the raw numbers are fixed**: the annual
  plan's per-month equivalent (`pricePerMonth`/`pricePerMonthString`) is
  computed here as `49.99 / 12`, a real division in code, not a
  separately typed-out literal that could silently drift from it — so
  `PremiumScreen._planPricing`'s existing "Save %" computation runs
  against this fixture for real, exercising the same math path a real
  product would, rather than being bypassed by a fixture that already
  did the work. Public specifically so a test can check the fixture's
  own numbers independent of the `kDebugMode` gate around it.
- **Settings > Developer gained "Preview paywall pricing"** — a plain
  `SwitchListTile`, not the `SegmentedButton` the entitlement override
  uses, since this is a single boolean, not a three-way choice.
  **Session-only by design, per this batch's own instruction**: reads
  its initial value from `subscriptionService.debugFixtureOffering`
  directly (never a separate stored preference, so it can't disagree
  with what `PremiumScreen` would actually see), and its setter
  (`_setPreviewPaywallPricing`) never touches `StorageService` at all —
  unlike the entitlement override right above it in the same section,
  which does persist. New tests confirm both the initial-value-reflects-
  reality behavior and that toggling it never writes to storage.
- **[Product]** `flutter analyze` and the full test suite (312 tests, up
  from 299) clean.

## 2026-09-15 (Premium screen redesign, Batch 2 — structure, comparison
rows, the Premium strip)

- **[Engineering] Structure: `BrandScaffold`'s `children:` (implicit
  `ListView`) replaced with `body:` + a manual `Column` — a scrollable
  `Expanded` middle plus a genuinely fixed footer**, the same shape
  `AvatarPickerScreen` already uses. This is the actual fix for Batch 0's
  finding that the CTA was never really pinned before — it just happened
  to be reachable without scrolling at one common screen size.
- **Footer content, by state** (`_PremiumFooter`, `Key('premiumFooter')`
  for tests): **loading** — a disabled `FilledButton` with an inline
  spinner (no disclosure, nothing to disclose yet) plus "Maybe later".
  **loaded** — the purchase status banner (idle/purchasing show nothing,
  already covered by the button itself), the CTA, the disclosure line,
  "Maybe later" (hidden once a trial has actually started — the CTA
  becomes "Continue" then, a second identical exit would be redundant).
  **pricing-unavailable** — *only* "Maybe later", no CTA, no disclosure;
  the retry card stays in the scrollable body, not duplicated into the
  footer. **purchase error** — unchanged from before: the same CTA allows
  retrying directly, no separate "Retry" button. Restore Purchases and
  the legal links moved to the end of the scrollable body, per this
  batch's own instruction.
- **Footer height measured at all four required combinations** (`Size ×
  textScale`, fake offering loaded so the disclosure line is present —
  the tallest realistic footer state):

  | Size | textScale | Footer height | % of viewport |
  |---|---|---|---|
  | 320×568 | 1.0 | 160.0pt | 28.2% |
  | 320×568 | 1.3 | 174.0pt | 30.6% |
  | 375×667 | 1.0 | 160.0pt | 24.0% |
  | 375×667 | 1.3 | 170.0pt | 25.5% |

  All four comfortably clear of the 40%-of-viewport stop-and-report
  threshold (worst case 30.6%, at 320×568 @1.3×) — no stop needed, but
  recorded here as the actual measurement this batch's brief asked for,
  not an assumption.
- **Comparison table merged from five rows to four**, per Batch 0's own
  finding: "Questions from your own mistakes" and "Targeted weak-spot
  practice" both claimed free = "—", which was wrong — `launchPracticeSet`
  genuinely grants `StorageService.freeDailyPracticeLimit` (1) such
  sessions/day. Merged into "Practice your weak spots", Free shown as
  **"${StorageService.freeDailyPracticeLimit} a day"** (read from the
  constant via string interpolation, never retyped as a literal "1") —
  `_ComparisonRow` gained an optional `freeLabel` field specifically for
  this, since the other three rows still use a plain checkmark/dash.
  Grepped the whole screen for "unlimited"/"Unlimited": zero hits, by
  design.
- **The Premium column reads as one continuous, rounded, highlighted
  strip** — built as N adjacent same-fill cells (one per row, zero gap
  between them, only the very first/last corners rounded) rather than a
  single overlay spanning the table, specifically so a row's own height
  (which can now vary — see below) is a non-issue: each cell simply
  fills whatever height its own row needs. Fill color is
  `colorScheme.secondaryContainer` / `colorScheme.onSecondaryContainer`
  for both the header text and the checkmark icon — **not**
  `colorScheme.secondary`, which the previous per-cell-icon design used
  and which Batch 0 measured at only 2.53:1 against this background in
  dark mode (fails the 3:1 non-text minimum). The new pairing measures
  9.79:1 light / 7.13:1 dark, both comfortably clearing 4.5:1 (text) and
  3:1 (icon).
- **The selected plan card still reads as selected next to the strip**,
  checked directly rather than assumed: it shares the exact same fill
  color (`secondaryContainer`) as the highlighted column now, but keeps
  its own 2px `colorScheme.secondary` border (1px when unselected) —
  verified via a new test asserting the border width switches between
  cards on selection, not just eyeballed. The two elements are also
  spatially separate (a whole card vs. a thin table column) and visually
  distinct in shape, so the shared hue doesn't collapse them into one
  reading.
- **`FittedBox(scaleDown)` removed from "PREMIUM"** — the column is now
  sized by actually measuring "PREMIUM" at the *current* text scale via
  `TextPainter` (`_ComparisonTable._premiumColumnWidth`), not a fixed
  56px constant, so there's no scale-down safety net needed at any
  Dynamic Type setting.
- **A real bug found and fixed while verifying the above at large text
  scale, not assumed away: `IntrinsicHeight` does not combine reliably
  with an `Expanded` child.** The first version of each comparison row
  used `IntrinsicHeight` + `CrossAxisAlignment.stretch` to make the
  Premium strip cell match its row's own (possibly wrapped) label
  height — this under-measured badly at 2.0x text scale (one row's
  reported height came back as 735 logical pixels, absorbing the rest of
  the table's own space and causing a real overflow elsewhere). Replaced
  with a height *measured up front* via `TextPainter` (one line for the
  header, two for data rows) and a plain `SizedBox(height: ...)` —
  `IntrinsicHeight` removed entirely from this file. Labels are capped
  at two lines with an ellipsis to match the two-line budget, and the
  merged row's own free-column text (`Flexible`, not a bare `Text`) can
  wrap to two short lines too, since the Premium strip's own measured
  width leaves little room beside it at 2.0x scale — found via the same
  overflow, fixed the same way, rather than shrinking the strip and
  reintroducing the original "PREMIUM" clipping bug.
- **[Engineering] Test suite substantially extended**
  (`test/premium_screen_test.dart`, 25 → 35 tests): the four-row table
  content and semantics counts updated for the merge; a new footer group
  covering all three content states, the four height measurements above,
  no-overflow at 320pt/375pt and at 1.3×/2.0× text scale specifically for
  the "PREMIUM" header, and the selected-card-border check. One existing
  test's assumption ("no spinner anywhere while loading") was corrected,
  not just patched, to scope specifically to the body's plan-card area —
  the footer legitimately has its own spinner now, by this batch's own
  design.
- **[Product]** `flutter analyze` and the full test suite (322 tests, up
  from 312) clean.

## 2026-09-15 (Premium screen redesign, Batch 3 — hero avatar group and
sub-headline)

- **[Engineering] `PremiumScreen` gained a required `StorageService`**,
  read once in `initState` (`_loadAvatar`) to get the real user's avatar
  for the hero, rather than threading `Avatar?` through its four call
  sites by hand — two of them (`practice_launch.dart`,
  `weak_spot_detail_screen.dart`'s own function-shaped caller) don't hold
  profile state today, and all four already hold a `StorageService`
  instance for other reasons (checked by reading each one, not assumed,
  in Batch 0). Updated all four: `home_screen.dart`,
  `weak_spot_detail_screen.dart`, `practice_launch.dart`, and
  `first_launch_flow.dart`'s `_DayZeroPaywallCta` (which didn't carry a
  `StorageService` at all before this — added).
- **Checked, not assumed: by the time the Day-0 flow's own `PremiumScreen`
  push happens, the profile is already saved.** `_DayZeroPaywallCta` only
  renders once `FirstLaunchFlow` has reached its `dailyTestResult` step,
  which only happens after `_completeOnboarding` has already awaited
  `storageService.saveUserProfile(profile)` successfully — so
  `getUserProfile()` inside `PremiumScreen._loadAvatar` reliably finds a
  real, already-random-assigned avatar on this path, not a legacy-null
  edge case.
- **A fallback avatar is picked immediately, not left null** —
  `late Avatar _userAvatar = _fallbackAvatar` (`_fallbackAvatar` itself a
  `late final Avatar.random()`, the same "computed once per visit, not
  re-rolled" pattern `SettingsScreen`'s own fallback already uses) — so
  the hero always has a real avatar to render from the very first frame,
  overwritten by the real one once the storage read resolves (or left as
  the fallback if the profile has none / an unrecognized legacy id). Per
  this batch's own instruction, the hero never shows the generic
  placeholder at all, confirmed by a new test asserting every `AvatarTile`
  in the hero always has a non-null `avatar`.
- **The four other avatars are picked deterministically** —
  `_otherAvatarsFor` offsets the center avatar's own index by 2/4/6/8
  positions around the 12-avatar cycle, not `Avatar.random()` — the same
  visitor sees the same group every time, verified by a test that pumps
  the screen twice and checks the same five avatars come back both times.
- **`_AvatarHero`: the user's own avatar front-and-center (radius 48),
  four others layered behind it (radius 32 inner pair, 26 outer pair,
  horizontal offsets ±58/±90, slight vertical stagger) at 60% opacity**,
  built from the existing `AvatarTile` (transparent background + ground
  shadow already baked in since the ring-removal batch) with **no `Hero`
  wrapper at all** — this screen has no push/pop partner to fly to, and
  wrapping these would risk colliding with Home's or Settings' own
  avatar Hero tags, both of which stay mounted simultaneously with this
  screen. A new test confirms zero `Hero` widgets anywhere on this
  screen, not just that the *right* tag is used.
- **[Engineering] A real accessibility gap found and fixed while writing
  the widget, not just while testing it: a bare `AvatarTile` carries no
  semantic label of its own** — `AvatarCarousel` adds one per page
  itself; this hero, built directly from `AvatarTile`, initially had
  none at all. Rather than replicate the carousel's per-tile
  `Semantics` (five separate nodes for what's actually one decorative
  group — the four "other" avatars aren't individually meaningful),
  wrapped the whole hero in one `Semantics(label: "Your avatar:
  $name")` over an `ExcludeSemantics`'d `Stack` — a screen reader hears
  one clear sentence instead of noise. Tests that need to know *which*
  avatars are actually rendered now read `AvatarTile.avatar` directly at
  the widget level instead of scanning semantics labels, since the
  labels are deliberately excluded now.
- **Sub-headline added below the existing (unchanged) contextual
  headline/fallback**: "Practice the mistakes you actually make." Both
  the headline and this line are now center-aligned, matching the
  centered hero visual above them — a small, deliberate visual-coherence
  call, not requested verbatim but consistent with the hero's own
  centered composition.
- **[Product]** `flutter analyze` and the full test suite (327 tests, up
  from 322) clean.

## 2026-09-15 (Premium screen redesign, Batch 4 — paywall analytics)

- **[Engineering] Four new PII-free events on `AnalyticsService`**,
  matching its existing pattern exactly (a plain `Future<void>` method
  per event, named string constants for every enum-shaped parameter,
  routed through the same private `_logEvent`): `paywallViewed(source)`,
  `paywallDismissed({source, method})`, `purchaseStarted(plan)`,
  `purchaseResult({plan, outcome})`. `source` is one of four constants
  (`paywallSourceHome`/`WeakSpotQuota`/`PracticeLaunch`/`Onboarding`) —
  one per real `PremiumScreen` push call site, confirmed by reading each
  one in Batch 0, not guessed. `method` is `close_button`/`maybe_later`/
  `system_back`. `plan` is `monthly`/`annual`. `outcome` is `success`/
  `cancelled`/`error` (the last one renamed from `PurchaseOutcome`'s own
  `failure` to match the word already used everywhere this outcome is
  shown to a user). `AnalyticsService.modeSelected` and
  `freePracticeQuotaExhausted` are completely untouched — confirmed by
  diff, not just by not having edited them.
- **`PremiumScreen` gained `required AnalyticsService analyticsService` and
  `required String analyticsSource`** — the latter deliberately required,
  not defaulted, since Batch 0 already established there are exactly four
  real entry points and no "unknown" case worth a silent fallback.
  `paywallViewed` fires once in `initState`.
- **`purchaseStarted`/`purchaseResult` wired into `_startTrial`** — the
  plan id is read from `_selectedPeriod` (whichever card is actually
  selected when the button is tapped, not always the preselected annual
  one), and `purchaseResult` always fires after the real
  `subscriptionService.purchasePackage` call resolves, mapping
  `PurchaseOutcome` to the three outcome strings.
- **`paywallDismissed` needed real design work, not just a call at each
  button** — three genuinely different trigger shapes exist: the X
  button and "Maybe later" each have their own `onPressed` (trivial to
  tag directly), but a system back gesture/hardware back button reaches
  a pop without going through either. Solved by wrapping the screen in
  `PopScope` (`canPop: true` — purely observing, not blocking, unlike
  `AvatarPickerScreen`'s own `PopScope` which has a real before-the-pop
  timing requirement this screen doesn't) plus a new `_exitHandled` flag:
  `_dismiss()` (shared by X, "Maybe later," and the post-success
  "Continue") sets it *before* triggering the pop, so `PopScope`'s own
  observer can tell "already logged by a specific button" apart from "a
  system back that reached a pop with none of this screen's own code
  involved" — logging `system_back` only in the latter case, and never
  double-logging when `_dismiss()`'s own `Navigator.pop()` call is what
  triggers the observer. The post-success "Continue" path calls
  `_dismiss()` with no dismiss method at all — a completed purchase
  isn't an abandonment, and it's already covered by `purchaseResult`.
- **[Engineering] New `_FakeAnalyticsService`** (`premium_screen_test.dart`)
  records every call (name + parameters) instead of hitting Firebase,
  the same "fake the platform-channel-backed service" approach this
  suite already uses for `SubscriptionService`. Eight new tests cover:
  `paywall_viewed` firing once with the right source; `paywall_dismissed`
  for all three methods (the `system_back` one driven by
  `tester.binding.handlePopRoute()` — the standard way to simulate a
  real system back gesture in a widget test, not a button tap); the
  purchase-flow pair firing in order with the correct plan id for both
  the preselected annual and a switched-to monthly selection, across all
  three outcomes; and that a successful purchase's "Continue" logs no
  `paywall_dismissed`. `analytics_service_test.dart` gained six more
  "does not throw without a Firebase project" tests for the new methods
  (plus the two from the free-practice-quota batch, which turned out to
  have been added to the service without ever getting one here).
- **[Product]** `flutter analyze` and the full test suite (340 tests, up
  from 327) clean.

## 2026-09-16 (iOS minimum deployment target: 13.0 → 15.0)

- **[Engineering] Reason.** The installed Xcode toolchain rejects a
  simulator build below iOS 15.0 outright: "The iOS Simulator deployment
  target IPHONEOS_DEPLOYMENT_TARGET is set to 13.0, but the range of
  supported deployment target versions is 15.0 to 27.0.x." Confirmed via
  `xcodebuild -showBuildSettings` against a concrete simulator
  destination — `DEPLOYMENT_TARGET_SUGGESTED_VALUES` for this SDK starts
  at 15.0, matching the error's own stated floor exactly.
- **[Product] Decision: minimum iOS 15.** iOS 13-14 devices are no longer
  supported. Not a meaningful reach reduction pre-launch — Apple's own
  adoption data has iOS 13/14 at a small single-digit share by this point
  — and the alternative (patching a global Xcode/Flutter toolchain
  mismatch some other way) isn't a real option.
- **[Engineering] No `ios/Podfile` in this project** — confirmed via
  `.flutter-plugins-dependencies`' `swift_package_manager_enabled: true`
  and the absence of `ios/Pods/`/`Podfile.lock`: this app uses Flutter's
  Swift Package Manager integration, not CocoaPods. So the fix is a
  single-file change: all three `IPHONEOS_DEPLOYMENT_TARGET = 13.0`
  occurrences in `Runner.xcodeproj/project.pbxproj` (the project-level
  Debug/Release/Profile configurations — `RunnerTests` has no override of
  its own, it inherits these) bumped to `15.0`. Nothing to add to a
  post-install hook that doesn't exist.
- **[Engineering] Pod versions unaffected, by construction.** There are
  no pods to change — `pubspec.lock` is unchanged (confirmed by diff)
  after `flutter clean` + `flutter pub get`, so no package version moved
  either.
- **[Engineering] Checked every native iOS dependency's own minimum
  before raising the floor.** Each SPM plugin's generated `Package.swift`
  (`ios/Flutter/ephemeral/Packages/.packages/<name>/Package.swift`)
  declares its own platform minimum: `firebase_analytics`,
  `firebase_core`, `firebase_crashlytics`, and `url_launcher_ios` at
  `.iOS("13.0")`, `purchases_flutter` at `.iOS(.v13)`, `sqflite_darwin`
  at `.iOS("12.0")`. None asks for higher than 15.0, so raising the app's
  own floor doesn't get blocked by a dependency.
- **[Engineering] Build verification blocked by an unrelated,
  pre-existing toolchain bug — not a regression from this change.**
  `flutter build ios --simulator --debug` fails on this machine with
  "Binary ... does not contain architectures 'arm64 x86_64'" even though
  `lipo -info` shows both are genuinely present in the framework binary.
  Root-caused: this Xcode's `lipo -verify_arch` now rejects being passed
  more than one architecture at once (`lipo: -verify_arch requires
  exactly one input file`, reproduced directly), which breaks Flutter
  3.44.6's own `thinFramework` step
  (`flutter_tools/lib/src/build_system/targets/darwin.dart`) — a Flutter/
  Xcode version mismatch, unrelated to this project. Confirmed the
  deployment-target change isn't the cause: reproduced the identical
  failure by stashing this commit and rebuilding against the original
  13.0 setting from a fully cleared `DerivedData`. `flutter analyze` and
  the full test suite (355 tests) are unaffected and clean, since neither
  touches native iOS compilation.

## 2026-09-16 (Two checks, and recent history cross-checked against git log)

Read-only session: two specific checks, then this file and
`docs/roadmap.md` brought in line with what's actually committed. No code
changed.

- **[Product] Check 1 — Settings > Change avatar's avatar-enlargement work
  is committed.** `70903e8` ("Settings avatar picker: bigger center
  avatar (128pt -> 160pt)", 2026-09-15): `AvatarPickerScreen`'s own
  `_centerRadius` constant, 64 → 80 (diameter 128pt → 160pt, +25%),
  `viewportFraction` unchanged at 0.5. Scoped to that one screen's
  constant — `AvatarCarousel`'s own defaults (what onboarding's embedded
  carousel uses) are untouched. This is the second of two enlargements on
  this same screen; the first (`eecbdba`, radius 56 → 64) landed the
  batch before it. Both are already documented in this file's own
  2026-09-15 "Avatar picker screen" and "Settings' avatar picker: bigger
  center avatar" entries — verified against `git show 70903e8`, not just
  recalled.
- **[Product] Check 2 — when `FirstLaunchFlow` opens the Premium screen
  from the Day-0 paywall pitch, the real profile (with its chosen avatar)
  is already saved, so the hero shows it — not the fallback.** Traced the
  actual call order in `lib/screens/first_launch_flow.dart` and
  `lib/screens/onboarding_screen.dart`: `OnboardingScreen._continue()`
  always includes a real `avatar` in the `UserProfile` it hands to
  `onComplete` (`_selectedAvatar` starts as `Avatar.random()` on mount
  and is never null, `docs/design-audit.md`'s avatar section already
  documents the "no empty state" rule this satisfies); `FirstLaunchFlow.
  _completeOnboarding` `await`s `storageService.saveUserProfile(profile)`
  *before* advancing `_step` to `dailyTest`, and only `dailyTest` →
  `dailyTestResult` → the paywall CTA's `PremiumScreen` push follows
  after that. So by the time a user can even reach "Start free trial" on
  the Day-0 result screen, the profile is already persisted.
  `PremiumScreen._loadAvatar()` still reads it asynchronously
  (`storageService.getUserProfile()`), so the hero briefly shows its own
  `_fallbackAvatar` for one frame while that read is in flight — a normal
  loading flash, not a wrong-data bug: the data being read is the real
  saved avatar, not a placeholder standing in for a missing profile.
- **[Product] Recent history cross-checked against git log — hashes and
  dates below verified directly (`git log`/`git show`), not recalled.
  Every item is already documented in full elsewhere in this file; this
  is a verification pass, not a rewrite.**
  - **Avatar asset fix — a defect fix, not a design choice.**
    `avatar_07.webp`'s own pixels carried a corrupted translucent stripe;
    Dinosaur was retired for Crab in that slot *because of that defect*,
    confirmed by decoding the shipped bytes, not a stylistic swap. New
    edge-alpha regression test; two unrelated pre-existing 1-pixel
    defects on `avatar_01`/`avatar_03` fixed losslessly in a follow-up
    (`eebecba`, `1be458d`). Date correction: `3def6f9`. See this file's
    own 2026-09-15 "Avatar asset fix" entry.
  - **Transparent avatar background + ground shadow — a design choice,
    not a response to a user-reported finding.** Made as part of this
    round's own avatar-presentation redesign (dropping the colored
    selection ring in favor of the carousel's existing scale/opacity
    cue), not because anyone flagged the ring as broken; the ring's own
    color palette was deleted outright, not carried forward again
    (`af078c4`). See this file's own 2026-09-15 "Avatar presentation"
    entry and `docs/design-audit.md`'s avatar named-exception section.
  - **Home avatar tap opens the avatar picker directly, with a real Hero
    flight — not a switch to the Settings tab (`0e8160a`).** Reasoning
    verified against the commit: keeps the tab model untouched everywhere
    else while still giving Home's avatar a genuine push/pop transition
    to fly across (a tab swap has none); a user tapping their own avatar
    is reaching for "change my avatar," which is exactly where this
    lands them, one screen closer than Settings would.
  - **Premium redesign, four batches (`eee79c2`, `29b08bc`, `7286b36`,
    `1a1291e`).** Debug-only pricing fixture; a genuinely fixed footer;
    a comparison-table correctness fix (free users get 1 targeted
    weak-spot practice/day, the table previously said "—"); the Premium
    column as one highlighted strip; the hero avatar group; four paywall
    analytics events.
  - **Premium visual fix, on-device review, two commits (`dc5a955`,
    `7e54966`).** The four-batch redesign was checked on-device and not
    accepted as-is: overlap and density problems the batches' own tests
    didn't catch. Root cause of the overlap: ordinary overflow tests only
    catch a *horizontal* `RenderFlex` overflow, never a vertical one —
    new geometry tests (checking rendered rects, not just the absence of
    an exception) now guard it. The fallback headline ("Personalized
    feedback, not a feature list") traced to no spec doc — `git log -S`
    shows it was written directly as ad copy in `4d327b7`, despite that
    commit's own message citing `docs/prd.md` — removed. Dark-mode
    Premium strip fill changed to `surfaceContainerHighest` (9.34:1
    contrast for the existing text, up from 7.13:1). Known debt, left
    open: at 375×667 the plan cards still extend below the fixed
    footer's own top edge. See this file's own 2026-09-16 entries and
    `docs/roadmap.md`'s matching "on-device review fixes" entry.
  - **iOS minimum deployment target, 13.0 → 15.0 (`9ac79d9`, `9f04956`).**
    Already logged in full in this file's own entry immediately above —
    not duplicated here.

## 2026-09-16 (pre-v3 repo snapshot: docs synced to code, v2/v3 boundary defined)

- **[Product]** Read-only audit first, no code changes: confirmed 15
  unpushed commits on `main` (all authored by Ahmet Tayfur,
  `Co-Authored-By: Claude Sonnet 5`, no other author on any commit, no
  other branch/stash/worktree), `flutter analyze` clean, `flutter test`
  355/355 passing.
- **[Product]** Checked, against the task's own premise, whether Weekly
  Climb gamification had actually been built by a separate Codex session:
  **it had not.** `grep -ril "Climb|Mountain|trailhead|badge"` across
  `lib/` and `test/` returns zero matches, and the only gamification-
  related commit in the entire git history is `2c70dbb`, which added
  `docs/prd-gamification.md` (status Taslak/draft) and nothing else. The
  two untracked files present at audit time —
  [`docs/gamification-handoff.md`](gamification-handoff.md) (dated
  2026-09-16, addressed to "the external AI tool that will build Weekly
  Climb's visuals and code" — a briefing for work not yet started, not a
  record of work done) and [`docs/AGENTS.md`](AGENTS.md) (an unrelated
  imported project-instructions file) — confirm this rather than
  contradict it. Both stay untracked; neither is committed here.
- **[Product]** v2/v3 boundary, decided: **v2 is the current build,
  frozen as-is** — the monetization pivot (free/trial/paid split, Daily
  Test, the merged Premium screen), the B-structure/B-polish visual pass,
  the free-tier practice quota, avatars, and the time-of-day greeting.
  Screenshots for `screenshots/v2/` are captured from this build.
  **v3 is next and not yet built:** a gamification layer (direction has
  moved from a weekly cycle, `docs/prd-gamification.md`'s "Weekly Climb"
  draft, to a monthly one, "Monthly Climb" — that redesign is happening
  outside this repo) plus a Home screen redesign. Freezing v2 now, before
  either lands, is deliberate: it gives the project a real before/after
  to show, rather than screenshotting a build that's already mid-change
  underneath the next iteration.
- **[Engineering]** Docs brought in line with the above and with what the
  audit actually found in code (not rewritten wholesale — targeted
  fixes):
  - `README.md`: trial length corrected 3→7 days (matches
    `SubscriptionService.trialLengthDays`) and the "payment method
    required up front / auto-renews unless cancelled" mechanics spelled
    out; the free tier's one-practice-session-per-day allowance
    (`StorageService.freeDailyPracticeLimit`) added, previously
    undocumented; Firebase Analytics + Crashlytics added to the Stack
    section (connected since 2026-09-13, previously missing from this
    list entirely); the contradictory `[x]` next to "User testing (in
    progress)" fixed to state the actual closed, 3-participant (T1–T3)
    result; the top status blockquote rewritten to state plainly that
    the app is pre-launch (not on the App Store, no TestFlight build,
    no subscription products in App Store Connect yet); the v1
    screenshot table moved into a collapsed `<details>` block and an
    empty "Screenshots (v2)" heading added as a placeholder for the next
    batch; the "Scope Decisions" (No gamification, streaks, levels)
    section labeled explicitly as v1/MVP-only scope, since it reads
    differently now that v3 has a name.
  - `docs/prd-gamification.md`: a status note added at the top only
    (body untouched) stating this is the superseded weekly-cycle draft,
    direction has moved to monthly, and nothing in it is implemented.
  - `docs/roadmap.md`: a stale "Paid Apps stays Pending User Info" line
    in the "Pre-launch checklist" narrative — left behind when "Current
    wiring" was updated to record Paid Apps going Active on 2026-09-15 —
    given its own update note rather than being silently left to
    contradict the newer section above it; the 2026-09-02 "heads-up, not
    yet decided" gamification note under "Later phases" replaced with a
    dated entry reflecting the actual current state (no code, draft PRD,
    direction changed).
- **[Product]** `flutter analyze` and `flutter test` (355 tests) clean;
  no code changed in this batch, docs only.

## 2026-09-16 (EU DSA: rejection diagnosed, corrected, resubmitted)

- **[Product]** EU DSA trader verification (Apple case 102955281512),
  previously In Review, came back rejected. Apple's notice was generic
  ("We weren't able to verify your trader contact information") and
  pointed at a resubmission flow rather than naming a cause, so the cause
  had to be diagnosed rather than assumed. Two candidates going in: the
  declared trader address itself, and the translation — the original DSA
  submission used a self-certified translation, and a separate case
  Apple had opened on the developer-account membership address (filed
  earlier, to correct that same address) demanded a solicitor-certified
  one instead, which looked like it might be a stricter, shared
  requirement rather than a case-specific one.
- **[Engineering]** Diagnosed, not guessed: opening the actual resubmit
  flow (Business → Agreements → Compliance → Digital Services Act →
  Complete Compliance Requirements) showed the previously submitted
  trader address had been filled in carelessly — a misspelled city, a
  placeholder-looking second address line, no street, no building or
  apartment number. No proof document could ever have matched an address
  that incomplete, regardless of translation. The translation was not
  the cause.
- **[Product]** The resubmit dialog also settled a question that had
  been open since the membership address-change case appeared: it
  states outright that the DSA trader information "won't impact the
  contact details for your Apple accounts or memberships" — the DSA
  trader address and the developer-account membership address are
  independent fields, not the same value shown twice. The membership
  case is therefore not a prerequisite for DSA.
- **[Product]** Corrected trader information — matching the same signed
  invoice PDF already on file (English translation included) exactly —
  was submitted through the DSA dialog itself, and the case is back to
  In Review as of 2026-09-16.
- **[Product]** The membership address-change case was dropped
  deliberately, not left to lapse: it's independent of DSA, that address
  isn't published anywhere public, and pursuing it would need a fresh
  certified translation for no real benefit. The developer-account
  address stays incomplete on purpose until Apple ever re-verifies
  account identity for an unrelated reason — do not reopen this case
  without one.
- **[Product]** Lesson for next time: the first submission failed
  because of what was actually typed into the form, not because of the
  document behind it. Check what was declared before assuming the
  evidence is at fault — the diagnosis here took longer than it needed
  to because the translation was checked first, not the form itself.
- **[Product]** Not on the launch critical path: EU DSA gates EU
  availability only; Türkiye, the primary market, is not in the EU.
- **[Product]** No phone number, street address, or Apple staff name is
  recorded in this repo for either case, since this repo is public —
  `docs/roadmap.md`'s "Current wiring" entry says only "the corrected
  address."

## 2026-09-17 (Per-plan trial length: monthly 3 days, annual 7 days)

- **[Product]** App Store Connect now configures a different introductory
  offer per plan: monthly (`grammarlens_premium_monthly`) is a plain 3-day
  free trial, annual (`grammarlens_premium_annual`) is 7 days — configured
  as a "1 Week" duration, not "7 Days" (StoreKit/RevenueCat report that
  back as `periodUnit` WEEK, `periodNumberOfUnits` 1). Rationale: steer
  users toward annual by putting the longer trial on the plan worth more
  to us — a bet, not a user finding, same status as the pricing bet
  already on record. Supersedes PRD v2 §13.2's "7 days on both plans" and
  the "the 7-day trial still applies to both" clause in §13.3 — both
  sections got dated superseded notes, original text kept per this
  document's own rule. Known side effect: introductory offers are one per
  subscription group, so a user who already used the monthly 3-day trial
  gets no annual 7-day trial on switching plans.
- **[Engineering]** Batch 0 (read-only diagnosis, no code) found every
  place a trial length reaches the UI: `SubscriptionService.trialLengthDays`
  (the marketing-copy constant, then hardcoded at 7), consumed by Home's
  locked Topic Practice card and the Day-0 result screen's paywall pitch
  (`_DayZeroPaywallCta`) — both plan-agnostic, shown before any plan is
  picked. `PremiumScreen`'s own purchase-point disclosure (`_disclosureText`)
  was already correct: it reads `_selectedPackage.storeProduct
  .introductoryPrice` live, never the constant. One inaccuracy found in the
  same pass: the constant's own doc comment claimed the free/trial/paid
  comparison table used it too — it never did; that table has no trial
  number in it at all.
- **[Engineering]** The same diagnosis pass caught a real bug in
  `buildDebugFixtureOffering()`: it built one `IntroductoryPrice` object
  and reused it for both the monthly and annual fixture products, so the
  debug/preview fixture and its own tests always saw two identical 7-day
  trials — never the asymmetric case that's now real, and never a
  week-unit trial at all. Fixed as part of this batch, not filed for
  later, since implementing the asymmetric trial without fixing the one
  thing meant to preview it would have shipped code nothing actually
  exercised.
- **[Engineering]** Implementation, three commits: (1) copy — Home's
  locked card and the Day-0 pitch both drop the hand-written number
  entirely ("Try it free, then continue with a subscription." /
  "...and you can try it free.") rather than trying to state a number that
  now differs by plan; `trialLengthDays` deleted along with its stale doc
  comment, since nothing plan-agnostic states a number anymore and the
  purchase point never read it. (2) `PremiumScreen._disclosureText` gained
  `_trialDurationInDays`, converting a week-unit introductory offer to
  days before formatting (`_hyphenatedDuration`) so the disclosure line
  reads "7-day free trial" for annual and "3-day free trial" for monthly —
  comparable units when the user toggles plans. Deliberately scoped to
  only the trial part: `_formatSubscriptionPeriod` (the separate renewal-
  period text) parses the product's own ISO subscription period, an
  entirely different input, so this conversion cannot leak into it —
  confirmed by reading both functions, not assumed. (3) the debug fixture
  split into two distinct `IntroductoryPrice` objects mirroring what
  StoreKit actually returns (monthly `P3D`/day/3, annual `P1W`/week/1).
- **[Engineering]** Tests: `subscription_service_debug_fixture_offering
  _test.dart` now asserts `periodUnit` alongside the count for both plans,
  catching the week-vs-day distinction the old pair of near-identical
  assertions couldn't. `premium_screen_test.dart`'s fakes are rebuilt the
  same way (annual as a week-unit offer, monthly as 3 days); its
  assertions cover the annual disclosure line reading "7-day" (proving the
  conversion, not just passing because the fixture happened to already say
  "day") and the monthly one reading "3-day" after switching plans. No
  test asserted the old plan-agnostic copy strings verbatim, so Home's and
  the Day-0 flow's own test files needed no changes. `flutter analyze` and
  the full suite (355 tests, same count — existing assertions extended in
  place rather than new cases added) clean before and after every commit.
- **[Product]** Not in this batch's approved scope, flagged rather than
  silently touched: `README.md`'s "Free to try for 7 days" line (added in
  the 2026-09-16 docs-sync batch above, when the trial was still 7 days on
  both plans) is now inaccurate for the monthly plan. `docs/roadmap.md`
  was explicitly excluded from this batch too, per instruction — it still
  says "7-day introductory offer on both" in its "Current wiring" block
  and needs its own update once the full App Store/RevenueCat chain is
  verified on device.

## 2026-09-17 (Savings-badge fix, and the store/billing chain completed)

- **[Product]** The subscription products, previously blocked only on Paid
  Apps Agreement going Active, are created in App Store Connect: subscription
  group "GrammarLens Premium" holding `grammarlens_premium_annual` (level 1,
  $49.99/year, 1-week free intro offer) and `grammarlens_premium_monthly`
  (level 2, $5.99/month, 3-day free intro offer) — status Ready to Submit,
  not yet submitted for review (first subscriptions go out with a new app
  version, not standalone). Two findings from actually going through App
  Store Connect, not assumed from the plan alone:
  - **The products already existed with no introductory offers configured
    at all** — a leftover from an earlier, incomplete pass at product
    creation. Adding the 3-day/1-week offers (§13.2) was the missing step,
    not a from-scratch creation.
  - **The subscription group's description said "Unlimited topic
    practice…"**, which has been false since the free-tier practice quota
    batch (2026-09-15, this file) capped premium at `dailySessionLimit`
    (10 sessions/day) — corrected to "Daily topic practice with
    personalized feedback" before anything gets submitted for review, not
    left for App Review to catch.
  - **RevenueCat only had Test Store products attached**, which is the
    actual reason every real-device paywall check up to this point showed
    the "pricing unavailable" state — not a RevenueCat misconfiguration
    unrelated to the missing App Store Connect API key, as previously
    suspected. Adding that key and creating/attaching the real App Store
    products (kept alongside the existing Test Store ones, not replacing
    them) is what made the dashboard show live product status and, in
    turn, made a real device finally load real prices — see the on-device
    verification (2026-09-17, `config/prod.json`) below.
  - **Review assets are still placeholders**: both products' App Review
    screenshot is a simulator capture of the debug fixture offering, and
    the review notes state US prices — flagged in `docs/roadmap.md`'s
    Pre-launch checklist (§1) as a to-do, not marked done here.
  - **Not yet done**, recorded rather than assumed: a sandbox purchase, a
    restore, and a cancellation haven't been exercised end-to-end; nor has
    a non-USD storefront (e.g. Türkiye / TRY) been checked for correct
    prices and a correct savings badge.
  - **Decided against** Apple's "Monthly with a 12-Month Commitment"
    billing option — outside the pricing decision (§13.3) and
    `PremiumScreen`'s disclosure block has no way to state a commitment
    term. Left as a post-launch idea only.
  Full detail: `docs/roadmap.md`'s "Current wiring" block and its
  Pre-launch checklist (§1), both updated the same day.
- **[Engineering]** With real prices finally loading on a physical iPhone,
  the savings badge read "Save 31%" against a true 30.44% saving — filed
  as a bug, diagnosed before any fix: `_planPricing` computed the
  percentage from `StoreProduct.pricePerMonth`, which StoreKit truncates
  to 2 decimals for display (49.99 / 12 = 4.1658... → "4.16", not rounded
  to "4.17"), then rounded the result — (5.99 - 4.16) / 5.99 × 100 =
  30.55% → `round()` = 31. The truncated intermediate value plus
  round-half-up compounded into an overstated discount. Fixed by computing
  the percentage from the two products' own raw `price` values directly
  (annual vs. 12 × monthly, full precision, no intermediate rounding) and
  flooring it, so display rounding can never overstate a discount again:
  1 − 49.99 / (12 × 5.99) = 30.44% → floor = 30.
  `buildDebugFixtureOffering()`'s annual `pricePerMonth` is now hardcoded
  to 4.16 (mirroring StoreKit's own truncation) instead of derived as
  `annualPrice / 12`, which formatted to "4.17" and silently disagreed
  with the real product — the fixture would never have caught this bug
  before the fix, only masked it. A new regression test uses the real
  $5.99/$49.99 prices and asserts "Save 30%"/not "31%"; confirmed it fails
  against the pre-fix computation before restoring the fix, not just
  assumed to. `docs/prd-v2.md` §13.3 gained a dated note: its own
  2026-09-07 entry had already written "$4.17/month" and "Save 30%" as
  the intended figures, so this correction is the code catching up to
  what the doc always specified, not a new decision. Full suite: 357
  tests (up from 355 — two new cases, the fixture's own truncation
  assertion and the on-screen regression test), `flutter analyze` clean.
- **[Product]** Sandbox purchase completed, same device, same day: a
  sandbox tester bought the annual plan's free trial, the `premium`
  entitlement was granted, and Home's locked cards unlocked. Deleting and
  reinstalling the app afterward (wiping local data, restarting
  onboarding) brought premium back without tapping Restore Purchases —
  StoreKit syncs transactions on launch, so entitlement reads from
  RevenueCat/StoreKit rather than anything reconstructed from local
  state, confirmed rather than assumed. Still not done: an *explicit*
  Restore Purchases tap in a scenario that actually needs it (second
  device, or a signed-out/re-signed-in sandbox account) — the reinstall
  test above didn't require it, so it doesn't stand in for it; added to
  the TestFlight pre-submission pass in `docs/roadmap.md`. Expiry/
  cancellation behavior and a non-USD storefront (e.g. Türkiye / TRY)
  price/savings-badge check remain open too. No code changed — docs only.

## 2026-09-17 (History rewrite: personal data removed from `main` and `v2-snapshot`)

- **[Product]** `main` and the `v2-snapshot` tag were rewritten with
  `git-filter-repo` to remove personal data that had been committed
  (docs/roadmap.md, since 2026-09-15): the trader street address line and
  a bank-account fragment. Both were already condensed out of the
  *current* file content earlier the same day; this rewrite is what
  removes them from *history* — every commit that ever carried either
  string, not just the tip. Only the two exact literal phrases were
  targeted, never a regex on short fragments of either one — a pickaxe
  survey confirmed a short-fragment regex would have clobbered unrelated
  content, since `web/sqflite_sw.js`'s generated `case 5007:` switch
  statement alone accounts for ~198 unrelated commits matching the bare
  numeric fragment of the account number. Verified zero hits afterward
  against a local, un-committed pattern file (see the note at the end of
  this entry on where that file lives and why it isn't in the repo).
- **[Engineering]** Full mirror backup taken first
  (`../GrammarLens-backup.git`), confirmed before any rewrite. The rewrite
  itself ran in a throwaway clone made with `git clone --no-local
  --mirror`, not in this working copy — `--no-local` specifically to
  avoid the hardlinked-object sharing a same-filesystem local clone would
  otherwise use, so nothing about the rewrite could touch this repo's own
  object store while it ran. `--refs main refs/tags/v2-snapshot` scoped
  the rewrite to exactly those two refs.
- **[Product]** `codex/monthly-climb` was deliberately excluded from this
  rewrite and left untouched — it was checked out with real uncommitted
  work in a separate Codex worktree
  (`/Users/ahmet/.codex/worktrees/575a/GrammarLens`) at the time, and
  `git worktree list` was checked before doing anything, per plan.
  **codex/monthly-climb was deliberately left out of the 2026-09-17
  history rewrite (it had uncommitted work in a Codex worktree). It is
  based on pre-rewrite commit 84deb91, whose history still contains
  personal data. NEVER merge or push this branch as-is. Before merging,
  rebase its new commits onto the rewritten equivalent of 84deb91
  (`ff52197`) with `git rebase --onto ff52197 84deb91
  codex/monthly-climb`, then confirm `git log -p main..codex/monthly-climb
  | grep -i -F -f ~/.config/grammarlens/pii-patterns.txt` returns
  nothing. Its worktree copy of docs/roadmap.md still contains the
  address line — resolve any conflict in favour of the redacted text.**
  See the matching note in `docs/roadmap.md`'s Monthly Climb item.
- **[Product]** Local `main` and `v2-snapshot` were updated to the
  rewritten history (old tips `f170af0`/`d86e31c` → new `647ecb9`/
  `aa2e0e5`); a separate commit ("docs: update commit references after
  history rewrite") remapped every short commit hash cited in `docs/` and
  `README.md` via `git-filter-repo`'s own commit-map, so `git show
  <hash>` citations in these docs still resolve. `flutter analyze` and
  the full test suite (357 tests) pass against the rewritten `main`.
  Force-pushed: `git push --force-with-lease origin main` and
  `git push --force origin v2-snapshot`. `v1-mvp` was untouched (predates
  the personal data) and was not pushed.
- **[Product]** The exact patterns this cleanup searches for and removes
  are deliberately not written out in this repo, in any commit, anywhere
  — quoting them here would just re-commit fragments of what was just
  redacted. They live in a local, un-committed file,
  `~/.config/grammarlens/pii-patterns.txt` (one pattern per line, for
  `grep -F -i -f`), and every verification/guard command in this file and
  in `docs/roadmap.md` reads from that file rather than spelling anything
  out inline.

## 2026-09-17 (Two pre-launch data-integrity fixes: destructive migration, non-atomic Daily Test completion)

A read-only verification pass against a separate branch's two claims about
`main` (both confirmed true, quoted with file:line, before any code
changed) turned into two approved fixes, landed as separate commits.
Neither problem had a regression test before this batch — both are called
out explicitly below, since that's exactly what let each one ship
unnoticed.

- **[Engineering] Commit 1 — incremental migration.**
  `StorageService.onUpgrade` (`lib/services/storage_service.dart`) used to
  drop and recreate every table but `device_identity` on *any* version
  transition, regardless of what that bump actually changed — a real
  schema bump today (`_dbVersion = 14`) would silently wipe every user's
  error history, Daily Test sets, profile (incl. avatar), and per-topic
  stats on the next release, not just ones that touch those tables.
  Replaced with per-version incremental steps (`if (oldVersion < N)`),
  each one replaying exactly what that historical bump actually added —
  reconstructed from `git log -p` on the file, not just the file's own
  comments, since the comments alone don't say which columns v1→v2 or
  v11→v12 touched. Every step is idempotent: `CREATE TABLE IF NOT EXISTS`
  for new tables, a `PRAGMA table_info` check
  (`StorageService._hasColumn`/`_addColumnIfMissing`) before any `ALTER
  TABLE ADD COLUMN` — required, not defensive polish, because sqflite
  silently lowers the on-disk schema version on a downgrade (installing an
  older build after a newer one) without touching the actual table shape,
  so a later upgrade back to the current version can re-run a step whose
  table/column already exists. `device_identity`'s own unconditional
  `CREATE TABLE IF NOT EXISTS` (every upgrade, not gated on a version
  check) is unchanged, including its existing doc comment on why it's
  never dropped.
  New `test/storage_service_migration_test.dart` (3 tests): a real
  `error_entries` row survives the full v1 → v14 upgrade with every later
  table created and usable; real rows across every v13 table (error
  entries with `source`, a profile with an avatar, a completed Daily Test
  set with `answers_json`, topic stats, review/theme/practice settings, a
  session-usage row, a debug override, and `device_identity`'s id) survive
  v13 → v14, including `device_identity` returning its *existing* id
  rather than regenerating one; running `onUpgrade` a second time over an
  already-fully-migrated schema (reproducing the downgrade-then-upgrade
  landmine above by forcing the stored version back down without touching
  the schema) doesn't throw and doesn't duplicate the seeded row. Confirmed
  by temporarily reverting to the old drop/recreate implementation: all
  three new tests fail against it (the seeded rows come back empty), so
  they genuinely exercise what broke.
- **[Engineering] Commit 2 — atomic Daily Test completion.**
  `DailyTestResultScreen.initState` used to fire `_saveErrors()` (writes
  wrong answers via `insertErrors`) and `_markCompleted()` (writes
  `completed_at`/`answers_json` via `markDailyTestCompleted`) as two
  independent, un-awaited calls, each swallowing its own exception. If the
  app was killed between them, or either write failed on its own, a retake
  of a still-not-completed set would re-log the same mistakes a second
  time, or a day that did get marked completed would permanently lose that
  session's mistakes with no error ever shown — and neither failure mode
  needed a crash to reach, since each write already caught and discarded
  its own exception independently. Replaced both with one
  `StorageService.completeDailyTest(answers, errorEntries)`, wrapping the
  `daily_test_sets` update and the `error_entries` batch insert in a single
  `db.transaction`: either both land or neither does. The old
  `StorageService.markDailyTestCompleted` and the
  `DailyTestService.markCompleted`/`recordErrors` pair are gone entirely
  rather than left as an unused parallel path — `completeDailyTest` is now
  the only way to complete a Daily Test set, at both the storage and
  service layers. `DailyTestResultScreen` calls it once from
  `_completeDailyTest`; a thrown exception is surfaced via the same
  `AppMessenger.show` toast this screen already used for a save failure
  (`_saveErrors`' old catch block) — checked first, and confirmed: this
  screen (like Topic Practice's `ResultsScreen`) has no dedicated
  saving/retry UI at all, so the fix reuses the existing failure-surfacing
  mechanism rather than inventing one.
  Tests: `test/daily_test_service_test.dart` gained two new cases proving
  rollback (a `PRIMARY KEY` conflict on the error-entries insert leaves
  `completed_at` unset and no error rows written) and clean retry-after-
  failure (a failed attempt followed by a successful retake leaves exactly
  one error row, never zero or two); `test/daily_test_result_screen_test.dart`
  gained a case proving a completion failure now reaches the screen's
  existing AppMessenger toast instead of failing silently.
  `test/storage_service_daily_test_set_test.dart` and
  `test/first_launch_flow_test.dart` updated to the new single method
  (renamed calls only, no behavior change to what they test).
- **[Engineering]** Both commits: `flutter analyze` clean, full test suite
  green (363 tests, up from 357 before this batch — 3 new migration tests
  in Commit 1, plus Commit 2's net +3: two new atomicity tests and one new
  failure-surfacing test, minus the one `markCompleted`-specific test that
  no longer applies once `markCompleted` itself is gone).

## 2026-09-17 (Monthly Climb transplanted onto rebuilt `main`, new branch `monthly-climb-v2`)

- **[Product]** `codex/monthly-climb` — the old home of the gamification
  build — was based on pre-rewrite commit `84deb91` and carried that
  commit's personal data in its history, from before the same-day history
  rewrite above. Rebasing it onto the rewritten history was the
  originally guarded plan (see the now-removed GUARD note in
  `docs/roadmap.md`'s Monthly Climb item), but the branch also predated
  both data-integrity fixes above (the destructive migration, the
  non-atomic Daily Test completion) — a straight rebase would have
  replayed the gamification commits' own, now-superseded versions of that
  same logic on top of the fixed one. Instead, the branch's uncommitted
  working-tree changes (still checked out in a separate Codex worktree,
  `/Users/ahmet/.codex/worktrees/575a/GrammarLens`) were treated as a
  patch and applied fresh to `monthly-climb-v2`, built from `main` at
  `0deb213` — after both fixes above, not before.
- **[Engineering]** What conflicted: the patch's own atomic-completion and
  migration work (an earlier, gamification-branch-local version of the
  same two problems Commits 1 and 2 above already fixed on `main`)
  against `main`'s real implementations. Resolved by keeping `main`'s
  `StorageService.completeDailyTest`/incremental-migration code as the
  base and layering the climb-specific parts on top — the
  `climb_daily_entries` table, `getClimbProgress`, and the transactional
  climb-entry insert — rather than replaying the branch's own superseded
  versions.
- **[Product]** Behavior change worth recording: `completeDailyTest` now
  returns early when there is no stored set for that day, so no error
  entries are written in that case either — before, a call against a
  missing cached set was the `isFalse`-returning no-op case Commit 2's
  own tests already covered for a *stale* set, but a genuinely missing
  set wasn't distinguished from one. Locked down by a new test,
  `test/storage_service_climb_test.dart`'s "a missing cached set never
  creates a climb entry or mistakes".
- **[Engineering]** Verified with the full test suite before pushing: 381
  tests passing, `flutter analyze` clean. Pushed as `monthly-climb-v2`,
  not merged into `main` — v3 scope, after launch, per
  `docs/roadmap.md`.
- **[Product]** Old worktree (`/Users/ahmet/.codex/worktrees/575a/GrammarLens`)
  and branch `codex/monthly-climb` removed after confirming every file in
  the worktree's uncommitted changes and untracked additions was already
  present on `monthly-climb-v2`, byte-identical or intentionally adapted
  (see above) — nothing was only in the old worktree. `~/GrammarLens-backup.git`
  still holds `codex/monthly-climb`'s full history if it's ever needed
  again.

## 2026-09-18 (Monthly Climb Stage 3: first Home integration slice)

- **[Product]** User approved connecting persisted monthly progress to Home
  after verifying `monthly-climb-v2` at `0cf7eaa`, with only the two existing
  untracked docs. This is post-launch work; no main merge or PR. Updated the
  preview instructions to the current checkout `/Users/ahmet/GrammarLens`.
- **[Engineering]** Home reads `getClimbProgress` for the current calendar
  month and renders the existing `MonthlyMountain` with the selected avatar.
  Added loading, empty, summit and read-error/retry states. Concurrent reads
  cannot overwrite newer results; a month key recreates the mountain at
  rollover, including transitions between equally long months. Resume and
  Daily Test/result return refresh local data without generating questions.
- **[Engineering]** Home uses DailyTestScreen's existing `onFinished` hook
  to own the result route and await its return. Added an optional result-screen
  callback after successful persistence so leaving during a pending write
  still refreshes Home after commit. No storage, migration, answer-matching or
  completion transaction implementation was changed. Day-0's existing hooks
  and navigation remain. Existing Topic Practice/weak-spot paywall gates and
  avatar Hero remain. At large text sizes, Home's locked Topic Practice card
  uses a labelled lock icon in place of the wide Premium pill; the new 320px,
  2× text tests exposed the pill's horizontal overflow.
- **[Validation]** `flutter analyze --no-pub`: no issues. Full
  `flutter test --no-pub`: **389 passed**. New Home coverage includes selected
  avatar/month length, same-length month rollover, stale reads, error/retry,
  delayed save after leaving results, all-skipped/answered completion, replay
  without another completion write or generation call, and small-screen large
  text/reduced motion in light/dark. Existing database atomicity/migration,
  Daily Test, onboarding and avatar tests passed unchanged.
- **[Visual/build]** Production entry point built and launched on the dedicated
  Monthly Climb simulator (iPhone 17 / iOS 26.5). Its data was at onboarding;
  no on-device Home/completion acceptance is claimed. Production Home widget
  renders with controlled 8/30 progress were inspected in light/dark; temporary
  render harness removed, images retained at `/tmp/climb-home-light.png` and
  `/tmp/climb-home-dark.png`. These omit the app's bottom-nav shell and are
  layout checks, not screenshots of the complete running app.
- **[Remaining]** Device Home/completion review, remaining Home redesign and
  error-preview access decision, medals/Profile and release measurements.
  Stage 3 is not marked fully accepted. No commit, push, merge or PR in this
  batch. Existing untracked docs were left untouched.

## 2026-09-18 (Device feedback package 1: result CTA and visible climb movement)

- **[Product]** User approved the first revision package after sharing
  `IMG_6217.PNG`, which showed the result list ending without a next action.
  No new paywall redirection in this package. Other planned revisions remain
  separate; see `monthly-climb-revision-plan.md`.
- **[Engineering]** Default Daily Test results now end with `See your climb`
  after a saved answered test, or `Back to Home` for all-skipped/replayed
  results. While saving, the footer action is disabled and says
  `Saving your results…`; a failure shows a footer retry and blocks a success
  CTA. Existing top error/retry and Day-0's custom `bottomBuilder` remain.
- **[Engineering]** Fixed the animation cause rather than only adding a button:
  the prior save callback updated Home while the result route still covered it.
  Home now defers climb presentation during the Daily Test/result flow, waits
  for the result route's reverse transition to complete, reveals the mountain,
  then applies the persisted target to its existing animation. The short Home
  content is kept in one mounted column so scrolling does not discard the
  mountain's previous position. A pending completion day handles late writes;
  `HomeScreen.active` is wired from the app's IndexedStack selection so a save
  finishing on another tab waits for Home. Month keys still reset presentation
  at rollover. Storage, migration, matching, service and atomic completion
  implementations were not changed.
- **[Validation]** `flutter analyze --no-pub`: clean. Targeted Home/result/
  first-launch tests: **61 passed**; full suite: **397 passed**. New tests
  compare the pawn's actual initial/intermediate/final positions for both
  CTA and back navigation, with/without reduced motion. They assert that
  persistence has completed while the covered Home still shows the old step,
  that the mountain is onscreen when movement starts, and that replay does
  not award or move again. Also covered delayed save on an inactive Home tab,
  busy/error/retry footer states at 320px with 2× text in light/dark, and
  all-skipped footer copy. Existing migration/transaction and Day-0 tests pass.
- **[Visual]** Inspected production result-widget renders with five fixture
  questions at 390×844 in light/dark. Output: `/tmp/climb-result-light.png`
  and `/tmp/climb-result-dark.png`; the temporary rendering test was removed.
  These are controlled widget renders, not physical-device screenshots.
  The user's physical-device acceptance is the next check.
- **[Delivery]** Changes remain on `monthly-climb-v2`, uncommitted. No push,
  merge or PR. No new application run/install on the user's phone in this batch.

## 2026-09-18 (Device feedback package 2: Home scrolling and compact progress)

- **[Product]** User confirmed package 1 works correctly on their phone and
  approved moving to package 2. No weekly participation strip or new mountain
  detail route was added; the compact monthly counter is retained.
- **[Engineering]** `MonthlyMountain.allowUserScroll` defaults to true for the
  standalone preview. Home sets it to false: the inner viewport uses
  `NeverScrollableScrollPhysics`, and its scrollbar does not respond to
  notifications or input. Vertical gestures over the mountain now reach the
  Home page. Programmatic scrolling still follows the pawn during the existing
  step animation. The long caption below the scene was removed; a wrapping
  heading holds the month and progress counter, with a live semantic label
  including the summit state.
- **[Validation]** Static analysis clean; full Flutter suite **399 passed**.
  New light/dark tests drag from inside the mountain at 320×568, assert outer
  page movement with unchanged inner trail position, reach Topic Practice,
  and verify counter placement and its actual semantic-node label. Existing
  small-screen/large-text, preview scrolling and package-1 initial/intermediate/
  final animation-frame tests pass. No physical-device install or check in
  this batch; package 2 awaits the user's device review.
- **[Delivery]** `monthly-climb-v2`; no storage/migration/completion changes,
  commit, push, merge or PR. Other revision packages remain pending.

## 2026-09-18 (Premium 4a: equal Annual/Monthly plan cards)

- **[Product]** User confirmed Home scrolling works and authorized proceeding
  within the remaining usage window. Scoped this batch to 4a ahead of font
  selection; the content-driven sizing also accommodates later typography.
  The final test rerun was interrupted by an automatic approval-review usage
  limit, then resumed after the user reported that usage had renewed.
- **[Engineering]** An `IntrinsicHeight` around the two-card horizontal Row
  stretches both frames to the taller natural content, including Annual's
  savings badge. This row has no vertical flex or LayoutBuilder children.
  Compensated card padding for 1px/2px border thickness so selection changes
  do not shift content width or change height. No fixed height, pricing,
  discount, purchase or analytics changes.
- **[Validation]** Static analysis clean. All **67 Premium tests passed**.
  New tests check equal width/height, aligned tops and stable sizes after
  selecting Monthly, at 320px/1× and 375px/2× in actual light/dark app themes.
  The full app suite was not rerun in this isolated pricing-layout batch.
- **[Open finding]** Testing 320px/2× exposed horizontal overflow in the
  separate comparison-table header/rows; left for the broader Premium layout
  pass rather than expanding 4a. Device acceptance of 4a is pending.
- **[Delivery]** Changes remain uncommitted on `monthly-climb-v2`; no push,
  main merge or PR. No device installation in this batch.

## 2026-09-18 (Premium 4b: contextual entry without a longer headline)

- **[Product]** User confirmed 4a on their phone and authorized the next item.
  Kept scope to weak-spot entry layout; avatar composition and typography remain
  separate. The prior 320px/2× comparison-table overflow remains open.
- **[Engineering]** Fixed `Unlock personalized feedback` as the shared heading.
  `sourceContext` now replaces the supporting sentence with `Practice <topic>.`;
  whitespace-only/absent context keeps the existing generic copy. No additional
  content block, line clamp, font shrinking, pricing or navigation change.
- **[Validation]** Static analysis clean; all **70 Premium tests passed**.
  Actual light/dark themes at 393×852 compare normal entry with Modal past
  forms, definite articles and blank context: body height, plan-card position,
  footer position and scroll extent match. A long topic at 375×667 and 2× text
  remains untruncated with the fixed footer accessible. This proves no extra
  scroll for the reported examples, not zero scroll on every device. The full
  app suite was not rerun for this local text/layout change.
- **[Delivery]** User device acceptance pending. No device install, commit,
  push, main merge or PR; work remains on `monthly-climb-v2`.

## 2026-09-18 (Premium 4c: opaque, non-overlapping avatar group)

- **[Product]** User confirmed 4b on device and authorized 4c.
- **[Engineering]** Replaced faded, translated overlapping avatars with a
  centered row: selected avatar larger, companions smaller and fully opaque,
  8pt gaps. Available width selects three or five avatars. Hero stays 90pt tall;
  deterministic identity, fallback and single semantic node remain unchanged.
  No pricing, storage, migration or completion changes.
- **[Validation]** Static analysis clean; all 74 Premium tests passed. Added
  light/dark checks at 320/390pt for count, centered selection, bounds, gaps,
  relative size and absence of opacity ancestors. Full suite not rerun for
  this isolated UI change. Physical-device visual acceptance remains pending.
- **[Delivery]** No install, commit, push, main merge or PR.
- **[Device acceptance]** User confirmed the 4c layout on their phone.

## 2026-09-18 (app typography: bundled Nunito Sans)

- **[Product]** User approved Nunito Sans after comparing the friendly rounded
  direction with a more neutral Manrope alternative.
- **[Engineering]** Added the Google Fonts variable TTF and OFL license to the
  repository and registered `NunitoSans` in `pubspec.yaml`. The shared theme
  sets it at the base, covering text themes, app bars and themed controls in
  light/dark without runtime downloads. Asset size is 571,240 bytes.
- **[Validation]** Static analysis clean. New tests assert the family across
  representative theme styles and render Turkish characters. All 120 focused
  theme/Home/Premium tests and the full **412-test** suite passed. Device review
  is still required for visual weight and line breaks on Home, Daily Results
  and the three Premium entry paths.
- **[Delivery]** No device install, commit, push, main merge or PR.

## 2026-09-18 (Profile tab + persisted text sizing)

- **[Product]** User accepted Nunito Sans but found its initial size small.
  Preserved that exact size as Small; Medium (1.10×) is the default and Large
  is 1.20×. Renamed the user-facing Settings tab/page to Profile with person
  icon while keeping all existing profile, appearance, data and debug tools.
- **[Storage]** Schema v16 adds only `text_size_settings` (`id=0`, `size`),
  layered after main's v15 climb ledger. Missing/unknown values safely resolve
  to Medium. No existing table, migration or atomic completion logic changed.
- **[Engineering]** The shared Material type scale applies the chosen factor
  before system MediaQuery accessibility scaling. Profile's Appearance section
  exposes a three-way segmented choice and persists changes immediately.
- **[Validation]** Static analysis clean; all **416 tests passed**. Coverage
  includes ordered scales, Profile labels/callback, preference round trips,
  oldest-schema migration, existing climb migration/data survival and the full
  Home/Premium/Daily Test suite. Physical-device acceptance remains pending.
- **[Delivery]** No device install, commit, push, main merge or PR.

## 2026-09-18 (Profile monthly-medal empty collection)

- **[Product]** User accepted Profile and text sizing on device, then authorized
  the next medal step. Kept scoring, thresholds, minimum participation and
  partial-month behavior open exactly as the PRD requires.
- **[Engineering]** Added a reusable `MonthlyMedalCollection` and `MedalTier`
  boundary. Profile renders Bronze/Silver/Gold specimens with subdued tier
  color, mountain mark, lock badge, `Not earned` copy and one semantic label
  per medal. Production passes no earned tiers; no award storage/migration or
  score inference was introduced.
- **[Validation]** Static analysis clean; all **424 tests passed**. Dedicated
  coverage checks 320pt light/dark at Small/Medium/Large, no overflow, explicit
  empty state and locked/earned semantics. Device visual acceptance pending.
- **[Delivery]** No device install, commit, push, main merge or PR.
- **[Device acceptance]** User confirmed the locked medal collection on phone.

## 2026-09-18 (monthly medal rule v1 + frozen history)

- **[Product]** User approved correct +2, wrong +1, skipped +0 and ceil
  25/50/75% Bronze/Silver/Gold thresholds against the full month's maximum.
  No separate minimum-day gate, partial-month proration or catch-up.
- **[Storage]** Additive schema v17 creates `monthly_medal_results`; main's v15
  climb ledger, v16 text preference and atomic Daily Test transaction remain
  unchanged. Past months with ledger activity finalize once, including a null
  tier below Bronze. Empty months are omitted because profile creation time is
  not stored. INSERT OR IGNORE plus rule version 1 prevents recalculation.
- **[Engineering]** Added pure `MonthlyMedalRules`, progress/result models and
  Profile loading on mount and tab re-entry. Current month remains `In progress`;
  history shows month, final tier or `No medal`, and frozen score/max.
- **[Validation]** Static analysis clean; all **436 tests passed**. Tests cover
  28–31-day ceiling thresholds, exact boundaries, current-month exclusion,
  below-Bronze persistence, frozen history, migration/data survival, semantics,
  and populated 320pt light/dark layouts at all three app text sizes.
- **[Delivery]** No device install, commit, push, main merge or PR.

## 2026-09-21 (launch checklist: code items)

- **[Product]** Session cap 10 → 5, a margin decision: at an estimated
  ~$0.034/session, 10 sessions/day is ~$10.20/month against ~$3.54/month of
  net annual-plan revenue. 5 sessions = 10 proxy units + 1 Daily Test unit,
  inside `DEVICE_DAILY_LIMIT` = 15, so the proxy limit stays and the
  2026-09-15 headroom question is closed. Premium's "3, 5 or 10" is question
  counts, not the quota; nothing in `lib/` says "unlimited". PRD v2 §13.8.
- **[Engineering]** The brief said no `AppLifecycleState` hook existed. It does:
  `HomeScreen` (Daily Test day, greeting, climb month, weak spots) and
  `GrammarLensApp` (analytics, medal finalization) each observe resume, with
  disjoint jobs. No third hook was added; a test-only `GrammarLensApp.clock`
  and `test/app_resume_test.dart` prove the overnight scenario end to end and
  that one resume runs each job once (launch itself finalizes twice, from the
  app and from Profile's mount; idempotent). The roadmap's stale open bug was
  closed with that explanation.
- **[Engineering]** Premium comparison table: reproduced the overflow (the
  header/data `Row` overflowed by 52 px at 320 wide @2x text, 126 px at 393
  @3x). Fix: when the label column would fall under 96 pt even with "1/day",
  rows stack (label, then Free/Premium chips), no scrolling, nothing removed.
  The pricing-unavailable card overflowed too and now drops its retry below the
  sentence. Table width measurement now uses the drawn font (it used the
  platform default, a mismatch since the Nunito change); row-height measurement
  was left alone because changing it moved normal layouts. Tests load the real
  font, since `flutter test` otherwise measures ~2x too wide. Open: at 320
  @1x and 393 @1.3x the existing table already ellipsizes a label to two lines;
  left as is on the "normal screens unchanged" rule.
- **[Product]** Onboarding privacy note rewritten to match the code and the
  privacy policy (name/goal stay on device; answers go to the AI provider;
  usage and crash data is collected). PRD v2 §13.9.
- **[Product]** Trial wording: annual = 7 days, monthly = 3 days, read from
  RevenueCat, never written into app copy. README and current-state doc text
  fixed; dated historical entries kept.
- **[Engineering]** Proxy token logging (`proxy/src/usage_log.ts`): one
  `console.log` line per successful Anthropic call with kind, operation,
  question count and input/output tokens; nothing user-related, tested with
  planted secrets. Not deployed. Storage options in PRD v2 §13.10, none built.
- **[Product]** Shared Daily Test recorded as a post-launch item in the
  roadmap's Launch scope, with trade-offs and why it waits.
- **[Delivery]** Automated tests only for all of the above; no device
  confirmation, no deploy, no main merge or PR.

## 2026-09-21 (launch checklist: debug tools out of release)

- **[Engineering]** Scanned the app for developer tooling. Found: Settings'
  "Developer" section (entitlement override, first-launch reset, pricing
  fixture, theme preview), raw error text on Daily Test's failure screen, the
  launch-time override load, and two `lib/preview` entry points. All UI was
  already behind `kDebugMode`, and the previews are imported by nothing.
  Gaps: `SubscriptionService`'s gate was a mutable static, and
  `resetOnboarding()` (deletes the profile) and the override read/write were
  unguarded methods. Added `DebugTools.enabledForTesting` and gated every site
  with `kDebugMode && DebugTools.enabledForTesting`; `SubscriptionService.debugModeForTesting`
  now drives the same switch. Text size untouched.
- **[Validation]** New release-simulation tests (Settings, Daily Test error,
  storage, app launch, subscription service) plus source-structure checks; a
  mutation that removed the Settings gate turned two of them red. A release
  web build was identical before and after and contains none of the tool
  strings. The iOS release build could not be run here (Xcode 27 `lipo`
  issue), so the AOT binary was not inspected. Debug builds unchanged.

## 2026-09-21 (launch checklist: Premium table never clips)

- **[Product]** Owner decision reversing the earlier "normal screens must not
  change" constraint: a sales table must not cut a label off with an ellipsis.
- **[Engineering]** The comparison table now also falls back to the stacked
  layout when any label does not fit in two lines, measured with the same
  style, text scale and label-cell width it is drawn with; the existing 96 pt
  minimum still applies. Old and new logic were compared over widths 320-430
  and text scales 1-3: every size that changed had a clipped label under the
  old table, and every unclipped size kept its table. Tests now assert that
  grid, plus that no label is clipped in either layout. Tests that expect the
  table load the real Nunito Sans and use the app theme (under the default
  test font almost every size would stack).

## 2026-09-21 (launch checklist: proxy failure logs without content)

- **[Engineering]** The proxy logged Anthropic's raw error body on a non-200
  and the JSON parse exception on unusable content; either can quote request
  or model text. Both, and the two other Anthropic-path error logs, now go
  through `logUpstreamFailure`: operation, kind, failure category, HTTP status
  and a whitelisted Anthropic error type; no body and no exception message.
  A 200 whose body is not JSON used to throw into the catch-all and is now
  handled and categorized. Tests cover each failure with planted secrets.
  Not deployed. The catch-all `Unhandled error` log in `index.ts` is unchanged.

## 2026-09-21 (Profile: age and occupation removed)

- **[Engineering]** Scanned all uses first: the two optional Profile fields
  appeared only in the Profile form, `UserProfile` and the `user_profile`
  table. Nothing in prompt generation, no proxy request body (the proxy
  rejects unknown fields), no analytics event, Home or Premium read them, so
  the removal loses no personalization.
- **[Engineering]** Removed from UI, model, storage and tests. Schema v19
  rebuilds `user_profile` (create new, copy id/name/goal/avatar, drop, rename)
  instead of `DROP COLUMN`, which needs SQLite 3.35+; guarded by a column check
  so the downgrade-then-upgrade replay is a no-op. Tests cover a seeded v18
  database with real values, no avatar, no profile row, saving afterwards, the
  replay and a fresh install. Docs and comments that described the fields were
  updated; dated history was kept with pointers.

## 2026-09-21 (proxy: catch-all error log narrowed)

- **[Engineering]** The catch-all `Unhandled error` log in `proxy/src/index.ts`
  wrote the whole exception. It now logs `unhandled_error` with the operation,
  its kind and an error category only (a built-in error name, `other_error`,
  or `non_error`); no message, stack or cause, and a custom error name is never
  echoed. Tested by forcing an unexpected error outside every handled path
  with secrets planted in the message, the request and a thrown string.
  Trade-off: real bugs now appear as a category and need a reproduction to
  diagnose. Not deployed.

## 2026-09-21 (Profile layout rework, Data screen, avatar credits)

- **[Product]** Order decided: Avatar, Name (+ Save), Monthly medals,
  Appearance, Data, Credits, Developer (debug only, last). The "Change avatar"
  row stays a row that opens the picker screen; an inline carousel was
  considered and rejected (a horizontal `PageView` inside the page's vertical
  list, and the picker's autosave, slot geometry and `Hero` all live in the
  pushed screen).
- **[Product]** "Reset progress data" moved off Profile onto a Data screen so
  the destructive option is not visible on the page itself; the existing
  confirmation dialog is the second layer. Text, buttons and messages moved
  verbatim.
- **[Product]** Attribution is required by the avatar set's CC BY 4.0 licence.
  Credits is a screen, not a dialog (long text, two URLs, must fit at large
  text sizes). The sentence is plain text, with two link buttons under it
  instead of inline tappable spans (larger touch targets, same pattern as the
  Premium legal links).
- **[Engineering]** Three commits: layout plus a private `_NavRow` (the avatar
  row's markup, reused by Data and Credits); `DataScreen`; `LegalLink` extracted
  from Premium plus `CreditsScreen`. Premium tests passed unchanged.
  Tests that tapped Appearance controls now scroll to them first (Appearance is
  below the medals), and the "release" tests anchor on the Data row instead of
  the reset button. The section-order test compares vertical positions on a
  tall surface; it fails on the old order (checked by reverting the layout).
  Link taps are not tested: no `url_launcher` fake and no new dependency.
- **[Idea, not planned]** Theme choice as one toggle button; recorded in the
  roadmap's out-of-scope table only.

## 2026-09-21 (destructive action colors)

- **[Problem]** Found on device: the Reset progress dialog had an orange
  Cancel and a Reset in `error`, which is dark red in light mode and pale pink
  (`#FFB4AB`) in dark mode. Emphasis on the wrong button, and a weak fill for
  an irreversible action.
- **[Engineering]** Measured before choosing (WCAG luminance, real theme
  values): the M3 `errorContainer` pair suggested for dark fails as a fill
  (`#93000A` is 1.52:1 against the dark dialog surface, `#FFDAD6` text is
  fine), and in light `errorContainer` is 1.03:1 against the dialog. A search
  over reds found one hex that passes in both themes: `#DC3232` with white
  text, 4.62:1 text, 3.67:1 (light) and 3.08:1 (dark) against the dialog
  surface, 4.20:1 / 3.71:1 against the page body. The margin is narrow both
  ways, so the constant's comment says to re-measure if it changes.
- **[Engineering]** `DestructiveColors` on `ColorScheme` (`destructive`,
  `onDestructive`), the same two constants in both themes, next to
  `BandColors`; swatches added to the debug theme preview. `error` stays the
  meaning-of-failure color (Premium and Review error text and icons) and
  `SemanticColors` is untouched.
- **[Product]** Used by every destructive confirm: Reset progress (dialog and
  the Data screen button, now filled instead of outlined, since a red outlined
  label cannot pass 4.5:1 on the dark body with this same hex), "Leave
  practice?" and "Leave Daily Test?" (Leave used to be the default blue).
  Cancel is a neutral `onSurface` text button in all three (11.06:1 dark,
  13.64:1 light on the dialog). A shared `DestructiveDialogActions` keeps the
  stacked order and the 52 pt full-width layout. Untouched by decision: the
  "That's all for today" dialog and the length-picker bottom sheet.
- **[Engineering]** Tests use `buildAppTheme` in both themes and check the
  role on each button, that Cancel is not `primary`, and the layout order. The
  `BandColors` doc comment that described orange dialog Cancel buttons was
  updated.

- **[Engineering]** Cancel in `DestructiveDialogActions` is now an outlined button (`onSurface` label, `onSurfaceVariant` border: 7.42:1 light / 8.39:1 dark against the dialog surface; `outline` was rejected at 2.72:1 in light) because the borderless text button did not read as a button beside the filled red one; size, order and behavior are unchanged.

## 2026-09-21 (launch checklist: Day-0 climb animation)

- **[Problem]** Found on device: after a normal Daily Test the pawn climbs on
  Home, but after the first-launch Daily Test (Welcome → Onboarding → Daily
  Test → Home) Home opened with the pawn already advanced.
- **[Engineering]** Root cause, from reading the code (three independent
  facts): `MonthlyMountain` animates only when `completedDays` changes on an
  already-mounted widget; Home animates only when it has a pending day, an
  earlier position (`_climbSteps != null`) and a larger saved value; and the
  pending day was set only by `HomeScreen._openDailyTest`'s result route. The
  Day-0 flow ends before any Home exists, never bound `onCompletionSaved`, and
  a fresh Home has no earlier position, so the mountain mounted straight at
  the new value. Rival explanations checked and rejected: reduce motion or a
  disabled ticker (the normal flow animates on the same device), a route
  transition hiding the animation (Home is built as Premium pops, and the
  existing visibility wait already covers that), and a `ValueKey` reset.
  One real second bug was found on the way: the Day-0 CTA buttons were
  enabled while the result was still being saved, so a fast tap could build
  Home before the write and leave it stale until the next resume.
- **[Engineering]** Fix: `FirstLaunchFlow` binds `onCompletionSaved` and
  passes `onComplete(profile, pendingClimb: (day, step))` (only when the save
  earned a step; the step comes from `DailyTestCompletion.step`, the rule the
  ledger write used). `app.dart` holds it as `initialPendingClimb` for the Home
  it swaps in and clears it as soon as Home has taken it, so it can only
  animate once. Home derives the mount position as `progress.steps - step`
  (not a constant 0: the debug onboarding reset deletes the profile but not the
  ledger), mounts the mountain there, then the existing pending-step path scrolls
  it into view and animates. Both Day-0 buttons ("Start free trial", "Maybe
  later") are disabled until the save lands; a set that was already completed
  (debug reset) is never saved again, so it does not wait.
- **[Engineering]** `GrammarLensApp` gained a `claudeService` seam, like its
  storage, analytics and clock seams, so the whole flow can be driven through
  the real app.
- **[Validation]** New `test/first_launch_climb_test.dart` runs the real app:
  Maybe later, Start free trial then Premium's Maybe later, reduce motion, all
  questions skipped, a slow save (buttons disabled, then Home shows the saved
  step) and leaving the first Daily Test. Each records the step counts the
  mountain was given and the pawn heights it was drawn at frame by frame
  (`pumpAndSettle` would hide a consumed animation). With the baseline mount
  disabled, four of the six fail (the two "nothing to animate" cases still
  pass, as they should). `first_launch_flow_test.dart` also asserts the
  `pendingClimb` handed over (answered / all skipped / abandoned). The existing
  Home return tests pass unchanged.

## 2026-09-21 (Daily Test: weak spots no longer sent)

- **[Product]** `generate_daily_test` stops sending `weakSpots`. Reasons: after
  launch the Daily Test moves to one shared set, personalization is reserved
  for Premium, and with this change the Daily Test sends no user data to
  Anthropic. Only Topic Practice answers leave the device (permission comes in
  a later batch).
- **[Engineering]** Client: `ClaudeService.generateDailyTestQuestions` takes
  only `deviceId` and `count`; `DailyTestService.getTodaysSet` no longer reads
  the error profile. Proxy: `validateGenerateDailyTest` accepts only `deviceId`
  and `count`, `WeakSpotInput` and the prompt's bias branch are gone, and the
  prompt is one fixed sentence (a varied general mix across all topics). The
  old "This user has no practice history yet" wording, which is false as a
  general statement, is replaced. The field is removed, not accepted and
  ignored: the proxy's existing unknown-field rejection now enforces it, and
  the app has never shipped, so no older client needs it.
- **[Validation]** Client tests: the request body is exactly
  `{deviceId, count}`, and generation never reads the error profile (a counting
  store proves it). Proxy tests: `weakSpots` (empty or not) and any other extra
  field give a 400 and never reach Anthropic, and two different devices produce
  byte-identical Anthropic bodies with no device id in them. `first_launch_*`,
  `home_screen_*` and `daily_test_*` fakes were updated for the new signature.
  Proxy not deployed: it and the app must ship together, since an app that
  still sent `weakSpots` would now get a 400.

## 2026-09-22 (AI permission before Topic Practice, part 1: storage, screen, gate)

- **[Problem]** App Review guideline 5.1.2(i) requires clear disclosure and
  explicit permission before personal data is shared with a third-party AI.
  Topic Practice sends the user's typed answers and the question text to
  Anthropic (Claude) through the proxy, with no permission step.
- **[Engineering]** What leaves the device, checked in code: only
  `score_answers` carries user text (`items[].prompt` and `userAnswer`);
  `generate_practice_set` sends a topic id and a count; the proxy never
  forwards the anonymous device id to Anthropic; the Daily Test sends nothing
  about the user (previous entry) and is graded on the device. `PracticeScreen`
  is constructed only inside `launchPracticeSet`, so that function is the one
  place a session, and therefore any answer, can begin.
- **[Product]** The check lives inside `launchPracticeSet`, after the
  entitlement, free-quota and session-cap checks and before the length picker
  (a user who says no is not first asked to choose a length). It reads the
  stored decision itself; there is no parameter a caller can pass to skip it,
  the same rule as the free-tier gate. Declining generates nothing, records no
  session and spends none of the free tier's daily practice. The screen returns
  on the next attempt; the Daily Test never asks.
- **[Engineering]** Schema v20: single-row `ai_consent` table (`granted`,
  `decided_at`, `consent_version`), created by the migration with no row (an
  existing user was never asked). `AiConsent.currentVersion` is 1; a grant given
  for a lower version does not allow sending, so a later change of provider or
  data re-asks. "Reset progress" does not touch it (permission is a setting,
  not progress; a test pins this). The read fails closed (an unreadable decision
  means asking again), unlike the quota checks around it, which fail open. If
  saving a yes fails, that launch proceeds (the user did agree) and the next
  one asks again. A second tap while a check is in progress is ignored
  (`ensureAiConsent`'s guard), so two screens, or two launches, cannot stack.
- **[Product]** `AiConsentScreen`: full screen, text scrolls, "Agree and
  continue" and "Not now" pinned in a footer; back arrow or system back counts as
  a decline. Wording is the approved draft. It says nothing about how the
  provider stores or uses data, on purpose (a test scans the screen for such
  claims); that belongs to the provider and the privacy policy.
- **[Validation]** `practice_launch_consent_test.dart` drives both real callers
  (`TopicPracticeScreen`, `WeakSpotDetailScreen`): first ask, agree, not now
  (nothing generated or counted, asked again), back arrow, existing grant, stale
  version, unreadable decision, failed save, permission before the length
  picker, and the double tap. Mutation checks: ignoring the gate's result, removing the
  guard and failing open each turn tests red. `ai_consent_screen_test.dart`
  pins the wording and the layout at 375x667 and 320x568, Large text, system
  scale up to 2x, both themes. The two existing launch tests grant permission in
  their fakes, since they are about the quota gates; the Day-0 test asserts the
  Daily Test never reads it. Migration tests cover v19 to v20 and a replay.

## 2026-09-22 (AI permission before Topic Practice, part 2: Data switch, onboarding wording, analytics)

- **[Product]** Profile → Data gets an "AI feedback" section above Reset: a
  switch, "Send my practice answers to Anthropic (Claude)", with one sentence
  saying what it controls and that the Daily Test is not involved. Switching on
  never flips silently: it opens the same permission screen (`requestAiConsent`),
  so the wording is always seen; Not now leaves it off. Switching off is
  immediate, with "Topic Practice will ask again." An unreadable decision shows
  off (fails closed); a failed save on switch-off keeps it on and says so. Reset
  progress leaves it alone.
- **[Product]** The onboarding privacy note now names the provider and says it
  asks: "Your name and goal stay on this device. If you use Topic Practice, your
  answers are sent to Anthropic (Claude) to give you feedback, and we ask first.
  Usage and crash data is collected." Every sentence checked against the code;
  "we ask first" is true because of part 1.
- **[Engineering]** `ai_consent_result` (docs/analytics-plan.md E7): `outcome`
  (granted / declined / revoked), `source` (practice_launch / data_settings) and
  `consent_version`, from closed enums, so nothing written by the user can reach
  it. Fired when the user decides, not when a stored grant lets a launch through.
  `outcome` and `source` reuse the paywall events' parameter names; the analytics
  plan tells the owner to slice them by event name and adds `consent_version` to
  the custom dimensions to register. `DataScreen` takes the analytics service
  (default like the other screens).
- **[Validation]** `data_screen_test.dart` covers the switch states, on via the
  screen (Agree and Not now), off, failed save, unreadable decision, Reset
  leaving it alone, the analytics parameters, and the smallest screen at 2x text.
  `practice_launch_consent_test.dart` asserts the launch-side events, and that an
  existing grant reports nothing. The onboarding test pins the exact sentence.

## 2026-09-22 (proxy: duration_ms on usage and failure logs)

- **[Problem]** The first Daily Test's load time was a guess: the proxy logged
  tokens but not how long Anthropic took, so the benefit of preloading (next
  batches) could not be judged.
- **[Engineering]** `anthropic_usage` and `anthropic_failure` lines gain
  `duration_ms`: wall time from just before the request to Anthropic until its
  body was read (failure lines: until the failure was known). It excludes
  validation and the quota check, so it is the upstream wait alone. In Workers
  the clock advances across I/O, which is exactly what is measured. It is a
  plain number (a missing or invalid value is `null`), so the privacy contract
  in `usage_log.ts` still holds and its comment now lists the field. A billed call
  whose content turns out unusable keeps its duration.
- **[Validation]** Tests use a controlled `Date.now` and a fetch mock that
  advances it: the logged value equals the simulated wait (usage, each call
  timed on its own, an unusable-content call, a non-200, a network failure), and
  the exact key sets of both lines include `duration_ms`. The planted-secret
  tests still pass. Not deployed: the owner deploys the proxy. After deploying,
  compare `duration_ms` with `output_tokens` for `generate_daily_test` in
  Workers Logs.

## 2026-09-22 (first Daily Test: preload, single-flight, request timeout)

- **[Problem]** The first Daily Test generated only after the user reached the
  Daily Test screen, so they waited in front of a spinner for the whole
  generation.
- **[Product]** Generation now starts on the "Get started" tap on Welcome, not
  when Welcome opens: the name/goal form takes long enough to hide most of the
  wait, and someone who leaves at the first screen never costs a generation.
  Nothing is requested while Welcome is open. The request carries no user data
  (previous entries).
- **[Engineering]** `DailyTestService.getTodaysSet` is single-flight per day:
  while a call for a day runs, other calls for that day get the same `Future`,
  so the Daily Test screen simply waits for the preload and no second request
  is made. The slot is cleared as soon as the call ends, success or failure, so
  a failure is never remembered and the next call is a real new attempt;
  everyone who joined a failing call sees its error. A call for another day (the
  clock crossed midnight) does not join. `preloadTodaysSet()` starts it and
  drops any failure on purpose: nothing has asked for the result yet, so it
  neither reaches Crashlytics' global error hook nor shows an error; the Daily
  Test screen makes its own attempt and shows its own error with Try again, as
  before.
- **[Engineering]** `ClaudeService` gives every request to the proxy a 40 s
  timeout (`ClaudeService.defaultRequestTimeout`, overridable for tests). It
  fails as a network error with "The practice service took too long to
  respond. Please try again.". Before, a request that never answered left a
  screen loading forever. 40 s is a starting value: check it against the
  proxy's new `duration_ms` (especially a 10-question Topic Practice
  generation) after the proxy is deployed.
- **[Engineering]** Found by the new tests: `StorageService.getOrCreateDeviceId`
  was check-then-insert, so two overlapping first calls made the second fail with
  a UNIQUE error. It now ignores the conflict and reads back the stored id, so
  overlapping callers agree on one id. (A preload widens the chance of overlap,
  which is how it surfaced.) A test starts six overlapping calls; it fails on
  the old code.
- **[Validation]** Service tests: two calls share one request and one set; a
  running preload is joined; a finished preload is served from the cache; a failed
  preload leaves no uncaught error and the real call retries; joiners of a
  failing call all see the error and the next call is fresh; another day does
  not join. Flow tests: no request while Welcome is open, one request on Get
  started and none more when the Daily Test opens, a request still running is
  joined, a failed preload is silent and retried by the screen, and two failures
  end on the screen's own error with Try again. Timeout tests use a client that
  never answers. Turning off the join makes six of them fail. Not covered, by
  choice: an app kill during a preload (the request is lost, the next launch
  starts again), and `saveDailyTestSet`'s replace-on-conflict, which single-flight
  makes unreachable within one service instance.

## 2026-09-22 (Premium: legal links in the fixed footer, hero dropped on short screens)

- **[Problem]** On device, at Medium and Large text the Terms and Privacy
  links were only reachable by scrolling. Measured at 375x667 (iPhone SE, real
  font, 20 pt status bar) before the change: the purchase button and the
  disclosure sentence were already in the fixed footer and visible, but the links
  were 236 pt (Medium) / 291 pt (Large) below the fold, Restore Purchases 180 /
  235 pt, and the plan cards were at most a 10 pt sliver at Medium. The
  disclosure sentence also had `maxLines: 2` with an ellipsis: at Large text and a
  system scale of 1.6x it was cut off.
- **[Product]** Owner decisions: the Terms/Privacy row goes into the fixed
  footer (above "Maybe later", which stays); on screens under 700 pt tall the
  decorative avatar hero is dropped (94 pt back for the table and plan cards);
  the disclosure sentence is never truncated (it wraps and the footer grows).
  Restore Purchases stays at the end of the scrolling body. Spacing tightening
  alone was rejected: the most it could recover (about 50 pt, about 100 with the
  hero) is far short of the 236-291 pt needed.
- **[Engineering]** Measured after: 375x667 Medium / Large: footer 218 / 222 pt
  (33% of the screen), text area 373 / 369 pt, button, two-line disclosure, both
  links and Maybe later all on the first screen. With the system text scale at
  1.6x: footer 321 / 327 pt (48-49%), disclosure three lines, links on two rows,
  text area 270 / 264 pt, still everything visible.
- **[Engineering]** A footer that grows with text size needs a limit. A first
  version capped it and scrolled inside itself; that made every Premium test's
  unqualified `scrollUntilVisible` ambiguous (two scrollables) and a second scroll
  area in a paywall is worse UX anyway. Instead the links stay in the footer only
  while `screen height / system text scale >= 400`, a rule fitted to the
  measurements (the footer is about 46 pt + 172 pt per unit of scale, so this
  keeps it at or under about half the screen). Past that (375x667 at 2x and above,
  320x568 above about 1.4x) the links go back to the end of the scrolling body,
  the layout from before, which fits (the existing 2x and 3x tests still pass).
  The footer's top border now shows in every state: the "stray divider above
  Maybe later" it used to be dropped for no longer applies, because the links sit
  between it and the body; that test was inverted.
- **[Validation]** Measurement-based tests in the real font and app theme, at
  375x667: Medium and Large, and each with a 1.6x system scale, assert the button,
  disclosure, both links and Maybe later end inside the screen with no scrolling,
  the links are in the footer, the disclosure is not truncated, the footer share
  and the text area height stay in bounds, the hero is absent and Restore is
  reachable; 320x568 in both themes; pricing unavailable; the 3x fallback with the
  links reachable at the body's end; the 699/700 pt hero boundary. Disabling the
  footer links, or restoring the truncation, turns them red. The old "footer at most
  40% at 320x568 @1.3x" guard was measured in the test font (about twice as wide
  as the real one) and is replaced by these; hero tests now use a phone-sized
  surface.
- **[Known limit]** On a 320x568 screen with a system scale of 1.3-1.4x the text
  area above the footer is about 220 pt; that size is outside the 375x667 target
  and was only checked for fit, not for comfort.

## 2026-09-22 (Welcome badge: one-time confetti)

- **[Product]** The Welcome badge celebration was a static card ("Welcome to the
  climb") that appeared at the top of the result list when the save landed, shoving
  the results down. It now gets a short confetti burst and eases in. Owner
  decisions: no package, a `CustomPainter`, an `OverlayEntry`, about 1.8 s,
  the theme's colors, once, never under reduced motion.
- **[Engineering]** `lib/widgets/confetti_burst.dart`: `buildConfettiParticles`
  (a seeded fan of 40 pieces thrown up and outward, so a burst is fully
  determined by its seed), `ConfettiPainter` (position under gravity, fade over the
  last 40%; repaints from one `AnimationController`) and `ConfettiBurst`
  (pointer-transparent, hidden from screen readers, one controller, `onFinished`
  when done). No dependency added: it is about 150 lines, deterministic and theme
  aware. The result screen throws it from the banner's own position into the
  navigator's overlay on the false to true flip of `_showWelcomeCelebration`,
  guarded by a separate `_confettiDecided` flag so it can run once per screen
  instance whatever rebuilds, scrolls or retries follow; leaving the screen removes
  and disposes the entry at once. The overlay (not a child of the list item) is
  what keeps a scrolled-away-and-back banner from replaying it and lets the pieces
  fall over the cards instead of behind them. Colors are the theme's primary,
  secondary and tertiary.
- **[Engineering]** The banner eases in with `AnimatedSize` and `AnimatedOpacity`
  (350 ms). Under reduced motion it renders plainly, with no `AnimatedSize` at all:
  a zero-duration `AnimatedSize` mutates its own layout and asserts in debug, which the
  reduced-motion test caught before it shipped. An item that is rebuilt later is
  created already in its final state, so the ease does not replay either.
- **[Validation]** Tests (`daily_test_result_screen_test.dart`): one burst on a
  live earn, present at 1.0 s and gone by 1.9 s, banner stays; it starts from the
  banner; the theme's colors in light and dark; none for an ordinary completion or
  a reopened completed set; a failed first attempt throws nothing and the retry that
  earns it throws exactly one; none under reduced motion (and no size or fade
  animation); the banner eases in; scrolling away and back replays nothing;
  leaving mid-burst removes it with no error; the painter's determinism, launch
  direction, gravity and fade. Ignoring reduced motion, or not removing the entry
  on leave, turns tests red. The existing Welcome, analytics and Day-0 tests pass
  unchanged.

## 2026-09-22 (answers: curly quotes, and no keyboard correction)

- **[Problem]** A phone keyboard can change what the learner typed before the app
  sees it, in two ways that spoil a measurement. Smart punctuation types "isn’t"
  with a curly apostrophe, which an exact comparison against "isn't" calls wrong.
  Autocorrect and suggestions can silently repair the very mistake the test is
  looking for ("She can speaks" becomes "She can speak").
- **[Engineering]** `normalizeAnswer` turns ’ ‘ into `'` and “ ” into `"` before
  the rest of the normalization, and it does this on both sides of the
  comparison (the answer key and each predicted wrong answer go through the same
  function), so a curly character in generated content matches too. The Daily Test
  and Topic Practice answer fields turn off autocorrect, suggestions, smart quotes
  and smart dashes. Practice answers are graded by the model, not compared, so
  only the keyboard half matters there: the model should see what the learner
  actually wrote. Nothing else about matching changed.
- **[Validation]** Tests: the normalization of each of the four characters; a
  curly apostrophe still gives `correct` and `commonWrong` with the right
  comment; a curly apostrophe in the key matches a straight one; both fields
  carry the four settings. Removing the ’ replacement or flipping a setting turns
  the matching tests red. Not covered: what a real iOS keyboard does with these
  flags, which needs a device (the flags are the documented Flutter switches for
  it).

## 2026-09-22 (a fixed first Daily Test, bundled with the app)

- **[Problem]** The first thing a new user does after onboarding is the Daily
  Test, and it was generated: a wait in front of a spinner (or a preload started
  on "Get started" to hide it), a proxy call and its cost for every install, and
  an answer key nobody had read. It is also the one test every new user sees, so
  an odd question or a wrong key there costs the most.
- **[Product]** Owner decision: the first day's test is a fixed set of five
  hand-written questions, the same for everybody, shipped as a Dart constant
  (`kDayZeroQuestions` in `lib/data/day_zero_daily_test.dart`, not an asset:
  nothing to load or lose). Three fill-in-the-blank and two error-correction, one
  per topic (gerund vs. infinitive, articles, modal verbs, modal past forms, tense
  selection), each with the predicted wrong answers and the comment for it, and for
  error correction the "unchanged sentence" wrong answer too. Ids are `day0_1` to
  `day0_5`. Later days are unchanged: generated, one per day.
- **[Engineering]** `DailyTestService.seedDayZeroSet()` writes the set as today's
  set only when today has none, so it can never replace a generated or a
  completed set. `FirstLaunchFlow._completeOnboarding` calls it *before* saving
  the profile: the profile row is what "onboarding done" means, so once it exists
  the set is already on disk, and a user who closes the app during the test and
  opens the Daily Test from Home gets the same fixed set. A failed write is not
  fatal: onboarding continues and the Daily Test screen generates a set as it did
  before. Because an AI set written by a preload would replace the fixed one
  (`saveDailyTestSet` replaces an unfinished day), the "Get started" preload is
  removed, and with it `preloadTodaysSet`, which nothing else called. Single-flight
  in `getTodaysSet` and the 40 s request timeout stay (they still serve Home and
  the Daily Test screen's retry).
- **[Engineering]** Schema v21: `daily_test_sets.source TEXT NOT NULL DEFAULT
  'generated'`. Every set stored before this was generated, which is exactly what
  the default backfills; the step is idempotent and creates the table first if a
  database somehow lacks it. `saveDailyTestSet` takes a `DailyTestSource`
  (`generated`, the default, or `bundled`) and `DailyTestSet.source` carries it
  back. A value the code does not know reads as `generated`.
- **[Analytics]** `daily_test_completed` gains `set_source` (`bundled` /
  `generated`), so the first test can be compared with the generated ones
  (analytics plan E1, §9 and §6).
- **[Validation]** `test/day_zero_daily_test_test.dart` reads the set the way a
  learner would: five unique ids in order; three fill-in and two error-correction;
  five different topics all in the catalog; every correct answer graded correct
  (also with case and a full stop); every predicted wrong answer graded
  `commonWrong` with its own comment; the guessable wrong answers written out
  again in the test from the decision (so removing one from the data turns it red);
  the unchanged sentence with and without its full stop; an unpredicted answer
  falls back; `toJson`/`fromJson`. Service tests: the seed writes a bundled set,
  the Daily Test then opens on it with no generation, and it never touches a
  generated or completed day or resets itself when run twice. Flow tests (rewritten
  for the fixed set): nothing generated or written before onboarding ends; the five
  questions are shown with no request; the seed lands before the profile; leaving
  the test and asking again from Home gets the same set; a day that already has a
  set is left alone; a failed seed does not stop onboarding; `set_source =
  bundled` and `day0 = 1` end to end. Migration tests: v20 to v21 keeps rows and
  backfills `generated`, the column is NOT NULL with that default, a replayed
  migration keeps a bundled set, and a fresh install has the column. The frozen v14
  upgrade test now expects the extra column. Mutations that turn tests red: no seed
  call, seed after the profile, a fatal seed failure, a seed that overwrites, no
  `set_source`, no v21 step, a wrong answer key, a predicted wrong answer removed,
  the source not stored.
- **[Known limit]** The content was written from the decision text, not
  play-tested: whether these five questions are the right difficulty for a
  first-time user is a hypothesis to read from `daily_test_completed`'s counts
  with `set_source = bundled` and `day0 = 1`. All five are stored with the same
  set for every user by design, so a user who resets onboarding in a debug build
  sees the same test again.

## 2026-09-22 (results: one fixed button, the badge card below, confetti on tap)

- **[Problem]** Three things on the Daily Test result screen worked against each
  other. The Welcome banner arrived at the top when the save landed and shoved the
  results down; the confetti fired by itself at that moment, over results the user
  was still reading; and the Day-0 screen ended in a paywall card plus "Maybe
  later", so the first thing after the user's first win was a sales pitch. Its
  buttons also lived at the end of the scrolling list.
- **[Product]** Owner decisions: the result screen has one primary button in a fixed
  footer (like Premium's), whose text follows the screen's state: "Saving your
  results…" (disabled), a retry after a failed save, "Start my climb" with a small
  badge icon when the Welcome badge was just earned, otherwise "Continue" (Day-0)
  or the existing "See your climb" / "Back to Home" (Home). The large badge card is
  the last item under the results. The confetti belongs to the tap: "Start my
  climb" disables the button, plays the burst on the results for its whole 1.8 s,
  and only then moves on, so the confetti and the next screen never overlap.
  Reduced motion: no confetti, straight through. A badge earned from a test opened
  on Home uses the same button and the same order (confetti, then Home animates the
  step). The Day-0 paywall card is gone; the paywall moves to Home (next batch), so
  until that lands a new user is not shown a paywall on Day 0.
- **[Engineering]** `DailyTestResultScreen` loses `bottomBuilder` and gets `onDone`
  (null pops the route, as before; the Day-0 flow, which is not a route, passes the
  callback that ends it). `_startClimb` sets the `_climbStarted` flag, throws the
  burst from the top of the button into the navigator's overlay and leaves when it
  finishes (`ConfettiBurst.onFinished`); a 2.5 s timer leaves anyway if the animation
  never completes (a paused ticker), and `_left` makes leaving happen once whatever
  gets there first. The post-save auto-trigger is removed. `FirstLaunchFlow` drops
  `_DayZeroPaywallCta` and its own "result saved" flag: the screen keeps its
  button disabled while saving, so the old guard against building Home ahead of the
  write (and the retry) now lives in the one button.
- **[Engineering]** The footer is `BrandScaffold.bottomBar`, a new slot mapped to
  `Scaffold.bottomNavigationBar`, not the end of a body column. Found by a test:
  the "could not save" SnackBar sat exactly over a footer that is part of the body
  and hid the retry button for its whole life; in the Scaffold's own bottom slot a
  SnackBar floats above it. (Premium's footer is built the older way and was not
  touched.) The list's own bottom padding shrinks to 16 when a bar is present, as the
  bar handles the safe area.
- **[Engineering]** Also found by a test: the saving bar disappearing when the save
  lands moved every card up 4 px, and it shifted the list's indices so the card
  (which had no key) was rebuilt already in its final state, skipping its ease-in.
  The bar now has a fixed 4 px slot and the card keeps a `GlobalKey`.
- **[Validation]** Result screen: the fixed footer stays in view, disabled while
  saving and as a retry after a failure, at 320x568 with 2x text in light and dark;
  the card sits below every result card and its arrival moves nothing above it;
  "Start my climb" with its icon replaces the plain button; Day-0 without a badge
  reads "Continue" and a double tap leaves once; nothing plays until the tap; one
  burst from the top of the button, 1.0 s in it is still playing and the screen is
  still there, and it leaves only after 1.8 s; the button is disabled after the tap;
  a burst that never finishes (tickers muted) still lets the user go at about 2.5 s;
  finished burst plus timer leave once; theme colors; reduced motion (no burst, no
  animation widgets, leaves at once); a failed first save then a retry shows the
  button, still no burst until the tap, and the card still eases in; scrolling away
  and back replays nothing; leaving mid-burst removes it, cancels the timer and
  never calls `onDone`; from a pushed route the pop comes only after the burst.
  Day-0 through the real app: confetti on the results with Home not yet built, then
  Home mounts before the step and the pawn climbs; reduced motion goes straight
  through; all-skipped ends on "Continue" with the pawn unmoved; a slow save keeps
  the button disabled until it lands. Home: a badge earned from a test opened on Home
  plays the confetti, then the mountain animates. Mutations that turn tests red:
  leaving at once instead of after the burst, ignoring reduced motion, an enabled
  button after the tap, no fallback timer, no once-only guard, a timer or burst left
  behind on dispose, no card key, `onDone` ignored, the badge state never shown.
- **[Known limit]** How the burst looks from the button on a phone (a throw from
  the bottom edge rises about 160 px at most, over the last result cards), and
  whether 2.5 s is the right ceiling on a slow device, are not device-confirmed.

## 2026-09-22 (the first-day paywall moves to Home, once, after the climb)

- **[Problem]** The Day-0 result screen ended in a paywall card, right after the user's
  first win and before they had seen the mountain move.
- **[Product]** Owner decision: the pitch comes after the payoff. Home opens the Premium
  screen by itself, once per install, about 600 ms after the pawn finishes climbing;
  when there is no step to climb (all questions skipped, or a step that belongs to
  another month) as soon as Home has loaded. Only for a user who finished the Day-0
  test (leaving it half-done, which lands on Home, gets no paywall), never for a
  user who already has full access, and never twice.
- **[Engineering]** `FirstLaunchFlow.onComplete` gains `dayZeroCompleted` (true only
  when the user left through the result screen's button, false for the exit from the
  test itself). `app.dart` holds it and gives it to the new Home once, the way it already
  gives the pending climb (Home takes it in `initState`, the owner clears it).
  `MonthlyMountain.onMotionEnd` reports the end of a move: after the animation, after
  the frame when there is none (reduced motion, a new month length), and not for a
  move another one interrupts or for the mount position. Home arms the paywall from
  it (600 ms) or, with nothing to climb, from a finished climb load; a reload while the
  pawn is still moving does not arm it early.
- **[Engineering]** It opens only when Home is visible: while another route or tab
  covers it, or the app is in the background, it waits and is retried when Home is
  visible again (route uncovered, tab active, app resumed). The entitlement is read
  fresh just before (`hasFullAccess` fails closed, and full access drops the offer for
  good). Then the flag is claimed and the screen pushed: schema v22 adds
  `one_time_flags(key TEXT PRIMARY KEY, set_at TEXT NOT NULL)`, and
  `claimOneTimeFlag(key)` is `INSERT OR IGNORE` followed by `changes()` in one
  transaction, true only for the first caller, so overlapping callers cannot both
  win. The flag is claimed right before the push, so an app closed on the paywall still
  counts as shown; if the flag cannot be read, the paywall is not shown and not
  retried (one that might show twice is worse than one that does not show).
  `resetOnboarding` (debug only) deletes the flag with the profile.
- **[Analytics]** `paywall_viewed` / `paywall_dismissed` carry a new source
  `day0_after_climb`; the old `onboarding` source is removed (its only user, the Day-0
  card, is gone). The automatic opening sends no `mode_selected`: `_openPremium` (a
  user tap) still logs it and uses source `home`, and both go through one
  `_pushPremium`. Analytics plan §6, §8 and §9 updated (the `source` dimension needs
  no new registration, only a new value).
- **[Validation]** `home_day0_paywall_test.dart` (a Home with fake storage and
  subscription): 600 ms after the animation ends (1450 to 1600 ms after the step
  appears, measured with frame pumps), 600 ms after the step under reduced motion,
  no early opening on a resume mid-climb, waits while covered and opens on uncover,
  waits on an inactive tab; no step, and a step from another month, opens once loaded;
  never when not offered, when the user has full access (flag untouched), when the flag
  was already claimed, or when it is unreadable (no retry, no exception); the flag is
  claimed before the route is pushed; dismissing returns to Home and nothing brings it
  back (a resume, more time); a second Home finds the flag claimed; analytics sources
  and no `mode_selected`, and a user tap on Premium still reports `home` and
  `mode_selected`. Through the real app (`first_launch_climb_test.dart`): confetti,
  climb, then paywall in that order and once; dismissed stays dismissed; all skipped;
  reduced motion; leaving the test unfinished shows nothing for 5 s. Also flow tests for
  `dayZeroCompleted`, the mountain's `onMotionEnd` (seven cases), the flag (first wins,
  independence, survives a restart, eight overlapping claims give one winner, reset), and
  the v22 migration (empty table, columns and primary key, replay keeps a claim, fresh
  install). Mutations that turn tests red: no 600 ms pause, no in-flight guard, ignoring
  full access, pushing before claiming, showing on an unreadable flag, no visibility
  deferral, always pending, `mode_selected` on the automatic opening, no retry on
  uncover, no zero-arm when loaded, an abandoned test counted as completed, the offer
  dropped in `app.dart`, `onMotionEnd` never called, no v22 step, a claim that is always
  true, a reset that keeps the flag.
- **[Known limit]** An app killed between the flag claim and the paywall showing costs
  that user their one paywall, by design (see above). A mountain replaced mid-climb (a
  month rollover during the animation) loses the callback, so that session has no
  first-day paywall; the Day-0 climb is seconds long, so this is theoretical. Not
  device-confirmed: how 600 ms feels after the pawn stops, and the Premium route's
  entrance over a Home that has just finished animating.

## 2026-09-22 (tomorrow's Daily Test, prepared in the background)

- **[Problem]** From the second day on, the Daily Test is generated when the user
  opens it: a spinner for the whole generation, every day. The user has just finished
  a test, so that is the moment the app can prepare the next one for free of waiting.
- **[Product]** Owner decision (P2): when a day's Daily Test is completed, the next
  day's set is generated in the background and stored under the next day's key
  (source `generated`). It also applies to the day of the fixed first test. It never
  delays the result, and any failure is silent: the next day then generates on open,
  exactly as before. A next day that already has a set, or one already being
  generated, costs no request.
- **[Engineering]** `StorageService.getDailyTestSet(day)` reads any day's set
  (`getDailyTestSetForToday` is now that with today's key) and `dayKeyAfter(day)`
  builds the next key from calendar fields (month and year ends, leap days,
  daylight saving). `DailyTestService.prefetchSet(day)` runs the same cache-or-generate
  path as opening a day and swallows every error. Single-flight became per day (a map,
  not one slot), so a preparation for tomorrow, today's open and a repeat all share
  requests by day; a call for another day still never joins. `completeDailyTest` starts
  the preparation for the day after the set's own day only after the completion is
  saved (a failed save throws first), without awaiting it. The day after the *set's* day,
  not after the wall clock, so a test finished just after midnight still prepares the
  right day. Nothing else reads `daily_test_sets` without a day, so a stored future set
  cannot be mistaken for today's.
- **[Engineering]** Home used to build a `DailyTestService` at three places (opening
  the test, its result, viewing a finished result); it now owns one, because
  single-flight and the preparation only work when they share an instance.
  Test doubles that override `getDailyTestSetForToday` also override
  `getDailyTestSet` (the service reads by day now).
- **[Cost]** One extra `generate_daily_test` per active day, moved from tomorrow's open
  to today's completion; the number of generations per user per day is unchanged
  unless a day is skipped (a prepared set is then simply used later, or replaced by
  nothing: it stays stored under its date and is not read again, so a skipped day
  wastes one generation). The proxy counts per device per UTC day: a full day of five
  sessions (10 units) plus today's test (1) plus this preparation (1) is 12 of 15, and a
  device at its limit just gets a silent failure here. The proxy was not touched.
- **[Validation]** Real-SQLite service tests: completing today's test costs exactly
  one more request, stored under tomorrow's day, generated and not completed, with
  today's set untouched; the next day opens from the cache (no request, same
  questions, not completed); a failed generation is silent (no uncaught error), leaves
  no set, still saves the completion, and the next day generates as before; completing
  again (immediately, and after it finished) asks for nothing more; a next day with a
  set already costs nothing; the fixed first-test day prepares tomorrow and stays
  bundled; opening the new day while it is still being prepared joins the request; a
  completion that fails to save starts nothing; `dayKeyAfter` across month, year, leap
  and (in a zone that has it) daylight-saving days; the storage read by day. Through
  Home (fakes): reopening the Daily Test while generation runs joins it (one request,
  not one per opening), finishing from Home stores tomorrow's set with one more request,
  and viewing the finished result again asks for nothing. Mutations that turn tests red:
  no preparation, preparing today instead of tomorrow, a preparation that throws, a
  preparation started before the save, no single-flight, a cache read that ignores the
  day, and a separate service for the test screen.
- **[Known limit]** The daylight-saving cases of `dayKeyAfter` are asserted but this
  machine's zone (Türkiye, no daylight saving) cannot tell the correct code from a
  24-hour-addition bug, so they are not proof by themselves; the code is correct by
  construction. A skipped day leaves one unused stored set. Not device-confirmed: that
  the next morning's Daily Test really opens without a wait (it needs a day to pass, or
  a device clock change).

## 2026-09-22 (Premium footer: tighter vertical spacing)

- **[Product/Engineering]** Device feedback: too much air between "Start free trial", the Terms/Privacy row and "Maybe later". The footer's text buttons now have a 44 pt target that is also the drawn button (shrink-wrapped, was a 40 pt button in a 48 pt padded target), the padding is 8 above and 4 below (was 12 and 8), the button-to-disclosure gap is 6 (was 8) and the gap under the disclosure is gone (was 4); nothing that is tapped got smaller than 44 pt. At 375x667 the footer is 196 pt at Medium (was 218), 200 at Large (222) and 295 at 1.6x system text (321), and the scrolling area above it grows by the same 22, 22 and 26 pt (373 to 395 at Medium); links stay in the footer by the same rule, the disclosure is still never truncated, and the measurement tests were updated to these values.

## 2026-09-23 (Premium prompt on the practice results screen)

- **[Problem]** A free user who finishes their one daily "Practice this" session
  (Review → weak spot → practice) lands on `ResultsScreen` with only "Back to
  topics"; nothing there says what Premium would add, at the moment the day's free
  practice has just been used.
- **[Product]** Owner decisions after a read-only Batch 0: "Back to topics" stays
  the primary `FilledButton`, unchanged in look and behavior. Under it, 12 pt, a
  `bodySmall` / `onSurfaceVariant` line and a full-width `OutlinedButton` "See
  Premium" to `PremiumScreen`. The line is exactly the weak-spot screen's locked-row
  copy, from one shared constant. Shown only when `hasFullAccess` is false **and**
  `getFreePracticeCountForToday() >= freeDailyPracticeLimit`; if either read throws,
  it is not shown. English only: the app has no localization, and Turkish copy is
  recorded as a post-launch roadmap item. No "unlimited", no new screen, nothing
  modal.
- **[Engineering]** `ResultsScreen` is shared by Topic Practice (premium only) and
  "Practice this"; a free user can only reach it through "Practice this", so the
  entitlement and quota check alone decides, with no origin flag. The
  `SubscriptionService` is passed down `launchPracticeSet` → `PracticeScreen` →
  `ResultsScreen` (required, no boolean from callers). The screen reads entitlement
  first and the free count only for a free user, then shows the prompt and logs
  `practice_result_upsell_viewed` once (from `initState`'s load, not from `build`).
  "See Premium" logs `practice_result_upsell_tapped` and pushes `PremiumScreen` with
  the new `AnalyticsService.paywallSourcePracticeResult` (`practice_result`) as its
  analytics source. `sourceContext` is left empty: `PremiumScreen` shows it as
  "Practice $source.", so it is display text, not an analytics tag. New
  `lib/utils/premium_copy.dart` holds `freePracticeUsedMessage`, now used by both
  `ResultsScreen` and `WeakSpotDetailScreen`'s locked row.
- **[Analytics]** Two parameterless events, E8 in `docs/analytics-plan.md`, with
  the note that `_viewed` is exposure (with a limit of 1 a day, spent at generation,
  practically every finished free session shows the prompt) and tapped/viewed is
  the metric. The `source` dimension gets a new value, no new registration.
- **[Validation]** `results_screen_test.dart` (fake storage and subscription,
  recording sink): premium user with a used-up count sees nothing and the count is
  not read; a free user with practice left sees nothing; a free user with practice
  used up sees the line and button below the primary button, one `_viewed` that a
  rebuild does not repeat, then `_tapped`, `PremiumScreen` with source
  `practice_result` and `paywall_viewed {source: practice_result}`; an entitlement
  read that throws and a count read that throws each show nothing and log nothing;
  "Back to topics" still pops to the first route with the prompt visible. Contract
  tests for both events; the all-events Firebase-limits test now covers 17.
  `flutter analyze` clean; 851 tests pass (843 before, 8 new).
- **[Known limit]** `SubscriptionService.hasFullAccess` swallows a RevenueCat
  failure and returns false, so the "read throws" rule does not cover that case: a
  paying user during a RevenueCat failure reads as free. The prompt still needs a
  used-up free count, which only builds up while a user is free, so they see it only
  if they also used the free practice earlier that day. Changing that would change
  `hasFullAccess`'s contract for every caller, so it is left as is. Not
  device-confirmed: spacing, and the prompt at Large text and 320 pt width.

## 2026-09-23 (pre-merge cleanup: `main` merged in, docs brought in line with reality)

- **[Engineering]** `main` merged into `monthly-climb-v2` (it was one commit
  ahead, `77c8d60`). Conflicts only in `docs/roadmap.md` and this file; both
  sides kept, except the 2026-09-16 v3 paragraph and the `codex/monthly-climb`
  GUARD note that `77c8d60` removed on purpose. Checked line by line: no line
  added on either side was lost. `codex/monthly-climb` has no common history
  with `main` (different root commit) and survives only in the pre-rewrite
  mirror backup, now scheduled for deletion a week after launch.
- **[Product]** Owner-confirmed facts written into the current-state docs:
  the proxy is deployed, so token logging, `duration_ms`, content-free failure
  logging and the Daily Test's `weakSpots` removal are live (the last proxy
  commit is `duration_ms`, and the worker deploys as a whole); EU DSA trader
  verification is Active since 2026-09-22; RevenueCat has live products; the
  Xcode 27 `lipo` blocker is resolved (a release IPA builds); PRD v2 is
  "v2 shipped". The launch-scope analytics row said "Not started" while E1 and
  E3–E8 are implemented; corrected. README no longer calls the gamification
  layer unbuilt v3 work.
- **[Product]** GDPR Art. 27 (EU representative) recorded in the roadmap as a
  deliberate, documented gap, with the owner's reasoning and revisit trigger.
- **[Product]** Still open, now collected in a TestFlight pre-submission
  checklist in the roadmap: the device DebugView run, the Premium plan cards
  at 375×667, and an explicit Restore Purchases tap. Apple Small Business
  Program enrollment stays open.
- **[Engineering]** `docs/analytics-plan.md` §6: the `devicectl` launch
  commands were missing `--` before the `-FIR…` arguments, so devicectl would
  have tried to read them as its own options. Fixed in both the enable and
  disable commands. Older dated entries elsewhere were not rewritten; where
  they would mislead, a short dated pointer was added.

## 2026-09-23 (submission prep: version, export compliance, launch screen)

- **[Product]** `pubspec.yaml` version `0.1.0` → `1.0.0+1` for the first App
  Store build. `ITSAppUsesNonExemptEncryption = false` added to Info.plist, so
  App Store Connect stops asking the export-compliance question per build.
  Checked first: no encryption or crypto package in `lib/`; `crypto` is only
  pulled in by build hooks (`hooks`, `sqlite3`); all traffic is HTTPS through
  the OS.
- **[Problem]** The launch screen was still Flutter's template: a hard-coded
  white `backgroundColor` and a 1×1 transparent image. iOS draws it from the
  system appearance, and Flutter keeps it up until the first frame, which also
  waits for `Firebase.initializeApp` and RevenueCat's configure in `main()`.
  A dark-mode user saw white first. The first Flutter frame itself (the
  profile-loading view in `app.dart`) painted no background at all:
  `LoadingView` deliberately leaves that to its host, and at that spot there
  is no host.
- **[Engineering]** New `LaunchBackground.colorset` (Any `#FAF3EC`, Dark
  `#1C1B1F`, the theme's `surfaceContainerLow`); `LaunchScreen.storyboard`
  refers to it as a named color. In `app.dart` the loading view now sits in a
  `Material` painted `surfaceContainerLow`, so the first frame matches the
  launch screen; `Material` also gives its text a real text style.
  `LoadingView` itself is unchanged, since elsewhere it must not paint. The
  storyboard compiles with `ibtool`, and `actool` compiles the catalog with
  both colors at the expected sRGB values.
- **[Validation]** `test/launch_background_test.dart`: the colorset's two
  colors equal the light and dark themes' `surfaceContainerLow`; the
  storyboard uses the named color; with the profile read held open, the first
  frame is a full-screen `Material` in that color under light and dark system
  appearance. Painting the view with `surface` instead turns the test red.
- **[Known limit]** The launch screen can only follow the system appearance,
  not the in-app theme setting (read from storage after launch), so a user who
  chose Dark on a Light system still starts on the light color. Not
  device-confirmed: the transition on a physical iPhone in both appearances.

## 2026-09-23 (practice results: the Premium prompt becomes an offer card)

- **[Product]** Same content, better grouping, from an owner mockup used for
  hierarchy only: chip, title, message, two benefits and the Premium button
  now sit together in one card after the results, and "Back to topics" moves
  under it. The mockup's blue surface, gradient, illustration and icon style
  were not reproduced; the project's tokens decide color, radius and padding.
- **[Product]** `freePracticeUsedMessage` now reads "You've used today's free
  practice. Unlock Topic Practice and more daily sessions with Premium." The
  weak-spot screen's locked row reads the same constant, so both change
  together. Both benefits were checked against the code: Topic Practice is
  locked for a free user, and "more daily sessions" is
  `freeDailyPracticeLimit` (1) against `dailySessionLimit` (5), not unlimited.
  The Premium screen's comparison table did not show that session difference;
  fixed in the next commit.
- **[Engineering]** New `PremiumOfferCard` (`lib/widgets/premium_offer_card.dart`):
  a plain `Card` with the usual 18 pt padding, a "PREMIUM" chip on
  `secondaryContainer`/`onSecondaryContainer` (not `LockedPremiumPill`, which
  means "locked", and not the orange band color), chip above the title rather
  than beside it, and a full-width FilledButton. The two benefits sit side by
  side while each column keeps at least 120 unscaled points, otherwise they
  stack; no fixed heights. Benefits are text only; each is one small tile
  widget, so an icon later goes inside it without touching either layout.
  `ResultsScreen` keeps `_loadUpsell`, `_openPremium` and the events exactly as
  they were; only the build changed: card then an OutlinedButton "Back to
  topics", or the old FilledButton when there is no card.
- **[Engineering]** Found by the requested 320 pt / Large / 2.0 check, not
  introduced by this change: each result card's header row (icon plus
  "Correct", "Skipped" or "Needs work") overflowed by 12 px at that size. The
  label is now `Flexible` and wraps.
- **[Validation]** `results_screen_test.dart`: every piece of the offer is
  inside the card, in order; the card follows the last result card with the
  same left edge and width; "Back to topics" is outlined and outside, below
  it; with no card it is filled and still pops to the first route; the
  earlier cases (premium, practice left, either read throwing, one `_viewed`,
  `_tapped` and `paywall_viewed {source: practice_result}`) still hold. At
  320 pt, Large text, 2.0 system scale: no overflow, benefits stacked, all
  text inside the card; at 430 pt, Medium: benefits side by side. 858 tests
  pass (855 before, 3 new); `flutter analyze` clean.

## 2026-09-23 (Premium comparison table: session row added, then reverted)

- **[Product]** A "Practice sessions" row (Free 1 a day, Premium 5 a day, from
  the constants) was added to the Premium screen's comparison table in
  `1be6314`, so the results offer card's "more daily sessions" could be
  checked on the paywall. Measured cost at 375x667: the plan cards' visible
  part above the fixed footer fell from 78 to about 30 pt at Medium, and from
  33 pt to none at Large. Owner decision: hiding the purchase cards is not
  acceptable, so the commit was reverted (`git revert`, history kept).
  Writing "5 a day" into an existing row's Premium cell was also rejected: it
  would blur that row's meaning. The gap is a post-launch roadmap item: fix it
  by shortening or restructuring the table, not by appending a row.

## 2026-09-23 (Premium offer card: benefit icons)

- **[Product]** The two benefits on the practice results offer card get their
  icons (owner-supplied): `ic_topic_practice` and `ic_daily_sessions`, each in a
  light and a dark variant, as PNGs at 24/48/72 px (1x, `2.0x/`, `3.0x/`).
  Text, order and the side-by-side / stacked rule are unchanged.
- **[Engineering]** `pubspec.yaml` registers `assets/icons/` as a folder, like
  `assets/avatars/`. A folder entry takes the files directly in it plus
  Flutter's resolution variants, not other subfolders, so the SVG sources in
  `assets/icons/_source/` stay in the repo but out of the app; checked in the
  built test bundle (`build/unit_test_assets`), which has the 12 PNGs and no
  SVG. No new package (`Image.asset`, no `flutter_svg`).
- **[Engineering]** `PremiumOfferCard.iconAsset(name, brightness)` is the one
  place the variant is chosen (`_dark` for `Brightness.dark`, `_light`
  otherwise); `_BenefitTile` reads `Theme.of(context).brightness` and puts a
  fixed 24x24 `Image.asset(excludeFromSemantics: true)` before an `Expanded`
  title/detail column, top-aligned, 10 pt apart. The icon's size is in logical
  points and ignores text scale; the text wraps beside it.
- **[Validation]** New `premium_offer_card_test.dart`: the light and dark
  themes each load their own variant for both benefits, and every chosen file
  loads from the bundle; the images are excluded from semantics and the
  card's merged label still has each benefit line exactly once; at 320 pt,
  Large text and a 2.0 system scale there is no overflow, the benefits stack,
  both icons are 24x24 on one left edge, each top-aligned with its own title
  with the text to its right and inside the card; on a 430 pt screen the two
  sit side by side, still 24 pt.
- **[Known limit]** Flutter bundles everything directly inside a registered
  folder, including a macOS `.DS_Store` if one exists. It is gitignored, so a
  clean checkout has none, but a release built on this machine would carry
  `assets/icons/.DS_Store` (and `assets/avatars/.DS_Store`, which predates
  this change). Delete them before building for release.

## 2026-09-23 (preflight removes `.DS_Store` from assets)

- **[Engineering]** Closes the known limit recorded with the benefit icons:
  `scripts/preflight.sh` now finds every `.DS_Store` under `assets/`, deletes
  it and prints each path it deleted (or that there were none). They are
  gitignored, so this only matters for a build taken on a Mac that has them,
  which is exactly where release builds are taken. Run once here: it removed
  `assets/.DS_Store`, `assets/icons/.DS_Store` and `assets/avatars/.DS_Store`;
  a second run reports none. The rest of the script is unchanged.
- **[Product]** README "Local setup" step 5 already said to run preflight
  before `flutter build ipa`; it now says before every TestFlight or App Store
  build and describes the new step. The roadmap's TestFlight checklist points
  to it.

## 2026-09-24 (Daily Test: a per-question explanation)

- **[Product]** Diagnosis first (2026-09-24): Daily Test grading is local and
  deterministic (PRD v2 §12.5), and the generated set had no field saying why
  the correct answer is right, only a comment per predicted wrong answer. So a
  correct or skipped card showed nothing and an unpredicted wrong answer showed
  the fixed "Not quite — here's the correct answer." line. That was by design
  (§12.5, and this log's 2026-09-05 entry), but it contradicts the App Store
  description ("you see why each answer was right or wrong"). Topic Practice
  was never affected: its scoring call returns an explanation for every item.
  The "Spot on…" text seen on a device came from the Topic Practice results
  screen, not from a Daily Test; there was no generation-quality bug. Owner
  chose option B: one explanation per question, generated up front.
- **[Engineering — proxy, not deployed]** `DAILY_TEST_SYSTEM_PROMPT` asks for
  a one-sentence, plain-language `explanation` per item: why `correctAnswer`
  is right, which rule is at work, standing on its own (no reference to a
  particular wrong answer, no praise, no "Not quite") because it is shown on
  every kind of card. The schema adds `explanation: string` and lists it as
  required; `commonWrongAnswers[{answer, comment}]` is unchanged.
  `maxTokensFor` (2048 for 5 items) is unchanged. There is no measured
  Daily Test `output_tokens` figure yet, so whether the extra ~150–250
  tokens stay comfortably inside it is unverified: after deploy, check the
  proxy token log for `generate_daily_test` and for truncated (unparseable)
  responses.
- **[Engineering — Flutter]** `DailyTestQuestion.explanation` is an optional
  `String?`. Unlike the required fields it is read leniently: a missing key
  (every set cached before this), a blank string or a non-string all read as
  `null`, so an old cached set never fails to parse over a field grading does
  not use. `toJson` writes the key only when it has a value, so an old set
  round-trips byte-for-byte. No schema bump: the field lives inside
  `questions_json`.
- **[Engineering — result screen]** `_QuestionResultCard` picks its text by
  match kind: `commonWrong` → that answer's comment (most specific, kept);
  `keyboardVariant` → its note, then the explanation; `fallback` → the
  explanation, else the old fixed line; `correct` and skipped → the
  explanation, else nothing (as before). This matches Topic Practice, whose
  skipped cards also show an explanation. The error-profile write is
  unchanged: a Daily Test `ErrorEntry.explanation` is still the matched
  comment or `null`, never the question's explanation (a possible follow-up,
  not part of this change).
- **[Content]** `kDayZeroQuestions` gets five hand-written explanations, one
  sentence each, in the Topic Practice tone (plain words, the rule named
  through an example, e.g. "After 'avoid', the next verb takes the -ing form,
  so it's 'avoid eating'.").
- **[Validation]** Proxy: the daily-test request's schema has `explanation`
  as a required string beside `commonWrongAnswers`, the prompt asks for it,
  and a response carrying it is passed through unchanged (67 → 68). Flutter:
  parsing reads and round-trips the field, an old question with no key parses
  to `null` and round-trips without gaining the key, and blank/null/non-string
  values read as `null`; a row written in the old JSON shape loads from the
  real sqflite cache with no explanation, and a new one survives the round
  trip; every first-day question has exactly one sentence that does not read
  as feedback on a particular answer; the result screen shows the explanation
  on correct, skipped and unpredicted-wrong cards, keeps the predicted
  comment over it, puts it after the keyboard note, and an old set with no
  explanations still shows the fixed line and the predicted comment with no
  blank text anywhere (864 → 875). `flutter analyze` clean. Proxy `tsc`
  clean.
- **[Deploy]** The proxy change is committed, not deployed; it goes out only
  on the owner's approval. Either order is safe: the new app with the old
  proxy shows the old behavior, and the old app ignores the new field.

## 2026-09-24 (weak-spot detail: the topic name once)

- **[Product]** Seen on a device: "You've had trouble with Modal Past Forms in
  Modal Past Forms. Practicing it again will help reinforce it." The template
  in `WeakSpotDetailScreen` is `'…with $ruleTitle in ${topic.title}…'`, where
  `ruleTitle = humanizeSlug(spot.errorType)`. A Daily Test `ErrorEntry` stores
  `errorType: topicId` (no finer classification exists, 2026-09-05), and
  `humanizeSlug('modalPastForms')` is exactly `'Modal Past Forms'`, so both
  slots always got the same value. The template only shows when the latest
  mistake has neither an explanation nor a rule, which in practice means a
  Daily Test mistake nobody predicted, so every time it showed it doubled
  the name. The same screen also printed `ruleTitle` under the frequency
  pill, under a page title that is already the topic name. `WeakSpotCard`
  had the same doubling fixed on 2026-09-05; this screen was missed then.
- **[Engineering]** `ruleRepeatsTopic = ruleTitle == topic.title`, the same
  comparison `WeakSpotCard` uses for its topic subtitle. When true, the
  sentence is "You've had trouble with <topic>. Practicing it again will help
  reinforce it." and the rule line under the pill is not built (the 20 pt gap
  before the recap card stays). When false (a Topic Practice record with a
  real rule slug and no recap), both are unchanged. A recorded explanation
  or rule still replaces the template in every case.
- **[Validation]** `weak_spot_detail_screen_test.dart`: a Daily Test-shaped
  spot with an unpredicted mistake shows the single-mention sentence, never
  "X in X", and "Modal Past Forms" appears only as the page title; a spot
  whose rule differs keeps the "rule in topic" sentence and the rule line; a
  recorded explanation still replaces the template (875 → 878). `flutter
  analyze` clean.

## 2026-09-24 (Daily Test: output measured, own token budget, word limit)

- **[Measurement]** Before deploying the explanation change, the proxy ran
  locally (`wrangler dev`, real Anthropic calls, Sonnet 4.6) for five
  5-item Daily Test generations. (A first attempt failed with Anthropic 401:
  the key in `proxy/.dev.vars` was stale; the owner replaced it.) Output
  tokens: 1632, 1470, 1527, 1497, 1481 (input 1166 each). Worst case left
  416 of 2048, 20.3%. Every response was HTTP 200 and parsed completely:
  5 questions, every required field, 2–3 filled predicted wrong answers,
  `explanation` present in 25/25. Every explanation was one sentence and
  stated a rule, none opened with praise or "Not quite", but they ran 18–43
  words (mean ~29), about twice the hand-written first-day ones, and a few
  contrasted with an alternative answer.
- **[Engineering — proxy, not deployed]** `dailyTestMaxTokensFor(count)`:
  3072 for 5 items, scaled with count and clamped to 1024–8192 like
  `maxTokensFor`, which is unchanged and still serves practice generation
  (2048 for 5). `buildGenerateDailyTestBody` is its only caller. Setting a
  higher `max_tokens` costs nothing by itself (only generated tokens are
  billed); it removes the truncation risk. The prompt now asks for "one
  sentence of fewer than 25 words"; the no-particular-wrong-answer and
  no-praise / no-"Not quite" rules are unchanged.
- **[Measurement — after]** Five more local generations: output tokens
  1496, 1436, 1319, 1486, 1335 (input 1173). Worst case leaves 1576 of 3072,
  51.3%. All five parsed completely, 25/25 explanations present, one
  sentence each, no praise or "Not quite" openings. Words per explanation:
  min 12, median 21, mean 20.0, max 27; 4 at ≤15, 8 at 16–20, 8 at 21–24,
  **5 at 25–27** — the limit is mostly, not always, followed. One of those
  still contrasts with an alternative ("'had discovered', not simple past
  'discovered'"). Nothing downstream depends on the length; whether 25–27
  words is acceptable is the owner's call (no further prompt change made).
- **[Product]** Also observed across the ten samples: the five topics come
  in the same order every time and scenarios recur ('admit', "needn't have
  looked", 'train had already left'), because every device sends the same
  prompt. Recorded as a post-launch roadmap item next to shared Daily Test
  generation.
- **[Validation]** Proxy: the Daily Test request carries `max_tokens: 3072`
  while a 5-item practice request keeps 2048, the prompt contains the word
  limit, and `dailyTestMaxTokensFor` gives 3072 / 6144 / 1024 for 5 / 10 / 1
  items (68 → 70). `tsc` clean. Flutter unchanged (878).

## 2026-09-24 (proxy deployed; build 2 archived)

- **[Deploy]** `npm run deploy` from `05e8f91`, on the owner's approval:
  wrangler 4.129.0, 26.83 KiB upload (8.37 KiB gzip), bindings `QUOTA_KV`,
  `DEVICE_DAILY_LIMIT` 15, `GLOBAL_DAILY_LIMIT` 300 (unchanged), custom
  domain `api.ahmettayfur.com`, Worker version
  `39f39064-0374-42ec-9257-282016c191ba`. Verified with one live
  `generate-daily-test` request (count 5, a throwaway device id): HTTP 200
  in 27.6 s, 5 questions, `explanation` on each (16, 18, 23, 22 and 27
  words), so the new prompt is live. `max_tokens` is not visible from the
  outside; it ships in the same build as the prompt.
- **[Release]** `pubspec.yaml` `1.0.0+1` → `1.0.0+2`: same marketing version,
  build number 2. Before the build: 878 Flutter and 70 proxy tests passed,
  `flutter analyze` and proxy `tsc` clean, `scripts/preflight.sh` passed (no
  `.DS_Store` under `assets/`).
- **[Release]** `flutter build ipa --release
  --dart-define-from-file=config/prod.json`: automatic signing with team
  `37U9L67C2J`, archive 225.0 MB, IPA `build/ios/ipa/grammar_lens.ipa` 30.3 MB.
  Validation: version 1.0.0, build 2, display name GrammarLens, deployment
  target 15.0, bundle id `com.ahmettayfur.grammarlens`. One warning: "Launch
  image is set to the default placeholder icon". The `LaunchImage` imageset
  is still Flutter's template 1x1 transparent PNG; the storyboard centers it
  over the `LaunchBackground` color, so nothing is visible and the launch
  screen is the plain color as intended. Not a blocker; replacing or
  removing the image view would only silence the warning. Not uploaded: the
  owner uploads through Transporter.

## 2026-09-24 (portrait lock on iPhone and iPad; build 3 archived)

- **[Product]** App Store Connect asked for 13-inch iPad screenshots because
  `TARGETED_DEVICE_FAMILY` is `"1,2"`. Decision: keep iPad support
  (unchanged `"1,2"`); it is kept on purpose for classroom and school iPads.
  Lock the app to portrait on both devices instead, because every screen is a
  single vertical column and landscape was never designed or checked. The
  owner accepted the cost on iPad: in a keyboard case or a landscape stand
  the app does not rotate, so the iPad has to be held in portrait.
- **[Engineering]** `lib/utils/app_orientation.dart`: `appOrientations`
  (`portraitUp`, `portraitDown`) and `lockAppOrientation()`, called in
  `main()` before Firebase and `runApp`. Info.plist agrees with it:
  `UISupportedInterfaceOrientations` is `Portrait` only (iOS intersects it
  with Flutter's list, so an iPhone never goes upside down), and
  `UISupportedInterfaceOrientations~ipad` is `Portrait` +
  `PortraitUpsideDown` (landscape removed from both). Added
  `UIRequiresFullScreen = true`: an iPad app that supports multitasking has
  to support all four orientations, and upload validation rejects a
  portrait-only one without this key. Side effect, accepted with the
  decision: no Split View / Slide Over on iPad. Apple has deprecated this
  key for iPadOS 26; it is still read today, and the upload is where a
  change in that would show.
- **[Engineering]** `test/app_orientation_test.dart` (5 tests): the platform
  call carries exactly portrait up and down, no landscape in the list, both
  Info.plist lists match, and `UIRequiresFullScreen` is true.
- **[Release]** `pubspec.yaml` `1.0.0+2` → `1.0.0+3`. Build 2 was never
  uploaded; build 3 replaces it. Before the build: 883 Flutter tests (878 +
  5 new) and 70 proxy tests passed, `flutter analyze` and proxy `tsc` clean,
  `scripts/preflight.sh` passed.
- **[Release]** `flutter build ipa --release
  --dart-define-from-file=config/prod.json`: team `37U9L67C2J`, archive
  225.0 MB, IPA `build/ios/ipa/grammar_lens.ipa` 30.3 MB. Validation: version
  1.0.0, build 3, display name GrammarLens, deployment target 15.0, bundle id
  `com.ahmettayfur.grammarlens`. One warning, the known `LaunchImage`
  placeholder (see build 2). Built Info.plist read back: `UIDeviceFamily`
  [1, 2], iPhone orientations [Portrait], iPad [Portrait,
  PortraitUpsideDown], `UIRequiresFullScreen` true, `CFBundleVersion` 3.
  Not device-confirmed. Not uploaded: the owner uploads through Transporter.

## 2026-09-24 (build 3 submitted for App Store review)

Owner-confirmed facts, recorded after the event; no code changed. Earlier
entries are left as written; where this entry corrects one, it says so.

- **[Delivery] Merge.** `monthly-climb-v2` was merged into `main` on
  2026-09-23 with `--no-ff` (`a0723c6`, "Merge branch 'monthly-climb-v2':
  Monthly Climb and first-release prep"). The branch was not deleted. The
  2026-09-23 "pre-merge cleanup" entry above records only the opposite merge
  (`main` into the branch).
- **[Release] Builds uploaded.** Build 1 (`1.0.0+1`) was uploaded to
  TestFlight on 2026-09-23. Build 2 was uploaded to App Store Connect
  (TestFlight) on 2026-09-24 but not submitted for review; build 3
  superseded it. Build 3 (`1.0.0+3`) was uploaded the same day. This corrects "Not uploaded" in the build 2 entry and "Build 2
  was never uploaded" in the build 3 entry: both were true when written.
- **[Release] What build 3 adds over build 1:** the per-question Daily Test
  explanation (proxy prompt and schema, app parsing and result cards), the
  Daily Test's own `max_tokens` budget (`dailyTestMaxTokensFor`, 3072 for 5
  items) with a word limit on the explanation, the single-mention topic name
  on the weak-spot detail screen, and the portrait lock on iPhone and iPad
  (`UIRequiresFullScreen = true`, iPad support kept). The proxy side of the
  explanation change is deployed (Worker version in the entry above), as is
  the proxy's token and `duration_ms` logging.
- **[Release] Submitted.** Build 3 went to App Store review on 2026-09-24
  together with both subscription products and their subscription group.
  Not approved yet. Manual release is selected, so approval does not publish
  the app by itself.
- **[Product] Completed in App Store Connect before submission:** age rating
  13+ (set by override), the privacy questionnaire (published), listing
  text, App Review notes, 8 iPhone and 5 iPad screenshots.
- **[Product] Privacy policy:** the current version has been live since
  2026-09-22; it names Anthropic and has a section on the AI permission.
- **[Analytics] Custom definitions:** everything in `docs/analytics-plan.md`
  §9 was registered on 2026-09-21: 2 user-scoped dimensions, 16 event-scoped
  dimensions and 8 metrics (the event-scoped `size` under the name "New text
  size"). `set_source` and `consent_version`, added to §9 on 2026-09-22, were
  registered separately.
- **[Product] Apple Small Business Program:** applied before 2026-09-14;
  the outcome is pending. Until it is approved, the margins in PRD v2 §13.7
  (which assume Apple's 15% commission) are an assumption.
- **[Device] Confirmed on a physical device:** the launch screen in light
  and dark; the practice results offer card; the portrait lock on iPhone
  (tried on iPad in the simulator, not on iPad hardware); `set_source =
  generated` in Firebase DebugView; the v22 migration; the first-day flow
  (climb, then the paywall) on 2026-09-22, after the commits that built it
  (`d0b6718`, 2026-09-22 02:08, and nothing later changed its timing);
  Restore Purchases with no purchase shows "nothing to restore".
- **[Open] Not verified, still open:** restoring an active subscription;
  cancellation and expiry; a non-USD storefront; the Premium plan cards at
  375x667; rotation on a real iPad; the Daily Test explanation on a
  generated set (seen only on the hand-written first-day set); whether the
  subscriptions' App Review screenshot was replaced. A full DebugView pass
  over every launch event is not recorded.

## 2026-09-24 (case study v2 published)

- **[Product]** The rewritten case study (v2, English) is published on
  ahmettayfur.com at the same URL as the MVP-era version. Decisions are framed
  as first framing → actual problem, and figures are tagged measured or
  estimated. Its brief lives in the site repository at
  `docs/grammarlens-case-study-v2.md`, not in this repo. The Turkish page still
  carries the MVP-era text with a notice linking to the English version.
  Follow-ups are in `docs/roadmap.md`, "Post-launch tasks".

## 2026-09-25 (Apple Small Business Program approved)

- **[Product] Apple Small Business Program:** approved 2026-09-25 (acceptance
  email 22:58). Reduced 15% commission effective per Apple's program terms
  (15 days after the end of the fiscal month of approval); the email gives no
  separate effective date. Impact: every margin figure in PRD v2 §13.7 was
  already built on 15%, so none of them change; the assumption is now
  confirmed. The pending status in the 2026-09-24 entry is superseded by this
  one. `docs/roadmap.md` and PRD v2 §13.7 updated with a dated note.

## 2026-09-26 (1.1.0 shared Daily Test — owner decisions)

Decisions only; no code changed. The Batch 0 report
(`docs/1.1.0-shared-daily-test.md`) is approved, and §13 there records each
answer with its date.

- **[Product] Revision of the 2026-09-22 direction.** "Shared generation +
  personal AI evaluation" is revised: evaluation stays on the device and
  deterministic (`checkDailyTestAnswer`), and explanations are generated with
  the set. A personal AI explanation ("why was this wrong?") becomes a
  low-priority draft. Reason: Daily Test cost becomes fully independent of the
  number of users, and the Daily Test stays free of the AI permission.
- **[Engineering] Legacy route (Option A).** `POST /v1/generate-daily-test`
  keeps its behavior, prompt, request and response, so 1.0.0 clients are
  unaffected (the proxy cannot tell their first open from their prefetch, and a
  shared set there would repeat tests). Only log additions that do not change
  behavior are allowed, such as `stop_reason`. Accepted cost: each 1.0.0 device
  keeps costing one generation per active day until it updates.
- **[Engineering] Cloudflare plan: Free, unchanged.** Consequences: the cron's
  10 ms CPU limit is measured at D1; KV writes are capped at 1,000/day. Rule:
  raising `GLOBAL_DAILY_LIMIT` above ~450 means deciding to move to Workers
  Paid (to be written into `proxy/README.md` in Dx).
- **[Engineering] Deploy rule.** After each proxy deploy (D1, D2), those proxy
  commits are also merged into `main`, so a 1.0.x proxy deploy from `main`
  cannot remove the cron or the new route. Client work (C1–C3) stays on
  `1.1.0`. Kill switch `SHARED_DAILY_TEST_ENABLED` approved for P3. P2 must
  also prove that a cron run with the set already in KV makes zero outbound
  calls.
- **[Content] Fallback pool: 7 sets,** generated once with the current prompt,
  reviewed by the owner, committed as bundled content in C2, recorded as
  "AI-generated, owner-reviewed". Rotation uses the 14 scenario themes of the
  report's §8 as written (work, travel, health, study, family, technology,
  food, money, sport, environment, shopping, housing, media, science).
  Explanation hard cap 35 words; the prompt still asks for fewer than 25.
- **[Analytics]** `set_date` is added to `daily_test_completed` (C1, Dx).
  "Ensure today's set on resume" (C3 option) is not in 1.1.0: the
  `set_source = fallback` share is measured first. C3's cleanup of old
  unused rows stays.
- **[Product] 1.1.0 scope.** Main work: the shared Daily Test. Side work, all
  client-side with no API cost: monthly themes, trail designs, a logo on the
  launch screen, possible new hero/avatar additions. Side work does not hold
  back the release; anything not ready moves to the next version, and each
  item is defined before code is written. Roadmap version table updated.

## 2026-09-26 (1.1.0 shared Daily Test — P1 core and P2 cron generation, proxy, not deployed)

Batches P1 (`2b473b6`) and P2 (`910687d`) of `docs/1.1.0-shared-daily-test.md`
§11, on branch `1.1.0`. Proxy only; `lib/` untouched. **Nothing is deployed**,
and nothing reads the sets yet (the read route is P3). Proxy tests 70 → 153
(P1) → 174 (P2), `tsc` clean.

- **[Engineering — P1]** `proxy/src/shared_daily_test.ts`, pure functions:
  the serving window `[UTC today − 1, UTC today + 2]` with strict
  `YYYY-MM-DD` parsing through `Date.UTC` (no time zones, no DST); the
  per-date plan; a TypeScript port of `normalizeAnswer` /
  `foldKeyboardVariants`; `validateSharedSet`, the quality gate (14 rejection
  codes, explanation cap 35 words). New operation `generate_shared_daily_test`:
  it reuses the legacy Daily Test model, system prompt, schema and `max_tokens`
  (3072) and differs only in the user prompt (the plan, plus up to 35 recent
  correct answers to avoid); `SHARED_PROMPT_VERSION` 1, guarded by a request
  fingerprint test. `usageKind` files it as `daily_test`. Every
  `anthropic_usage` line gains a whitelisted `stop_reason`.
- **[Engineering — plan rules]** A date's plan is a function of the date
  alone: a seeded permutation of the 5 topics (one question each); a 3/2 or
  2/3 fill-in / error-correction split alternating by day, with the
  alternation flipping every 14 days so a theme does not always get the same
  split; the theme cycles through the 14 approved themes, so none repeats
  within 14 days. A validated set is **published in plan order**, whatever
  order the model returned. The order is not a rejection rule; a topic–type
  pairing that differs from the plan is (`plan_mismatch`).
- **[Finding — `İ`]** The normalization fixture
  (`proxy/test/fixtures/answer_normalization.json`) was produced by running the
  Dart functions, not written by hand. It showed a real difference: Dart
  lowercases `İ` (U+0130) to plain `i`, JavaScript to `i` + a combining dot. The
  port corrects it. The Dart test that reads the same fixture comes in C1.
- **[Engineering — P2]** `proxy/src/shared_generation.ts` and a `scheduled`
  handler: hourly cron `7 * * * *` (UTC); dates UTC today … today + 3,
  nearest first; at most 3 attempts per date, counted before the call;
  write-once `set:{date}` (read again right before the write, never
  overwritten), 35-day TTL; `attempts:{date}` 7-day TTL with a 2-minute lease;
  an idle run (all dates filled) only reads KV. One `shared_set_generation`
  line per paid attempt: date, attempt, outcome, rejection code, failure
  category, stop_reason, tokens, duration, prompt version, no content. New
  failure category `timeout`. Kill switch `SHARED_DAILY_TEST_ENABLED`. New
  `DAILY_SETS_KV` binding with a marked placeholder id; `npm run deploy` now
  runs `scripts/check-placeholders.mjs` first and refuses while it is there.
  No path reserves quota.
- **[Deviations from the report / the P1 and P2 briefs]**
  1. P1: the five existing usage-log tests that pin the line's exact key set
     were updated for `stop_reason` (nothing else in them changed; the
     planted-secret checks are the same).
  2. P1: the `İ` difference above.
  3. P1: the shared request reuses the legacy system prompt, schema and budget
     unchanged. The schema moved into a shared function; the legacy request
     bytes are unchanged, as the pin test shows.
  4. P1: `proxy/README.md` updated for the log format in the same commit
     (existing practice), and `resolveJsonModule` added to `tsconfig.json` to
     import the fixture.
  5. P1: sets are published in plan order; order itself is not a rejection
     rule, the topic–type pairing is.
  6. P1: no build-log entry at the time (to keep P1 one commit); this entry
     covers it.
  7. P1: single praise words ("Great", "Correct") count as a bad opening only
     when punctuation follows, so "Great Britain aside…" or "Correct article
     use…" pass; every rejection is a paid retry.
  8. P2: **timeout 90 s, not the 60 s in the brief.** The one live
     measurement was 27.6 s for ~1,500 output tokens (~54 tokens/s); a full
     3,072-token response at that pace is ~57 s, so 60 s could cut off (and
     waste) a billed response that is still arriving. Nobody waits on a cron,
     and a cron may run 15 minutes. One constant (`GENERATION_TIMEOUT_MS`).
  9. P2: **at most one Anthropic call per run**, not one per missing date.
     This bounds each run's cost and its CPU (Workers Free: 10 ms per
     invocation) to one set. After a first deploy, the four dates fill in over
     four hours.
  10. P2: the kill switch **fails closed**: only the exact string `"true"`
      enables generation, so a typo or an empty value stops it rather than
      running it. A disabled run writes one `shared_set_cron` line (no KV, no
      Anthropic), so the switch can be seen working in the logs.
  11. P2: a **lease** (2 minutes) in the attempt record, beyond the brief's
      read-before-write, so a run that starts while another is waiting on
      Anthropic skips the date instead of paying for a second set. KV has no
      compare-and-swap, so two runs that both read the date as free within
      the same few milliseconds could still both generate. With an hourly
      schedule this needs Cloudflare to start two runs at the same instant.
  12. P2: the `scheduled` handler logs an unexpected error by category and
      rethrows, so the dashboard marks the run as failed.
- **[Process]** While testing the new deploy guard, `npm run deploy` was run
  once by mistake. The guard stopped it (placeholder present, exit 1) before
  `wrangler deploy` ran, so nothing was uploaded. From then on the guard was
  tested only by running `node scripts/check-placeholders.mjs` directly. A
  dry run (`wrangler deploy --dry-run`, local bundling only) confirmed the
  config parses: bindings `QUOTA_KV`, `DAILY_SETS_KV` (placeholder), three vars.
- **[Validation]** P2 tests (21): a missing date generated once and a second
  run with no request; an idle run with zero fetches and zero KV writes;
  nearest date first, one call per run; three rejected attempts then stop, no
  set written, reason in each line; a retry after a rejection publishes; two
  overlapping runs make one request and one set write; a set that appears
  mid-call is never overwritten (`already_published`); a timeout gives
  `failure: "timeout"` on both lines and counts the attempt; the 90 s signal
  exists only on this path; an HTTP error and a truncated answer are logged
  with their category and stop reason; the avoid list covers exactly 7 days
  back; the TTLs; four kill-switch values that touch nothing; no path touches
  `QUOTA_KV`; no content in any log line, and a fixed key set; the Worker's
  `scheduled` export. Mutations that turn tests red: no lease, no re-read
  before the write, a switch that only checks for "false", no attempt cap, no
  presence check, no timeout signal, no one-call-per-run limit, no set TTL.
  In P1, mutations that turn tests red: one legacy prompt word, one schema
  field, dropping the `İ` fix, `usageKind` without the new operation, no fold
  check, a plan algorithm change.
- **[Open]** Not measured until D1: CPU time per run against the Free plan's
  10 ms, and real `shared_set_generation` outcomes. What a bare
  `npx wrangler deploy` does with the placeholder id is expected to be a
  rejection by the Cloudflare API (an invalid namespace id), but that was not
  tried; `npm run deploy` stops before it.

## 2026-09-26 (1.1.0 shared Daily Test — P3 read route, proxy, not deployed)

Batch P3 (`2b85b7b`) of `docs/1.1.0-shared-daily-test.md` §11, on `1.1.0`.
Proxy only; `lib/` untouched; **not deployed**. Proxy tests 174 → 213, `tsc`
clean, `wrangler deploy --dry-run` bundles (45.37 KiB).

- **[Engineering]** `GET /v1/shared-daily-test/{date}` in
  `proxy/src/shared_read.ts`, routed in `index.ts` before the POST-only check.
  Checks, in order, before any cache or KV read: app token (401), date format
  (400), window `[UTC today − 1, UTC today + 2]` (404), kill switch
  `SHARED_DAILY_TEST_ENABLED` exactly `"true"` (404, the same fail-closed rule
  as the cron, and it also hides a set that is already cached). Then the Cache
  API under a synthetic key without the token
  (`https://shared-daily-test.cache.grammarlens/set/{date}`, `public,
  max-age=3600`, written through `ctx.waitUntil`), then
  `DAILY_SETS_KV.get(…, {cacheTtl: 3600})`. A found set answers 200
  `{date, promptVersion, questions}` with `Cache-Control: private, max-age=0`.
  A miss answers 404 `{"error":"not_found","message":"No shared Daily Test for
  this date."}`, is not cached, and never generates.
- **[Engineering]** `setKey` and `PublishedSet` moved from
  `shared_generation.ts` to `shared_daily_test.ts` (re-exported), so the read
  side's import graph (`shared_read` → `auth`, `types`, `shared_daily_test` →
  `topics`) contains neither `anthropic.ts` nor `quota.ts`. A test walks that
  graph from the sources (`?raw` imports). New error code `not_found`.
  `logUnhandledError` accepts `read_shared_daily_test` (kind `daily_test`) for
  an unexpected error on the route.
- **[Deviations from the P3 brief]**
  1. A malformed date answers **400 `invalid_request`**, not 404. It is a bad
     request, not a missing set; the app treats any non-200 the same way
     (fallback), so nothing depends on the difference.
  2. The response carries `{date, promptVersion, questions}`, not the stored
     record: `generatedAt` and `attempt` stay server-side.
  3. A stored value that does not parse, or whose `date` differs from the key,
     is treated as missing (404, not cached).
  4. The D1 commit (the `DAILY_SETS_KV` id) was **not on `origin`** when P3
     started: `1.1.0` still has the `REPLACE_WITH_DAILY_SETS_KV_ID`
     placeholder, and no branch has a newer commit. P3 does not touch
     `wrangler.jsonc`, so that commit will merge cleanly once it is pushed.
- **[Validation]** 39 new tests in `test/shared_read.test.ts`. Every test
  asserts, in `afterEach`, zero outbound requests and an empty `QUOTA_KV`.
  Hit for −1/0/+1/+2 with the headers and body; the storage-only fields not
  sent; the second read from the Cache API with no KV read; a cached set still
  served after its KV key is deleted; the cache key (synthetic, no token), its
  `max-age=3600` and KV's `cacheTtl: 3600`; miss → 404 and not cached (found
  once published); an unusable value → 404; −2/+3/−30/+400 → 404, and a
  malformed date → 400, and a missing, wrong or empty token → 401, each with
  **no KV or cache call at all**; a bad token beats a bad date; four
  kill-switch values → 404 with no KV or cache call, even with the set cached;
  POST to the path → 404; path variants; the import graph. The existing POST
  tests and the byte-pinned legacy request pass unchanged. Mutations that turn
  tests red: no token check, the token or the window checked after the
  cache/KV read, no window check, no switch, a switch that only checks for
  "false", the request URL as the cache key, no cache write, no `cacheTtl`, a
  public client header, a cached miss, `quota.ts` imported, the route
  answering POST.

## 2026-09-26 (1.1.0 shared Daily Test — first deploy)

First deploy of the shared Daily Test proxy side (P1–P3 plus the
`DAILY_SETS_KV` id, `910f6e7`), from `1.1.0`. Docs only in this commit; no
code, config or test changed. No client reads the new route yet.

- **[Deviation from the plan]** D1 and D2 of `docs/1.1.0-shared-daily-test.md`
  §11 were **combined into one deploy**. Reason: no client uses the read route
  yet, so watching the cron alone before the read route went live had no
  benefit.
- **[Deploy]** 2026-09-26, from `1.1.0`, with `npm run deploy`. New version
  `5089ae26-4b08-4ae2-a11e-bb6ac9693fc5`; rollback target
  `39f39064-0374-42ec-9257-282016c191ba`. Bindings: `QUOTA_KV`,
  `DAILY_SETS_KV` (`fa8b5ef8463540afb1d125ba644da824`).
  `SHARED_DAILY_TEST_ENABLED` `"true"`; limits 15/300 unchanged; cron
  `7 * * * *`.
- **[First cron run]** 15:07 UTC: `set:2026-09-26` published on attempt 1.
  `stop_reason` `end_turn`; 1,380 input + 1,620 output tokens (≈ $0.028);
  wall time 35.4 s; **CPU time 8 ms**, 80% of the Free plan's 10 ms limit.
  Being watched.
- **[Live read tests]** (`curl`) Today: 200, `Cache-Control: private,
  max-age=0`, no `generatedAt` or `attempt` in the body. Today + 3: 404
  `not_found`. Bad token: 401. Malformed date (`2026-13-01`): 400
  `invalid_request`.
- **[Content — owner review of `set:2026-09-26`]** The validator checks
  structure, not grammatical correctness. Issues found:
  1. `modalPastForms` question: the answer ("should have come") is right, but
     the hint and explanation teach a rule that does not exist ("should"
     becomes "should have" in reported speech).
  2. `modalVerbs` question: two defensible answers ("must" and "should"). The
     exact on-device check marks "should" wrong.
  3. Minor: in a `tenseSelection` question, "I already had taken", listed as
     a wrong answer, is an acceptable form.

  These most likely also occurred in legacy sets, which use the same prompt;
  the shared set makes them visible and fixable in one place. **No decision
  yet**: more sets are reviewed first. Candidates: a prompt improvement (no
  cost); `acceptedAnswers` (schema and client change); a daily verification
  call (~1–2 cents/day, independent of the number of users).
- **[Product — launch screen, 1.1.0 side work]** Owner decision, 2026-09-26:
  logo + "GrammarLens" wordmark. Animation: the logo settles with a slight
  scale-up and the wordmark fades in; at most ~1.2 s, overlapping launch work;
  cold start only; the iOS static launch screen is identical to the
  animation's first frame; static when Reduce Motion is on. Idea for a later
  version: the wordmark coming into focus through a lens transition.
  Implemented after the `main` merge.
- **[Open]**
  - The 1.0.0 app's live legacy route is not verified on a device yet (owner,
    2026-09-27).
  - No read test for tomorrow's date yet.
  - CPU time of the following cron runs not yet watched.
  - The `1.1.0` → `main` merge of the proxy commits (deploy rule, §11) is not
    done.

## 2026-09-26 (1.1.0 design side tracks defined)

- **[Product] 1.1.0 design side tracks defined.** Docs only, on branch
  `1.1.0-design`; no code, config or test changed, and nothing is
  implemented. The owner's decisions for the 1.1.0 side work are written into
  [`1.1.0-design-side-tracks.md`](1.1.0-design-side-tracks.md): the launch
  screen (recorded earlier today, repeated there), four monthly themes that
  rotate every month (Green Slope, Ember Peak, Glacier Peak, Red Canyon;
  visual and identity only, the theme id stored with each month), a
  serpentine trail with medal camps, a one-time month transition card, a
  "Mountain of Learning" title on Home, 4 new avatars appended as
  `avatar_13`–`avatar_16`, and `theme_id` plus a transition-card event for
  analytics. The work is split into Batches 0–8 after the `main` merge;
  Batch 0 is a read-only check, and every claim about today's code in that
  file is marked "to be verified in Batch 0".
- **Rejected, with the reason:**
  - Seasonal themes: themes rotate by month, and a season does not follow a
    fixed month order (nor both hemispheres); Glacier Peak therefore carries no
    winter cues.
  - Idle sway animation for the avatar: battery use, distraction, and the
    risk of breaking `pumpAndSettle` in tests.
  - Spiral trail: steps that fall on the far side of the mountain are hidden
    or overlap, which makes progress hard to read; the trail is a serpentine
    with 4–5 legs.
  - Premium avatars: deferred together with earned avatars; earned avatars are
    reconsidered after the themes' effect on return visits is measured.
- **[Open → resolved 2026-09-27]** Medal rule v1 is score-based (ceil
  25/50/75 % of `daysInMonth × 10` points), while the transition card's
  "Climb [X] days" line and the medal camps assumed a threshold in days.
  - *Sub-note, owner decisions 2026-09-27 (docs only, on `1.1.0-design`):*
    medal camps are dropped; a thin score bar with Bronze/Silver/Gold marks
    (computed from the code's thresholds) sits under the trail, which keeps
    showing days. Case (b) of the transition card reads "Answer all [Q]
    questions on [N] days to earn your first [Theme] medal. Correct answers
    get you there sooner.", with [N] = ceil(Bronze threshold ÷ [Q]) and a
    fallback line when [N] exceeds the days left. The Gold line becomes "Can
    you win Gold again?" (the summit is a day, Gold is a score). The default
    theme keeps its 1.0 name, Green Slope (draft id `green_slope`), instead of
    the "Greenway Peak" name first written here, to avoid a possible
    migration. Batch 0 gains two checks: how a blank answer comes about, and
    where the daily question count comes from. The rule itself is still to be
    confirmed against the code in Batch 0.

## 2026-09-27 (1.1.0 design side tracks — Batch 0 decisions)

- **[Product] Owner decisions on the Batch 0 report** (1.1.0 design side
  tracks). Docs only, on branch `1.1.0-design`; no code, config or test
  changed. Written into
  [`1.1.0-design-side-tracks.md`](1.1.0-design-side-tracks.md), "Decisions
  after Batch 0", each with its reason and the report's conflict number
  ([`1.1.0-design-batch0-report.md`](1.1.0-design-batch0-report.md)).
  - **The dark mode decision CHANGED.** It was "the scene is the same in light
    and dark mode" (a cost decision). Now every theme has a light and a dark
    palette; Green Slope's existing dark palette is kept and is the model;
    only external WebP layers stay the same in both modes, and the B-polish
    exception is narrowed to them. Reason: the report showed the dark palette
    mechanism already exists in the code (C2).
  - Theme stored in a new `climb_month_themes` table (schema v22 → v23), no
    backfill; a month without a row is Green Slope (C1). Rotation by global
    calendar, the same theme for everyone in a month; anchor month open.
  - Trail: already a serpentine (C3); Batch 3 makes step spacing even (C4;
    1.0 is still in review, so no user sees steps move) and joins the trail's
    end with the summit (C5). The four stop markers stay shared, palette-
    colored and inside the 4–6-object budget (C12).
  - Home: no separate title row; the header becomes "Mountain of Learning ·
    [month]" (C6, C7).
  - [Q] from one source: the medal maximum's `× 10` becomes
    `questionCount × 2` (same value) and Home's "5-question" copy follows it;
    one separate small commit (C8).
  - Month transition card: also checked on return from the background, once
    per month; it waits for the launch-time month finalization before
    reading last month's medal (C13, C14).
  - Launch: `runApp` runs immediately with the animation while Firebase and
    RevenueCat initialize; Home opens when both are done. The static screen
    and the animation follow the system appearance, Home the app's theme,
    with a fade between them (C9, C10).
  - Batch 0 checklist gains one open item: iOS's minimum supported version
    and the smallest supported screen.

## 2026-09-27 (1.1.0 design side tracks — Batch 1: launch screen)

On branch `1.1.0-design`; not merged, not pushed. Commits `301bb91` (splash
and `LaunchGate`), `b14752a` (`runApp` first), `de11c7e` (iOS static launch
screen), plus this docs commit. **Pending the owner's device check**; the
final duration is decided after it.

- **[Stop check before any code]** What in `main.dart` ran before `runApp`
  and depended on Firebase or RevenueCat:
  1. `Firebase.initializeApp`, then the Crashlytics hooks
     (`FlutterError.onError`, `PlatformDispatcher.onError`). Moved after
     `runApp`, errors raised while the splash draws would have gone only to
     the console.
  2. `SubscriptionService().initialize()` (`Purchases.configure`, anonymous;
     no RevenueCat log-in exists). Every other `SubscriptionService` method
     returns its safe default until `_configured` is set, so a Premium user
     checked before it would have looked free.
  3. Not in `main.dart`, but started by the app as soon as it is built:
     `GrammarLensApp.initState` finalizes medal months and reports
     `medal_month_finalized` through `FirebaseAnalytics.instance`, and sets
     the `text_size` user property. Before `Firebase.initializeApp` those calls
     throw inside `AnalyticsService`'s `try`, so the event would be **dropped
     silently**, and because finalization is idempotent it would never be sent
     again.

  **A safe order exists, so the work went ahead:** early error handlers are
  installed first thing in `main()` and keep every error until Firebase is
  ready, then hand them to Crashlytics in order (or restore Flutter's
  defaults if Firebase fails, as before); `runApp` shows `LaunchGate`, which
  starts Firebase and RevenueCat in parallel (neither depends on the other)
  and builds `GrammarLensApp` **only after both have finished**. Nothing in the
  app can therefore reach an unconfigured SDK, and the pre-init error window
  is smaller than before (it used to include orientation locking and
  Firebase's own start without any handler).
- **[Design]** Logo (`BrandMark`) centered 32 pt above the screen's center,
  "GrammarLens" wordmark 16 pt under the logo's box (34 pt, w700, fixed
  size). The logo scales 0.92 → 1.0 over 0–600 ms (`easeOutCubic`); the
  wordmark fades in over 300–800 ms (`easeOut`); the finished frame holds
  until 1000 ms; the splash then fades out over the app in 200 ms, so Home is
  fully shown at 1.2 s if launch work is shorter. *Why:* 600 ms is long
  enough for an 8 % scale change to read as settling rather than a jump; the
  wordmark starts once the logo is mostly in place; the 200 ms hold lets the
  full wordmark be read before it leaves. If launch work is longer, the last
  frame holds and the fade starts when it finishes. Follows the system
  appearance (colors from `buildAppTheme(platformBrightness)`, background
  `surfaceContainerLow`), not the in-app theme; the fade covers the change
  to the app's theme. Cold start only: the gate lives at the root and is not
  rebuilt on resume. **Reduce Motion:** no animation; the logo stays at 0.92
  (so there is no jump from the static screen), the wordmark is shown at
  once, and the app replaces the splash on the next frame after launch work.
- **[Measured] Launch work (Firebase + RevenueCat, in parallel):**
  - Debug, iPhone 17 Pro simulator (iOS 26.5), 7 cold starts: 245 ms (first,
    with the debugger attached), then 182, 126, 121, 121, 120, 162 ms.
  - Profile, iPhone (iOS 27.0, over Wi-Fi), 4 cold starts: 13, 12, 13,
    11 ms. (Two more attempts did not start: the phone was locked.)
  - Both finish within 1 ms of each other in every run.

  Launch work is far shorter than the intro, so **the splash adds wait
  time**: Home is fully shown about 1.19 s after the first frame in profile
  (1.02–1.08 s in debug), where before it followed launch work directly.
  **Proposed shortest readable variant, ~0.8 s:** logo 0–350 ms, wordmark
  150–500 ms, hold to 650 ms, 150 ms fade (added wait ~0.79 s). Not applied;
  decided after the device check.
- **[iOS static launch screen]** `LaunchImage` (a 1 × 1 transparent
  placeholder) is replaced by the logo rendered from the app's own
  `LaunchLogo` widget at 0.92: @1x/@2x/@3x (100/200/300 px), light and dark
  appearance variants, generated by `scripts/generate_launch_image.sh`. The
  storyboard centers the 100 × 100 pt image with a centerY constant of
  −32 pt. **Measurements:** logo box 100 × 100 pt, center (W/2, H/2 − 32); the
  drawing at 0.92 fills 92 × 92 pt of it; its inked area runs from −32.7 to
  +39.6 pt around that center. iPhone 17 Pro (402 × 874 pt): box (151, 355) to
  (251, 455), inked area x 168.3–240.6, y 372.3–444.6 pt. 375 × 667: box
  (137.5, 251.5) to (237.5, 351.5). 320 × 568: box (110, 202) to (210, 302).
  Wordmark top at H/2 + 34 pt. On the simulator, burst screenshots of a cold
  start in both appearances show the logo's pixels at exactly the computed
  place (x 505–720, y 1117–1332 px at @3x) on the first frames, then growing.
  `LaunchBackground` is unchanged. **iOS files changed:**
  `ios/Runner/Base.lproj/LaunchScreen.storyboard`;
  `ios/Runner/Assets.xcassets/LaunchImage.imageset/` `Contents.json`,
  `LaunchImage.png`, `LaunchImage@2x.png`, `LaunchImage@3x.png` (replaced),
  `LaunchImageDark.png`, `LaunchImageDark@2x.png`, `LaunchImageDark@3x.png`
  (new), `README.md` (Flutter's template note, removed).
- **[Tests]** 901 passed (883 before): `launch_gate_test.dart` 11 (finite
  animation with `pumpAndSettle`, first frame = static screen, Reduce Motion,
  launch work shorter and longer than the intro, failed launch work, no
  replay on resume, both appearances); `early_error_reporting_test.dart` 3;
  `launch_image_test.dart` 4 (catalog variants, storyboard geometry, images
  re-rendered and compared).
- **[Note]** The profile build used for measuring was installed on the
  owner's iPhone with `config/prod.json`; it stays there until the next
  install.
- **[Open — device check]** No jump from the static screen to the
  animation on a cold start; light and dark system appearance; Reduce
  Motion; no splash on return from the background; the fade into an in-app
  theme that differs from the system; the first-launch Welcome screen,
  whose own entrance starts under the splash.

## 2026-09-27 (1.1.0 design side tracks — Batch 1 follow-up: size, Welcome timing, decisions)

On branch `1.1.0-design`; not pushed. `1.1.0` was merged into the branch
first (a merge, not a rebase): "Already up to date", since `1.1.0`'s tip
`b08a7ca` was already contained. Commits `5ed21d4` (size), `79f161e`
(Welcome timing), plus this docs commit.

- **[Product] The launch animation stays at 1.2 s.** An owner decision,
  made after seeing it on a device. Cost: launch work takes 11–13 ms on the
  phone (profile), so every cold start gets about 1.2 s longer. Ready
  alternative if "the launch is slow" feedback comes: logo 0–350 ms,
  wordmark 150–500 ms, last frame held to 650 ms, 150 ms fade (about 0.8 s).
- **[Product] The launch screen was enlarged, after Ahmet's feedback on the
  device.** Asked: 40 %. **Applied: 25 %**, because at 1.4 the wordmark
  is 303.4 pt wide and leaves only 8.3 pt per side on a 320 pt screen; 1.25
  is the largest scale that keeps the required 24 pt (270.9 pt wide, 24.5 pt
  per side). Logo box 100 → 125 pt, gap 16 → 20 pt, wordmark 34 → 42.5 pt
  (58 pt tall); durations and curves unchanged. The logo's center moved from
  32 to 39 pt above the screen's center, so logo, gap and wordmark (203 pt)
  are centered. Launch images regenerated (125/250/375 px, light and dark),
  storyboard size and offset updated. Finished frame, in pt:

  | Screen | Logo box | Wordmark |
  |---|---|---|
  | 402 × 874 | x 138.5–263.5, y 335.5–460.5 | x 65.5–336.5, y 480.5–538.5 |
  | 375 × 667 | x 125–250, y 232–357 | x 52.0–323.0, y 377–435 |
  | 320 × 568 | x 97.5–222.5, y 182.5–307.5 | x 24.5–295.5, y 327.5–385.5 |

  On the first frame (and the static screen) the logo is drawn at 0.92
  (115 pt) inside the same box, and the wordmark is not shown.
- **[Fix] Welcome waits for the splash.** On a first install Welcome was
  built under the splash and part of its entrance played unseen. `LaunchGate`
  now tells the app whether the splash still covers it
  (`LaunchSplashScope`); Welcome draws every motion at its first frame and
  starts it once the fade has finished. Nothing is held without a gate or
  after it, so no other screen changes.
- **[Open — for the owner] Splash → Welcome handoff.** The splash's last
  frame and Welcome's mark differ: Welcome's mark at rest is 177 pt (402 ×
  874) or 146 pt (375 × 667, 320 × 568) against the splash's 125 pt, and its
  center is 98–102 pt higher (402 × 874: y 297 vs 398; 375 × 667: 197 vs 295;
  320 × 568: 143 vs 245). The background also changes (cream to Welcome's
  orange in light mode). There is no visible slide, because Welcome's mark
  starts invisible and fades in over 900 ms, but the logo disappears in one
  place and reappears larger and higher. Only on a first install. Not
  changed here (Welcome's design is the owner's). Options: (1) keep it —
  Welcome's entrance is its own moment and is seen once; (2) a handoff: the
  splash's logo glides to Welcome's mark (size and place) during its fade,
  and Welcome shows its mark already in place instead of fading it in;
  (3) Welcome's mark keeps its entrance but starts from the splash logo's
  size and place. Recommended: (1) for 1.1.0, (2) if the device check finds
  the change distracting.
- **[Product] Rotation anchor:** October 2026 = Green Slope, then Ember Peak
  (November), Glacier Peak (December), Red Canyon (January). It follows the
  global calendar and is a constant in the code, not tied to the release
  date.
- **[Answered] iOS minimum version: 15.0** (`IPHONEOS_DEPLOYMENT_TARGET`),
  so 320 pt wide devices are supported. Vertical additions to Home must be
  checked on that screen (320 × 568).
- **[Tests]** 906 passed (901 before): `launch_splash_layout_test.dart` 3
  (the layout at 402, 375 and 320 pt with the bundled font: block centered,
  24 pt margins); `welcome_after_splash_test.dart` 2 (Welcome held under the
  splash and started after the fade; unchanged without a splash).

## 2026-09-27 (1.1.0 design side tracks — Batch 2: theme data model)

On branch `1.1.0-design`; not pushed. `1.1.0` merged first (a merge, not a
rebase): "Already up to date". Commits `41a807c` (table), `7af4ee5`
(registry and rotation), `21cdf8e` ([Q] from one constant), plus this docs
commit. **No visible change.**

- **[Schema] v22 → v23: `climb_month_themes`** (`month` TEXT primary key,
  `YYYY-MM`; `theme_id` TEXT; `assigned_at` TEXT). An idempotent
  `CREATE TABLE IF NOT EXISTS` step, like v20 and v22; no backfill.
  `StorageService.resolveClimbMonthTheme(year, month)`:
  - a month with a row reads its row;
  - a past month without a row is `green_slope` (all 1.0 ever showed);
  - the current month without a row gets one, written once (`INSERT OR
    IGNORE`) and never changed;
  - a future month is not written.

  "Current" is the Monthly Climb's own calendar (`clockForTesting`,
  `_monthKey`), the one medal progress and finalization already use; no new
  date logic. The only writer today is `completeDailyTest`, in its own
  transaction (Home was out of scope).
- **[Data] Themes are data** (`lib/models/climb_theme.dart`): id, name,
  tagline, light and dark palette, layer image slots, summit, emblem. Green
  Slope is complete; its palettes are `ClimbPalette.of`'s values moved out of
  `lib/theme.dart` unchanged (a test pins every value; the scene rendered
  byte-identical before and after the move, light and dark, 28 and 31
  days). Ember Peak, Glacier Peak and Red Canyon have their names and
  taglines and are marked **not ready**. The scene's only change is where
  its palette comes from.
- **[Rotation]** Global calendar, anchor constant in code: October 2026 =
  Green Slope, November Ember Peak, December Glacier Peak, January 2027 Red
  Canyon, then repeating; earlier months are Green Slope.
- **[Rule] What is recorded for a month is what the month is shown with.**
  If the calendar's theme for a new month is not ready, the month is
  recorded as `green_slope`, because that is what the user sees. *Why:* the
  record exists to measure themes; a record naming a theme nobody saw would
  make every later analysis wrong, and it cannot be corrected afterwards
  because a month's row never changes. If Batch 4 misses 1.1.0, the data
  stays truthful. **Consequence for measurement:** a month whose scheduled
  theme was not ready never appears as that theme in the data, it appears
  as Green Slope. Its scheduled theme can still be recomputed from the
  month key (the calendar is fixed), which is how "Green Slope by schedule"
  and "Green Slope by fallback" can be told apart if ever needed. A theme
  that becomes ready in the middle of a month shows from the next month;
  the running month keeps its row.
- **[Follow-up, before any theme is marked ready]** Home's climb load must
  resolve the month's theme (which records it) and the scene must draw the
  resolved theme, in the same release. Otherwise a month that is viewed but
  never completed has no row and reads as Green Slope afterwards.
- **[Q] from one constant: `DailyTestSet.questionCount` (5).** It sits on
  the model because the medal rules are imported by storage, which the
  Daily Test service imports. Readers: generation; the medal maximum, now
  `days × questionCount × pointsPerCorrect` (still 10 a day, so rule v1 and
  every threshold are unchanged, which a test checks for 28/29/30/31-day
  months); and Home's Today card copy. The bundled Day-0 set is checked
  against it by a test; the proxy's `SHARED_SET_QUESTION_COUNT` stays a
  separate copy. **Home change:** `lib/screens/home_screen.dart`, `_TodayCard`
  (lines 861–862), the "5-question" description now interpolates the
  constant; nothing else in Home changed.
- **[Tests]** 929 passed (906 before): `storage_service_climb_month_theme_test`
  10 (migration from a v22 database with climb, medal, badge, flag and
  profile rows; table shape; replayed migration; read and write rules;
  completion writes the row); `climb_theme_test` 10 (registry, palettes,
  rotation and wrap, pre-anchor, not-ready fallback, a stored month
  unchanged after a theme becomes ready); 3 for [Q]. Two older checks of the
  schema version moved from 22 to 23.
- **[Device check]** Home looks the same in light and dark mode.

## 2026-09-27 (1.1.0 shared Daily Test quality — owner decisions, P4)

Decisions only in this entry; no code changed. The P4 batch 0 report
(`docs/1.1.0-shared-daily-test-quality.md`) is approved; §12 there records
each answer with its date.

- **[Facts verified 2026-09-27]**
  - The 1.0.0 legacy route was verified on a device: one
    `generate_daily_test` call with 1,173 input tokens, the same as before
    1.1.0 (build log 2026-09-24), so the legacy request is unchanged in
    production as well as in the byte-for-byte test.
  - `1.1.0` was merged into `main` (`f011885`), as the deploy rule requires.
  - The shared sets for 26–29 September were published on attempt 1.
  - The highest cron CPU time so far is 8.73 ms, on the first generation, of
    the Free plan's 10 ms.
- **[Product] Why a quality step at all.** The owner's review of the 26 and
  27 September sets found 4 of 10 questions defective: `error_correction`
  sentences that were already acceptable, questions with two defensible
  answers under exact-match grading, and hints or explanations stating rules
  that do not exist. `validateSharedSet` checks structure, not grammar. One
  shared set reaches every user, so a defect is everyone's.
- **[Decisions]** Prompt v2 as a separate system prompt (rules 1–5; final
  wording after the local measurement E), with the legacy prompt and request
  unchanged byte for byte. A new automatic rule: an `error_correction` answer
  may change only one contiguous part of the sentence, at most 4 words.
  Full-sentence answers stay (the wrong-answer share is measured after C1).
  No per-topic "safe ground" list for now. The checker decision table is
  approved as written: at most 2 alternatives become `acceptedAnswers`; an
  original that is not wrong, a wrong key, a false rule, an acceptable
  "wrong" answer and an explanation that excludes an alternative always
  reject. Checker model: different from the generator and at least as strong
  (default candidate `claude-sonnet-5` with thinking, compared with
  `claude-sonnet-4-6` with thinking). At most 3 generations + 3 checks per
  date. Fail-closed, with no switch that skips the check; the bundled fallback
  pool covers long outages. Rejected sets kept as `review:*` in KV for 14 days
  in the first weeks, to measure checker false alarms. The v1 sets are exported
  and then deleted (`set:`/`attempts:` from that day on) at D3. The check is
  counted as `daily_test` cost. E runs before D3, and never without the
  owner's approval of the run. If CPU exceeds 10 ms: trimming first, Workers
  Paid ($5/month, a cost increase) only if that is not enough, decided on the
  D3 measurement.
- **[Additions, owner]** Reason for each:
  - **A. Over-generate and select** (2 candidates per topic, the 5 clean ones
    that fit the plan are published), or regenerate only the failing question.
    Reason: with the whole set rejected for one bad question, a 40% defect rate
    publishes a date only ~22% of the time within 3 attempts. Choosing among
    candidates, or repairing one slot, makes that far less sensitive to the
    defect rate.
  - **B. `claude-sonnet-5` as a generator candidate** for the shared set only
    (the legacy route keeps its model). Reason: a stronger model at a lower
    list price; costs are compared on measured tokens because its tokenizer
    produces more tokens for the same text.
  - **C. Message Batches API** evaluated for the cron (50% discount).
  - **D. Roadmap note** after 1.1.0: practice generation model migration to
    `claude-sonnet-5`, quality and schema compliance first.
- **[Process]** The batch order stays P4 → … → D3 → `main` merge, all before
  C1, and is updated for the additions in the report's §13.

## 2026-09-27 (1.1.0 shared Daily Test quality — P4 prompt v2 and one-span rule, proxy, not deployed)

Batch P4 (`9ce63c1`) of `docs/1.1.0-shared-daily-test-quality.md` §13.5, on
`1.1.0`. Proxy only; `lib/` untouched; **not deployed**, and Anthropic was not
called. Proxy tests 213 → 240, `tsc` clean, `wrangler deploy --dry-run`
bundles (50.63 KiB).

- **[Why this batch first]** Of the updated plan, P4 is the one batch the
  additions A–C do not change: every generation variant in E (either model,
  either strategy) uses the v2 text and the one-span rule, and E needs both
  prompt versions buildable. P5 (model and candidates per slot) and P6
  (checker) depend on A and B.
- **[Engineering]** `SHARED_DAILY_TEST_SYSTEM_PROMPT_V2` in `anthropic.ts`,
  used only by `generate_shared_daily_test` when the request asks for
  `promptVersion: 2`. Self-contained (the legacy prompt refers to a practice
  prompt the model never sees and never defines "hint"), with the five
  correctness rules; the answer-key, predicted-wrong-answer and explanation
  paragraphs are carried over. Model, schema and `max_tokens` are unchanged.
  Version 2's user prompt adds one clause (keep the slot's topic and type, move
  the situation). `SharedPromptVersion` = 1 | 2 is a request option;
  **`SHARED_PROMPT_VERSION`, what the cron sends and stores, stays 1** until
  the two-phase cron ships (P7), so the final wording can still change after E
  with no deploy in between.
- **[Engineering]** `validateSharedSet` rule `error_correction_multi_edit`,
  via `isSingleShortEdit`: after `normalizeAnswer`, a word-level common prefix
  and suffix (never overlapping) leave one differing span, which may hold at
  most `ERROR_CORRECTION_MAX_EDIT_WORDS` (4) words on each side. Linear in
  sentence length. It applies to every version, so it also takes effect on the
  current cron at the next deploy (none is planned before D3).
- **[Deviations from the report]**
  1. Rule 5 (hint) also allows the base form of the word to change, e.g.
     "(travel)". The report's wording ("never gives the answer; points to where
     to look") would have forbidden the hint form the bundled day-0 set uses.
  2. The user-prompt clause says "without breaking the correctness rules"
     instead of "under the rules above": the rules are in the system prompt, not
     above the clause.
  3. The cron keeps version 1 (the report's P4 row said "`SHARED_PROMPT_VERSION`
     → 2"); explained above.
  4. One existing test changed its data, not its assertion: `plan_mismatch`
     "a type the plan does not give that topic" switched a fill-in item to
     `error_correction` without changing its text, which the new rule now
     rejects first. The item is now a valid error-correction pair, so the test
     still isolates the type mismatch.
- **[Validation]** New tests: the rule accepts an inserted, replaced or removed
  word, 4 words each side, and normalized differences (case, spacing, curly
  quote, final full stop); it rejects 5 words either side, two fixes far apart
  and a rewritten sentence; `unchanged_error_correction` still wins for an
  unchanged sentence; fill-in items are exempt; 12 table cases for
  `isSingleShortEdit`, including repeated words. The owner's cases (c) and (d)
  are one-word edits, and a test records that the rule does **not** catch them
  (the checker's job). Request: version 1's fingerprint unchanged (`c1a5703`),
  version 2 pinned (`22121840`); v2 keeps v1's model, budget and schema; its
  system prompt is its own and carries the five rules; the user prompts differ
  only by the clause; the default is version 1, and a cron test checks that the
  hourly run sends the version 1 system prompt. The legacy byte pin
  (`test/index.test.ts`) passes unchanged. **Mutations that turn tests red:**
  the rule not applied; the limit 4 → 5; the rule on raw instead of normalized
  text; a suffix allowed to overlap the prefix (this one survived at first and
  got its own test case); only the removed side checked; v2 sending the legacy
  system prompt; the clause added for every version; one word of the legacy
  prompt; the cron switched to version 2; one word of the v2 prompt.

## 2026-09-27 (1.1.0 shared Daily Test quality — P5, P6 and E prepared, proxy, not deployed, E not run)

Batches P5 (`6017820`) and P6 (`087ee61`) of
`docs/1.1.0-shared-daily-test-quality.md` §13.5, and the preparation of the
local measurement E (`3619d8b`), on `1.1.0`. Proxy only; `lib/` untouched;
**not deployed**; **no Anthropic call** (E's dry run makes none, and E itself was
not run). Proxy tests 240 → 252 (P5) → 308 (P6) → 330 (E), `tsc` clean (now also
`tsc -p eval`), `wrangler deploy --dry-run` bundles (56.11 KiB).

- **[Owner decision, 2026-09-27]** P4 approved, its deviations 1–7 accepted.
  On the conflict in deviation 7: if E picks `claude-sonnet-5` as the generator,
  the checker candidate is `claude-opus-5-5` (E measures it as K3).
- **[Engineering — P5]** The shared generation request takes a model
  (`SharedGeneratorModel`: `claude-sonnet-4-6`, the default, or
  `claude-sonnet-5`, sent with `thinking: {type: "adaptive"}` and
  `THINKING_HEADROOM_TOKENS` (12,000) more `max_tokens`) and 1 or 2 candidates
  per plan slot (the request asks for 10 questions grouped by slot, with the
  budget for 10). Options are an object: `sharedDailyTestRequest(plan, avoid,
  {promptVersion, model, candidatesPerSlot})`. `validateSharedCandidates` judges
  an over-generated answer's shape as a whole (count, plan, two per slot,
  unique ids) and drops only candidates that break a content rule; a slot left
  empty rejects it with that slot's first reason. The legacy route keeps its own
  `MODEL` constant; the cron's request is unchanged (v1 fingerprint
  `c1a5703`). The measured variants are pinned: G3 `9391a5af`, G4 `f04badb8`,
  G5 `98f1bfc3`.
- **[Engineering — P6]** `src/shared_check.ts` and operation
  `check_shared_daily_test`: the §2.1 checker prompt, the §2.2 schema (enums
  for every verdict field), adaptive thinking for all three checker candidates,
  and a budget of 400 tokens per question + the thinking headroom. The proxy
  decides: `parseCheckOutput` (an unusable review is `unreadable`, a failed
  check rather than a rejection), `decideQuestion` (§2.3 rows 1–9 in order;
  noise among the alternatives is dropped, not rejected), `decideCheckedSet`
  (one per slot) and `selectCandidates` (two per slot: the passing candidate
  with the fewest alternatives, then the first). Up to 2 alternatives become
  `acceptedAnswers`, always present (possibly empty) on a published question.
  `CHECK_VERSION` 1, fingerprint `3c489122`. The check is `daily_test` cost
  (decision 11), and its log line carries no content (planted-secret test).
  `gradeAnswer` states the grading order C1 implements, against a new shared
  fixture, `proxy/test/fixtures/daily_test_grading.json` (written by hand: the
  `accepted` kind does not exist in Dart yet). Not wired to the cron (P7).
- **[Engineering — E, prepared]** `proxy/eval/` (Node, bundled with the esbuild
  wrangler already installs; the Worker never imports it): the §13.6 matrix
  (111 requests: 30 generations, 81 checks), stages A (5 synchronous
  generations) → B (25 batched) → C (3 synchronous checks) → D (78 batched),
  prices from the 2026-09-27 pricing page, a $4.00 cap on measured spend
  (a stage is trimmed, least important first, if spend so far + 1.25 × its
  estimate would pass it; token estimates are replaced by the synchronous
  stages' measurements), resume of a stopped run, a synchronous request the
  API refuses with a 4xx drops the rest of that variant or checker, and the
  results host is checked before the key is sent. The owner's sheet
  (`labels.csv`) is shuffled with a seeded generator under random keys; the
  mapping, raw outputs and state are under `private/`. `analyze` reports raw and
  published defect rates, checker recall and false rejects, publish rates (S1,
  S2 measured, S3 simulated), measured tokens and cost, wall time, and the JSON
  work per phase timed in Node. The day-0 set is exported to
  `eval/reference/day0.json` (through a throwaway Flutter test, not committed).
  `eval/out/`, `eval/input/` and `eval/.build/` are gitignored.
  `@types/node` added as a dev dependency, for `eval/tsconfig.json` only.
  Owner checklist: `proxy/eval/README.md`.
- **[Dry run]** `npm run eval -- dry-run`: 111 requests, **estimated $3.12**
  (all synchronous would be $5.84); reference sets R1/R2 not exported yet (their
  checks would be skipped); API key found in `proxy/.dev.vars` (not shown; not
  tested against the API).
- **[Offline rehearsal]** The full `run` → `labels.csv` → `analyze` path was
  run once against a stub of `fetch` loaded with `node --import` (fake key, fake
  responses, one expired batch result): no network call, and no change to the
  code under test. 30 generations, 3 synchronous and 67 batched checks, a
  155-row sheet with no source information in any cell, and a report from
  synthetic labels. The rehearsal's files were outside the repo, and a fake R1
  input it needed was deleted afterwards.
- **[Deviations]**
  1. `sharedDailyTestRequest`'s third parameter became an options object
     (P4's tests call it with `{ promptVersion }` now); the requests are
     unchanged, as the fingerprints show.
  2. P6 has no `review:*` records or log line yet: both belong to the cron
     wiring (P7).
  3. Reference sets R1/R2 are labelled in the sheet like every other row, not
     pre-filled as §13.6 said: pre-filling would reveal which rows are
     references, and the owner reviewed them anyway.
  4. E's checks of over-generated sets send only the candidates that passed the
     proxy's gate (up to 10).
  5. `@types/node` added (a dev dependency, used by `eval/tsconfig.json` only).
  6. One mutation survived and is equivalent: using the two-candidate gate
     with one candidate per slot accepts and rejects exactly what
     `validateSharedSet` does (a P5 test asserts that).
- **[Validation]** Mutations that turn tests red. **P5 (11):** the default model
  changed, thinking for every model or for none, no headroom, the builder
  ignoring the model, the count ignoring candidates, a bad candidate rejecting
  all, no per-slot limit, no duplicate-id check, an empty slot allowed, the
  legacy model constant changed. **P6 (21):** each §2.3 row removed or
  loosened, `uncertain` passing, no dedupe, the key kept as an alternative, no
  length limit, a review missing or an id repeated in the parse, selection
  ignoring the alternative count, two grading-order changes, `acceptedAnswers`
  sent to the checker, a checker without thinking, the check filed as practice
  cost, one word of the checker prompt. **E (13 of 14):** the budget drop
  order, margin or spent ignored, full price for batches, K2 on every
  variant, all calls synchronous, no formula guard in the CSV, doubled quotes,
  the source leaking into a row, a key collision kept, no shuffle, any label
  accepted, recall swapped. The legacy byte pin passes unchanged throughout.

## 2026-09-28 (1.1.0 shared Daily Test quality — E reduced to 3 dates, not run)

- **[Decision — owner]** E runs reduced (option B): the matrix is unchanged
  (G1–G5, R1–R3, the same checkers); the generation dates go from 6 to 3.
- **[Engineering]** `EVAL_DATES` is now 2026-10-10 (health), 2026-10-11 (study)
  and 2026-10-13 (technology): 3 themes, both splits, all 10 topic × type
  pairs, and `modalVerbs` / `modalPastForms` in error correction twice each
  (§13.6 has the table and the tie with 10/14/15). `EXTRA_DATES`
  (2026-10-12, 2026-10-14, 2026-10-15) also cover all 10 pairs on their own.
  `planRequests(dates)` takes the run's dates. `run --out DIR --add-dates
  [YYYY-MM-DD,…]` adds dates to a run that has written its sheet: the dates
  are kept in `state.json` with a round number, each round gets its own batches
  (`B2`, `D2`, …) so it never resumes an earlier round's, and only the new
  rows are written, to `labels-2.csv`, under keys not already in the mapping.
  A written sheet is never rewritten (before, running a finished run again
  would have replaced `labels.csv` and its labels). `analyze` reads every
  sheet. The $4.00 cap still covers the whole run folder.
- **[Dry run]** 69 requests (15 generations, 54 checks), **estimated $2.06**
  ($3.71 all synchronous). Adding the extra dates: +42 requests (15
  generations, 27 checks), +$1.06, all batched; 6 dates in all ≈ $3.1 as
  before. Sheet: at most 90 rows, about 1 h; the extra dates at most 75 more,
  in `labels-2.csv`.
- **[Offline rehearsal]** Against the same `fetch` stub (no network): a
  3-date run (75 rows, the R1/R2 inputs being absent), synthetic labels, a
  second `run` on the finished folder (no call, sheet untouched), then
  `--add-dates` (round 2: batches `B2`/`D2`, 70 new rows in `labels-2.csv`, no
  key shared with `labels.csv`, which stayed byte-identical), `analyze` over
  both sheets. `--add-dates` is refused without a finished run, for a date
  already in it, and with nothing left to add, before anything is written.
- **[Validation]** 337 tests (330 + 7). Mutations that turn tests red (17 of
  17): the default extra dates, their order, no already-in-run or repeat
  check, no calendar round trip or NaN check, the batch key for round 0 or
  off by one, generations or set checks ignoring the run's dates, another
  date chosen, the first sheet renamed, the dedupe ignoring the date or
  inverted, the sheet pattern loosened or taking `labels-1.csv`. A redundant
  format regex whose removal no test could see was deleted (the round trip
  already rejects anything but `YYYY-MM-DD`). The legacy byte pin passes
  unchanged; `src/` and `lib/` unchanged.

## 2026-09-28 (1.1.0 shared Daily Test quality — E run, owner decisions, not deployed)

- **[E — run]** Approved by the owner and run by the owner on the 3-date
  matrix (`run-2026-09-28T13-58-26-981Z`): 63 minutes, **$2.849 measured**
  over 60 billed calls (estimate $2.06; the difference is thinking output),
  no request left out for the $4.00 cap, 0 errored or expired batch requests.
  54 rows to label. Claude pre-labelled every row with a reason; the owner
  reviewed each pre-label and set the final labels, deciding 2 rows alone:
  32 ok, 7 minor, 15 defect.
- **[E — findings]** Defect rate by the owner's labels: G1 60% (n=5), G2 30%
  (10), G3 30% (10; the report's 22% of 9 misses one row, below), G5 14% (14,
  after K1), R1/R2 40%, R3 0%. Checkers: K1 `claude-sonnet-5` recall 44%, 4%
  clean rejected, 0 of 4 reference defects; K2 `claude-sonnet-4-6` 100%, 15%,
  91 s per call; K3 `claude-opus-5-5` 79%, 14%, ≈ $0.047 and 14 s per call
  (model mapping verified in the records). Checked: G5's synchronous
  generation took 100.4 s (above the 90 s timeout); all 3 K1 checks of G4
  stopped at `max_tokens` (16,000), which is why K1 reviewed no G4 set; the 8
  unusable checks are all `max_tokens` stops (K3 never exceeded 2,280 output
  tokens); the 9 unbilled calls are checks of sets that failed the gate, not
  errors. Found while labelling: `error_correction` questions without a
  sentence (§14.4 of the report), and one key (`267981e9`) that Numbers
  turned into `2,67981E+14`.
- **[Decisions — owner]** (1) Live: prompt v2 + `claude-sonnet-4-6` +
  checker `claude-opus-5-5` + S3, no over-generation. (2) **Decision 5
  revised:** a question whose only problems are `multiple_answers` or
  `wrong_answer_acceptable` is not rejected; the alternatives go into
  `acceptedAnswers` (max 2) and leave the wrong answers; `original_not_wrong`,
  `key_incorrect` and `wrong_rule` always reject. (3) E is not extended; the
  live sets, `review:*` records and a weekly owner look replace it.
  `docs/1.1.0-shared-daily-test-quality.md` §14.
- **[Docs]** Numbers exported the sheet with `;`: `proxy/eval/README.md` now
  says so and gives a one-line conversion (chosen over teaching `analyze` to
  detect `;`, since E is closed), and warns about keys read as numbers.
  Roadmap 1.1.0 status updated.
- **[A — impact, no code]** In E's raw outputs, 19 of 28 `error_correction`
  questions from `claude-sonnet-4-6` (G1 4/7, G2 5/7, G4 10/14; 6 of 9 sets)
  and 0 of 21 from `claude-sonnet-5` had no `context`; in none of the 19 was
  the sentence in any other field. The legacy route uses the same system
  prompt, schema and model as G1 and returns the response unchecked, so it
  can produce them; how often is not measurable from stored data (the two
  reviewed v1 sets had none). On 1.0.0 such a question renders without a
  sentence, cannot be answered, and does not crash (report §14.4, with
  file:line). A read-only KV scan command for the published sets was written
  and tested against a local KV; the owner runs it. Options for the legacy
  route compared (as now / regenerate in-request / error / drop with a floor
  of 3); recommended: drop, error below 3; the owner decides.
- **[B — engineering]** `error_correction_missing_sentence`: an
  `error_correction` question needs a `context` of at least 3 words with a
  letter; checked first among the content rules, in `checkQuestion`, so both
  `validateSharedSet` and `validateSharedCandidates` apply it to every prompt
  version. Prompt version 2's schema makes each question one of two shapes
  (`anyOf`, `type` as `const`), requiring `context` for `error_correction`
  (structured outputs has no `minLength`, so blanks are the validator's job).
  v1 and legacy schemas unchanged; v2, G3, G4, G5 fingerprints re-pinned (no
  v2 set was ever published). 346 tests. Mutations that turn tests red (13
  of 13): the rule removed, 1 word enough, no letter check, applied to every
  type, the wrong code, the rule moved after the wrong-answer checks, the
  `error_correction` shape without `context`, the fill shape requiring it,
  the v2 schema used for v1, v1's schema used for v2, `const` loosened to an
  `enum`, the legacy schema requiring `context` (the legacy byte pin fails),
  `minLength` added. Re-analysis of E with the rule: report §14.5.
- **[Plan]** Report §14.6 replaces §13.5: P7a (decision table, decision 2,
  checker `claude-opus-5-5`) → P7b (repair generation) → P7c (two-phase cron
  with S3: generate / check / repair runs, one Anthropic call per run, 3
  generations + 3 checks per date) → D3 → M → Dx → C1, plus an optional L
  (legacy response check) if the owner picks an option. Cost: ≈ $0.071 per
  normal day, ≈ $0.23 absolute worst per date. CPU risk sits in P7c (the
  cron's highest measured CPU is 8.73 ms).

## 2026-09-28 (1.1.0 shared Daily Test quality — generator D, legacy check L, not deployed)

- **[Decisions — owner]** Report §14 approved; deviations 1, 3, 4 accepted.
  (1) **Combination C → D:** the shared set generator becomes
  `claude-sonnet-5` (repairs too), because `claude-sonnet-4-6` left the
  sentence out of 19 of 28 `error_correction` questions and `claude-sonnet-5`
  of 0 of 21, at the same labelled defect rate (30% each); the checker stays
  `claude-opus-5-5`. (2) L3 for the legacy route, first: built, deployed by the
  owner (D-L), then `1.1.0` merged into `main`, before P7. (3) After P7a moves
  answers, at least 1 wrong answer must remain, else reject; the 2–3 rule
  becomes 1–3 only for such questions. Report §15.
- **[Timeout — assessment]** `claude-sonnet-5` generated at 97–98 output
  tokens/s; E's single sets used 4,052–4,878 tokens (≈ 41–50 s), so 90 s holds
  them with ≈ 1.8× margin but not the 15,072-token budget (≈ 155 s).
  Recommended for P7c: 150 s, lease 180 s (a cron may run 15 minutes;
  waiting on `fetch` is not CPU). Report §15.2.
- **[L — engineering]** `proxy/src/legacy_daily_test.ts`: the legacy route
  drops sentenceless `error_correction` questions from Anthropic's response
  with the shared gate's rule (now exported as `hasSentenceToCorrect`); fewer
  than 3 left after a drop → the existing `502 upstream_error`, which 1.0.0
  shows with "Try again". New count-only line `legacy_daily_test_filter`
  (`received_count`, `removed_count`, `served_count`, `outcome`), its own line
  because `anthropic_usage` is written before the response is parsed.
  Request, quota and cost unchanged. 358 tests (346 + 12). Mutations that
  turn tests red (14 of 14): the filter disabled, dropped questions served,
  the floor at 2, the floor applied when nothing was removed, a rejected set
  served, another error code, `fill_in_blank` dropped too, a weaker rule of
  its own, the served count on a rejection, content in the log line, the log
  line missing, a copied object when nothing changed, the order reversed, the
  removed count wrong. One further mutation (a request built with
  `count + 0`) was equivalent and is not counted. The legacy byte pin passes
  unchanged. `wrangler deploy --dry-run` 59.05 KiB.
- **[Plan]** L → D-L → M → P7a → P7b → P7c → D3 → Dx → C1. D costs ≈ $0.096 on
  a normal day, ≈ $0.29 at the absolute worst per date. D-L checklist and the
  merge steps: report §15.5. Checked read-only: `1.1.0` changes nothing under
  `lib/` or outside `proxy/` and `docs/` against `origin/main`, and merging it
  into `main` is conflict-free and gives exactly `1.1.0`'s tree.

## 2026-09-29 (1.1.0 shared Daily Test — D-L deployed, path A, cron on prompt v2, not deployed)

- **[D-L — owner]** L deployed: version
  `45cf4ef3-5a8b-43e7-a351-22bc4f504140` (rollback target `5089ae26`).
  Verified on a device: 2 legacy requests, both `input_tokens` 1,173 (the
  same as before 1.1.0), `legacy_daily_test_filter` `received_count` 5 /
  `removed_count` 0 / `served_count` 5 / `outcome` `served`. `1.1.0` merged
  into `main` (`52a6d09`).
- **[Kill switch — owner]** To pause the cron until release, the owner set
  `SHARED_DAILY_TEST_ENABLED` to `"false"` (`8ac4605`): 29 tests turned red,
  because the cron and read-route tests used the value in `wrangler.jsonc` and
  one test checked that it was on. Reverted (`7323075`); the deploy went out
  with `"true"`.
- **[Decisions — owner]** **Path A:** the shared Daily Test ships with prompt
  v2 and a newer Sonnet generator; the check call and repairs (P7a–c) move to
  after 1.1.0; the P5/P6 code stays, not wired. **Release plan (planned):** if
  1.0.0 is approved it is held, and 1.1.0 is the first public release.
  Anthropic released `claude-sonnet-5-5` on 2026-09-28 (Sonnet 5's price).
  Report §16.
- **[Sonnet 5.5 — review, no code]** From the Anthropic docs (sources in
  report §16.2): ID `claude-sonnet-5-5`, $2 / $10 per MTok, Sonnet 5's
  tokenizer, adaptive thinking by default, effort default `high` with
  recalibrated levels, structured outputs supported on the Claude API. Its
  breaking changes (`disabled` thinking, forced `tool_choice`, preserved
  thinking, computer use, advisor) touch none of our single-turn, tool-less
  request. Worth knowing: with structured outputs at `low`/`medium` effort
  the model occasionally thinks until `max_tokens` (our gate rejects such a
  response). Not verified against the live API.
- **[Cron on v2 — engineering, not deployed]** `SHARED_PROMPT_VERSION` 2;
  `SHARED_GENERATOR = { model: 'claude-sonnet-5' }`, the one line to change
  after the comparison; `GENERATOR_MODELS` holds each model's thinking mode;
  an `effort` is sent only when set; `claude-sonnet-5-5` buildable.
  `GENERATION_TIMEOUT_MS` 150 s, lease 180 s. One call per run, the gate, the
  read route, the legacy route and L unchanged; no check call. The cron's
  request is pinned (`b7ef3b35`). Tests set the kill switch themselves
  (`vitest.config.ts` binding, explicit env in direct calls); the
  `wrangler.jsonc` test only asks for `"true"` or `"false"`. With `"false"`
  there, all tests pass. 368 tests (358 + 10); 18 of 18 deliberate breakages
  red. Commit `6d0fac6`.
- **[Generator comparison — prepared, not run]** `npm run eval -- compare`:
  v2 + `claude-sonnet-5` (V1, the cron's request), v2 + `claude-sonnet-5-5`
  (V2), and the same at `effort: "low"` (V3), E's 3 dates, 9 synchronous
  calls, no check call, no labels. Reports gate passes and rejection codes,
  sentenceless `error_correction`, tokens, cost per set, time against
  90 s / 150 s and `stop_reason`, plus `questions.md` (question text only).
  A call is made only if spend + its worst case stays within $1. Dry run: 9
  calls, ≈ $0.44. 13 tests; 11 of 11 deliberate breakages red. 381 tests in
  total. Commit `e7d4eaf`.
- **[Plan]** Step 2 (this) → comparison (owner) → cron deploy → merge into
  `main` → C1 → C2 → C3 → release; P7a–c after 1.1.0. Report §16.4.


## 2026-09-29 (1.1.0 shared Daily Test — generator comparison run, V3 chosen, not deployed)

- **[Comparison — owner run]** `eval/out/compare-2026-09-29T18-01-35-800Z`,
  $0.385 (cap $1). All three variants passed the gate 3 of 3, 0 of 7
  sentenceless `error_correction` each, `stop_reason` `end_turn` everywhere,
  nothing over 90 s. V1 (`claude-sonnet-5`) $0.055 per set, 48 s; V2
  (`claude-sonnet-5-5`, default effort) $0.054, 39 s; V3 (`claude-sonnet-5-5`,
  `low`) $0.019, 11 s. The owner's reading of `questions.md`: no clear quality
  difference; remaining defect types in all three are "more than one correct
  answer" and "optional time shift"; `low` writes the context more explicitly.
- **[Decision — owner]** Generator `claude-sonnet-5-5`, `effort: "low"` (V3).
  `SHARED_GENERATOR` changed, the cron's fingerprint re-pinned (`80b1fa85`).
  381 tests; 21 of 21 deliberate breakages red. Commit `2dc8ad8`.
- **[Finding — fill_in_blank without a blank]** Checked in `records.json`: V1
  3 of 8 `fill_in_blank` questions have no blank in any field (all on
  2026-10-13; the scene is in `context`, a generic instruction, the key only),
  V2 0 of 8, V3 0 of 8. Not a `questions.md` display gap. In E: 8 of 26 with
  prompt v2 on `claude-sonnet-4-6` (G2, G4), 0 of 24 with `claude-sonnet-5`,
  0 of 8 with prompt v1; 0 of 5 in the published v1 sets. The gate does not
  check it. Proposed (not built): `fill_in_blank_missing_blank` /
  `fill_in_blank_multiple_blanks`, exactly one underscore run across
  `context` and `instruction`. L: not now (0 of 13 on the legacy request);
  a count-only field first if wanted. Report §16.6.
- **[Cost]** With V3 and no check call: ≈ $0.019 per date, ≈ $0.57 a month
  normally; ≈ $1.71 a month if every date used all 3 attempts. Report §16.7.
- **[Plan]** Cron deploy (owner) → merge into `main` → C1 → C2 → C3 →
  release. The `fill_in_blank` rule waits for the owner's decision.

## 2026-09-29 (1.1.0 shared Daily Test — fill_in_blank blank rule, model in the log, not deployed)

- **[Decisions — owner]** Before the cron deploy: the §16.6 rule for the
  shared path only (not L); `model` and `effort` on `shared_set_generation`.
- **[Engineering]** `blankCount` beside `hasSentenceToCorrect`: exactly one
  run of two or more underscores across `context` and `instruction`, else
  `fill_in_blank_missing_blank` / `fill_in_blank_multiple_blanks`, in
  `validateSharedSet` and `validateSharedCandidates`. L unchanged (byte pin
  and behavior). `shared_set_generation` gains `model` and `effort` (`null`
  when none) from the request; `anthropic_usage` unchanged, so every
  operation's line keeps one shape. Commits `785216e`, `c51ae16`.
- **[Replay, no call]** On the stored records the rule changes one outcome:
  the comparison's V1 2026-10-13 set would now be rejected. E: 0 of 15 (its
  blankless questions sit in sets already rejected for other reasons); V2 and
  V3: 0 of 3 each.
- **[Tests]** 391 (381 + 10); 16 of 16 deliberate breakages red. Report §16.8.

## 2026-09-30 (1.1.0 shared Daily Test — client C1, not on a device yet)

- **[State at start]** Cron on prompt v2 + `claude-sonnet-5-5` `low` live
  (version `7e91abd3`); `main` equals the deployed tree (`d49cfb4`).
- **[Engineering — grading]** `DailyTestQuestion.acceptedAnswers` (lenient
  parse; written back only when present, so a set without it is stored
  byte-for-byte as before). `checkDailyTestAnswer` follows the shared order:
  correct → keyboard variant → accepted (exact, then keyboard variant) →
  predicted wrong → fallback; `AnswerMatchKind.accepted` counts as correct
  (score, never "Needs work", never in the error profile). Result card copy
  for it: `Also correct: "<key>".` before the explanation — a placeholder
  until the owner picks the copy (report §8.4). No set carries the field yet;
  it lets P7 turn on server-side without an app update. The Dart side of both
  proxy fixtures (`answer_normalization.json`, `daily_test_grading.json`) is
  now a test. Commit `6c07dc2`.
- **[Engineering — the chain]** `ClaudeService.fetchSharedDailyTest(date)`:
  `GET /v1/shared-daily-test/{date}`, app token only (no device id, no body),
  10 s timeout; null on 404, an exception on anything else, including a body
  that is not a complete set for that date. `generateDailyTestQuestions` is
  removed, so 1.1.0 has no way to call `POST /v1/generate-daily-test` (a test
  checks that the path appears nowhere in `lib/`). `DailyTestService`:
  local cache → the date's shared set (saved as `shared`) → fallback (saved
  as `fallback`, so the day keeps its questions until midnight). The date is
  the app's local day key. Single-flight per day kept. After a completion,
  tomorrow's shared set is read and saved only if found; a 404 or failure
  writes nothing (never the fallback) and that day's first open tries again.
  No read on launch or resume (C3 decision). Commit `e61afc6`.
- **[Deviation — fallback content]** Until C2's 7-set pool the fallback is
  the bundled day-0 question set, marked `fallback` (not `bundled`), exposed
  as `DailyTestService.fallbackQuestions` so C2 swaps one getter. A learner
  who did day 0 and then falls back sees those five questions again. The
  report's selection rule (first unused pool set) comes with C2.
- **[Engineering — analytics]** `daily_test_completed`: `set_source` now
  `shared` / `fallback` too; new `set_date` = the set's own day.
  `docs/analytics-plan.md` updated; `set_date` must be registered as a custom
  dimension before release. Commit `0fc07d8`.
- **[Not changed]** Monthly Climb keys on the set's own day as before; Home and
  Daily Test visuals unchanged (the unreachable "Today's limit reached" branch
  in the Daily Test screen is left in place to keep the diff small against
  `1.1.0-design`; C3 can remove it). The Daily Test still needs no AI consent.
- **[Tests]** 970 Flutter tests (883 before C1; +87, of which 41 are the
  two shared fixtures run case by case). 29 of 29 deliberate breakages red: the accepted branch,
  its keyboard pass, order, counting, JSON write/parse; 404 handling, date
  check, empty set, timeout (value and which one is used), a device header,
  the legacy path; no fallback, fallback on 404, fallback not cached or
  mislabeled, shared mislabeled, cache skipped; prefetch removed, writing the
  fallback, reading today, ignoring an existing set; single-flight removed;
  not waiting for a running prefetch; `set_date` missing or wrong,
  `set_source` constant, the accepted copy dropped.
- **[Rule — from C1 on]** `1.1.0` now carries `lib/` changes that must not
  reach `main` before release. Proxy commits made on `1.1.0` are moved to
  `main` by **cherry-pick**, never by merging `1.1.0` into `main` (this
  replaces the "merge `1.1.0` into `main`" step of report §13's deploy rule).
  A proxy deploy is still made from the tree that has every deployed proxy
  commit.

## 2026-09-30 (1.1.0 shared Daily Test — C1 verified; C2 infrastructure, C3)

- **[Verified — owner, device]** C1: after a completion one
  `GET /v1/shared-daily-test/2026-10-01`, no `POST /v1/generate-daily-test`,
  Monthly Climb unaffected.
- **[Decisions — owner]** C1 deviations 1, 2, 3, 5, 6, 8 accepted. The
  `acceptedAnswers` card copy stays a placeholder until P7. Registering
  `set_date` in Firebase is an owner item on the new 1.1.0 release checklist
  (roadmap). **Fallback pool content:** 7 sets the live cron published
  (prompt v2, `claude-sonnet-5-5` at `low`, passed the gate), exported from
  KV and reviewed by the owner; no separate API call. When committed they are
  recorded here as "live-generated, validator-passed, owner-reviewed".
  *(P13, 2026-10-04: "live-generated, validator-passed, owner-reviewed and
  owner-corrected".)*
- **[Engineering — C2 pool, app side]** `FallbackPool`
  (`lib/data/fallback_pool.dart`) reads `assets/daily_test_fallback/pool.json`
  (`{"formatVersion": 1, "sets": [{"questions": [...]}]}`) once and picks a set
  by date: days since 1970-01-01 modulo the pool size, so a day always gets the
  same set and 7 sets give one per weekday; a set's origin date plays no part.
  Each set is checked at load with the gate rules the app depends on (five
  questions, five distinct catalog topics, unique ids, exactly one blank in
  `fill_in_blank`, a sentence in `error_correction` that is not the key, 2–3
  predicted wrong answers that each reach their own comment, a key that grades
  correct); a bad set is left out. A missing, unreadable, other-version or empty
  pool gives the day-0 questions, so the Daily Test is never empty. The asset
  ships with no sets. Commit `dc066b2`.
- **[Engineering — C2 export, owner's tool]** `scripts/fallback_pool.sh`:
  `fetch <dates>` runs only `wrangler kv key get --binding DAILY_SETS_KV
  --remote "set:<date>"` into `tool/fallback_pool/raw/` (git-ignored; a test
  checks the script has no other KV command); `build <dates>` runs
  `tool/fallback_pool/convert.ts`: prompt v2, the stored date equals the key,
  the proxy's own `validateSharedSet` with `dailyPlan(date)` (blank rule
  included), exactly 7 distinct dates; it drops `date`, `generatedAt`,
  `attempt`, `promptVersion`, renames ids to `fbNN_i`, writes the asset and
  `tool/fallback_pool/review.md` (question text and answers only) only if all
  pass, then runs the app-side asset test; `test` runs the converter's 13
  `node:test` cases. Checked end to end with 7 synthetic sets: the written
  asset passed every app-side test. Commit `0dccfff`.
- **[Deviation — selection]** The report's rule (§5: first unused pool set,
  then least recently used) is replaced by the owner's date rotation. A
  learner can meet a pool set they already had: on its own date as the shared
  set, or a week later as the fallback.
- **[Engineering — C3]** `StorageService.deleteStaleDailyTestSets` at launch
  (not on resume): deletes rows never completed whose day is more than 7 days
  before today; completed rows, the last 7 days, today and tomorrow are kept.
  Commit `eb0f736`. The Daily Test's "Today's limit reached" state removed
  (unreachable since C1); `1.1.0-design` does not touch
  `daily_test_screen.dart`. The error state's copy ("…generating it. Check
  your connection…") is unchanged although only a local storage failure can
  reach it now. Commit `a1ee36c`.
- **[Heads-up — merge with `1.1.0-design`]** That branch moves
  `DailyTestService.questionCount` to `DailyTestSet.questionCount` and still
  calls `generateDailyTestQuestions` (removed in C1): expect a small conflict
  in `daily_test_service.dart` and in tests using the old constant.
- **[Tests]** 1015 Flutter tests (970 before; +45) and 13 converter tests.
  33 of 33 deliberate breakages red: rotation (off by one, wall clock), pool
  ignored, empty pool, unreadable asset, re-read, format version, invalid
  sets kept, each set rule (count, topics, no blank, two blanks, one
  underscore, sentence, unchanged, reachability, wrong-answer count), the
  service ignoring the pool; cleanup (completed deleted, 6 or 8 days, `<=`,
  not at launch, on resume); converter (v1, date, gate skipped, count,
  duplicates, ids kept, origin fields kept, explanations in the review); the
  script writing to KV.

## 2026-09-30 (1.1.0 ships with the full scope; Batch 3a decisions)

Docs only, on branch `1.1.0-design`; no code, config or test changed.

- **[Product — owner] D7. 1.1.0 ships with the full scope:** it does not
  ship before the theme package (design Batches 4–6) is done. Batch 7
  (one-time environment motion) may still move to the next version.
  - **This knowingly overrides**, for this release, the rule "side work
    never holds back the shared Daily Test"
    (`1.1.0-design-side-tracks.md`, "Rules").
  - **Facts:** 1.0.0 is in App Store review and has no users; the app will
    most likely enter the store with 1.1.0 (roadmap, "Version naming").
  - **The cost is conditional:** only if 1.0.0 is approved, released and
    gains users before 1.1.0 do those users stay on the old per-device Daily
    Test route, which costs per user.
  - **Why:**
    - (A) the first store entry comes with a complete, visible package;
    - (B) one submission cycle instead of two;
    - (C) the decision and its cost analysis are to be written up in the
      Medium article and the case study on the personal site.
  - **Target date:** not set.
- **[Product — owner] Batch 3a decisions D1–D6**, written with their
  reasons into `1.1.0-design-side-tracks.md`, "Decisions after Batch 3a":
  - trail (b) "Wide S" with a steeper first leg, frozen after measured
    renders (D1);
  - a stop marker within the month's last 2 steps is not drawn; the summit
    takes its place (D2);
  - stop coordinates as a generated, normalized table per month length,
    checked against the curve by a test, with the camera as its own layer
    (D3);
  - no avatar mirroring and no facing data (D4);
  - mountain framing: a measured comparison in Batch 3b, a ridge/summit
    silhouette slot in Batch 4, a once-a-month zoom after the month card in
    Batch 6; a zoom on every open rejected; a "see the mountain" button
    parked for 1.2 (D5);
  - the 14 pt shift at 320 pt: diagnosed and fixed in Batch 3b if it comes
    from this work, otherwise reported separately (D6).

## 2026-09-30 (1.1.0 design side tracks — Batch 3b built, not on a device yet)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Details,
measurements and images: `docs/design/batch3b/report.md`, "After".

- **[Decisions — owner]** Approved after the Batch 3b measurements and
  written into `1.1.0-design-side-tracks.md`:
  - D1: first leg at 45° from (136, 700), curve frozen;
  - D5: framing F1, 480 scene units tall at every width;
  - D6 rewritten: there was no 320 pt shift. Batch 3a's tool applied text
    size twice, and its §0 carries a correction note;
  - D4's evidence corrected: only the snail is side-on;
  - new D8 (hop), D9 (score bar) and D10 (two-row header, which replaces
    Batch 0 decision 7's one-line format).
- **[Engineering]**
  - `tool/design_measure/` reproduces the report. Text size goes only
    through `buildAppTheme(textSize:)`.
  - `ClimbRoute` holds the frozen curve, one path for all month lengths
    with evenly spaced steps, and the flag on the trail's end.
  - `tool/climb_table/` + `scripts/generate_climb_table.sh` generate
    `climb_table.dart`: steps and stop markers, normalized to mountain
    space, D2 applied. A test compares the file with a fresh generation.
  - `ClimbCamera` (F1).
  - Hop of 14 units per step, phased on whole days; none with Reduce Motion.
  - `ClimbScoreBar` under the window; tier colors moved into a shared
    `MedalTierColor`.
  - Header "Mountain of Learning" / "\<month\> · n / N steps".
  - No change to the Daily Test, medal rule v1, `dayKey` or analytics.
- **[Measured]** Mountain above the fold at 320 × 568:
  - Medium 79 → 81 pt;
  - Large 38 → 66 pt;
  - at 375 × 667 Small 233 → 213 pt (the header is now always two rows).

  Avatar 42.3 pt and one day's step 17.7 pt (30-day month) at every width.
  At 320 pt these were 52.2 and 24.3.
- **[Tests]** 1108 passed (1061 before). Deliberate breakages red: curve
  change vs table, D2 rule loosened, hop phase from the move's start.
- **[Open — owner]**
  - Device check: the hop's feel, Reduce Motion, dark mode, the side sky at
    430 pt.
  - App Store screenshots and case-study images change.
  - Merge approval.

- **2026-09-30 — Batch 3b verified on the owner's device and merged into `1.1.0`** by fast-forward (no merge commit; `1.1.0` now at `497b6f9`); 1108 tests green on `1.1.0`.

## 2026-09-30 (Home greeting: the user's name was lost at 320 pt — fixed, not on a device yet)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Report:
`docs/design/greeting-fix/report.md`.

- **[Bug] Root cause.**
  - The greeting was one line, `Text('$word, $name', maxLines: 1,
    overflow: ellipsis)`, beside the 60 pt avatar: 216 pt of width on a
    320 pt screen.
  - An ellipsis cuts from the end, where the name is. "Good morning, "
    leaves less room than one letter plus "…" (228 pt at Medium), so the
    whole name went.
  - **Every name was lost at 320 pt at the default and Large text sizes.**
    Across 108 cases (3 widths × 3 text sizes × 3 greetings × 4 names) the
    name was lost in 30 and cut in 60.
- **[Bug] Also in 1.0.0.** Measured on `v1.0.0` (`509f94d`, build 3, the
  build in App Store review): byte-identical results. **If 1.0.0 is
  released, it ships with this bug.**
- **[Fix — owner's choice, option A]** `HomeGreeting`:
  - one line when it fits;
  - otherwise "Good morning," on the first line (scaled down only if the
    word alone does not fit) and the name on its own line, at the user's
    text size, cut with "…" only if longer than a line;
  - VoiceOver reads one sentence.
  - Rejected: first name only (it does not fit at 320 pt either) and
    shrinking the text (it overrides the user's text size).
- **[Cost — measured]** Mountain above the fold at 320 × 568:
  - Medium 81 → 73 pt;
  - Large 66 → 52 pt;
  - Small 97 → 95 pt.

  With a longer name at 375 × 667: Medium 199 → 191 pt, Large 186 → 172 pt.
  No change wherever the greeting fits one line.
- **[Result]** Of the 108 cases:
  - name lost 30 → **0**;
  - name in full 18 → **105**.

  The other 3 are a 15-character full name at 320 pt Large, shown as "Mary
  Anne S…".
- **[Tests]** 1120 passed (1108 before):
  - the 108-case regression test, red on the tree before the fix in all 9
    groups (separate worktree);
  - 3 VoiceOver tests, red without the single label.
- **[Open — owner]** Device check and merge approval.

## 2026-09-30 (1.1.0 design side tracks — Batch 3c decisions: mountain redesign)

Docs only, on branch `1.1.0-design`; no code changed.

- **[Product — owner, after the Batch 3b device check]** The mountain is
  redesigned as a visual layer (`1.1.0-design-side-tracks.md`, "Batch 3c —
  mountain redesign"). Not touched: the Daily Test data flow, `dayKey`, the
  medal rule.
  - a. A thin frame around the card: the B-polish card border.
  - b. "Mountain of Learning" moves onto a trail-sign plaque centered on the
    frame's top line, as real text. The header row above the card goes.
  - c. The month without the year ("September") goes top left inside the
    frame, the step counter top right. Medals keep month and year.
  - d. A new trail:
    - a long low start, then legs that get steeper and shorter up to the
      summit;
    - steps evenly spaced;
    - step markers turned with the trail or round;
    - stop markers from a fixed table, D2 kept;
    - side-facing avatars mirrored to their walking direction.
  - e. A mountain that reads as one:
    - a summit with sky around it and lighter ridges behind;
    - flat-color light and shadow, no gradients;
    - a concave silhouette, shared by all themes.
  - f. Green Slope's environment items (pine, shrub, wildflower; 4–6
    objects in the scene).
  - g. Framing unchanged: a measured comparison with a wider one; the
    month-change zoom is Batch 6; no zoom on every open.
- **[Changes earlier decisions]**
  - D1 (the frozen 45° curve) is reopened. The table machinery (D3) stays.
  - D4 is reversed: side-facing avatars are mirrored, which needs a facing
    value per avatar (today only the snail).
  - D10's two-row header is replaced by (b) and (c).
- **[Correction — owner, 2026-09-30, after reviewing Batch 3c-A]** The "D4
  is reversed" line above is withdrawn: D4 stays in force, and no avatar is
  mirrored. The reversal came from a prompt written without knowledge of D4
  (K2). Also decided: candidate 1 (K1), with a new acceptance criterion
  (≥ 17 pt a day and ≥ 5 pt between neighbouring steps at 320 pt, 31 days)
  and an accepted cost of 3–5 covered days a month. The card shell is
  accepted if the mountain above the fold at 320 × 568 stays at or above
  73 pt (default text) and 52 pt (Large) (K3). Sky-colored chips give the
  month and the counter at least 4.5:1 contrast (K4).
  `1.1.0-design-side-tracks.md`, "Decisions after Batch 3c-A".

- **2026-09-30 — Home greeting fix verified on the owner's device and merged into `1.1.0`** by fast-forward to `69bef5f` (no merge commit; the Batch 3c-A commits `133c53f` and `baf4eef` stay on `1.1.0-design` only); 1120 tests green on `1.1.0`.

## 2026-09-30 (1.1.0 design side tracks — Batch 3c-B built, not on a device yet)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Details,
measurements and renders: `docs/design/batch3c/report.md`, "After: Batch
3c-B built".

- **[Commits]**
  - `ccdca12`: `1.1.0` merged in; the `build-log.md` conflict resolved by
    keeping both entries.
  - `97d0b16`: K1–K4 in the docs.
  - `4f6f428`: the 3c-A harness in the repo, reproducing its numbers
    exactly.
  - `e351bb1`: the K3 gate.
  - `1d84b32`: candidate 1's trail and silhouette.
  - `22e2e23`: turned step pills.
  - `c5faf8d`: the mountain's layers and tone rule.
  - `9687363`: pine and shrub.
  - `08f036c`: `ClimbCard`, with the frame, plaque and chips.
  - `836e65b`: contrast, VoiceOver and no-mirroring tests.
  - `2bd9387`: after-build measurements.
  - `4ed15d7`: the renders.
  - Plus this docs commit.
- **[Decisions — owner, after the build]** (`1.1.0-design-side-tracks.md`,
  G1–G3)
  - **G1.** The K3 gate is read on the whole window: 109 / 91 pt at 320 ×
    568 (default / Large) against 73 / 52. Below the chips it is 61 / 40
    pt, also recorded. *Why:* the thresholds were measured on the whole
    window, and the chips cover only the sky at its top edge.
  - **G2.** Green Slope keeps 2 items; the free ground would hold 11 more
    pines or 19 more shrubs. *Why:* the 4–6 object limit keeps the scene
    uncluttered. The count is looked at again in Batch 4b, with all four
    themes.
  - **G3.** Batch 3d is planned: the stop markers move to the trail's 4
    turns as "save points", in the same place every month. The weekly days
    and D2 are then retired. A weekly reward, if one is ever designed,
    belongs to the calendar (Batch 5). Open: inside or outside the turn.
- **[Tests removed or changed]**
  - The two-row header test (D10) is replaced by `home_climb_card_test.dart`
    (K3).
  - The preview test pins the new corners and the ~12° start, no longer
    3b's start and 45°.
  - The camera test's summit day moves 17 → 19: the new trail's long lower
    legs reach the height where the flag comes into F1's view later in the
    month.
  - Home and first-launch tests find the counter as "n / N". Its VoiceOver
    label is "n of N steps." (K3), and it sits inside the frame, no longer
    above it.
- **[Measured cost]** At 320 pt, 31 days:
  - a day's step 17.2 → 20.6 pt;
  - closest neighbouring markers 2.67 → 5.16 pt (K1: ≥ 17 and ≥ 5, pinned
    by a test);
  - covered days 2 → 3, and 5 in 30- and 28-day months, the cost K1
    accepts;
  - the summit in view from day 17 → 19.

  Mountain above the fold at 320 × 568: 73 → 109 pt (default), 52 → 91 pt
  (Large).
- **[Tests]** 1143 passed (1120 before this batch). `flutter analyze` is
  clean. Deliberate breakages red on backup copies: level pills, a flipped
  avatar, a 3.78:1 chip.
- **[Open — owner]** Device check and merge approval.

- **2026-09-30 — Batch 3c-B verified on the owner's device and merged into `1.1.0`** by fast-forward to `0488714` (no merge commit); 1143 tests green on `1.1.0`.

## 2026-09-30 (1.1.0 design side tracks — Batch 8: four new avatars, looping carousel; not on a device yet)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed.

- **[Commits]**
  - `a75f71f`: four new avatars, `avatar_13`–`avatar_16`.
  - `3080861`: `AvatarCarousel` loops in both directions.
  - Plus this docs commit.
- **[Engineering] Source check, before any conversion.** Four PNGs in the
  owner's folder (plus a `.DS_Store`), all 1024 × 1024 RGBA, the same
  soft-clay style as the existing twelve; three carry Figma's export tag,
  the fox none. Checked against the `avatar_07` precedent: no column or row
  with alpha over 95% of the image's length, no stripe. What the sources do
  carry is alpha 1–3 specks outside the body (bird 839 px, panda 801,
  sloth 382, fox 0), the same invisible class the shipped set already has
  (`avatar_02` 91 px, `avatar_12` 77); the bird and the sloth also bake in
  a soft ground shadow, like `avatar_02`/`05`/`06`/`12`. The sloth's
  shadow runs out to the source's left edge (41 px, alpha ≤ 5).
- **[Engineering] Pipeline.** Premultiplied Lanczos resize to 508 × 508,
  lossy WebP quality 90 with a separate `ALPH` chunk (the set's
  convention); alpha checked by decoding. Alphabetical file order gives
  13 Bird, 14 Fox, 15 Panda, 16 Sloth. Sizes: 41.3 KB, 43.9 KB, 38.4 KB,
  114.3 KB. Feet land at y ≈ 452–472 of 508, inside the existing set's
  428–485, so the fixed ground-shadow placement in `AvatarTile` holds.
- **[Engineering] `avatar_16` edge fix, the `avatar_01`/`03` way.** After
  encoding, 21 pixels of the sloth's shadow (left column, alpha ≤ 5) were
  still on the edge. Decoded, zeroed exactly those 21, re-saved lossless
  (`exact`); the decoded diff against the lossy encode is those 21 pixels
  and nothing else. 45.9 KB → 114.3 KB, the tradeoff already accepted for
  `avatar_01`/`03`. Putting the unfixed lossy file back turns the edges
  test red.
- **[Product] Append-only.** The original twelve files, indices and labels
  are untouched (a test pins all twelve labels in order); `Avatar.count`
  12 → 16. Credits unchanged: the attribution names the set ("Cute Animal
  3D Icons" by Tran Mau Tri Tam), not a count. Labels Bird, Fox, Panda,
  Sloth are for the owner to confirm on a device.
- **[Decision — owner] The carousel loops in both directions.** After the
  last avatar comes the first; dragging back from the first reaches the
  last. *Why:* with a clamped list, whoever starts at either end (and the
  onboarding start is random) meets a dead end in one direction; a loop
  removes it, and with sixteen avatars the ends are further apart than
  before. One widget, so onboarding and Settings' picker both change.
- **[Engineering] How it loops.** `PageView.builder` without `itemCount`;
  a raw page maps to `Avatar.values[rawPage % Avatar.count]`, starting at
  `Avatar.count * 1000 + selected index` (out of reach by swiping).
  `_settledIndex` keeps the raw page, and "settled" compares raw pages,
  never modulo: when another copy of the same avatar is built, it must not
  count as settled, or `centerTileBuilder` would give the same `Hero` tag
  to two tiles. `onSettled`, the haptic and the pop fire only when the
  avatar changes; a full lap moves the settled page (the `Hero` follows
  the centered tile) and nothing else. Geometry and the layout-footprint
  rule are unchanged.
- **[Tests]** New: wrap forward from the last and back from the first;
  every start, one page forward and back; neighbors on both sides of
  avatars 1 and 16 at mount; a silent full lap; one `Hero` and one
  selected node while duplicate copies are on screen (viewportFraction
  0.02); one `Hero` across the seam in the picker; the bundled avatar
  files equal `Avatar.count`, each 508 × 508 with real decoded alpha.
  Changed: onboarding's opposite-direction retry (the 2026-09-15 boundary
  flake workaround) is removed, since one forward drag now changes the
  avatar from any random start; Settings' autosave test keeps its fixed
  start for determinism, comment updated. Mutation checks, each red:
  clamp instead of modulo, modulo by `count - 1`, modulo in "settled",
  and no same-avatar guard.
- **[Tests]** 1156 passed (1143 before this batch), full suite three runs
  in a row, the onboarding/Settings/picker files ten more. `flutter
  analyze` is clean.
- **[Visual — pre-release check]** The paywall's hero companions
  (offsets 2, 4, 6, 8 modulo `Avatar.count`) now draw from sixteen, so
  for a user whose avatar is 6–12 the companions change. New avatars can
  appear in onboarding, Home, Settings. App Store screenshots and
  case-study images that show a carousel end or the paywall hero may
  differ.
- **[Open — owner]** Device check (the four labels, the loop in onboarding
  and Settings) and merge approval.

- **2026-09-30 — Batch 8 device-checked by the owner and merged into `1.1.0`** (`--no-ff`). Checked: all 16 avatars in the picker and onboarding, both loop seams, the Hero back to Home, an existing selection preserved, a silent full lap. Label decision: `avatar_13` stays "Bird".

## 2026-10-01 (1.1.0 design side tracks — scene art decisions; Scene Art Batch 0 started)

Docs and source images only, on branch `1.1.0-design`; no product code
changed. `1.1.0` merged in first (fast-forward to `b34fd06`, no conflict).

- **[Product — owner, after the Batch 3c-B device check]** The code-drawn
  mountain looked low-quality next to the avatars. The scene becomes a set
  of ChatGPT illustrations in the avatars' style
  (`1.1.0-design-side-tracks.md`, "Scene art (2026-10-01)", S1–S5):
  - **S1.** Illustrated scene, ~35° oblique camera, 3:4. Replaces Batch 3c
    e's flat colors and the coded mountain (`ClimbScene` silhouette,
    layers, environment items).
  - **S2.** The trail is in the image; code extracts its center line,
    measures it and spreads 28–31 steps evenly; the avatar scales to fit.
    Replaces "the trail is drawn in code", K1's curve and D3's table from
    the curve (now from the extracted polyline). K1's criterion (≥ 17 pt a
    day, ≥ 5 pt between steps at 320 pt, 31 days) is re-checked.
  - **S3.** 6 clearings on the bends' outer corners (3 left, 3 right);
    the save point objects (campfire, tent, fountain, cabin) are separate
    PNGs placed by code; which 4 clearings is open; summit flag only where
    the summit suits it (not volcanic); pine and shrub dropped. Makes
    Batch 3d (G3) concrete.
  - **S4.** Each theme is a light + dark (starless dusk) pair. Green: both.
    Volcanic: light only, temporary. Others not produced. One coordinate
    set for all images (Ahmet's overlay check; to be checked
    automatically).
  - **S5.** START word and flag are in the image; no code text.
- **[Tool — recorded]** Images: ChatGPT image generation, 2026-10-01
  (Gemini tried and dropped: it could not produce the mountain). Upscale
  (2×) and background removal by Ahmet. Commercial-use terms and a Credits
  line are still to be checked (side-tracks, "Production of the
  artwork").
- **[Files]** `docs/design/scene-art/source/` (green light/dark and their
  pre-upscale `raw/`, volcanic light, five objects; byte-identical to the
  owner's folder) and `docs/design/scene-art/PROMPTS.md`. Not yet app
  assets.
- **[Open — not done]** Dark volcanic and the other 3 themes; how the
  objects read at device size (tent entrance, fountain, cabin; the
  campfire's smoke after background removal); upscale and background
  removal checked by Ahmet only.
- **2026-10-01 — Scene Art Batch 0 report written, not decided**
  (`docs/design/scene-art/batch0/report.md`; tools in `tool/scene_art/`).
  - The trail, its 6 bends and the 6 clearings are extracted
    automatically.
  - S4 holds on green dark and volcanic light (theme check; a deliberate
    break fails).
  - K1 passes at 320 pt with K-b 1.3 and 1.6, but not with K-a (pills
    kept) or K-c.
  - The trail is narrower than today's 42 pt avatar in most framings.
  - The campfire's smoke is gone; the objects' edges are clean.
  - 1536 px q80 WebP is about 0.64 MB per theme pair.
  - Ten open questions, each with a recommendation, wait for the owner. No
    product code changed.

## 2026-10-01 (1.1.0 design side tracks — Scene art decisions G1–G7; Stage 1 started)

Docs only, on branch `1.1.0-design`; `1.1.0` had no new commits to merge.

- **[Product — owner, on Scene Art Batch 0 §6]** Recorded in
  `1.1.0-design-side-tracks.md`, "Decisions after Scene Art Batch 0":
  - **G1.** The source images stay in history (30 MB); looked at again
    near 100 MB.
  - **G2.** Daily framing K-b 1.3×, with one zoom constant for a K-a
    comparison on the device. K-c only as the start of the month-change
    zoom. F1 is replaced.
  - **G3.** The avatar's shadow fits the trail. It shrinks gradually
    toward the summit, with a floor; the span and the floor are chosen in
    the build from the trail's narrowing.
  - **G4.** Save points on C1–C4; C5 and C6 empty; D2 retired with them
    (Stage 2).
  - **G5.** Faint dots on passed days only, behind one setting; the step
    pills are replaced.
  - **G6.** Dark-mode object filter from the clearings, with the flame
    kept out by a colour threshold (Stage 2).
  - **G7.** S4's note confirmed: the background has its own dark version.
- **[Changes earlier decisions]** Marked where they were written:
  - F1;
  - K1's curve (its criterion stays);
  - `ClimbScene`'s silhouette and layers;
  - the environment items;
  - the code-drawn step markers.
- **[Product] Until other themes have images, every month shows the Green
  Slope image.** No other theme is ready, so the rotation already resolves
  to Green Slope; the record (`climb_month_themes`) is unchanged.
- **[Open]** Still open from Batch 0 §6, none blocking Stage 1:
  - the campfire's smoke;
  - the volcanic resolution;
  - the theme check's thresholds;
  - the image tool's terms and Credits.

## 2026-10-01 (1.1.0 design side tracks — Scene Art Stage 1 built, not on a device yet)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Green
Slope's illustration replaces the coded mountain. Numbers:
`docs/design/scene-art/stage1/numbers.txt`. Renders:
`docs/design/scene-art/stage1/`, starting with `overview.jpg`.

- **[Commits]**
  - `60db4c0`: decisions G1–G7, replaced decisions marked.
  - `f52c80a`: the WebP backgrounds (1536 × 2048, q80;
    `tool/scene_art/export_assets.py`).
  - `4208c49`: the trail table generated from Batch 0's polyline
    (`scripts/generate_climb_trail.sh`).
  - `9803320`: the illustration replaces the coded mountain.
  - `0f5d13d`: camera K-b 1.3×, following on both axes.
  - `b02dbf9`: the avatar sized to the trail.
  - `afbbee6`: passed-day dots.
  - `35f7e7f`: the dusk image in dark mode.
  - `1b061fd` and `1f2ad99`: the numbers and renders.
  - Plus this docs commit.
- **[Engineering] The trail.** `climb_trail_table.dart` is generated from
  `docs/design/scene-art/batch0/trail_green.json`: 739 points, the trail's
  horizontal width at each, and the 28–31-day step table evenly spaced by
  arc length. The JSON gained `chord_px`; its other fields are unchanged.
  `ClimbRoute` works in image widths.
  - D3's test is now the regenerate-and-compare test. It turned red on a
    backup copy with one table value edited, and again with one JSON point
    edited.
- **[Engineering] Camera (G2).** `ClimbCamera.zoom = 1.3` is one constant.
  The camera follows on both axes and clamps both, so the window never
  shows past the image. A boundary test checks every twentieth of a day of
  28–31-day months at three widths.
  - It turned red on a backup copy without the x clamp, and again without
    the bottom clamp.
- **[Product] Avatar (G3), chosen from the trail's narrowing.**
  - **Base:** the footprint (the ground shadow, 0.65 of the tile) fits the
    narrowest horizontal width over the trail's first 85 % (121 px of
    2172), never above 42.3 pt.
  - **Shrink:** from 85 % of the trail to the summit the size falls
    linearly to a 0.6 floor. That is the latest start that keeps the
    footprint inside the trail up to 99 % of its length; only the tip is
    narrower than the floor.
  - **Days shrinking:** 27–31 in a 31-day month, 24–28 in a 28-day month.
  - **Hop:** stays 14/58 of the tile (D8's ratio); Reduce Motion is
    unchanged.
  - G3 estimated about 30 / 35 / 40 pt. The built base is 32.1 / 38.0 /
    42.3: Batch 0's 112 px day-30 width now falls inside the shrink.
- **[Product] Dots (G5).** 4 pt, 22 % opacity, in the palette's ink, on
  days 1 to n − 1 (behind the avatar). The switch is
  `MonthlyMountain.passedDayDots`.
- **[Product] Light and dark.** The scene follows the app's mode, light or
  dusk image.
  - Every month shows Green Slope until other themes have images: none is
    ready, so the rotation shows and records Green Slope. This is stated
    in code (`shownFor`, `MonthlyMountain`) and in the side-tracks file.
- **[Measured]** 31-day month, K-b 1.3×, at 320 / 375 / 430 pt:

  | | 320 | 375 | 430 |
  |---|---|---|---|
  | Day step | 29.7 pt | 35.2 pt | 40.4 pt |
  | Shortest straight step | 23.3 pt | 27.6 pt | 31.7 pt |
  | Gap between dots | 19.3 pt | 23.6 pt | 27.7 pt |
  | Avatar, days 0–26 | 32.1 pt | 38.0 pt | 42.3 pt |
  | Avatar at the summit | 19.3 pt | 22.8 pt | 25.4 pt |
  | Summit in the window from | day 13 | day 15 | day 20 |
  | Summit below the chips from | day 16 | day 21 | day 22 |
  | Share of the image shown | 54 % | 46 % | 40 % |

  - **K1** (320 pt, 31 days): a day's step is 29.7 ≥ 17 pt and the dot
    gap is 19.3 ≥ 5 pt, both pinned by tests.
  - **App size:** the assets add 638.1 KB (366 + 272 KB). The code change
    was not measured with a build. The generated table is 28 KB of Dart
    source; the coded painter, scene and old tables are removed.
- **[Tests removed]** 14 tests in total; the reason for each is in the
  `9803320` commit message.
  - `climb_scene_test.dart` (6), `climb_environment_test.dart` (3) and
    `climb_markers_test.dart` (3): the coded mountain, the environment
    items and the weekly markers are gone.
  - `climb_table_test.dart` (2): replaced by `climb_trail_table_test.dart`.
  - Also removed: the pill and F1 cases in the acceptance and camera tests.
- **[Tests added]** Assets, the trail table, the K-b camera and its
  bounds, avatar size and shrink, dots, light/dark, chip opacity (K4 over
  any background). Also K1's dot gap.
- **[Tests]** 1154 passed (1156 before this stage). `flutter analyze` is
  clean.
- **[Visual — pre-release check]** The Home mountain card changes
  completely: the illustration, the camera, the avatar's size and the
  dots. App Store screenshots and case-study images that show Home's
  mountain will differ.
- **[Open — owner]** The device check, including K-a against K-b by
  changing `ClimbCamera.zoom`. Then merge approval.

## 2026-10-01 (1.1.0 design side tracks — Scene Art Stage 1 after the device check)

On branch `1.1.0-design`; not merged, not pushed.

- **[Device — owner]**
  - The framing was compared at 1.3×, 1.0× and 1.1×; 1.1× is best.
  - The backgrounds are sharp on the phone.
  - The dusk (dark) version is very good, better than the light one.
  - No passed-day dots were seen, on the month's first day after one
    step.
- **[Commits]**
  - `5383c01`: `ClimbCamera.zoom` is 1.1. G2 records the comparison.
    Measured in a 31-day month at 320 / 375 / 430 pt
    (`docs/design/scene-art/stage1-device/numbers.txt`):
    - a day's step: 25.1 / 29.8 / 34.2 pt;
    - gap between dots: 15.7 / 19.4 / 22.8 pt;
    - avatar, days 0–26: 27.2 / 32.2 / 36.9 pt;
    - avatar at the summit: 16.3 / 19.3 / 22.1 pt;
    - summit in view from day 8 / 13 / 15.

    K1 holds.
  - `6674980`: `--dart-define=CLIMB_DEBUG_DAY=<n>` shows step n in debug
    builds only (`kDebugMode`). It is display only: progress, the Daily
    Test, `dayKey` and the chips are untouched.
  - `d92ea2c`: **fix**, the dots.
    - *Root cause:* step 0 (the foot) was left out by Stage 1's design, so
      n steps gave n − 1 dots, and one step gave none.
    - *Ruled out (a):* the calendar day. On October 20 one step also gave
      0 dots, not 19.
    - *Ruled out (b):* too faint. Nothing was drawn at all.
    - *Fix:* dots on steps 0 to n − 1, none under the avatar. The
      reproduction test was red before the fix.
    - *Measured anyway:* at the current 0.22 opacity a dot is 1.45:1
      against the trail in light mode and 1.36:1 in dark
      (`stage1-device/dot_contrast.txt`). Unchanged: the owner decides on
      the device.
  - *Correction:* the Stage 1 entry above says "on days 1 to n − 1"; since
    `d92ea2c` it is steps 0 to n − 1.
- **[Tests]** 1161 passed. `flutter analyze` is clean.
- **[Open — owner]** The device check of the dots and their opacity, then
  merge approval.

- **2026-10-01 — Scene Art Stage 1 verified on the owner's device (1.1× framing; days 2, 15, 27 and 31 through `CLIMB_DEBUG_DAY`; dots at 0.40) and merged into `1.1.0`** by fast-forward to `0740e83` (no merge commit; Scene Art Batch 0 comes with it); 1161 tests green on `1.1.0`.

## 2026-10-01 (1.1.0 design side tracks — Scene Art Stage 2 decisions G8, G9; D2 retired)

Docs only, on branch `1.1.0-design` (at `1.1.0`, `537a68e`).

- **[Product — owner]** Recorded in `1.1.0-design-side-tracks.md`,
  "Decisions for Scene Art Stage 2":
  - **G8.** A save point is faded (lower opacity, slight desaturation)
    until the avatar reaches it, then takes its colours with a short fade
    when the hop ends; there is no animation with Reduce Motion. The
    campfire's flame burns only once reached. *Why:* "you took a break
    here", small rewards through the month.
  - **G9.** Placement by clearing size: cabin and tent on the largest of
    C1–C4, campfire and fountain on the smaller ones. This replaces G4's
    order. A tie is reported with a proposal.
- **[Changes earlier decisions]** D2 (the day-28 rule) is retired. The
  save points are reached on days 7–26 (corrected in Stage 2's state commit; first written as 6–25), never within the last 2 steps.
- **[Roadmap]** Scene Art Batch 0 is marked done. Stage 2 is described;
  the volcanic theme stays open (its resolution is too low and it has no
  dark version).

## 2026-10-01 (1.1.0 design side tracks — Scene Art Stage 2 built, not on a device yet)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Numbers,
placement and object data: `docs/design/scene-art/stage2/` (start with
`overview.jpg`).

- **[Commits]**
  - `bf49ba4`: G8, G9, D2 retired.
  - `aa68983`: object assets.
  - `e003fb4`: placement and the summit flag.
  - `e931a76`: G8 states.
  - `ee71470`: G6 dark filter.
  - `c8418be`: measurements and renders.
  - Plus this docs commit.
- **[Engineering] Assets.** `tool/scene_art/export_objects.py` made
  `assets/climb/objects/`: five objects, 192 px wide, WebP q90 with
  lossless alpha, 6.7–8.4 KB each, plus `campfire_flame.webp`, 44.1 KB in
  all.
  - Zeroed: the 12 invisible alpha = 1 corner pixels, and 29 faint pixels
    the resize left cut off from the flag.
  - A test checks that every object is one alpha region.
- **[Product] Placement (G9).**
  - Tent C1, cabin C2, fountain C3, campfire C4. The large objects are on
    the two largest clearings.
  - *Open choices, measured (`placement.json`, "alternatives"):* this
    combination keeps each object largest. C3/C4 is a true tie (125 against
    120 px for either small object); the fountain takes C3.
  - *Batch 0's width ratio 1.0 covered the trail* (the cabin on C1 by 344
    px, the fountain on C4 by 44). Each object takes the largest ratio
    whose shape stays off the trail: tent 0.9, cabin 1.0, fountain 1.0,
    campfire 0.9.
  - The table is generated and tested like the trail's. A test checks the
    objects' and the flag's alpha rows against the trail's runs (new
    `run_px`).
- **[Product] Summit flag.** `ClimbTheme.hasSummitFlag`: Green Slope true,
  the default false. It stands 95 px right of the trail's end (at 2172), on
  the grass. On the renders the avatar's arm and the flag's stones stand
  side by side; their boxes overlap by 2.7–3.7 pt of transparent margin.
- **[Product] States (G8).**
  - *Unreached:* opacity 0.5 and saturation 0.6, one colour matrix, the
    flame included.
  - *Reached:* the avatar's arc is at or past the nearest trail point's.
    Days in 28 / 29 / 30 / 31-day months:
    - tent: 7 / 7 / 7 / 7;
    - cabin: 14 / 14 / 15 / 15;
    - fountain: 19 / 20 / 20 / 21;
    - campfire: 23 / 24 / 25 / 26.
  - *Lighting:* a 400 ms fade when the hop ends; at once with Reduce
    Motion.
  - The first docs commit said "days 6–25"; corrected to 7–26.
- **[Product] Dark mode (G6).**
  - Gain R 0.4824, G 0.5182, B 0.6714, from the clearings of the app's
    backgrounds.
  - *Flame threshold* (campfire only): hue 15–60°, saturation ≥ 0.55,
    value ≥ 0.90. It also catches the tent's trim, the cabin's knob and
    the flag's pennant, so it is not applied to them.
  - *Reached:* the flame layer is drawn unfiltered over the relit fire.
    *Unreached:* filtered and faded.
- **[Measured]** At 320 pt on day 31 the flag's top is 46.9 pt into the
  window, against a chip band ending at 48.0. The flag stands between the
  chips, 49–69 pt clear across, so there is no overlap. No fix is applied.
  *If more air is wanted:* move the flag 10 px lower (at 2172), about
  1.5 pt on screen.
- **[Size]** +44.1 KB of object assets. The generated tables add the
  trail's runs (739 pairs) and a 4-entry save point table.
- **[Tests]** 1191 passed (1161 before this stage). `flutter analyze` is
  clean.
  - *Deliberate breaks on backup copies:* a stray corner pixel in the
    flag; the tent at ratio 1.0 (table and trail tests); the flame layer
    removed (the dark test).
- **[Visual — pre-release check]** The save points, the flag and their
  states change Home's mountain card. App Store screenshots and case-study
  images will differ.
- **[Open — owner]**
  - The device check: the states and the fade, the dark flame, the sizes
    at 320 pt.
  - C6's small object (G4).
  - The volcanic theme: its resolution is too low and it has no dark
    version.

## 2026-10-01 (1.1.0 design side tracks — Scene Art Stage 2 after the device check)

On branch `1.1.0-design`; not merged, not pushed.

- **[Device — owner]**
  - The campfire is right in both modes, its flame exclusion included;
    unchanged.
  - In dark mode every other object looked darker than the scene, even on
    day 31: G6's full filter is too strong.
  - The flag did not fit beside the summit: its pole leant on the snow cap
    and the rocks, and its base stood on no flat ground.
- **[Commits]**
  - `bdf86af`: **G6 strength.** `ClimbSavePoints.defaultDarkFilterStrength`
    in `lib/widgets/monthly_climb/climb_save_points.dart`: 0 is the object
    as it is, 1 the full filter, a linear mix in between. The flame stays
    outside the filter at any value. Set to **0.6, to be chosen on a
    device.**
    - Measured at 375 pt in dark mode (`stage2/fix_dark_strength.txt`,
      `fix_dark_strength.jpg`):

      | Strength | Cabin against its ground, reached | Fountain, reached − unreached | Campfire, reached − unreached |
      |---|---|---|---|
      | 1.0 | −13.9 L* | −0.2 L* | +7.9 L* |
      | 0.8 | −9.6 L* | +2.9 L* | +8.9 L* |
      | 0.6 | −5.3 L* | +5.8 L* | +9.8 L* |
      | 0.4 | −1.2 L* | +8.7 L* | +10.6 L* |

    - At the full filter the fountain looked the same reached and
      unreached.
  - `177bdb9`: **the flag moves to C5.** The Stage 2 spot was in no
    clearing (`stage2/fix_flag_clearings.txt`).
    - It is placed by the save points' rule at a width ratio of 0.55: 0.6
      touches the trail by 1 px.
    - It is faded until the month's last step, then lit with the same fade
      and Reduce Motion behaviour. In dark mode it takes the theme filter.
    - G4 is updated. C6 stays empty.
    - `stage2/numbers.txt` still describes the old flag spot.
  - Renders: `stage2/fix_*.jpg`, 375 pt, light and dark, days 20, 30, 31.
    On day 30 the flag is faded, and lit on day 31.
- **[Tests]** 1206 passed (1191 before). `flutter analyze` is clean.
- **[Open — owner]** The device check: the dark strength (0.4 / 0.6 /
  0.8) and the flag on C5.

- **2026-10-01 — Scene Art Stage 2: the flag moves from C5 to C6.**
  - *Why:* the first fix's C5 came from a label mix-up. Ahmet meant C6
    from the start: the clearing under the summit, left of bend B6
    (Batch 0's `verify_trail.jpg`).
  - *Size:* by the save points' rule it fits at ratio 1.0 of C6's width:
    116 px at 2172, about 20 pt at 375 pt (on C5 it was 0.55, 101 px,
    17.5 pt).
  - *Unchanged:* it is faded until the month's last step, lit on it.
  - C5 is now empty. C6, left empty at first for being within 3 steps of
    the summit, takes one object, accepted on the device. G4 is updated.
  - *Seen on renders:* on day 30 of 31 the avatar stands at B6, just right
    of the flag; the pennant comes close to its ear but does not cover it.

- **2026-10-01 — Scene Art Stage 2: dark filter strength 0.5, chosen on
  the device** (`ce05163`).
  - The full filter (1.0) was too dark. 0.6, 0.4 and 0.5 were tried, and
    0.5 is used (`ClimbSavePoints.defaultDarkFilterStrength`; G6).
  - Renders: `stage2/fix2_*.jpg` and `fix2_overview.jpg` (375 pt, light
    and dark, days 30 and 31). The flag on C6 is faded on day 30 and lit
    on day 31.
  - 1206 tests passed; `flutter analyze` is clean.

- **2026-10-01 — Scene Art Stage 2 verified on the owner's device (save points faded and lit, the flag on C6 faded on day 30 and lit on day 31 with no overlap with the avatar, dark filter strength 0.5) and merged into `1.1.0`** by fast-forward to `75d717f` (no merge commit); 1206 tests green on `1.1.0`, `flutter analyze` clean.

## 2026-10-02 (1.1.0 design side tracks — Batch 4: three theme images in, checked)

On branch `1.1.0-design` (at `1.1.0`, `a76a4b0`); not pushed.

- **[Files]** Ember Peak, Glacier Peak and Red Canyon backgrounds, light
  and dark, copied byte-identical to `docs/design/scene-art/source/`
  (`ember/`, `glacier/`, `canyon/`; no `raw/`).
  - Each is 2172 × 2896, like Green; light and dark are the same size.
  - Batch 0's `volcanic/` draft moved to `source/archive/volcanic/` (with
    a README: the first Ember Peak draft).
  - `PROMPTS.md` on the Desktop is byte-identical to the repository's, so
    it is unchanged.
- **[Engineering] Theme check (`0f087dd`).** The first version failed five
  of the six; the images are aligned (START flags within 2 px), its Green-
  tuned detection was not. The check now verifies at Green's positions,
  and all seven pass (Green dark and the six new):

  | Image | Trail centre | Trail edges | Clearings (max) | Flag |
  |---|---|---|---|---|
  | Green dark | 100 % | 100 % | 0.53 | 0 px |
  | Ember light | 100 % | 100 % | 0.73 | 1 px |
  | Ember dark | 100 % | 100 % | 0.45 | 0 px |
  | Glacier light | 100 % | 100 % | 0.40 | 2 px |
  | Glacier dark | 100 % | 100 % | 0.24 | 2 px |
  | Canyon light | 100 % | 100 % | 0.40 | 3 px |
  | Canyon dark | 100 % | 100 % | 0.37 | 2 px |

  Thresholds: ≥ 99 %, ≥ 99 %, ≤ 1.0, ≤ 0.002 h (about 6 px). All four
  breaks fail (moved 8 and 20 px, scaled 1.5 %, C3 covered).
- **[G1]** The sources in the repository are now 82 MB, under the 100 MB
  mark.
- **[Product — for the owner, not decided] Names and images** (Batch 2's
  accuracy rule):
  - *Ember Peak:* basalt, a glowing crater, lava cracks. A small share of
    the lava pixels is close to the destructive red `#DC3232`: 11 % of
    them within ΔE2000 10 in light, 21 % in dark (redder there, median ΔE
    11.4). The Ember constraint in the side-tracks file asks the lava
    not to be close to it.
  - *Glacier Peak:* ice and snow. The ground is snow-covered all over; no
    falling snow is seen, but it may read as winter (the "no season cues"
    rule).
  - *Red Canyon:* red rock and mesas.

- **2026-10-02 — Batch 4, step 2: the three themes are in the app.**
  - **Assets:** `export_assets.py` with Green's settings (1536 px, q80).
    Green's own files are byte-identical.
    - Ember Peak 363.1 + 275.6 KB;
    - Glacier Peak 298.2 + 237.3 KB;
    - Red Canyon 345.6 + 276.7 KB;
    - 1.80 MB for the three; 2.43 MB for all four themes' backgrounds.
  - **Themes:** all four are ready, with their light and dark images.
    Rotation and names checked against the table and the side-tracks
    file: October 2026 Green Slope, November Ember Peak, December Glacier
    Peak, January Red Canyon. No difference.
    - The palettes now colour only the dots and the loading fill, so the
      three share Green's.
  - **Home:** `_loadClimb` resolves the month's theme
    (`resolveClimbMonthTheme`, which records the current month on its
    first view, per the Batch 2 note) and passes it to `MonthlyMountain`.
    If storage fails, the rotation's theme is shown and nothing is
    recorded.
  - **Flag (G4):** drawn in all four themes; the field stays.
  - The temporary "every month shows Green" note is removed from the code
    and the docs.
  - **Not yet:** the new themes have no dark-mode object gain (step 3), so
    their objects are drawn unfiltered in dark mode until then.
  - 1230 tests pass. Changed: the "only Green is ready" tests, and the
    November expectations (now Ember Peak). Added: each theme's image per
    mode, Home's theme per month (recorded, rotation fallback), the flag in
    every theme.

- **2026-10-02 — Batch 4, step 3: the dark-mode filter per theme.**
  - `export_objects.py` derives each theme's gain from its own
    backgrounds' clearings (`stage2/objects.json` `dark_gain`; the table
    has all four). Green's gain and the object assets are byte-identical.
  - Gains (R, G, B):
    - Ember 0.619 / 0.726 / 0.952;
    - Glacier 0.537 / 0.530 / 0.644;
    - Canyon 0.599 / 0.615 / 0.809.
  - At strength 0.5 every theme keeps its unreached state distinguishable
    (`batch4/dark_filter.txt`). On Glacier the reached cabin is 16.3 L*
    darker than the snow (recorded).

## 2026-10-02 (1.1.0 design side tracks — Batch 4 built, not on a device yet)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Renders:
`docs/design/scene-art/batch4/`, starting with `overview.jpg` (the four
themes side by side, light and dark, day 20 and the last day).

- **[Commits]**
  - `0f087dd`: the theme check, now at Green's positions.
  - `1be1d17`: the sources.
  - `42f8866`: the themes in the app.
  - `5b3d627`: the dark-mode gain per theme.
  - `8b615b9`: `CLIMB_DEBUG_THEME`.
  - Plus the renders and this docs commit.
- **[Renders]** The real Home at 375 pt, light and dark, days 1, 20 and
  the last (November 30, December and January 31), for the three new
  themes, plus Green Slope (October) in the overview.
  - *Seen:* on Red Canyon in light mode the orange flag on C6 stands on
    orange rock and is harder to pick out than in the other themes. For
    the device check.
- **[Size]** +1.80 MB of backgrounds (Ember 638.7 KB, Glacier 535.5 KB,
  Canyon 622.3 KB). The objects are shared, and the code change is a few
  KB. All four themes' backgrounds together are 2.43 MB.
- **[Tests]** 1235 passed (1206 before Batch 4). `flutter analyze` is
  clean.
- **[Visual — pre-release check]** November, December and January now
  show their own themes on Home. App Store screenshots and case-study
  images may differ by month.
- **[Open — owner]**
  - The device check of the three themes.
  - The Ember lava against the destructive red (dark mode).
  - Glacier's snow and the season rule.
  - Glacier's dark cabin.
  - Then merge approval.

## 2026-10-02 (1.1.0 design side tracks — Batch 4 device check; G10: Red Canyon's pennant is blue)

On branch `1.1.0-design`; not merged, not pushed.

- **[Device — owner]** Ember, Glacier and Red Canyon are right in both
  modes. The one problem: Red Canyon's orange pennant on C6 is hard to
  pick out on its orange rock in light mode.
- **[Product — owner] G10.** Only in Red Canyon the pennant is blue; the
  pole, the stones and the other themes stay. An outline was rejected:
  not enough at about 20 pt faded, and in every theme it would change
  themes that work.
- **[Engineering]** `export_objects.py` cuts the pennant by a colour
  threshold, applied to the flag only (hue 10–40°, saturation ≥ 0.72,
  value ≥ 0.40, the largest region).
  - Checked by eye: the whole pennant, shade included; not the pole or
    the stones.
  - It writes `summit_flag_pennant.webp` (3.3 KB) and
    `summit_flag_base.webp` (6.5 KB). Their alphas add up to the flag's.
  - The other object assets are byte-identical.
  - Red Canyon draws the base and the pennant through a shading-keeping
    recolour, both through the same G8 state and 0.5 dark filter.
    `ClimbTheme.flagPennantColor` is set for Red Canyon only.
- **[Measured]** ΔE2000 of the pennant against the rock around it, for
  the faded (day 30) and lit (day 31) flag (`batch4/flag_pennant.txt`):

  | Pennant | Light, faded | Light, lit | Dark, faded | Dark, lit |
  |---|---|---|---|---|
  | Dark blue `#1E4FA3` | 26.2 | 54.3 | 14.5 | 28.2 |
  | Mid blue `#2F7BD8` | 21.7 | 46.5 | 13.6 | 29.6 |
  | Cyan `#1FB5C9` | 19.0 | 41.7 | 16.4 | 46.1 |
  | Orange (≈ today) | 8.4 | 8.7 | 10.1 | 24.7 |

  The default is cyan `#1FB5C9`, the best in the weakest shot.
  `ClimbThemes.redCanyonPennant` changes it.
- **[Renders]** `batch4/flag_red_canyon_*.jpg` and `flag_overview.jpg`:
  Red Canyon at 375 pt, light and dark, days 30 (faded) and 31 (lit),
  with the cyan pennant. 1250 tests pass; `flutter analyze` is clean.

- **2026-10-02 — Batch 4 verified on the owner's device (Ember Peak, Glacier Peak and Red Canyon right in both modes; Red Canyon's cyan pennant, G10, easy to pick out in light mode) and merged into `1.1.0`** by fast-forward to `d403e3f` (no merge commit); 1250 tests green on `1.1.0`, `flutter analyze` clean.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 decisions M1–M9; Batch 0 started)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date,
both at `31cc1d6`); not pushed. Docs only. Full text and reasons:
`docs/1.1.0-design-side-tracks.md`, "Batch 6 — month transition".

- **[Product — owner] M1 trigger.** The month card shows on the new
  month's first Home open, before anything else. *Rejected:* after the
  first Daily Test (the changed mountain and the avatar back on START
  would go unexplained); a delayed card over a visible Home (reads as a
  flicker).
- **[Product — owner] M2 new user.** No card; on the first Home open,
  once, a zoom from the whole mountain (K-c) to the avatar on START. To be
  confirmed against the first-launch flow after the Batch 0 report.
- **[Product — owner] M3 variants.** A summary card if the previous
  calendar month has at least one step, otherwise a fresh-start card
  (avatar, warm, no numbers, a clean start rather than "we missed you").
  One card whatever the number of skipped months, for the month the user
  is in. Mid-month return card parked for 1.2.
- **[Product — owner] M4 form.** A bottom sheet over Home, which shows
  dimmed in the K-c framing.
- **[Product — owner] M5 content.** Last month's name, the medal (no row
  if none), steps n / N, points, a near-miss line under a threshold (never
  after Gold; threshold chosen from the Batch 0 numbers), the new month's
  theme name, one button. A detailed-statistics button and a premium
  monthly report parked for 1.2.
- **[Product — owner] M6 zoom.** After the sheet closes, a short pause,
  then a zoom from K-c to the daily framing. Home takes touches
  throughout; a tap on the mountain card jumps to the last frame. Button,
  swipe down and tap outside all count as "seen". Duration chosen on a
  device from three values. Reduce Motion: a short cross-fade instead.
  The card's "seen" is recorded on dismissal (a card open when the app is
  closed comes back); the zoom's when it starts (it never plays twice).
- **[Product — owner] M7 measurement.** Three events: card shown
  (`theme_id`, variant, tier, near-miss line shown), card dismissed
  (method, time open), zoom ended (completed / skipped / Reduce Motion;
  month change / first open). Names not fixed.
- **[Product — owner] M8 Batch 5.** Batch 6 goes first, with today's
  medals; the card reads tier, thresholds and image from the medal system
  (no hard-coded numbers, no copied image). Batch 5's device checklist
  gains "month card with the new medals".
- **[Product — owner] M9 debug.**
  `CLIMB_DEBUG_MONTH_CARD=<summary_gold|summary_none|summary_near|fresh|first_run>`,
  debug builds only (`kDebugMode`), replays sample data on every launch
  and hot restart, never reads or writes the stored "seen" records. The
  real trigger is tested with an injected clock.
- **[Docs]** The side-tracks file's "Month transition card" and
  "Measurement" sections point to M1–M9, which list what they replace:
  cases (a)/(b) become the two variants; the card events become M7; the
  "card comes last" order under the one-time opening motion is replaced
  by M1. Open for the report: the button's label and action, and whether
  the [N] goal line and the tagline stay.
- **[Roadmap]** Parked for 1.2: a monthly learning report (premium
  candidate, entered from the month card) and a mid-month return card.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 Batch 0, step 2: the plaque's corners rounded, not on a device yet)

On branch `1.1.0-design`; not merged, not pushed. The one product-code
change of Batch 6's Batch 0 (owner's request).

- **[Design]** The "Mountain of Learning" plaque keeps its "<=>" trail
  sign silhouette; all six corners, the two points included, are rounded.
- **[Engineering]**
  - The card radius is now one constant, `appCardRadius` (20 pt,
    `lib/theme.dart`), used by `CardThemeData` and by `ClimbCard`'s frame
    (`ClimbCard.frameRadius`); the frame had its own literal 20.
  - The plaque's radius is derived from it:
    `frameRadius × ClimbCard.plaqueRadiusShare`, **the one setting** to
    try on a device; 0.4 for now, so 8 pt.
  - `TrailSignBorder` (was the private `_TrailSignBorder`) rounds each
    corner with a tangent arc and fits a corner down only where the arc
    would take more than half of an edge, so the silhouette holds at any
    share. Text padding, the opaque chips and the plaque's place on the
    frame line are unchanged.
- **[Measured]** (`docs/design/batch6/plaque/plaque_numbers.txt`) The
  plaque is 34 / 36 / 38 pt tall at Small / Medium / Large; 8 pt fits
  every corner unchanged at every size; each point moves in by 2.05 pt.
  Above a share of 0.70 (Small) to 0.79 (Large) the points would be drawn
  smaller than asked.
- **[Renders]** `docs/design/batch6/plaque/plaque_before_after.jpg` and
  `cards_before_after.jpg`: the real Home at 320 / 375 / 430 pt, light and
  dark, day 15, before (`ac6c900`) and after.
- **[Tests]** 1253 pass (3 new: the radius is derived from the frame's,
  which is the app's card radius; the rounded outline keeps the sign's
  extent and pulls the points in by r (1 / sin(half) − 1); a too-large
  radius is fitted to half the edge). No golden files exist; none
  changed. `flutter analyze` clean.
- **[Visual — pre-release check]** The plaque shows on Home in App Store
  screenshots and case-study images.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 Batch 0 report written; waiting for the owner)

On branch `1.1.0-design`; not merged, not pushed. Report:
`docs/design/batch6/batch0-report.md`; renders and numbers in the same
folder. Nothing of Batch 6 is built.

- **[Commits]** `ac6c900` (M1–M9 in the docs), `7642fe3` (the plaque's
  rounded corners, the only `lib/` change), `e2bf3b0` (measuring tools and
  outputs), plus this report.
- **[Measured — main findings]**
  - The default bottom sheet covers the whole mountain window at
    320 × 568, and all but 0–27 pt of it at 375 × 812 (summary card), with
    Home at its scroll top. Scrolled so the climb card is at the top first,
    44 % / 69–76 % / 86–87 % of the window shows at 320 / 375 / 430.
  - The fullest summary card (321–344 pt) does not fit the 271.5 pt room
    at 320 × 568 and scrolls; it fits at 375 and 430 at every text size.
    The fresh-start card fits everywhere. No overflow in 72 renders.
  - K-c is only 1.21× / 1.43× / 1.64× smaller than the daily framing at
    320 / 375 / 430 pt and leaves 12.8 / 39.4 / 64.4 pt side bands.
  - Rule v1 thresholds for 28–31 days; near-miss candidates ≤ 5, ≤ 10 and
    ≤ 5 % of the maximum show on 6–7 %, 13–14 % and 19–20 % of each tier
    band. Real score distribution not measured.
- **[Found in the code]**
  - Last month's medal is frozen at launch / resume without Home waiting;
    the card path should call the idempotent finalization itself.
  - `one_time_flags` has only a claim operation and one key; "seen" needs
    a read method and per-month keys.
  - Next tier and gap are not in `MonthlyMedalRules`; a small pure
    function covers it.
  - Debug builds send events to the production Firebase project (no
    build-mode gate); a debug replay would pollute the card events.
  - `CLIMB_DEBUG_MONTH_CARD` under `kDebugMode` cannot trigger the zoom in
    the profile build its performance has to be measured in.
- **[Open — owner]** Q1–Q11 in the report (§11): plaque radius reading,
  near-miss limit, the button, the old card's [N] line and tagline, sheet
  room, K-c bands, Daily Test during the zoom, profile builds, debug
  events and the developer-traffic filter, event names, first-run order.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 decisions M10–M20; build started)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date);
not pushed. Owner's answers to the Batch 0 report's §11; full text and
reasons in `docs/1.1.0-design-side-tracks.md`, "Decisions after Batch 6's
Batch 0".

- **[Product — owner]**
  - M10: Home scrolls the climb card into view before the sheet opens;
    the summary card is compacted for 320 × 568, or the scroll stays as a
    written-down flaw.
  - M11: K-c side bands in one colour per theme and mode, measured from
    the image's edge (rejected: the window's fill, a blurred copy).
  - M12: one button, "See the mountain", only closes the sheet.
  - M13: no [N] goal line; the tagline only on the fresh-start card.
  - M14: first run: zoom → hop → Premium, never stalling.
  - M15: near-miss line at a gap of 5 points or less; one constant; never
    at Gold; the gap as a number, no "one more day".
  - M16: four zoom outcomes; opening the Daily Test is its own.
  - M17: `CLIMB_DEBUG_MONTH_CARD` also in profile builds.
  - M18: the debug replay sends no events; an opt-in define for DebugView.
  - M19: the three events with their parameters; `theme_id` on the Daily
    Test start (`mode_selected`, `mode = daily_test`).
  - M20: the card freezes last month's medal itself; a read method and
    per-month keys for `one_time_flags`; a next-tier function as the
    card's only source.
- **[Plaque — owner]** `plaqueRadiusShare` goes from 0.4 to 0.7 (14 pt).
- **[Docs]** `analytics-plan.md`: the card events of 2026-09-26 replaced
  by M19, with the differences from Batch 0 §8; still planned, not built.
  `roadmap.md`: the Firebase developer-traffic filter under the 1.1.0
  release checklist (not verified, most likely not set up); Batch 5's
  device checklist gains the month card with the new medals and a review
  of the near-miss threshold.

- **2026-10-02 — Batch 6 step 2: the plaque's share 0.4 → 0.7 (14 pt), owner.**
  `ClimbCard.plaqueRadiusShare` is 0.7. Measured
  (`docs/design/batch6/plaque/plaque_numbers.txt`): 14 pt fits every
  corner unchanged at Small / Medium / Large (Small's limit is 0.70, so
  0.7 is at its edge); each point moves in by 3.58 pt. Comparison of 0.4 /
  0.7 / 1.0 at 375 pt, light and dark:
  `docs/design/batch6/plaque/plaque_shares.jpg` (made through a new
  debug-only `ClimbCard.debugPlaqueRadiusShareOverride`, like
  `ClimbSavePoints.debugDarkFilterStrengthOverride`, and the render tool's
  `DESIGN_MEASURE_PLAQUE_SHARE`). 1255 tests pass (2 new).

- **2026-10-02 — Batch 6 step 4: the zoom (not on a device yet).**
  - `lib/widgets/monthly_climb/climb_zoom.dart`: `ClimbOverview` (K-c: the
    image fitted to the 350 pt height, centred; its transform to the daily
    layer) and `ClimbZoomController` (hold K-c; then the claim, a 0.3 s
    pause and a 1.8 s zoom, `duration` and `pause` named constants;
    Reduce Motion a 250 ms cross-fade; `skip`, `dailyTestOpened`; four
    outcomes, M16). A run always completes (skip, Daily Test, "already
    played", dispose), so a chain waiting on it never stalls.
  - `MonthlyMountain` draws the scene once in the daily framing behind a
    `RepaintBoundary`; during a zoom only a `Transform` above it changes.
    Tested: the boundary is not repainted across the zoom's frames (its
    symmetric paint count stays); only the layer is reused.
  - The month and step chips fade in over the zoom's last 15 % (they cover
    the top of the image in K-c).
  - M11: band colours per theme and mode measured from the images' side
    edges (`tool/scene_art/kc_band_colors.py`,
    `docs/design/batch6/kc_bands.txt`) into `ClimbTheme`; seam ΔE2000
    (edge rows to the band colour) median 5.9–12.0. The vertical-gradient
    alternative is only a render: `docs/design/batch6/kc_bands_430_light.jpg`.
  - Home: tap on the climb card during a run skips it; opening the Daily
    Test or its result jumps it to the end (M16).
  - First run (M2, M14): the Home that replaces the first-launch flow
    holds K-c from its first frame; zoom → Day-0 step → paywall. Tested:
    the order; a tap skip; the Daily Test result opened during the zoom
    (after it closes, the step and the paywall follow); Reduce Motion.
    Flag `first_run_zoom` claimed when it starts; the debug onboarding
    reset clears it.
  - Found and fixed while testing: starting a run and choosing the
    cross-fade did not notify Home, so tap-to-skip was off and Reduce
    Motion showed the zoom.
  - Three existing first-launch tests changed on purpose: the hop now
    comes after the zoom (observed over 200 frames, not 100), and the
    claimed flags include `first_run_zoom`.

- **2026-10-02 — Batch 6 step 5 stopped at its stop condition (owner's
  rule): nothing of the month card is built.**
  - Measured (`docs/design/batch6/scroll/scroll_check.txt`, renders in
    `scroll_overview.jpg`): with M10's scroll (the climb card at the top
    of the list), the Today card, the Daily Test's entry, is **entirely
    off screen at 320 and 375 pt** at every text size (0 pt of 113–129 /
    96–108 pt). At 430 pt the list cannot scroll that far, and 30–58 pt of
    it show.
  - Two other scrolls measured for the owner's decision:
    - `today` (the Today card at the top): the whole entry shows; the
      window above Batch 0's summary sheet is 4–9 % at 320 pt, 34–45 % at
      375, 65–76 % at 430;
    - `peek` (the Today card's last 56 pt show): 24–25 % / 49–56 % /
      67–68 %.
  - These use Batch 0's fullest summary prototype; a compacted card (M10)
    is shorter, so more of the window would show. Not measured yet.
  - Waiting for the owner. Steps 5–8 not started.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 decision M21; the rest of the build resumes)

On branch `1.1.0-design` at `d98c083`; not pushed.

- **[Product — owner] M21 (corrects M10).** Before the month card opens,
  Home scrolls until the Today card's last 56 pt still show. *Why:* with
  the climb card at the top the Daily Test's entry is off screen at 320
  and 375 pt (`d98c083`), which breaks reaching the Daily Test during the
  zoom. *Rejected:* the climb card at the top; the Today card at the top
  (4–9 % of the mountain at 320 pt). *Known flaw:* at 320 pt about a
  quarter of the mountain shows with the sheet open.
- **[Product — owner] Accepted deviations:** `theme_id` only on
  `mode_selected` (`daily_test`), derivable from the date elsewhere (global
  calendar); no first-run zoom if the first-launch flow is quit half way;
  a covered Home pauses the zoom, with no extra outcome.

- **2026-10-02 — Batch 6 step B: the month card (not on a device yet).**
  - `lib/widgets/month_card_sheet.dart`: `MonthCardSheet` (summary and
    fresh start) and `showMonthCard`, which reports how it was closed:
    button, drag or barrier (where the last pointer went down: on the
    sheet or outside it). Its own drag handle, so the sheet's top is the
    content's top.
  - Summary: "Your {Month} climb"; the medal row (the shared
    `MedalBadge`, now Profile's too; no row without a medal); "n / N
    steps"; points; "Just {gap} points from {Tier}" from
    `MonthlyMedalRules.nearMiss`; "Next: {Month} · {Theme}"; "See the
    mountain". Fresh start: the user's avatar beside "A new mountain
    awaits" and the theme name; the tagline; "Your avatar is ready at the
    start."; the same button; no numbers.
  - `lib/widgets/medal_badge.dart`: Profile's medal circle made public
    (M8); Profile looks the same (its tests unchanged).
  - Home: the card is decided inside the climb load, before the new
    month's mountain is drawn, so the mountain is first drawn in K-c behind
    it (M1); it opens once Home is visible, the launch splash has gone and
    no Daily Test runs. Before it opens, Home scrolls until the Today
    card's last 56 pt show (M21, `HomeScreen.monthCardTodayPeek`). Any
    close records "seen" and starts the month-change zoom (flag
    `month_zoom:YYYY-MM` claimed as it starts). Never on the first run's
    Home (M2).
  - **Measured** (`docs/design/batch6/card/month_card_real_numbers.txt`,
    renders in the same folder; light and dark identical):

    | Card | Screen | Sheet (share) S / M / L | Scrolls | Mountain above the sheet S / M / L |
    |---|---|---|---|---|
    | Summary | 320 × 568 | 294 / 302 / 311 pt (52–55 %) | no | 32 / 30 / 27 % |
    | Summary | 375 × 812 | 328 / 336 / 345 (40–42 %) | no | 85 / 82 / 79 % |
    | Summary | 430 × 932 | 328 / 336 / 345 (35–37 %) | no | 100 % |
    | Fresh | 320 × 568 | 247 / 280 / 294 (43–52 %) | no | 46 / 36 / 32 % |
    | Fresh | 375 × 812 | 260 / 291 / 303 (32–37 %) | no | 100 / 95 / 91 % |
    | Fresh | 430 × 932 | 260 / 264 / 269 (28–29 %) | no | 100 % |

    The Today card's last 56 pt show in every case (58.4 pt at 430 /
    Small, where the list ends). The avatar on START shows above the sheet
    at 430 pt (both cards) and at 375 pt for the fresh card only. No
    overflow in the 36 renders. The first fresh layout (avatar above the
    title) scrolled at 320 pt Medium and Large (307 / 352 pt against 319.5
    pt); the avatar now sits beside the title.
  - **Tests** (`test/month_card_test.dart`, 16): variants end to end
    (summary; no medal → Bronze gap; Gold → no line; a gap of 6 → no
    line; fresh with no digits; no card for a user new this month); the
    three closes each record "seen" and start the zoom; `showMonthCard`
    reports button / drag / barrier; a card open when the app is closed
    shows again, and not after it is closed; after closing, the Daily
    Test entry shows at least 56 pt and a tap on it opens the test during
    the zoom, at 320, 375 and 430 pt.
  - *Seen in a test, not a product finding:* `DailyTestScreen` overflows
    at 320 × 568 under the test font (Ahem, wider than the app's), which
    is why the entry test checks that the route was pushed rather than
    laying the screen out. Not checked with the real font.

- **2026-10-02 — Batch 6 step C: the events (not seen in DebugView).**
  `month_card_shown`, `month_card_dismissed`, `month_zoom_ended` (M19)
  and `theme_id` on `mode_selected` when `mode = daily_test`
  (`docs/analytics-plan.md`, "Month transition"). `open_ms` counts only
  foreground time, through a test clock
  (`HomeScreen.monthCardClockForTesting`): measured on the first try with a
  plain `Stopwatch`, which test time does not move. A zoom that had already
  played (its flag claimed) sends nothing. Tests: each event's exact keys;
  each once on Home; `button` / `drag` / `barrier`; `completed` /
  `skipped` / `reduce_motion` / `daily_test_opened` on the month change
  and on the first run; the limits test covers 20 events.

- **2026-10-02 — Batch 6 step D: `CLIMB_DEBUG_MONTH_CARD` (not on a device yet).**
  `lib/widgets/monthly_climb/climb_debug_month_card.dart`. Applies when
  `!kReleaseMode` (debug and profile, M17; the two older defines stay
  `kDebugMode`). Home replays it once per Home, so on every launch and hot
  restart, not on resume; the samples come from `MonthlyMedalRules`
  (Gold + 12; Bronze − 33; Gold − 5 for the near-miss line). The replay
  never asks storage for the card, never reads or writes a "seen" record
  (the zoom claims nothing), and sends no `month_*` event unless
  `CLIMB_DEBUG_MONTH_CARD_EVENTS=true` (M18). `first_run` plays the first
  run's zoom through the same chain. With `CLIMB_DEBUG_THEME` the card
  names that theme; with `CLIMB_DEBUG_DAY` the zoom ends on that step.
  Tests (`test/climb_debug_month_card_test.dart`, 15): the release / debug
  truth table; samples; each value on Home with no flag access recorded and
  no event; replay on a new Home, not on resume; the combination with the
  other two defines; the events opt-in. README: a new "Monthly Climb debug
  defines" section (the two older defines were only in this log before).
  The card's test harness moved to `test/support/month_card_support.dart`.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 built, awaiting device verification)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed.

- **[Commits]** `6fbf2a9` (M10–M20), `89be9a7` (plaque 0.7), `b9f7d88`
  (detection, flags, next tier), `94d9a88` (zoom, first run), `d98c083`
  (step 5's stop measurement), `08f4680` (M21), `ada478b` (month card),
  `fe47227` (events), `d69463f` (debug define), and this closing commit.
- **[Tests]** 1335 pass (1250 before Batch 6); `flutter analyze` clean.
- **[Open — owner]** The zoom's duration (1.2 / 1.8 / 2.5 s); single band
  colour or vertical gradient; the 320 pt flaws (a quarter to a third of
  the mountain above the sheet; START under the sheet); performance on a
  device (not measured); DebugView and registering the new parameters;
  the device checklist; then merge approval.
- **[Visual — pre-release check]** The plaque's rounder corners and the
  month card may appear in App Store screenshots and case-study images.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 device check; M22: blurred K-c bands)

On branch `1.1.0-design` at `d723917`; not pushed.

- **[Device — Ahmet, iPhone 14 Plus]** The five `CLIMB_DEBUG_MONTH_CARD`
  states work. The zoom stays at **1.8 s**. The plaque at 0.7, the fresh
  card's avatar beside the title and the cards' copy are accepted. The
  single-colour K-c bands are not liked: on Green Slope they read as a
  flat greenish strip.
- **[Product — owner] M22 (replaces M11).** The bands show a pre-made
  blurred copy of the image. *Rejected:* a live blur (computed on every
  frame of the zoom).
- **[Accepted — owner]** The 320 pt flaws are known flaws (only while the
  sheet is open); `open_ms` counts only foreground time.
- **[Performance]** Not measured with DevTools; no stutter was reported on
  the device. Not a measurement.
- **[Replaced by M22]** The single-colour bands of Batch 6 step 4
  (`tool/scene_art/kc_band_colors.py`, `docs/design/batch6/kc_bands.txt`,
  `.json`, `kc_bands_430_light.jpg`) stay as a record.

- **2026-10-02 — Batch 6, M22: the blurred K-c backdrop (not on a device yet).**
  - `tool/scene_art/export_blur.py`: from each full-resolution source, a
    192 × 256 px Lanczos copy, a Gaussian blur of sigma `STRENGTH` × width
    (the one setting: 0.03, so 5.76 px), WebP quality 70. Eight assets,
    `assets/climb/<theme>/background_<mode>_blur.webp`, **12.0 KB in all**
    (1.1–1.8 KB each; `docs/design/batch6/blur/blur_assets.txt`).
  - `ClimbTheme.kcBackdropFor` names it; `MonthlyMountain` draws it, only
    during a zoom, inside the scaled scene layer behind the sharp image, at
    `ClimbOverview.backdropRect`: exactly the window at K-c (cover fit). No
    run-time blur. The daily framing is unchanged (the backdrop lies
    outside the image's bounds and is not drawn without a zoom). In dark
    mode it is the dark image's blur; the object filter is untouched.
  - **Replaced by M22:** `ClimbTheme.kcBandLight` / `kcBandDark` /
    `kcBandFor` removed; the window's fill is the palette's `sky` again.
    `tool/scene_art/kc_band_colors.py` and its outputs stay as a record.
  - `check_theme.py --blur`: each of the eight exists and matches what
    `export_blur.py` makes now from its source (same bytes, or pixels
    within 2). All eight pass (`blur_check.txt`). Break check on a backed-up
    copy: Ember's dark backdrop replaced by the "strong" candidate failed
    (max pixel difference 36); restored byte-identical, passes again.
  - **Renders:** `docs/design/batch6/blur/blur_430_light.jpg` and
    `blur_430_dark.jpg`, K-c at 430 pt with the sheet closed, four themes,
    strengths light 0.015 / medium 0.03 (in the product) / strong 0.06.
  - **Seam (reported, nothing added):** the sharp image's edge stays a
    visible hard line against the backdrop at every strength. CIEDE2000
    across the edge (4 px each side, row by row; median / 95th percentile,
    worse side; `blur_seam.txt`): medium 8.3–14.6 / 19.0–44.6; light
    8.9–15.4; strong 7.7–13.4. A stronger blur lowers it only a little.
  - Tests: the backdrop is inside the scene's repaint boundary and covers
    the window at K-c exactly; none without a zoom; no `ImageFiltered` or
    `BackdropFilter` in it; the eight assets bundled, 192 × 256, under
    4 KB. The zoom's "scene not repainted" test stays green. 1343 tests
    pass.

- **2026-10-02 — Batch 6: the month card measured at 375 × 667 (iPhone SE).**
  The real card on the real Home after the M21 scroll, both cards, three
  text sizes, light and dark (identical)
  (`docs/design/batch6/card/month_card_real_numbers_375x667.txt`, renders
  in `overview_375x667.jpg`, with the M22 backdrop):

  | Card | Sheet S / M / L | Scrolls | Mountain above the sheet S / M / L | Today card's last 56 pt |
  |---|---|---|---|---|
  | Summary | 294 / 302 / 311 pt (44–47 %) | no | 61 / 58 / 55 % | on screen |
  | Fresh | 226 / 257 / 269 pt (34–40 %) | no | 80 / 71 / 67 % | on screen |

  No overflow. The avatar on START (in K-c) is under the sheet with both
  cards; known, like at 320 pt. Nothing changed.
  - *Note:* the step B renders for 320 / 375 × 812 / 430 pt in the same
    folder were made before M22 and show the single-colour bands; their
    numbers do not depend on the bands.

## 2026-10-02 (1.1.0 design side tracks — Batch 6: blurred bands built; awaiting their device check)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed.

- **[Commits]** `56b0edf` (M22 and the device check in the docs),
  `94ef852` (the blurred backdrop), `cbcb590` (the 375 × 667 measure),
  and this closing commit.
- **[Status]** Batch 6 awaits device verification of the blurred K-c
  bands only (and their strength). Everything else was checked on the
  device (iPhone 14 Plus). Performance not measured.
- **[Tests]** 1343 pass; `flutter analyze` clean.

## 2026-10-02 (1.1.0 design side tracks — Batch 6 done; merged into 1.1.0)

- **[Device — Ahmet, iPhone 14 Plus]** The blurred K-c bands approved, as
  seen on **Green Slope in dark mode only**. The other three themes and
  light mode were verified in renders only
  (`docs/design/batch6/blur/blur_430_light.jpg`, `blur_430_dark.jpg`),
  not on a device. Strength stays medium (0.03). The seam between the
  sharp image and the backdrop (CIEDE2000 median 8.3–14.6) is accepted as
  a known small flaw.
- **[Done]** Batch 6 is done. Everything else was device-checked earlier
  the same day (the five debug states, the 1.8 s zoom, the plaque at 0.7,
  the cards).
- **[Still open]**
  - frame times and memory: not measured on a device (no stutter was
    reported, which is not a measurement);
  - the three events and `theme_id`: not yet seen in DebugView, not
    registered;
  - at 320 pt and 375 × 667 the avatar on START is under the open sheet;
  - if the first-launch flow is quit half way, the first run's zoom does
    not play;
  - the Firebase developer-traffic filter (release checklist).
- **[Next]** Batch 5 (medals); its checklist keeps "the month card with
  the new medals" and "review the near-miss threshold".
- **[Merge]** `1.1.0` fast-forwarded to `1.1.0-design` (the commit
  carrying this entry); see the roadmap.

## 2026-10-02 (1.1.0 design side tracks — Batch 5 decisions N1–N14; Batch 0 started)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date,
both at `8301088`); not pushed. Docs only. Full text and reasons:
`docs/1.1.0-design-side-tracks.md`, "Batch 5 — medals, save point names,
the C5 signpost". The owner's prompt numbered them R1–R14; they are
recorded as N1–N14 because R1–R6 already name the Batch 3b report's items.

- **[Product — owner] N1 medal identity: per theme.** Each medal is
  composed ahead of time from the tier's body, the theme's mountain and
  stars on the rim (Gold 3, Silver 2, Bronze 1): 4 themes × 3 tiers = 12
  images. *Rejected:* three generic medals (the collection repeats);
  twelve separate generations (style drift); a written ribbon (unreadable
  small). Stars sharp, golden, dark-edged (a soft cream star was lost on
  Silver). Silver and Bronze are recoloured from the Gold body, same
  geometry. Replaces "one body + emblem + month label, 7 layered assets".
- **[Product — owner] N2 Welcome badge.** The same body in beige, a grey
  stone mountain with an orange START flag, an orange ribbon with
  "WELCOME" (Poppins Bold, SIL OFL 1.1, baked in), no stars.
- **[Product — owner] N3 production.** `tool/medals/build_medals.py`
  composes the images from `docs/design/medals/source/`; the app picks a
  finished image and never layers one. Composed PNGs are not committed;
  the app's assets are produced by the tool.
- **[Product — owner] N4 thresholds unchanged** (25 / 50 / 75 %, rule
  v1). *Why:* no user score distribution yet; the rule is versioned.
- **[Product — owner] N5 no proration** for a late starter. 1.2: a
  "reachable tier" hint.
- **[Product — owner] N6 save point names**, the same in every theme:
  tent "First Camp", cabin "Halfway Hut", fountain "Mountain Spring",
  campfire "High Camp", flag "Summit". When the avatar arrives and the
  object comes alive, an opaque name label shows above it, stays briefly
  and fades; no tap; kept inside the card; no animation under Reduce
  Motion; no day count. *Rejected:* a snackbar (covers Home's bottom
  items), a popup (interrupts). 1.2: tap a save point to see its name.
- **[Product — owner] N7 parked for 1.2:** a save point earning a "rest
  day".
- **[Product — owner] N8 tier celebration** the moment the score crosses
  a threshold: medal image and confetti, reusing the Welcome badge's
  celebration layout; once per tier per month; one tap moves on; no
  confetti under Reduce Motion. The month card still sums up the month.
- **[Product — owner] N9 same day:** the celebration first, then on Home
  the avatar's step and the save point label (exact order after the
  report).
- **[Product — owner] N10 collection:** each month with its own theme's
  medal; "Gold unlocks Bronze and Silver" stays; unearned medals faded
  (opacity 0.5, saturation 0.6), no new image.
- **[Product — owner] N11 C5 signpost** (dark wood, no lettering, arrow
  up-left): decoration, not a save point; no name or label; always lit.
  Changes G4's "C5 stays empty". *Why:* the empty clearing looked
  unfinished; a save point there would crowd the last five steps (C5 is
  reached on step 26 of 28, 29 of 31). It can become a save point later.
- **[Product — owner] N12** two new events: a save point reached, a tier
  becoming certain; names after the report. **N13** a `CLIMB_DEBUG_*`-style
  setting to play the celebration and the label on a device. **N14** no
  Home shortcut to the medals in 1.1.0.
- **[Known limits]** Stars unreadable below 48 px and "WELCOME" below
  96 px; the weakest colour pair is Red Canyon's mountain on Bronze; Ember
  Peak's smoke is partly behind the stars; the medals on a dark background
  are not yet checked on a device.
- **[Roadmap]** Parked for 1.2: the reachable-tier hint (N5), tapping a
  save point for its name (N6), the rest day (N7).

## 2026-10-02 (1.1.0 design side tracks — Batch 5 Batch 0 report written; waiting for the owner)

On branch `1.1.0-design`; not pushed. No `lib/` or `assets/` change.
Report: `docs/design/batch5/batch0-report.md`.

- **[Commits]** `2ddef83` (N1–N14), `4a53de9` (the owner's inputs, hashes
  verified; `build_medals.py` unchanged, 13 medals, byte-identical runs),
  `065d879` (tools and outputs), and this report.
- **[Measured]** The Day-0 Welcome card is 980–1954 pt below the fold
  when it appears, on every screen; N6's label above its object overlaps
  the arriving avatar in 43 of 45 cases (above object and avatar: none);
  the month card's 40 pt medal is below the stars' 48 floor, a 48 pt disc
  makes it scroll 2.2 pt at 320 × 568 Large; the signpost fits C5 at
  ratio 0.95 only (tent-sized), ΔE2000 ≥ 14.2 from the ground in every
  theme and mode; C5 is reached on step 26 of 28 and 29 of 31, as N11
  says; source images total 97.51 MB (G1: 100 MB).
- **[Open — owner]** Thirteen questions in the report's §9 (celebration
  place, label placement and timing, month card medal size, Profile
  layout, events, debug define, assets, signpost size, OFL text, G1).
- **[Tests]** 1343 pass; `flutter analyze` clean.

## 2026-10-03 (1.1.0 design side tracks — Batch 5 decisions N15–N26; build started)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date at
`8301088`); not pushed. Full text and reasons:
`docs/1.1.0-design-side-tracks.md`, "Decisions after Batch 5's Batch 0".

- **[Product — owner] N15** the celebration is an overlay over the result
  screen, opened when the test is saved; medal and confetti at the
  opening; one tap closes it; no confetti under Reduce Motion. The Welcome
  badge moves into it; the old card under the results goes. *Why:* that
  card sat 980–1954 pt below the fold and its confetti was the exit.
- **[Product — owner] N16** the month card's medal disc is 48 pt; the
  2.2 pt it adds at 320 × 568 Large comes from the card's gaps or is a
  known flaw; the card gets last month's theme.
- **[Product — owner] N17** Profile: one row per month, the running month
  on top marked in progress, tiers lit as they become certain; the Gold
  ladder and N10's faded look stay.
- **[Product — owner] N18** signpost at the rule's 0.95; the theme check
  verifies it touches no trail in the four themes; the wood is mid brown,
  not dark (corrects N11).
- **[Product — owner] N19** the label above the object and the avatar,
  below the top band where it would touch it; 200 ms / 2.5 s / 400 ms,
  3 s without animation under Reduce Motion. *Rejected:* above the object
  only (43 of 45 cases covered the avatar's head).
- **[Product — owner] N20** readability floors in pt. **N21** events
  `save_point_reached`, `medal_tier_reached`, `tier` reused, both with
  `theme_id`. **N22** `CLIMB_DEBUG_MILESTONE`, eight values, debug only.
  **N23** assets 384 px WebP q90 (512 above a 128 pt medal). **N24** no
  new record for "once per month"; a late completion of an
  already-finalized month is not celebrated and shows no label. **N25**
  sources 97.51 MB, G1 looked at before the next theme. **N26** the OFL
  text beside the font.

## 2026-10-03 (1.1.0 design side tracks — Batch 5 built, awaiting device verification)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed.

- **[Commits]** `a2c0036` (N15–N26), `1f3b076` (assets), `248f799`
  (medal widget, month card), `a4b0208` (Profile), `896e83a`
  (celebration), `051cdbf` (names, label, signpost), `efd3308` (events),
  `740d686` (debug define), and this closing commit.
- **[Assets]** 13 medals, 384 px WebP q90, 374.2 KB
  (`tool/medals/export_medal_assets.py`; `--check` compares them with
  the sources); the signpost, 10.0 KB. Tracked `assets/` 3932.2 →
  4316.4 KB (+384.2 KB, +9.8 %). 384 px because the largest medal drawn,
  the celebration's 112 pt disc, needs a 126 pt canvas (≤ 128 pt, N23).
- **[Built]**
  - `MedalBadge` draws the composed image (theme × tier, or Welcome); the
    caller gives the disc; the stars' room is inside the widget; unearned
    faded 0.5 / 0.6.
  - Month card (N16): last month's theme (`MonthCardData.previousTheme`),
    a 48 pt disc; the gaps around the medal row 10 → 8 pt. Measured with
    the real card: the summary card +6.7 pt everywhere, no scrolling at
    320 × 568 (317.7 of 319.5 pt at Large), 375 × 812, 430 × 932 and
    375 × 667; the fresh card unchanged (`docs/design/batch5/card/`).
  - Profile (N17): one row per month in its own theme, the running month
    on top marked in progress with tiers lit as they are crossed;
    finalized months keep their frozen tier; themes read from
    `climb_month_themes` (`StorageService.getClimbMonthThemes`), Green
    Slope for a past month without a row.
  - Celebration (N15, N24): a layer over the result screen when the save
    lands, medal and confetti at the opening, one tap closes it; under
    Reduce Motion no fade and no confetti. The Welcome badge moved into
    it; the old card under the results is gone. "Start my climb" is
    unchanged (label, its own confetti, then Home), so the first-day
    chain keeps its order: celebration → results → Start my climb → Home
    → zoom → step → Premium (an end-to-end test). Detection
    (`ClimbMilestones`): the set's month after the save minus this
    completion; nothing for a month already finalized.
  - Save points (N6, N19): names; the label above the object and the
    avatar's art, 200 ms / 2.5 s / 400 ms (3 s without animation under
    Reduce Motion); below a chip it would touch; none during a zoom or on
    mount. The C5 signpost drawn always lit, no name, no label.
  - Events (N21): `save_point_reached`, `medal_tier_reached` (both with
    `theme_id`, `tier` reused), from the result screen after the save.
  - Debug (N22): `CLIMB_DEBUG_MILESTONE`, eight values, debug builds only.
- **[Measured]**
  - Label on the real Home (`docs/design/batch5/labels_real/`): 34 of 45
    light cases touch nothing; High Camp overlaps the unlit flag's box at
    every width; Summit at 320 pt Medium / Large moves below the month
    chip and then covers 60 / 78 % of the avatar art's box.
  - Signpost (`check_theme.py --signpost`): Green and Ember touch no
    trail; Glacier light 36 px, Glacier dark 69 px and Canyon dark 5 px
    at 2172 px graze the trail's edge (at most 2.7 pt² on a 430 pt
    phone). N18 expected none: reported, the ratio kept at 0.95.
  - Celebration card 261–316 pt tall, with at least 106 pt above it at
    320 × 568 (`docs/design/batch5/celebration/`).
- **[Not measured]** Anything on a device: the medals in dark mode, frame
  times, the confetti, the timings; the events in DebugView.
- **[Known limits]**
  - stars unreadable below 48 pt and "WELCOME" below 96 pt (N20): the
    Profile Welcome row's 64 pt badge does not read "WELCOME";
  - Red Canyon's mountain on the Bronze body is the closest colour pair;
  - Ember Peak's smoke is partly behind the stars;
  - the signpost's margin is thin (1.0 and 0.90 touch the trail on
    Green) and it grazes the trail's edge on Glacier and Canyon dark;
  - 320 pt: Summit's label covers the avatar at Medium and Large text;
  - Day 0 now has two bursts: the celebration's and "Start my climb"'s.
- **[Tests]** 1429 pass (1343 before Batch 5); `flutter analyze` clean.
- **[Visual — pre-release check]** The result screen, Profile and the
  month card may appear in App Store screenshots and case-study images.

## 2026-10-03 (1.1.0 design side tracks — N27: an in-app debug panel)

On branch `1.1.0-design`; not pushed. Docs only.

- **[Product — owner] N27.** A "Debug" row at the bottom of Settings
  opens a panel that changes `CLIMB_DEBUG_DAY`, `CLIMB_DEBUG_THEME`,
  `CLIMB_DEBUG_MONTH_CARD` and `CLIMB_DEBUG_MILESTONE` at run time, in
  debug and profile builds; no effect in release. *Why:* every value
  needed a rebuild (seventeen values, four themes, the day), and a debug
  build did not feel like the real app. The `--dart-define` values stay
  as starting values. M9's and N22's "debug only" widens to "debug and
  profile". The panel writes no stored record except its reset; replays
  send no events. Changes the earlier rejection of an in-app debug menu
  (Batch 6 discussion, not recorded in the docs).

## 2026-10-03 (1.1.0 design side tracks — N27 debug panel built)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed.

- **[Commits]** `de123cf` (N27), `6ec005b` (the panel), and this one.
- **[Built]** Settings' "Debug" row (debug and profile builds; none in
  release, `!kReleaseMode`) opens a panel: the scene's theme and day
  (memory only), the eight milestones and five month cards (each closes
  the panel and plays on Home; repeatable), and "Reset local data
  (first-day flow)" behind a confirmation. `CLIMB_DEBUG_DAY`, `THEME` and
  `MILESTONE` now apply in profile builds too (N27 widens M9 and N22);
  the defines stay as starting values.
- **[Reset scope]** Deletes the whole local SQLite database (profile,
  Daily Test sets and answers, mistakes, practice counts, climb ledger,
  month themes, medals, Welcome badge, one-time flags, AI consent,
  appearance, text size, settings, usage counters, debug override, the
  anonymous device id); the app returns to Welcome. Not touched:
  purchases (App Store / RevenueCat), Firebase's app instance and sent
  analytics, Crashlytics, the proxy's shared sets.
- **[Found and fixed while testing]** Home took a replay while the shell
  was building when its tab became active (a route pushed during build);
  it now waits for the frame.
- **[Tests]** 1467 pass (1429 before); `flutter analyze` clean.
- **[Not checked]** On a device, debug or profile build.

## 2026-10-03 (1.1.0 design side tracks — Batch 5 device check; decisions N28–N36)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date);
not pushed. Docs only. Full text: `docs/1.1.0-design-side-tracks.md`,
"Decisions after Batch 5's device check".

- **[Device — Ahmet, iPhone 14 Plus, profile build, debug panel]** The
  celebration layer was seen; the confetti and the one-tap close work.
- **[Product — owner]** N28 the celebration: dark screen, a large medal
  with a glow and slowly turning rays in the tier's colour, light text,
  a shrink-and-fade close (fade only under Reduce Motion). N29 "{Tier}
  medal earned". N30 month card: the medal large and centred (88 pt
  target; the largest that does not scroll at 375 × 667), steps and
  points side by side under it. N31 each save point pinned to a step,
  the avatar standing on its point; steps between save points even by
  arc. N32 the climb ends at the flag (a constant restores the trail's
  tip). N33 Profile's bar: thresholds under the marks, the current score.
  N34 Profile: a shelf of one medal per month (highest tier, the month's
  theme), Welcome first, oldest to newest, the running month in progress,
  tap for a detail. N35 the signpost moves inside C5 until the theme check
  passes on all eight images. N36 no exit confetti on "Start my climb".
- **[Accepted]** The 320 pt "Summit" label over the avatar.
- **[Release checklist]** Register the new custom dimensions before the
  release; merge Settings' Developer and Debug sections.

## 2026-10-03 (1.1.0 design side tracks — Batch 5 correction round built, awaiting device verification)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Decisions
N28–N36 (entry above).

- **[Commits]** `fd215e4` (decisions), `34b0a7a` (N31, N32), `a343d29`
  (N35), `c05ab32` (N28, N29, N36), `e45be5b` (N30), `37f8f87` (N33,
  N34), and this one.
- **[N31, N32 — steps]** Each save point is pinned to step round(its arc
  share × days), strictly increasing and never on the last two steps; the
  days between pinned steps are even by arc. The climb ends at the flag's
  point (96.35 % of the trail, 3.65 % unused);
  `ClimbRoute.endsAtFlagSetting` switches back to the trail's tip. Steps
  that changed: C4 23 → 24 (28 days), C3 20 → 21 (30 days). Neighbour
  gaps against the even gap, ending at the flag: 0.863–1.125 (28 days),
  0.927–1.117 (29), 0.948–1.156 (30), 0.956–1.038 (31); within the STOP
  limits (0.75–1.35). `docs/design/batch5/steps/`.
- **[N35 — signpost]** Moved 4 px away from the trail inside C5's
  clearing (the smallest shift of 49 searched); `check_theme.py
  --signpost` passes on all eight images. Ratio 0.95 kept.
- **[N28, N29, N36 — celebration]** Dark layer, a 144 pt medal, a glow
  and 12 rays in the tier's colour (turning a sixth of a turn over 12 s,
  then still), light text, "{Tier} medal earned"; shrink-and-fade close
  (220 ms), fade only under Reduce Motion (no confetti, no turning). On
  short screens the group scales down (about 0.89 at 320 × 568). "Start
  my climb" has no confetti; its label and behaviour are unchanged. The
  medal assets went to 512 px (528.9 KB, was 374.2 KB) so the 162 pt
  canvas is sharp at 3x.
- **[N30 — month card]** The medal centred and large, by screen height:
  88 pt (740 pt and up), 70 pt (640–739; at 375 × 667 the fullest card
  fits 88 / 80 / 70 by text size, so 70), 48 pt below. At 320 × 568 no
  disc fits without scrolling (none down to 40 pt): 48 pt, and the card
  scrolls. `docs/design/batch5/card/month_card_disc.txt`.
- **[N33, N34 — Profile]** A shelf: the Welcome badge, then one medal per
  month oldest to newest (the highest tier, the month's theme); the
  running month marked "In progress", its theme's Bronze faded until a
  tier; past months without a medal left off. A tap shows the medal at
  144 pt with month, theme, tier, steps (n / N) and points; a tap anywhere
  closes it. The running month's bar writes Bronze / Silver / Gold and
  their thresholds under the marks, and the score, from
  `MonthlyMedalRules`. `docs/design/batch5/profile/`.
- **[Debug panel]** New tests drive the correction round through it:
  the pinned steps in the scene, the last day at the flag, the card's
  medal from `summary_gold`, a Gold milestone under Reduce Motion.
- **[Test changes]** The default test screen for Home's card tests went
  from 375 × 812 to 430 × 932: with the larger medal, the test font
  (wider than the app's) makes the fullest card scroll at 375 × 812, and
  a drag on a scrolling sheet scrolls instead of closing. Screen-specific
  tests pass their own size.
- **[Known flaws]** 320 × 568: the card scrolls, so a swipe down scrolls
  it instead of closing it. The resting avatar overlaps the C5 signpost
  on the step it passes it (29–31-day months, 21 % of the signpost's box
  under the art's box; the avatar in front). The 320 pt "Summit" label
  over the avatar (accepted).
- **[Tests]** 1485 pass (1467 before the round); `flutter analyze`
  clean.
- **[Not checked]** On a device; frame times and memory not measured.

## 2026-10-03 (1.1.0 design side tracks — Batch 5 N37, N38 built, awaiting device verification)

On branch `1.1.0-design`; not merged into `1.1.0`, not pushed. Decisions:
`docs/1.1.0-design-side-tracks.md`, "Decisions after the correction
round's device check".

- **[Device — Ahmet, iPhone 14 Plus]** The month card's 88 pt medal looked
  small; its text reads comfortably. The climb ending at the flag (N32)
  confirmed.
- **[Commits]** `894aaea` (decisions, 1.2 notes), `734ffc8` (N37),
  `50d2c35` (N38 and the shelf test), and this one.
- **[N37 — month card]** 112 pt on screens 740 pt tall and up; 70 pt on
  640–739 (at 375 × 667 the fullest card fits 88 / 80 / 70 pt at Small /
  Medium / Large, under N37's 88 pt cap); 48 pt below. Measured on the
  real card (`docs/design/batch5/card/`): no scrolling at 375 × 812 and
  430 × 932 in any text size (the sheet 431–452 pt of 457 and 524), so
  375 × 812 keeps 112 pt. The mountain above the sheet: 375 × 812
  218 / 207 / 195 → 193 / 182 / 170 pt (55 / 52 / 48 % of the window);
  430 × 932 324 / 315 / 303 → 298 / 290 / 278 pt (85 / 83 / 79 %), and
  the avatar on START is now under the sheet there (it was above it).
  375 × 667 and 320 × 568 unchanged. Light and dark lay out the same.
- **[Tool fix]** `month_card_real_render_test.dart` named its images by
  width only, so 375 × 667's overwrote 375 × 812's: N30's "375 pt"
  overview showed 375 × 667. 375 × 667 now has its own name; the
  overview shows four screens.
- **[N38 — Profile]** The section heading "Medal collection"; the bar
  labelled "This month", the theme moved under the bar with the points
  (at 320 pt Medium that line wraps to two lines).
- **[Shelf test]** No test ran the shelf from a Daily Test save; added
  `test/profile_medal_shelf_end_to_end_test.dart` (real SQLite): the
  running month's medal is a faded Bronze, then Bronze, Silver and Gold
  from the save that crosses each threshold (8, 15 and 23 perfect days in
  a 30-day month). Profile reads the medals when its tab becomes active,
  so the change shows the first time Profile opens after that save.
- **[Accepted]** 320 × 568: the summary card scrolls and a downward drag
  does not close it while it scrolls (the button and a tap outside do).
  The faded unearned Welcome badge on the shelf is deliberate.
- **[Tests]** 1487 pass (1485 before); `flutter analyze` clean.
- **[Not checked]** On a device.

## 2026-10-03 (1.1.0 design side tracks — Batch 5 and the debug panel done; merged into 1.1.0)

On branch `1.1.0-design`, then `1.1.0` fast-forwarded to it; not pushed.

- **[Done]** Batch 5 (N1–N38) and the debug panel (N27). Decisions:
  `docs/1.1.0-design-side-tracks.md`, "Batch 5 closed".
- **[Device check scope — Ahmet, iPhone 14 Plus, profile build, debug
  panel]** The whole checklist seen and approved: the celebrations, the
  save points and the summit, the signpost, the month card with the
  112 pt medal, Profile's shelf and headings, dark mode, Reduce Motion,
  the first-day flow. No item-by-item notes were kept. Other screen sizes
  were verified only by renders and tests.
- **[N37 confirmed]** The 112 pt medal accepted on the device. Known
  result: at 430 × 932, while the card is open, the avatar on START is
  under the sheet.
- **[Still open]**
  - frame times and memory not measured on a device;
  - the events (Batch 6's and Batch 5's) not seen in DebugView;
  - the Firebase custom dimensions to register before the release; the
    developer-traffic filter not set up;
  - the source images at 97.51 MB (G1), handled before the next theme;
  - 320 × 568: the summary card scrolls, and a downward drag does not
    close it while it scrolls;
  - 320 pt: the "Summit" label covers the avatar;
  - 29–31-day months: the avatar is drawn over the C5 signpost on one
    step;
  - the stars unreadable below 48 pt, "WELCOME" below 96 pt;
  - Settings' two developer sections (Developer, Debug) not merged.
- **[1.2 notes, unchanged]** The summit challenge, the rest day, the
  reachable-tier hint, a tapped object's name, a paywall button on the
  month card, the monthly report, the mid-month return card
  (`roadmap.md`, "Parked for 1.2").
- **[Next]** Release preparation: App Store screenshots and case-study
  images (the result screen, Profile, the month card and Home changed).
  Batch 7 (environment motion) is not required for 1.1.0; the decision is
  Ahmet's.
- **[Merge]** Full suite and `flutter analyze` run before the merge;
  `1.1.0` fast-forwarded (`git merge --ff-only`) to `1.1.0-design`.

## 2026-10-03 (1.1.0 — development done; release preparation starts)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date at
`82eaf4a`); not pushed. Docs only. Owner decisions (Ahmet, 2026-10-03).

- **[Product] Batch 7 (one-time environment motion) deferred to 1.1.x.**
  *Why:* its definition was written for the old code-drawn scene; on the
  illustrated scene it needs a new image layer per theme. The scene
  already moves (the zoom, the hop, the save points coming alive, the
  label), and the opening sequence is full.
- **[Product] G1 rewritten.** 100 MB was not a technical limit but the
  project's own checkpoint. New rule: if the source images approach
  200 MB, or the same images start being regenerated often, consider
  keeping the large files apart (for example Git LFS). Current measure:
  97.51 MB (Batch 5 N25). This replaces "looked at again past 100 MB" in
  `1.1.0-design-side-tracks.md` (G1, N25), which is left as written.
- **[Product] 1.1.0's development is done; release preparation remains.**
  None of it is done yet (`roadmap.md`, "Development of 1.1.0 is done"):
  - required: App Store screenshots (iPhone and iPad); the iPad check; an
    end-to-end pass on a release build; the Firebase custom dimensions
    registered before the release; version and build number, the What's
    New text, `1.1.0` merged into `main`; the submission path by 1.0.0's
    state;
  - recommended: the events seen in DebugView; the developer-traffic
    filter; a performance look on a profile build; docs tidy-up;
  - not waiting for the release: case-study images; Medium posts;
    Settings' two developer sections merged (this moves that item out of
    the 1.1.0 release checklist).
- **[Release] 1.0.0's state.** Resubmitted on 2026-09-28 (the reason for
  the resubmission is not recorded here); four items are "Waiting for
  Review": the app version 1.0.0 (build 3), the two subscriptions and the
  subscription group. Plan: not withdrawn until 1.1.0 is ready. When 1.1.0
  is ready: if 1.0.0 is approved, it is released and 1.1.0 is submitted as
  an update; if it is still in review, the submission is withdrawn, the
  version becomes 1.1.0 and is resubmitted with the new build; if it is
  rejected, the fix is made inside 1.1.0. This replaces the 2026-09-29
  plan (an approved 1.0.0 held back, 1.1.0 the first public release).
  Open checks: the 1.0.0 build works with today's server; manual release
  is selected in App Store Connect (Ahmet to verify).

## 2026-10-03 (1.1.0 release step 1 — iPad check and screenshot plan; waiting for the owner)

On branch `1.1.0-design`; not pushed. No `lib/` or `assets/` change.

- **[Commits]** `097a5fc` (docs: release preparation), `a2674df` (the
  tool and its outputs), and this one (the report).
- **[Tool]** `tool/design_measure/release/ipad_render_test.dart` and
  `tool/scene_art/release_ipad_sheet.py`: 14 states of the screens 1.1.0
  changed, at 1032 × 1376, 834 × 1194 and 744 × 1133 (2x, portrait, safe
  areas 24 / 20 pt assumed), light and dark, Medium and Large: 168
  renders, no framework exception.
- **[Found]** No iPad layout rule in `lib/` (no max content width). Nothing
  broken. Ugly: Home's mountain window becomes a strip (976 × 350 pt at
  13 in, 2.79 : 1) and the scene is upscaled 1.40× (13 in) and 1.11×
  (11 in) against its 1536 px asset; K-c is 73 % blur at 13 in; the result
  screen's lines hold 132–139 characters at 13 in; Profile's shelf leaves
  one medal alone on a row at 13 in with 13 slots; the avatar picker's
  neighbours sit half off-screen 464 pt from the centre. One proposed fix
  for all: a centred max content width on iPad. The month card sheet is
  capped at 640 pt by Material 3 and hides none of the mountain on iPad.
  Not seen on an iPad or its simulator.
- **[Screenshots]** 1.0.0: 8 iPhone (only 600 px copies in the
  repository; originals, framing tool and the 5 iPad screenshots not
  recorded). For 1.1.0, 01 (result), 04 (Home) and 06 (Welcome card) are
  outdated; 02, 03, 05, 07, 08 can stay. A 10-frame order is proposed;
  Apple's sizes read 2026-10-03 (6.9 in or 6.5 in iPhone, 13 in iPad
  required).
- **[Waiting]** Ahmet's answers to the report's §6 questions. No fix and
  no screenshot started.

## 2026-10-03 (1.1.0 release preparation — P1: a maximum content width on iPad)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date);
not pushed. Docs only.

- **[Product — owner] P1.** On iPad the content is centred and capped at
  a maximum width; iPhone does not change. *Why* (the iPad report,
  `docs/design/release-1.1.0/ipad-and-screenshots-report.md`): the app had
  no iPad layout rule; every screen stretched to the full width, the
  mountain window became a 976 × 350 pt strip at 13 in, the scene image
  was upscaled 1.40×, the result screen's lines held 132–139 characters.
  *Rejected:* shipping as it is; releasing for iPhone only (1.0.0 is in
  review with iPad support; once it is approved and released, iPad
  support cannot be removed).
- **[Release]** Manual release is selected in App Store Connect for 1.0.0
  (Ahmet verified, 2026-10-03).

## 2026-10-03 (1.1.0 release preparation — P1 built; waiting for the simulator check)

On branch `1.1.0-design`; not merged, not pushed. Report:
`docs/design/release-1.1.0/p1/report.md`.

- **[Commits]** `1b6d130` (P1 and the manual release, docs), `3400766`
  (the content width), `ab0b772` (renders, comparison, report), and this
  one.
- **[Built]** `lib/utils/content_width.dart`: on a screen whose shortest
  side is 600 pt or more the content column is centred and capped at
  `ContentWidth.maxContentWidth` (640 pt); below that nothing changes.
  `BrandScaffold` applies it to every list screen and moves the band's
  content in (band colour full width behind it). The screens that lay out
  their own body (onboarding, Daily Test question and results footer,
  practice question, Premium, AI consent, avatar picker) and Welcome pass
  their existing padding line through the rule (each had a raw copy of
  the padding formula, now gone); the avatar carousel is inset to the
  column; the nav pill stays full width with its tabs over the column.
  Unchanged: modal sheets (Material 3 already caps them at 640 pt),
  dialogs, the celebration and the medal detail (fixed 288 pt), the
  launch splash, the two plain loading screens.
- **[iPhone proof]** 590 renders at 320 × 568, 375 × 667, 375 × 812 and
  430 × 932 (every screen state, light and dark, Medium and Large, plus
  the Batch 5/6 and Scene Art tools' renders), before (`1b6d130`) and
  after: all 590 identical pixel for pixel
  (`docs/design/release-1.1.0/p1/iphone_before_after.txt`). The first
  comparison showed 15 onboarding images differing; the same code
  rendered twice differed the same way (onboarding starts on a random
  avatar), so the tool now fixes the carousel's page, and onboarding's
  before images were re-made in a worktree at `1b6d130`.
- **[iPad renders]** 25 states × three iPads × light/dark × Medium/Large =
  300, no exceptions. Nothing broken; K-c still ugly. The report's five
  findings: window 2.79 / 2.22 / 1.97 : 1 → 1.83 : 1; the scene 1.40× /
  1.11× / 0.99× → 0.92× (no enlargement); K-c blur 73 / 66 / 62 % → 59 %;
  result lines 139–89 → 93 / 80 characters; shelf 8 / 5 everywhere and the
  avatar picker's neighbours at the column's edges. 560 / 640 / 720 pt for
  Home: 720 enlarges the scene (1.03×); 640 is the widest cap that does
  not (limit 698 pt).
- **[Tests]** 1492 pass (1487 before; `test/content_width_test.dart`
  added); `flutter analyze` clean.
- **[Not checked]** An iPad or its simulator; the practice length picker
  sheet, the dialogs and the loading screens (not rendered); iPadOS 26's
  windowing.
- **[Next]** Ahmet's simulator check (`p1/report.md` §6); the roadmap's
  iPad item stays open until then.

## 2026-10-03 (1.1.0 release preparation — decisions P2–P6)

On branch `1.1.0-design` (`1.1.0` merged in first: already up to date);
not pushed. Docs only. Owner decisions (Ahmet, 2026-10-03), recorded in
`roadmap.md` under P1:

- **P2.** On iPad the floating nav bar itself is held to the 640 pt
  column. Corrects P1's "the bar stays full width" (written as if the bar
  were docked); `p1/report.md` is annotated where it said so.
- **P3.** K-c on iPad (59 % of the window blurred at the zoom's first
  frame) is a known, accepted flaw; the cap stays 640 pt, the widest that
  does not enlarge the scene image.
- **P4.** Nine App Store frames: Daily Test result with explanations,
  the mountain on Home, a question, the Gold celebration, Review, a weak
  spot's detail, the month card, the medal collection, Welcome. *Why:*
  the first three show in search; the core promise first, then the
  mechanic that brings people back. *Rejected:* the mountain first.
- **P5.** Captured from the real app in the simulator (debug build,
  states set with the debug panel), not from the render tool (its text
  rendering differs). Light mode; status bar fixed at 9:41, full battery
  and signal.
- **P6.** A debug-panel "sample collection" view: Profile's shelf with
  sample months, no stored record written; for screenshots only.

## 2026-10-04 (1.1.0 release preparation — P2, P6 built; the screenshot set drafted; waiting for the owner)

On branch `1.1.0-design` (`1.1.0` merged in first on 2026-10-03: already
up to date); not merged, not pushed.

- **[Commits]** `eae456e` (P2–P6, docs), `267fbd0` (P2), `ce37761` (P6),
  `1c965e4` (screenshots: tools, raw captures, draft set), and this one.
- **[P2 built]** On an iPad the floating nav pill spans the 640 pt column;
  on an iPhone it keeps its 16 pt from each edge. iPhone proof: 466
  renders at 320 × 568, 375 × 667, 375 × 812 and 430 × 932 before and
  after, all identical pixel for pixel
  (`docs/design/release-1.1.0/p2/iphone_before_after.txt`); iPad renders of
  the tab screens in `p2/ipad/`.
- **[P6 built]** Settings → Debug → "Sample collection": Profile's shelf
  shows the Welcome badge, seven finished months across the four themes
  and every tier, and the running month, relative to today. Memory only;
  no stored medal record read or written, no finalization, no
  `profile_medals_viewed`. Debug and profile builds only. Tests:
  `test/debug_sample_collection_test.dart` (5). The debug panel test now
  scrolls the reset button wholly into view (the panel grew by a row).
- **[Screenshots]** `tool/screenshots/capture.sh` makes the whole set in
  one command (about 45 minutes): iPhone 17 Pro Max (1320 × 2868, the
  6.9" slot) and iPad Pro 13-inch (M5) (2064 × 2752, 13"), iOS 26.5,
  English (US), light, status bar 9:41 with full battery and signal; a
  fresh install per run; `flutter drive` with a target that seeds a
  fictional learner ("Sam") and starts the real app without Firebase or
  RevenueCat, every analytics event dropped and no network call; a driver
  that taps through the frames and saves each with `simctl io
  screenshot`. All nine frames are automatic, none manual. Welcome comes
  from a second, unseeded run. Home's clock is today at 9:41 so the
  greeting matches the status bar.
- **[Frame tool]** The 1.0.0 set's own tool was not found. Two earlier
  Codex iterations from 2026-09-24 are in `~/Documents/Codex/2026-09-24/`
  but draw other styles and depend on files outside the repository; not
  copied in. `tool/screenshots/frame.py` rebuilds the style from
  measurements of the committed images. Difference: Nunito Sans weight
  800 instead of the rounded face 1.0.0's titles appear to use.
- **[Added]** `flutter_driver` (SDK) as a dev dependency, for the capture
  only.
- **[Size]** The draft adds 26.8 MB of images (raw 15 MB, framed 11.3 MB,
  overview 0.4 MB); with G1's 97.51 MB of sources the repository's images
  pass 120 MB (G1's review line is now 200 MB).
- **[Simulators changed]** Both simulators are now English (US) with the
  status bar override in place (simulator settings only).
- **[Tests]** 1499 pass; `flutter analyze` clean.
- **[Waiting]** Ahmet: captions, typeface, the frames.

## 2026-10-04 (1.1.0 release preparation — decisions P7, P8)

On branch `1.1.0-design`; not pushed. Docs only. Owner decisions (Ahmet,
2026-10-04), recorded in `roadmap.md` under P1:

- **P7.** The set's order and captions (updates P4): 1 result "Every
  answer explained", 2 Home "Climb a new mountain each month", 3 Gold
  "Earn medals as you climb", 4 Review "Your weak spots, tracked", 5 weak
  spot "Practice what you got wrong", 6 question "A new test every day",
  7 month card "Your month at a glance", 8 collection "Collect every
  mountain", 9 Welcome "Start in under a minute". *Why:* the draft's
  question frame was nearly empty and among the first three that search
  shows; the first three now read learn, climb, earn; no repeated
  "every", no promise of a medal every month.
- **P8.** Titles stay in Nunito Sans 800. Raw captures leave the
  repository (one command makes them); the framed set and the overview
  stay.

## 2026-10-04 (1.1.0 release preparation — the screenshot set in P7's order; waiting for final approval)

On branch `1.1.0-design`; not merged, not pushed.

- **[Commits]** `7b8a5e6` (P7, P8), `a8b4b0c` (the set, the tools, the
  sample collection's change), and this one.
- **[Frames]** P7's order and captions; files renamed to it
  (`01-result` … `09-welcome`).
  - 02: the hop onto Halfway Hut replayed from the debug panel, taken
    while the "Halfway Hut" label shows; the driver measures Home at rest
    and scrolls to the smallest offset whose bottom edge falls in a gap
    with the whole mountain card in view (iPhone 3.4 pt, iPad 0).
  - 06: the first question with "eating" typed and the real iOS keyboard
    up. Found: `flutter_driver`'s text-entry emulation stands in for iOS
    text input, so no keyboard opens while it types, and on a first
    keyboard iOS shows its "slide to type" introduction over it. Now:
    type, unfocus, emulation off, tap again (a new connection, to iOS);
    the introduction is marked as shown on the simulator
    (`DidShowContinuousPathIntroduction`).
  - 07 and 08: the sample collection's last month is the month card's
    Gold summary (theme, tier, steps, points), the same function.
  - 02 and 08: the sample collection's running month is the stored
    progress (read only), so Profile shows Home's days and points.
    Changes P6's "no stored record read" to "only the running month's
    progress read"; nothing is written, no event is sent.
  - 08: ten slots (Welcome, eight finished months, the running month):
    5 + 5 on the iPhone, 8 + 2 on the iPad. On the iPad the whole of
    Profile fits the screen, so it cannot be scrolled to the shelf.
- **[Not fixed — found in the review]** The Gold frame (03) reads "Gold
  medal earned · October" while 02 and 08 put October at 149 points (Gold
  is 233). The debug replay celebrates the running month, and Gold is out
  of reach by step 15. Frame 01's last explanation runs under the result
  screen's fixed footer (the screen's design, as in 1.0.0).
- **[P8]** Raw captures leave the repository: `capture.sh` writes them to
  `build/screenshots/raw/` (git-ignored); `frame.py` clears its output
  folders first, so no frame of an earlier order lingers.
- **[Size]** The set in the repository: 10 MB (iPhone 5.3 MB, iPad
  4.3 MB, overview 0.5 MB), down from 26.8 MB with the raw captures.
- **[Tests]** 1501 pass (`test/debug_sample_collection_test.dart` now 7);
  `flutter analyze` clean.
- **[Waiting]** Ahmet's final approval of the set; the Gold frame's month.

## 2026-10-04 (1.1.0 release preparation — decision P9)

On branch `1.1.0-design`; not pushed. Docs only.

- **[Product — owner] P9.** Frame 3 shows last month's Gold celebration
  ("Gold medal earned · September"). *Why:* the draft celebrated October,
  which Home and Profile show at 149 points; Gold is out of reach by the
  15th. Story: Gold in September (3), the month card sums September up
  (7), September's Gold on the shelf (8), October's climb goes on (2).
  *Rejected:* leaving it; reshooting at a month's end. *Accepted:* frame
  1's last explanation under the fixed footer; the iPad's frame 8 showing
  the whole of Profile.

## 2026-10-04 (1.1.0 release preparation — P9 built; the set regenerated; waiting for final approval)

On branch `1.1.0-design`; not merged, not pushed.

- **[Commits]** `92615db` (P9), `410beac` (the replay option, tests, the
  set), and this one.
- **[Built]** Debug panel → Milestones → "Celebrate last month" (debug
  and profile builds, memory only): a replayed tier's celebration names
  last month and its theme, taken from the month card's `summary_gold`
  sample (`ClimbDebugMonthCard`), the same source as the month card and
  the sample collection's last month. The real celebration (the result
  screen) is untouched.
- **[Tests]** The replay with the switch on: last month and its theme,
  the matching medal, no record read or written, no event; the result
  screen's real Gold celebration with the switch on still names the
  set's own month; the panel switch (off by default, never on when the
  debug tools are off). Two existing panel tests now scroll their button
  wholly into view first (the panel grew by a row). 1504 pass; `flutter
  analyze` clean.
- **[Set]** Regenerated for both devices with `tool/screenshots/capture.sh`.
  Frame 03 now reads "Gold medal earned · September · Green Slope".
  Checked: 02 October, Green Slope, 15 of 31; 03 September, Green Slope,
  Gold; 07 September, Green Slope, Gold, 26 of 30 steps, 237 points (next:
  October, Green Slope); 08 September Gold on the shelf, October 149
  points and 15 active days. September and October are both Green Slope
  by the rotation (October 2026 is its first month; earlier months are
  Green Slope). Observation, not changed: the shelf's sample months
  February–August carry the other themes (P6's sample), which a real
  user could not have before October 2026. Every frame except 03 and 09
  (Welcome animates) came out byte-identical to the previous run.
- **[Waiting]** Ahmet's final approval of the set.

## 2026-10-04 (1.1.0 release candidate — step 1: verification records, docs tidy-up)

On branch `1.1.0-design`; not merged, not pushed. Docs only.

- **[Verified — owner] The App Store screenshot set is approved** (Ahmet,
  2026-10-04): the set of P4–P9, nine frames each for iPhone 6.9" and
  iPad 13". Not uploaded to App Store Connect yet.
- **[Verified — owner, simulator] The iPad layout (P1–P3).** Ahmet went
  through it on the iPad Pro 13" simulator in a debug build and reported
  no problem. Not seen on a real iPad. No item-by-item notes against
  `p1/report.md` §6 were kept, so the iPadOS 26 window question and the
  iPad mini have no recorded answer.
- **[Docs]** `roadmap.md`: a "1.1.0 — release candidate" summary (what
  ships, what moved to 1.1.x / after 1.1.0 / 1.2 / later, the known
  flaws); the release preparation list updated (screenshots and the iPad
  check ticked; the fallback pool added, since it was on the release
  checklist but missing from that list; "version and build number", "the
  What's New text" and "merged into `main`" split into three lines);
  stale ticks corrected: Batch 0 and Batch 1 were done on 2026-09-27 but
  never ticked, the scene art parent item was done through Batch 4, and
  Batch 3d was superseded by Scene Art Stage 2 and Batch 5.
  `prd.md`: a status note (an MVP document kept as written; where the
  current scope lives). README: status, the Daily Test's shared set, the
  1.1.0 climb and iPad lines, the version table (1.1.0 was "Planned, not
  started"). The screenshots README now says approved.
- **[Found]** `assets/daily_test_fallback/pool.json` still has 0 sets: a
  1.1.0 built today shows the day-0 questions on every fallback day.
  `proxy/wrangler.jsonc` has `SHARED_DAILY_TEST_ENABLED` `"true"`; the
  deployed value was not checked from here.
- **[Tests]** 1504 pass; `flutter analyze` clean (docs only).

## 2026-10-04 (1.1.0 release candidate — step 2: version 1.1.0+4)

On branch `1.1.0-design`; not merged, not pushed.

- **[Release]** `pubspec.yaml` `1.0.0+3` → `1.1.0+4`. *Why 4:* the last
  build uploaded to App Store Connect is `1.0.0+3` (builds 1–3, all
  1.0.0; build-log 2026-09-24); a new version could start its own build
  numbers, but if 1.0.0's submission is withdrawn and the version becomes
  1.1.0 (the roadmap's submission path), one rising number avoids any
  question.
- **[Checked]** Where the version appears: `Info.plist` reads
  `$(FLUTTER_BUILD_NAME)` / `$(FLUTTER_BUILD_NUMBER)`, which Flutter writes
  from `pubspec.yaml` into the git-ignored `ios/Flutter/Generated.xcconfig`
  at build time. The app shows no version anywhere (no `package_info_plus`,
  no version line in Settings or Credits). `MARKETING_VERSION = 1.0` in the
  Xcode project belongs to the `RunnerTests` target, not the app. Not built
  as an IPA here, so the archived `CFBundleShortVersionString` /
  `CFBundleVersion` are not read back yet (do it at the release build).
- **[Tests]** 1504 pass; `flutter analyze` clean.

## 2026-10-04 (1.1.0 release candidate — step 3: store copy draft)

On branch `1.1.0-design`; not merged, not pushed. Docs only:
`docs/design/release-1.1.0/store-copy.md`.

- **[Found]** 1.0.0's description, promotional text, keywords and
  subtitle are not in the repository (entered in App Store Connect only).
- **[Draft]** What's New for 1.1.0, short and longer, only from what
  ships; it applies only if 1.0.0 is released first (on path 2, 1.1.0 is
  the first version and has no What's New). A promotional text, a
  description section for the Mountain of Learning, and lines to check in
  the live description ("generated for you" would now be wrong; "Monthly
  Climb" is "Mountain of Learning" on screen). Keywords not proposed
  without the live list. Apple's character limits are from memory, to be
  confirmed in the form.
- **[App Privacy]** No change needed, by comparing the data flows of
  `509f94d` (`1.0.0+3`) and now: no new runtime SDK, `Info.plist`
  unchanged, the Daily Test request now sends less (no device id), the
  new analytics are usage data of the type already covered. The 1.0.0
  answers themselves are not in the repository; Ahmet confirms them in
  the form.
- **[Tests]** 1504 pass; `flutter analyze` clean.

## 2026-10-04 (1.1.0 release candidate — decisions P10, P11; three acceptances)

On branch `1.1.0-design`; not merged, not pushed. Docs only. Owner
decisions (Ahmet, 2026-10-04), recorded in `roadmap.md` under P8:

- **[Product — owner] P10.** The fallback pool is filled before the
  release. *Why:* it has 0 sets, so every day the shared set cannot be
  read shows the day-0 questions again.
- **[Product — owner] P11.** Debug and profile builds send no analytics
  events by default; one explicit setting turns them on for a DebugView
  check. *Why:* they write to the production Firebase project, and GA4's
  developer-traffic filter only removes devices flagged in debug mode.
  *Rejected:* relying on the filter alone.
- **[Accepted — owner]** Release without a look on a real iPad (verified
  in the simulator; the window behaviour on the newest iPadOS not
  verified); build number 4 (`1.1.0+4`); `1.1.0` merged into `main` after
  the TestFlight round.
- **[Tests]** 1504 pass; `flutter analyze` clean (docs only).

## 2026-10-04 (1.1.0 release candidate — P11 built: no analytics outside release builds by default)

On branch `1.1.0-design`; not merged, not pushed.

- **[Engineering]** `AnalyticsGate` (`lib/services/analytics_service.dart`):
  `enabled = kReleaseMode || ANALYTICS_DEBUG_EVENTS`, a compile-time
  constant. Applied in two spots that read the same constant:
  - `AnalyticsService`'s default sink is now
    `GatedAnalyticsSink(FirebaseAnalyticsSink(), enabled: AnalyticsGate.enabled)`:
    the app's events and user properties are dropped when it is off.
    Tests that pass their own sink are unaffected.
  - `main()` calls `FirebaseAnalytics.instance.setAnalyticsCollectionEnabled(AnalyticsGate.enabled)`
    right after `Firebase.initializeApp`, so Firebase's automatic events
    (`first_open`, `session_start`, ...) stop too. Without this, a debug
    install would still add users and sessions to the retention reports.
- **[Release builds]** Events and user properties pass as before. The one
  new call is `setAnalyticsCollectionEnabled(true)`, which is Firebase's
  default (no `FIREBASE_ANALYTICS_COLLECTION_ENABLED` key in `Info.plist`),
  so no user's collection changes. Where it does make a difference: a
  device where a debug build left the switch off (Firebase stores it on
  the device) gets it back on.
- **[Not verified, no device run]** Whether Firebase's automatic events
  on the very first launch of a fresh debug install go out before the
  switch is turned off (Firebase configures, and may log `first_open`,
  inside `initializeApp`); from the second launch the stored "off" applies
  from start-up. Whether Crashlytics' crash reports in debug and profile
  builds lose their analytics breadcrumbs, or Crashlytics' crash-free
  statistics change for those builds. Crashlytics' own collection switch
  is not touched.
- **[Docs]** README "Analytics in debug and profile builds";
  `analytics-plan.md` §6: the define on every build command there, and
  `CLIMB_DEBUG_MONTH_CARD_EVENTS` now needs it too.
- **[Tests]** `test/analytics_gate_test.dart` (9): release sends with or
  without the opt-in, debug/profile sends nothing by default, the opt-in
  sends; events and user properties through the gated sink in each case;
  this test run is gated off; `main()` and the default sink use the gate
  (source checks). The existing "does not throw without a Firebase
  project" tests in `analytics_service_test.dart` now stop at the gate
  instead of reaching Firebase's plugin. 1513 pass; `flutter analyze`
  clean.

## 2026-10-04 (1.1.0 release candidate — decisions P12, P13, P14: the Daily Test's answer key)

On branch `1.1.0-design`; not merged, not pushed. Docs only. Recorded in
`roadmap.md` under P11:

- **[Finding — owner review] P12.** Grading is plain text matching and the
  live shared sets carry no `acceptedAnswers`: in 6 of the 35 reviewed live
  questions (29 September – 5 October) a right or defensible answer is
  "Needs work" and goes into the error profile. `validateSharedSet` checks
  the structure, not the grammar. The live daily sets have the same flaw.
  Added to the known flaws.
- **[Product — owner] P13.** The fallback pool gets owner corrections: a
  recorded file the export tool applies and validates again. The pool's
  provenance becomes "live-generated, validator-passed, owner-reviewed and
  owner-corrected" (C2 entry above annotated). The "only the check call
  writes `acceptedAnswers`" decision is extended to these corrections
  (`1.1.0-shared-daily-test-quality.md` §8.1).
- **[Product — owner] P14.** The first job after 1.1.0, on the server side
  and independent of an app release: other accepted answers on the live
  sets (the deferred check call, P7a–c, or new generation rules). Notes:
  a hint must not contradict the key; an `error_correction` context must
  really be wrong; "said that … will" contexts must force the past;
  spelling variants and contractions handled in grading.
- **[Tests]** 1513 pass; `flutter analyze` clean (docs only).

## 2026-10-04 (1.1.0 release candidate — P13 built: owner corrections for the fallback pool)

On branch `1.1.0-design`; not merged, not pushed. The pool asset itself is
not part of this commit.

- **[Engineering — tool]** `tool/fallback_pool/corrections.json`
  (`{"formatVersion": 1, "corrections": [...]}`, committed empty here). Each
  correction names its set by **publication date** and its question by
  **number** (from 1, `review.md`'s numbering, the order the gate returns),
  never by `fbNN` (those follow the dates chosen), and carries a `reason`.
  Operations: `addAcceptedAnswers`, `removeWrongAnswers`, `removeHint`.
  `convert.ts` applies them after the gate, then runs the corrected set
  through `validateSharedSet` again (so a removal below 2 predicted wrong
  answers fails) and checks every accepted answer with the check call's
  alternative rules (quality report §8.2: not blank, ≤ 300 characters, not
  the key, not the `error_correction` sentence, not a predicted wrong
  answer, no two alike; all as graded). §8.2's cap of 2 entries is **not**
  applied to owner corrections (it is the checker's "tests more than one
  thing" signal; an owner may list spelling variants). A correction that
  matches no question (a date outside the build, a number past the set, a
  missing hint, a wrong answer not found exactly once), an unknown field, a
  missing reason, or one question corrected twice: nothing is written. The
  pool keeps `acceptedAnswers` on a question only when some were added.
  `review.md` shows "Also accepted" and an "Owner correction" line (the
  changes and the reason) per question; its header now says corrections go
  in `corrections.json`. `export.ts` reads the file (required).
- **[Engineering — app]** No logic change: `DailyTestQuestion.fromJson`
  already reads `acceptedAnswers` and the pool's load check already makes
  every predicted wrong answer reach its own comment. Doc comments updated
  (`daily_test_question.dart`, `answer_matching.dart`,
  `fallback_pool.dart`).
- **[Tests]** Converter 13 → 39 (`node:test`): the operations, the review
  lines, three accepted answers allowed, 9 correction problems, 12 file
  problems, the committed file reads. 8 of 8 deliberate breakages red
  (re-validation skipped, accepted-answer rules skipped, unmatched
  correction ignored, a missing wrong answer or hint ignored, accepted
  answers dropped from the output, no review line, duplicates allowed).
  `tsc` strict on the three tool files: clean. Flutter: +5 in
  `fallback_pool_test.dart` (a pool's `acceptedAnswers` are read; a
  matching answer is `accepted` and counts as correct, in the score and not
  in the errors; an accepted answer that is also a predicted wrong one
  leaves the set out; every accepted answer in the shipped asset grades as
  `accepted`); red when `fromJson` stops reading the field.
  1518 pass (1513 + 5); `flutter analyze` clean.

## 2026-10-04 (1.1.0 release candidate — P13: the owner's corrections and the pool's dates)

On branch `1.1.0-design`; not merged, not pushed. Commit `804858b`
(`tool/fallback_pool/corrections.json` only; the pool asset and the review
were generated but left uncommitted for the owner's review). Record added
afterwards.

- **[Data — owner] Dates:** 2026-09-30 – 2026-10-06 (7 live v2 sets).
  2026-09-29 is left out: its question 1's sentence ("…but a technician was
  on holiday") is already correct, so it cannot be corrected.
- **[Data — owner] Five corrections** (by date and question number):
  2026-09-30 q3 hint removed (it contradicted the key), "'m cooking" moved
  from the predicted wrong answers to `acceptedAnswers`; 2026-10-01 q3
  "his"; 2026-10-02 q5 "I have run marathons since I was twenty.";
  2026-10-05 q2 "The flat has sun in the living room all afternoon." moved
  from the predicted wrong answers to `acceptedAnswers`; 2026-10-05 q4 three
  accepted answers (the present perfect continuous, and both forms with the
  US spelling "neighborhood"). Both removals left 2 predicted wrong answers,
  the gate's minimum. The `reason` texts were drafted by Claude.
- **[Engineering]** `6a1ccb1`: the review's correction line quotes the
  answers (answers ending in a full stop ran into the separator).
- **[Tests]** 1518 pass; `flutter analyze` clean; the build's app-side asset
  test 46 of 46.

## 2026-10-04 (1.1.0 release candidate — the fallback pool final: owner approval, ten corrections)

On branch `1.1.0-design`; not merged, not pushed.

- **[Verified — owner] The fallback pool is approved** (Ahmet,
  2026-10-04). Ahmet reviewed the 35 questions of the live sets; seven
  corrections came out of that review (the five above, and 2026-10-06 q1
  "I have read this newspaper since I was a teenager." and q4 "must", the
  key being "have to"); then three more for consistency with them:
  2026-10-03 q2 "'re cleaning" (like "'m cooking"), 2026-10-02 q2 and
  2026-10-05 q3 "have to" (like "must"). **Ten corrections in all**, all
  `acceptedAnswers` additions except the two moves and the one hint removal
  above. The 2026-09-29 set is left out (its question 1's context was
  already correct).
- **[Decision — owner]** The "said that … will" items stay as they are, as
  the textbook rule; noted for P14 (the context must force the past).
- **[Decision — owner]** More than two accepted answers on one question
  are allowed in owner corrections (the check call's cap of 2, quality
  report §8.2, does not apply).
- **[Known limit]** On an accepted answer the result card shows "Also
  correct: …" with the question's explanation, which explains the key only
  (e.g. "his" is followed by "We use 'the' because …").
- **[Data]** `assets/daily_test_fallback/pool.json`: 7 sets
  (2026-09-30 – 2026-10-06 as fb01–fb07), 10 owner corrections;
  `tool/fallback_pool/review.md` regenerated. Provenance:
  "live-generated, validator-passed, owner-reviewed and owner-corrected".
- **[Tests]** 1518 pass; `flutter analyze` clean; the build's app-side
  asset test 46 of 46.

## 2026-10-04 (1.1.0 release candidate — the fallback pool guarded: exactly 7 sets)

On branch `1.1.0-design`; not merged, not pushed.

- **[Engineering — tests]** `fallback_pool_test.dart`: the shipped asset
  must hold exactly 7 sets (was 0 or 7); every accepted answer in it grades
  as `accepted` **and** counts as correct, and at least one exists; seven
  consecutive days get seven different pool sets from the shipped asset,
  never the day-0 questions. `daily_test_service_test.dart`: with the
  shipped asset (the service's default pool), a failed shared read gives a
  pool set (`fbNN_*`, `fallback`), not the day-0 questions, and the next
  day a different one. All four red with an empty asset. Already there
  (synthetic pools): "with a pool, a failed read gives the pool set the
  date rotates to, marked fallback; another date gets another set",
  "seven consecutive days get seven different sets, then it repeats", and
  the P13 group "a matching answer grades as accepted and counts as
  correct".
- **[Engineering — release gate]** `scripts/preflight.sh` fails unless
  `assets/daily_test_fallback/pool.json` has 7 sets (`plutil -extract sets
  raw`, macOS); checked with the real asset (pass), an empty pool and an
  unreadable file (both fail, exit 1). README's preflight line updated.
- **[Docs]** `roadmap.md`: the fallback pool ticked in the release
  preparation list and the 1.1.0 release checklist; the release
  candidate summary no longer says the pool ships empty.
- **[Tests]** 1520 pass (1518 + 2); `flutter analyze` clean.

## 2026-10-04 (README rebuilt around three decisions; local setup moved)

On branch `1.1.0-design`; not merged, not pushed. Docs only, no `lib/`,
`proxy/` code or test changed.

- **[Product — owner] Why.** The README is the first page a hiring manager
  for a PM role reads, in about two minutes. It used to open with eight
  1.0.0 screenshots and a long feature list, and ended in a 150-line local
  setup guide. It now leads with status, four 1.1.0 screenshots and three
  decisions, each with its problem, decision, cost and evidence:
  1. one shared Daily Test per date instead of one per device (cost);
  2. the "Practice this" paywall gap and the free quota (one Daily Test
     and one 3-question practice session a day);
  3. the known flaw: plain text matching grades right answers as wrong on
     the live sets (P12), not fixed (P14).
  Every number in the cards comes from the docs and is labelled measured or
  estimate. One figure was corrected against the record before drafting:
  the owner's review found 6 of 35 live questions with a right answer
  graded wrong; "10" is the number of fallback pool corrections (7 from
  that review, 3 for consistency), not of findings.
- **[Engineering] Why three commits.** The README commit is cherry-picked
  onto `main` by the owner, so it holds only `README.md` and the four
  600 px screenshots (`screenshots/1.1.0/`): the full-size App Store set in
  `docs/design/release-1.1.0/screenshots/` is not on `main`. In that commit
  the local setup stays in the README, text unchanged, in a collapsed block
  at the end, and links to sections that exist only on `1.1.0-design` are
  full GitHub URLs (checked with `git cat-file -e main:<path>` for files,
  and by heading for sections). The second commit, which stays on the
  branch, moves the setup to `docs/development.md` (text unchanged,
  headings one level up) and updates the references in `scripts/dev.sh`,
  `scripts/preflight.sh`, `proxy/README.md` and `docs/analytics-plan.md`.
  This third commit holds the roadmap and the build log.
- **[Known limit]** `ClaudeService`'s "not configured" message still names
  the README's "Local setup" (`lib/` not touched); the README's pointer
  line leads on to `docs/development.md`. Roadmap, "Post-launch tasks":
  the message fix and turning the full URLs back to relative links once
  1.1.0 is on `main`.

## 2026-10-04 (Free practice limit: rationale recorded after the fact)

Docs only. **Recorded after the fact:** the limit of one free "Practice
this" session a day was set on 2026-09-15 (entry "free-tier 'Practice
this' leak — diagnosis + fix") without a written reason for the number.

- **[Product — owner, stated 2026-10-04]** The limit is 1 to cap the cost
  of each free user (a free user who takes the Daily Test and the practice
  session every day costs about $1.72–1.86 a month on 1.0.0, `prd-v2.md`
  §13.7, part estimate) and to point anyone who wants more practice to
  Premium.
- The quota model stays open: it is re-evaluated with four weeks of data
  (roadmap, "Post-launch tasks", "Free practice quota model").
- `case-study-material.md` §2 no longer marks the number as not in the
  record; it cites this entry and says it was written after the fact.

## 2026-10-04 (token cost data: no persistent storage for now)

Docs only; no code changed.

- **[Product — owner] Decision.** No persistent storage for token cost data
  for now. The measure of real cost is the monthly usage in the Anthropic
  Console. The shared Daily Test is one call a day, so it is a fixed item;
  the total minus that item is the cost of practice sessions. Workers
  Analytics Engine (PRD v2 §13.10, the option recommended there) stays as
  the job for when real users arrive.
- **[Product — owner] Reasons.** There are no users today, so there is no
  data to lose. §13.10's proposal was written (2026-09-21) while every
  device generated its own Daily Test.
- **[Accepted cost]** Only the total is visible, not the split per session
  or per operation. Workers Logs is not persistent: retention is 3 days on
  Workers Free and 7 days on Workers Paid (Cloudflare, "Workers Logs" page,
  pricing section, read 2026-10-04). The proxy is on Workers Free (entry
  2026-09-26, owner decisions); the retention shown in this account's
  dashboard was not checked (not verified).
- **[Note — from the record]** The legacy route
  (`POST /v1/generate-daily-test`) still generates one set per 1.0.0 device
  per active day (2026-09-26, Option A); while 1.0.0 devices are in use,
  those calls are also in the Console total
  (`1.1.0-shared-daily-test.md` §10, option 3: a separate key for the cron
  would split shared and legacy spend; not built).
- **[Docs]** `roadmap.md` ("Proxy token logging"; "6. Cost measurement")
  and `prd-v2.md` §13.10 carry a note; the earlier text is kept.

## 2026-10-05 (1.2.0 redesign — Batch 0 report; owner decisions Q1–Q18)

On branch `1.2.0`; not pushed. Batch 0 (read and measure, no code):
`docs/design/1.2.0/batch0-report.md` (`f2b99f1`). The design package is
`d26579e`. That commit was made with `--no-verify`, once, with the owner's
approval: the local PII hook matched a short pattern by chance inside
base64 PNG data. Every match was checked to be inside a `data:image`
payload; the commit body records the bypass.

- **[Product — owner] Scope.** Home, Review, Profile and Topic Practice
  (Topic Practice approved 2026-10-05). **The question screen is out of
  scope:** no layout or structure change in `practice_screen.dart`,
  `daily_test_screen.dart`, `question_app_bar.dart` or
  `practice_step_footer.dart`. They only inherit the new theme tokens.
  The report's Batch 6 is postponed, and Q11 / Q12 stay open. Its
  keyboard behaviour is to be designed separately. A known issue was
  added to the roadmap: the single-line answer field scrolls sideways.
- **[Product — owner] Decisions** (numbers from the report's §10):
  - Q1: the dark primary button is `#0D3B8F` with a 1 px `#5C7CFA` edge,
    dark mode only.
  - Q2: cards use the brief's `border` and shadow; to be judged on the
    device, and if too faint, interactive cards go back to `outline`.
  - Q3: the input edge is `#8E8577` (light) / `#85818B` (dark).
  - Q4: disabled buttons use the mockup's colours.
  - Q5: the brief's text sizes are what Medium renders; the base size is
    the brief's size ÷ 1.1.
  - Q6: the mockup's `#241200` "ink" is not a text colour.
  - Q7: medals newest first, Welcome last; this replaces N34.
  - Q8: the topic activity bar goes.
  - Q9: Home's topic tiles open the existing Topic Practice screen (no new
    route).
  - Q10: no arrows under the topic strip.
  - Q13: no allowance card for premium users.
  - Q14: weak spot detail stays a pushed screen.
  - Q15: Home's Premium row is replaced by a Review call-out; the event
    and source are unchanged.
  - Q16: the stadium plaque with a 1.5 px outline replaces the 2026-10-02
    trail sign.
  - Q17: a solid nav bar replaces the frosted glass.
  - Q18: horizontal padding is 14 under 360 pt wide, 18 above.

## 2026-10-05 (1.2.0 redesign — Batch 1: theme and typography; awaiting the device check)

On branch `1.2.0`; not pushed (the owner pushes after the device check).
Visual only: no state, routing, premium or quota check, AI/proxy call,
storage schema, analytics event or gamification math changed. No
screen layout, shared component structure, nav bar, plaque or copy
changed.

- **[Decisions this replaces]** Each is replaced by the 1.2.0 brief
  (`docs/design/1.2.0/CLAUDE-CODE-BRIEF.md`), approved by the owner.
  1. **The orange header band (D1, `BandColors.bandBackground` /
     `bandForeground`).**
     - *Why it existed:* it kept the brand orange in view after the
       full-orange scaffold was dropped.
     - *Why it goes:* the brief keeps orange for a few meaningful elements
       (the Daily Test card, the Review allowance, the question counter,
       Profile's points, the Topic access label) instead of a full-width
       bar. The app bar and scaffold are now the page colour with
       `onSurface` content.
     - The `BandColors` extension is removed. Welcome, D1's full-orange
       exception, used to inherit the band through the scaffold colour; it
       now sets its own orange (light) and neutral `surface` (dark), so it
       looks as it did.
  2. **The orange primary button.** It already stopped being one in v2.2
     (FilledButton → `secondary`). The brief makes the button the navy
     `#0D3B8F` with white text in both themes. The button moved out of
     `ColorScheme` into `AppPalette.button`, because dark `secondary` is
     now the link colour (`#B4C8FF`). Before, the dark button was `#5C7CFA`
     with `#04123A` text.
  3. **"Dark mode never uses orange as a surface" (D1).**
     - The brief puts orange surfaces in dark mode too, always with the
       dark `#241200` text: 7.71:1 on `#FF8A3D`. Light text measures
       1.99:1 (`#F0ECE7`) and 2.35:1 (white), so the dark text is the only
       legible choice.
     - Dark `onPrimary` moves from `#3D1300` to `#241200`. No orange
       surface is added in this batch.
  4. **The card rule: `outline` border plus elevation 1, radius 20.**
     - *The old rule:* a 1 px `outline` border with a black elevation 1
       and radius 20. It was chosen because `outlineVariant` measured
       1.34:1 and was hard to see on the device.
     - *The new rule (Q2):* a 1 px `border` token edge (`outlineVariant`,
       `#DED5C6` / `#45454D`) and a shadow in the brief's colour, radius
       24. The edge is 1.41:1 (light) and 1.61:1 (dark) against the card;
       the shadow does part of the separating.
     - `Card` cannot take the brief's exact shadow (offset 0,5, blur 18),
       so it uses elevation 2 in the brief's shadow colour (`#483018`
       light, black dark). The exact shadows are `AppPalette.cardShadow` /
       `navShadow`, for hand-drawn cards in later batches.
     - **To judge on the device.**
- **[Engineering] What changed.**
  - **`lib/theme.dart`: colours (batch0-report.md §1.1).** Only `primary`
    (brandOrange) keeps its role meaning. The others:

    | Role | Token | Light | Dark |
    |---|---|---|---|
    | `surfaceContainerLow` | page | `#F3EFE6` | `#151517` |
    | `surfaceContainerHigh` | card | `#FFFBF4` | `#252528` |
    | `surfaceContainerHighest` | subtle | `#F6F0E5` | `#303034` |
    | `onSurface` | textPrimary | `#1B1B1F` | `#F0ECE7` |
    | `secondary` | linkAndActive | `#0D3B8F` | `#B4C8FF`, with `onSecondary` `#0A2E70` |
    | `secondaryContainer` | info | `#D7E1FA` | `#243859` |
    | `outlineVariant` | border | `#DED5C6` | `#45454D` |

  - **`lib/theme.dart`: `AppPalette`** (a new `ThemeExtension`): the
    button, its dark edge, the disabled colours, nav surface and border,
    the input edge, the path outline and the two shadows.
  - **`lib/theme.dart`: components.**
    - Buttons: radius 14, minimum height 48 (was 52), label `labelLarge`
      (14/800 at Medium; the label used to be a fixed 16/600 that ignored
      the text size).
    - Inputs: radius 18 and the Q3 edge.
    - Cards: as above.
    - App bar: the page colour with `onSurface`.
  - **`lib/theme.dart`: type scale (report §1.3, Q5).** Every style now
    names its weight. Sizes: brand/page title 34/900 (`displaySmall`),
    Topic title 32/900, question title 26/900, card title 24/900, section
    20/800, list card title 17/800, scenario 16/400, body 14/400 and
    13/400, button 14/800, meta 12/700 and 11/600. Line heights and
    letter spacing come from the brief.
  - `lib/widgets/brand_scaffold.dart`: the band is gone (colours from
    `appBarTheme`; the `bandBottom` parameter keeps its name).
  - `lib/utils/page_title.dart`: the theme's weight (900) instead of
    w700.
  - `lib/screens/welcome_screen.dart`: its colours are pinned explicitly.
- **[Engineering] Kept as they were on purpose** (outside the batch's
  file list, each changed only to undo a side effect of the theme):
  - **The brand mark's rim.** It read `colorScheme.secondary`, so the
    dark rim would have turned `#B4C8FF` and changed the logo and the
    committed launch images (`launch_image_test` caught it). Its two
    earlier colours are now `brandMarkRim()`.
  - **The launch splash wordmark.** It inherited `headlineLarge`'s line
    height; the new 1.10 shrank it from 58 to 47 pt and moved the
    approved launch layout. It now has its own style at the font's
    natural line height.
  - **The mountain card and its plaque** (`ClimbCard`). The frame stays
    at radius 20 instead of following the card's 24, and the plaque's
    text keeps its pre-1.2.0 metrics, so its owner-approved 14 pt corners
    fit at every text size. Both are redone with the plaque (Q16).
  - **The iOS launch background** (`LaunchBackground.colorset`) is now
    `#F3EFE6` / `#151517`. It has to equal the first frame's page colour,
    or the app flashes at launch.
  - **`PracticeStepFooter`** no longer styles its button itself
    (`secondary` would have made the dark button light blue). It takes
    the theme's button, colours only; no layout change.
- **[Measured]**
  - **A theme equality bug.** A per-call `resolveWith` closure for the
    dark button edge made two identical dark themes unequal, so
    `MaterialApp` animated between them; `monthly_climb_preview_test`
    caught it. The edge property is now built once.
  - **Font.** A `TextStyle` without a weight renders identically to w400
    (same width and ink), not at the variable font's default 200.
  - **Weightless `TextStyle`s in `lib/`:** 3, all left as they are:
    - `daily_test_screen.dart:289` (debug error text);
    - `practice_length_picker.dart:320`;
    - `premium_screen.dart:1726` (a measuring fallback, unused while a
      theme exists).

    The first two are `Text` styles and take their weight from the
    ambient `DefaultTextStyle` (`bodyMedium`, w400).
- **[Tests]** `flutter analyze` clean; **1,520 passed, 0 failed** (the
  same count as before the batch). Behaviour tests unchanged. Updated
  look assertions, 14 test cases:
  - `practice_step_footer_test`, the disabled pairing (1): it now reads
    the theme's button style.
  - `climb_card_test`, the frame radius (1): the frame is 20, no longer
    the card radius.
  - `data_screen_test`, Cancel height (2): 52 → 48.
  - `premium_screen_test`, the purchase button height (5): ≥ 52 → ≥ 48.
  - `premium_screen_test`, the table or stacked layout (4): the measured
    rule is unchanged, but with the smaller default text 360 pt @1.15x
    and 393 pt @1.3x now fit the table.
  - `launch_background_test`, the hex constants (1).
- **[Side effects on screens without a mockup]**
  - **Every screen:** text is about 9 % smaller at the default Medium
    (body 14 instead of 15.4), and titles, buttons and segmented controls
    are heavier (800–900).
  - **Premium and Data:** buttons are 48 tall; the comparison table stays
    a table at two more sizes.
  - **Results and Daily Test result:** the score line in the app bar is
    no longer on orange.
  - **Onboarding:** in dark mode the selected goal is light blue with
    navy text (was `#5C7CFA` with `#04123A`). In light mode, unselected
    goals have the page colour as their fill, so their 1.5 px `outline`
    edge (2.98:1 on the page) is what separates them.
  - **Welcome:** no change.
- **[Not measured]** Anything on a device: the card shadow's strength
  (elevation 2 approximates the brief), the dark button edge, the font
  weights 400 / 800 / 900, and how the smaller body text reads.

## 2026-10-05 (1.2.0 redesign — Batch 2: shared components; awaiting the device check)

On branch `1.2.0`; not pushed. **Batch 1 was approved on a device by the
owner** (iPhone 14 Plus, light and dark): the body text reads well; the
card edge with elevation 2 separates enough, so Q2 is closed and there is
no return to `outline`; the dark button edge works; Premium looks right.

Visual only. State, routing, premium/quota checks, AI/proxy calls,
storage, analytics and gamification math are unchanged. The Home, Review,
Profile and Topic layouts and all copy are unchanged. The question screen
is not touched.

- **[Decisions this replaces]**
  1. **The frosted-glass nav bar** (roadmap, "Home + nav bar revision
     round"s): a translucent tint over a 24 pt blur, radius 32. Replaced
     by **Q17**: a solid `navigationSurface` bar with a 1 pt
     `navigationBorder` edge, the brief's nav shadow and radius 29.
     Unselected items are textPrimary (Q6); the selected item is
     linkAndActive, its label 800 instead of 600, so weight marks it as
     well as colour.
     - *Why:* the brief specifies a solid bar.
     - *Why it matters:* the label contrast on a solid surface is fixed
       and measurable (8.08–16.78:1). Through the glass it depended on
       whatever scrolled behind.
     - `NavBarClearance` still measures the laid-out bar every frame.
  2. **The trail-sign plaque** (2026-10-02, corner radius 0.7 × the frame
     = 14 pt). Replaced by **Q16**: a stadium plaque on the neutral card
     surface with a 1.5 pt `AppPalette.pathOutline` edge, its title
     16/900 in textPrimary.
     - The frame gets the same 1.5 pt edge and the list card radius (22).
     - *Why:* the brief describes a rounded, outlined plate bound to the
       map's top edge on a neutral surface; no colour comes from the
       month's map theme.
     - The Batch 1 holds go: the frame no longer stays at 20, and the
       plaque's text no longer keeps its pre-1.2.0 metrics.
     - The game engine, scoring, motion and zoom are unchanged.
- **[Engineering] What changed.**
  - `climb_card.dart`: Q16. `TrailSignBorder`, `plaqueRadiusShare` and
    its debug override are removed. With them go the two measuring tools
    that existed only to measure them
    (`tool/design_measure/batch6/plaque_numbers_test.dart`,
    `tool/scene_art/batch6_plaque_sheet.py`) and the plaque-share hook in
    `tool/design_measure/scene_art/home_render_test.dart`. The tools
    README notes the removal; the Batch 6 report's numbers stay as
    recorded.
  - `floating_nav_shell.dart`: Q17, plus `FloatingNavShell.barKey`.
  - New `widgets/section_title.dart`: 20/800 textPrimary with header
    semantics. It replaces Home's and Profile's private `_SectionLabel`s
    (14/700 in `secondary`).
  - `weak_spot_card.dart`: a list card (radius 22, padding 17).
    - The topic, when shown, becomes a linkAndActive eyebrow above the
      title. Its text is not uppercased, so the copy is unchanged.
    - The title is 17/800 and wraps instead of ending in an ellipsis.
    - The explanation is a muted two-line excerpt; the frequency stat sits
      on the info surface.
  - `app_segmented_button.dart`: a subtle tile (radius 14, 4 pt inset),
    no outline. The selected segment is the info surface with an 800
    label, the others textSecondary 700. Segments are at least 44 pt tall.
  - `locked_premium_pill.dart`: no fill or outline; the lock, "Premium"
    in 11/800 and the chevron are all linkAndActive.
  - `theme.dart`: `AppPalette.of` falls back to the palette for the
    theme's brightness when a theme has none.
  - `onboarding_screen.dart`: see the `secondary` scan below.
- **[Scan] `secondary` / `onSecondary` / `secondaryContainer` in `lib/`.**
  Dark `secondary` is the link colour (`#B4C8FF`) since Batch 1.
  - **(a) Link or active state, correct.** 18 uses:
    - `theme.dart`: outlined button foreground and side, text button,
      focused input border;
    - `loading_view.dart:74` (accent icon);
    - `practice_screen.dart:217` and `daily_test_screen.dart:328` (item
      type label; question screen, out of scope);
    - `practice_length_picker.dart:245` (selected length label);
    - `premium_screen.dart:336` (caption), `:1537` (selected plan
      border), `:1604` (check icon);
    - `legal_link.dart:33`;
    - `floating_nav_shell.dart` (active item);
    - `weak_spot_card.dart` (eyebrow);
    - `locked_premium_pill.dart`;
    - the debug-only `theme_preview_screen.dart` swatches.
  - **The info surface (`secondaryContainer` / `onSecondaryContainer`)**
    is the brief's infoSurface / onInfo in both themes, so it did not turn
    light blue. That covers the length picker's selection card and dial
    track and text, Premium's comparison strip and marks, the weak spot
    detail pill, the segmented control, the weak spot badge,
    `premium_offer_card.dart` and the theme preview.
  - **(b) Fills that turned light blue in dark mode:**
    - **`onboarding_screen.dart:216, 236`, the selected goal card:**
      rebound to `AppPalette.button` / `onButton`, plus the dark `#5C7CFA`
      button edge. Dark mode is now a navy fill with white text and a
      `#5C7CFA` edge (the fill is 1.77:1 on the dark page, the edge
      4.97:1). Before 1.2.0 it was a `#5C7CFA` fill with `#04123A` text.
      Light mode is unchanged.
    - **`practice_length_picker.dart:141, 143, 144, 148, 408`, the
      slider's active track, thumb and tick marks, the thumb's chevron and
      the dial's fill: not rebound, owner decision needed.**
      - The navy measures **1.91:1** against the dark sheet
        (`surfaceContainerLowest` `#0B0B0D`), so the thumb would vanish,
        and **1.14:1** against the dark info card the dial sits on.
      - The current link colour measures 11.84:1 and 7.09:1. The
        pre-1.2.0 `#5C7CFA` would measure 5.35:1 and 3.20:1.
    - **`topic_practice_screen.dart:211`, the activity bar's fill:** left
      alone. The bar is removed in the Topic Practice batch (Q8).
- **[Scan] Heading styles with a local `fontWeight`.** A
  `textTheme.display*/headline*/title*.copyWith(fontWeight: …)` overrides
  the theme's weight. There are 39. Below: `file:line`, style, the local
  weight → the brief's weight. To be fixed in each screen's batch, not
  here.
  - **Lower than the brief:**
    - `home_screen.dart`: `:1073` headlineLarge w800 → 900 (the brand),
      `:1104` headlineSmall w700 → 900 (the greeting), `:1354` and
      `:1430` titleMedium w700 → 800;
    - `ai_consent_screen.dart:54` titleLarge w700 → 800;
    - `avatar_picker_screen.dart:162` titleMedium w700 → 800;
    - `onboarding_screen.dart:96, 111` titleMedium w700 → 800;
    - `practice_length_picker.dart:132` titleLarge w600 → 800;
    - `premium_screen.dart:318` titleLarge w700 → 800, `:1584`
      titleMedium w700 → 800;
    - `weak_spot_detail_screen.dart:400` titleMedium w700 → 800;
    - `welcome_screen.dart:230` headlineLarge w700 → 900;
    - `loading_view.dart:81` titleMedium w600 → 800;
    - `premium_offer_card.dart:63` titleLarge w700 → 800;
    - `question_app_bar.dart:122` titleLarge w600 → 800 (out of scope);
    - `result_score_band.dart:38` headlineSmall w700 → 900.
  - **Equal to the brief (redundant):**
    - `medal_celebration.dart:252` titleLarge w800;
    - `month_card_sheet.dart:141, 211` titleLarge w800, `:145`
      titleMedium w800;
    - `monthly_medal_collection.dart:345` titleLarge w800.
  - **`titleSmall`, a style the brief does not cover** (theme w500),
    overridden to w700 / w600 / w800:
    - `ai_consent_screen.dart:129`;
    - `data_screen.dart:139, 161`;
    - `onboarding_screen.dart:270`;
    - `settings_screen.dart:506, 551, 588, 620` (debug section);
    - `weak_spot_detail_screen.dart:172` (w600);
    - `month_card_sheet.dart:165, 191, 215`;
    - `monthly_medal_collection.dart:425` (w700), `:431` (w800);
    - `premium_offer_card.dart:159`;
    - `debug_panel_screen.dart:108`;
    - `preview/monthly_medal_preview.dart:348`.
  - Deliberately fixed and not counted: the launch wordmark (a logotype,
    w700, pinned in Batch 1) and the plaque (900 from the brief).
- **[Note] Test counts.** The Batch 0 report's 1,126 counts `test(` /
  `testWidgets(` calls in the source; many sit inside loops over themes,
  sizes and text scales. That is why `flutter test` runs 1,520 test cases.
- **[Tests]** `flutter analyze` clean; **1,520 passed, 0 failed**.
  Behaviour tests are unchanged, except that two found the nav bar by its
  old widget type; only their finder changed, their assertions did not:
  - `floating_nav_shell_test` (the clearance test: `BackdropFilter` →
    `FloatingNavShell.barKey`);
  - `content_width_test` (P2's pill: `ClipRRect` → `barKey`, 2 cases).

  `climb_card_test`:
  - removed: 5 cases about the trail sign (the radius derived from the
    frame, 0.7 asking 14 pt at every text size, the measuring override,
    the sign's geometry and the radius fitting);
  - added: 5 cases (the stadium's surface, edge and title, and the frame's
    edge and radius, in both themes; the plaque centred on the frame's top
    line).

  The "Skip" `OutlinedButton` finders and the `question_app_bar` tests are
  untouched.
- **[Not done here]** Q18's padding (14 under 360 pt, 18 above) changes
  every screen's side padding (`ContentWidth.basePadding`); it was not in
  this batch's list.
- **[Not measured]** On a device: the nav bar's shadow and edge in both
  themes, the plaque at 320 pt with Large text and a large system text
  size, the segmented control's selected state, and the onboarding
  selected goal in dark mode.

## 2026-10-05 (1.2.0 redesign — Batch 3: Home; awaiting the device check)

On branch `1.2.0`; not pushed. **Batch 1 and Batch 2 were approved on a
device by the owner** (the nav bar, the plaque, the segmented controls, the
weak spot card).

Presentation only. State, routing, premium/quota checks, AI/proxy calls,
storage, analytics events, the Daily Test logic and gamification math are
unchanged. The question screen, Review, Profile and Topic Practice
layouts are not touched.

- **[Product — owner] Decisions recorded with this batch.**
  - **The length picker in dark mode:** its slider and dial stay on the
    link colour `#B4C8FF`. The navy would measure 1.91:1 on the dark sheet
    and 1.14:1 on the dark info card (Batch 2 scan). No code change.
  - **Q18:** `ContentWidth.basePadding` is 14 pt below 360 pt wide and
    18 pt above. This is the one place every screen's side padding comes
    from; it was 4.5 % of the width, clamped to 16–28 pt.
  - **A wider plaque** (owner feedback after Batch 2): its side padding
    goes from 16 to 28 pt. Measured at 320 pt, where the card is 292 pt
    wide: 234.5 pt at Large text and 289.0 pt at Large with a 1.3x system
    text size, so it stays on one line. 32 pt would reach 297 pt there.
- **[Decisions this replaces]**
  1. **The combined "Today" card** (PRD v2 §13.5 item 2). Before: one
     whole-card tap target with a small icon, the title "Daily Test" or
     "Today's test: N/M correct", and a one-line description, under a
     "Today" label.
     - Now a separate orange card. It has two states: not started (the
       real question count, "Start daily test") and done (the real score,
       "Review results"). Its navy button is the only tap target and
       calls the same `onStart` / `onViewResult`.
     - *Why:* the brief and the approved mockup; one clear action instead
       of a whole card that did two different things.
     - `HomeScreen.monthCardTodayPeek` goes from 56 to 66. The month card
       has to leave the entry visible, and the entry is now the button
       (48) plus the card padding below it (18). A test measures this.
  2. **Home's Premium row** (PRD v2 §13.5 item 5: "Premium · Unlock
     targeted practice on your weak spots", free users).
     - Replaced (Q15) by a call-out to Review's free daily practice,
       which switches to the Review tab (`HomeScreen.onGoToReview`, wired
       in `app.dart`).
     - It shows only for free users who have weak spots (see the
       deviations below).
     - *Why:* the brief ends Home with what a free user can do today
       instead of a second sales line.
     - Free users still reach the paywall from Home through the locked
       topic strip and the locked weak spots. `paywallSourceHome` and the
       events are unchanged.
  3. **The single "Topic Practice" card** becomes a "Topic practice"
     section: a sideways strip of the real `kTopics` and "Explore all
     topics". Every one of them calls the existing `_openTopicPractice`
     (Q9; free users get the paywall as before), with no scroll arrows
     (Q10).
- **[Engineering] What changed.**
  - `home_screen.dart`:
    - the brand and greeting sit in the page and scroll with it, and the
      app bar is the status bar's height;
    - the greeting is two lines, the name 900 and free to wrap;
    - the hero is 108 pt (was 60) with an edit badge;
    - `_DailyTestCard`, `_TopicStrip`, `_TopicTile`, `_SectionHeader`,
      `_CountBadge`, `_ReviewCallout`, `_HeroButton`;
    - `HomeScreen.dailyTestCardKey`, `onGoToReview`;
    - `_TodayCard`, `_PracticeModeCard` and `_PremiumRow` are removed.
    - The Home-local weights from the Batch 2 scan are gone with the code
      that held them: `:1073` brand w800 → the theme's 900; `:1104`
      greeting w700 → 900; `:1354`, `:1430` titleMedium w700 → removed.
  - `home_greeting.dart`: the optional `nameStyle` two-line mode.
  - `locked_premium_pill.dart`: `showChevron`.
  - `theme.dart`: `AppPalette.brandTint`.
  - `app.dart`: wires `onGoToReview` to the Review tab.
  - **Layout fix found by the tests:** at 320 pt with a 2x system text
    size, the card's label row ("DAILY TEST" + "Free every day")
    overflowed by 69 pt. It is now a `Wrap` with a flexible label.
- **[Copy] Old → new** (new texts from the mockup's Home tab; **for the
  owner's approval**):
  - Section label "Today" → *(removed)*.
  - The card's label → "DAILY TEST" and "✓ Free every day" *(new)*.
  - Card title "Daily Test" → "Your next step." (not started); "Today's
    test: N/M correct" → "Daily test complete." (done).
  - Description "Today's 5-question warm-up is ready — free, always." →
    "Take today’s test and move your hero forward."; "New test tomorrow.
    Tap to see today's result again." → "New test tomorrow. Review today’s
    answers."
  - Score box *(new)*: "5" / "questions" (not started), "N/M" / "correct"
    (done).
  - Button *(new)*: "Start daily test" / "Review results".
  - Card "Topic Practice" → section title "Topic practice"; descriptions
    "Deep grammar practice with plain-language feedback." / "Try it free,
    then continue with a subscription." → "Pick a topic. Build confidence
    where you need it."; "Explore all topics" *(new)*; the topic tiles use
    the existing `kTopics` titles.
  - Weak spots badge *(new)*: "1 weak spot" / "N weak spots" (the mockup
    says "1 topic").
  - Premium row "Premium" / "Unlock targeted practice on your weak spots"
    → *(removed)*. Review call-out *(new)*: "One free practice. Every
    day." / "Choose one weak spot in Review. Get AI feedback on your
    answers." / "Go to Review".
  - Hero semantics label *(new)*: "Change your avatar".
  - Unchanged: "GrammarLens", the greeting text, "Your weak spots", the
    Premium tag text "Premium".
- **[Deliberate deviations from the mockup]**
  - **The weak spots badge** says "weak spots", not "topic": an entry is
    an error type, and two can share a topic. It counts the entries Home
    shows, which Home caps at 3 (`getWeakSpots(limit: 3)`), so with more
    than three it says "3 weak spots".
  - **The Review call-out shows only for a free user who has weak
    spots.** Premium users have no quota to describe (as Q13 decides for
    Review). Without a weak spot there is nothing to choose, so the
    call-out would promise something the user cannot do yet.
  - **A topic tile opens the Topic Practice screen**, not the mockup's
    per-topic Premium dialog (Q9).
  - **The weak spot cards keep Batch 2's Premium tag** instead of the
    mockup's "Practice with Premium" link (copy unchanged).
  - **Icons are Material equivalents of the mockup's Lucide icons:**
    edit, check, arrow_forward, north_east, auto_awesome and each topic's
    existing icon.
  - **Shadows are the theme's elevation 2** (Q2, approved), not the
    mockup's CSS shadow.
  - **The score number is `headlineMedium`** (26 at Medium), not 29; the
    card title is `headlineSmall` (24), not 25. Both are the nearest
    type-scale styles.
  - **The brand stays outside the app bar,** and the app bar is the status
    bar's height, so content scrolls under it.
- **[Tests]** `flutter analyze` clean; **1,532 passed, 0 failed** (1,520
  before this batch).
  - **New and replacement tests in `home_screen_test`:**
    - the Daily Test card: not started (real count, no progress bar, the
      button opens the Daily Test); done (the real score, "Review
      results", tomorrow's line); the button calls `onViewResult`; only
      the button is the entry; orange with onOrange text in both themes
      and a navy button; the peek equals the button plus the padding;
    - the analytics entry through the button;
    - the card at full content width at 320 / 390 / 430;
    - the strip: the real topics, not the mockup's; free → Premium screen
      for a topic and for "Explore all topics"; premium → Topic Practice
      for both; a live entitlement change; a sideways drag leaves the page
      where it is;
    - the order: card, mountain, topics, weak spots, call-out;
    - the Review call-out: shown for a free user with weak spots and
      switches the tab; hidden for premium; hidden without weak spots;
      no Premium row;
    - the count badge;
    - no overflow scrolling top to bottom at 320 / 390 / 430 pt, Large
      text, light and dark, with a long name: the greeting and the hero do
      not overlap, the whole name shows, and the last item comes into
      view.
  - **Removed (replaced by the above):**
    - the three "Today" tests;
    - "shows the Topic Practice card"; the full-width card test (old
      padding formula); the old order test; the three Topic Practice card
      tests;
    - the four Premium row tests.
  - **Finder changes only, assertions unchanged:**
    - "Daily Test" → "Start daily test" and "N/M correct" → "Review
      results": `home_screen_test` (×6), `home_daily_test_service_test`
      (×6), `first_launch_climb_test` (×1), `app_resume_test` (×1);
    - `month_card_test`: the card by `dailyTestCardKey`, and the tap on
      the button;
    - `home_day0_paywall_test`: the Premium row → "Explore all topics",
      still asserting `mode_selected: premium` and source `home`;
    - "Topic Practice" → "Topic practice" in two scrolling tests;
    - two weak spot taps now pump after `ensureVisible` (Home got longer).
- **[Not measured]** On a device:
  - the orange card and the edit badge in dark mode;
  - the topic strip's swipe next to the page scroll;
  - the larger hero's flight to the avatar picker;
  - the month card's peek during the zoom;
  - VoiceOver order;
  - the Home screenshots for the App Store, which change.

## 2026-10-05 (1.2.0 redesign — Batch 4: Home revisions and Review; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner saw Batch 3 on a device and
approved its copy list and deliberate deviations,** including the Review
call-out showing only to free users who have weak spots.

Visual only, plus one read. State, routing, the premium/quota checks and
how the quota is spent, AI/proxy calls, storage, analytics events and
gamification math are unchanged. The question screen, Profile and Topic
Practice are not touched.

- **[Home revisions — owner device feedback]**
  1. **The hero's edit badge is gone.** Tapping the avatar still opens the
     picker with the Hero flight, and "Change your avatar" is still its
     label.
     - *Found while testing this:* Batch 3's `Semantics(button, label)` on
       the hero, `Semantics(header)` on the brand and the same on
       `SectionTitle` had no `container`. Their flags and labels merged
       into the enclosing node (a whole list item) instead of marking
       their own widget. All three now form their own node.
  2. **The score box shows its label above the value.**
     - Done: "correct" over "N/M". Not started, for the same layout:
       "questions" over the count.
     - The label goes from `labelSmall` (11 at Medium) to `labelMedium`
       (12/700), one step up. The value stays `headlineMedium` (26/900).
  3. **The greeting line is larger: 22 pt at Medium** (`titleLarge` ×
     1.1, weight 600, textSecondary; 20 / 22 / 24 at Small / Medium /
     Large). It sits above the 20 pt section titles and below the name
     (24) and the brand (34).
     - With the real font, "Good afternoon," measures 172.2 pt at Large.
       So the gap to the hero goes from 12 to 8 pt (the mockup's 6), and
       it fits beside the hero at 320 pt (176 pt).
     - Tests check the size order and a long name wrapping at 320 pt,
       Large.
  4. **The weak spots badge shows the real total.**
     - The source is `StorageService.getTopicStats()`, an existing read:
       its per-topic `COUNT(DISTINCT error_type)` is the same grouping
       `getWeakSpots` uses, so the sum is the number of weak spots.
     - No new storage code and no writes. If the read fails, the badge
       falls back to the cards shown.
     - Home still shows at most three cards.
- **[Review]**
  - **Header.** "Review" (34/900, −1.1) and "Turn your mistakes into
    progress." sit in the page; the app bar is the status bar's height.
  - **`DailyPracticeCard`, free users only (Q13).**
    - *Available:* brandOrange with onOrange text in both themes, the
      eyebrow "YOUR DAILY PRACTICE", the remaining count and a check icon.
    - *Used today:* the subtle surface with a border, its own text and a
      clock icon, and no free-practice call to action.
    - **N1:** it reads the existing `getFreePracticeCountForToday()`
      against `freeDailyPracticeLimit`, plus the entitlement. The reads
      happen on load, when the tab becomes visible, when a weak spot's
      screen closes, and on an entitlement change.
    - The card only shows the allowance. It is still spent only when
      `launchPracticeSet` generates a set; opening a weak spot spends
      nothing (tested).
    - The card is hidden until the first read answers, so it never shows
      the wrong state.
  - **List.**
    - The heading is "Saved weak spots" with the total (the same
      `getTopicStats` read).
    - The sort control moved from the app bar to the heading. The orders
      and their storage are unchanged.
    - The cards are Batch 2's `WeakSpotCard`, unlocked as before.
  - **Empty.** No allowance card (there is nothing to spend it on), and a
    way back to the Daily Test: the Home tab, as before. The loading
    state and the error with Retry keep their behaviour, under the
    header.
- **[Weak spot detail]** Still a pushed screen (Q14), restyled.
  - **Layout:**
    - the topic as an eyebrow, left out when it would repeat the title;
    - the weak spot's name as the title (26/900);
    - the frequency on the info surface;
    - the recap in a "Saved feedback" panel;
    - "Recent mistakes" as a `SectionTitle` over the same mistake cards.
  - **Buttons by allowance state (N3):**
    - a free user with the allowance left: "Start free practice", with
      the existing "1 free practice today" under it;
    - used up: "Practice with Premium", the same paywall entry, source
      and quota-exhausted event, with the existing used-today message;
    - premium: "Practice this", unchanged.
  - The generating screen still replaces the page, so the action cannot
    start twice.
- **[Copy] Old → new** (new texts from the mockup's Review tab):
  - **Review:**
    - The title "Review" moved from the app bar into the page.
    - New: "Turn your mistakes into progress."
    - New: "YOUR DAILY PRACTICE" · "One weak spot. One step forward." ·
      "Choose any saved weak spot below. Practice for free and get AI
      feedback." · "1 free practice available today".
    - New (used state): "Today’s practice is complete." · "Keep reviewing
      your saved feedback. Your next free practice is available
      tomorrow." · "Next free practice tomorrow".
    - New: "Saved weak spots" and its count; sort tooltip "Sort weak
      spots". The sort labels are unchanged.
    - Empty: "Practice a topic and your mistakes will show up here." →
      "Mistakes from your Daily Test and practice will show up here.";
      "Start practicing" → "Go to Daily Test". "No weak spots yet." is
      unchanged.
  - **Detail:**
    - The topic's name is no longer the app bar title. It shows as the
      eyebrow (when it differs), and the rule's name, a small line before,
      is now the title.
    - New: "Saved feedback".
    - Free user's button: "Practice this" → "Start free practice".
    - Used-up state: the muted "Practice this" row with the Premium tag →
      a "Practice with Premium" button; the message under it is
      unchanged.
    - Unchanged: "Recent mistakes", "Practice this" (premium), "1 free
      practice today".
- **[Deliberate deviations from the mockup]**
  - **Spelling:** "Practise" → "Practice", the app's American spelling.
  - **The used card has no Premium link.** The way to Premium stays on
    each weak spot's screen ("Practice with Premium").
  - **The count shows the total, while the list shows up to 10** (the
    existing `getWeakSpots` default); unchanged behaviour.
  - **The detail stays a pushed page, not a sheet (Q14).** The mockup
    sheet's footnotes ("Use today’s free practice on this weak spot.",
    "Your next free practice is available tomorrow.") are replaced by the
    existing captions, as N3 asked.
  - **The cards keep Batch 2's single frequency badge**, not the mockup's
    split count and date.
  - **The empty state's button switches to the Home tab**, where the Daily
    Test card is; it does not open the test (no new route).
- **[Owner decision recorded]** The length picker's slider and dial stay
  on the link colour in dark mode (from Batch 3; no code change).
- **[Tests]** `flutter analyze` clean; **1,559 passed, 0 failed** (1,532
  before this batch).
  - **New:**
    - `review_screen_test.dart` (23): the card available, used (no free
      CTA, its own icon) and hidden for premium; re-read on tab return and
      after the detail closes; a trial hiding it live; the empty state;
      the list and its total; the stored sort order and a new choice being
      saved; no overflow at 320 / 390 / 430 pt, Large text, light and
      dark, both states.
    - `home_screen_test`: no edit badge, and the "Change your avatar"
      control opens the picker; the score box order and label size; the
      greeting size order; a long name wrapping at 320 pt, Large; the
      badge showing 7 with three cards.
  - **Changed:**
    - The Home test fake's `getWeakSpots` now honours its limit, and its
      `getTopicStats` can answer.
    - `weak_spot_detail_screen_test` (3): the button labels; the
      exhausted case asserts "Practice with Premium" instead of
      `LockedPremiumPill`.
    - `practice_launch_free_tier_test` (2) and
      `practice_launch_consent_test` (the helper used by 8 cases): finders
      only, for the free user's new label. Their assertions on generation,
      quota, consent and routing are unchanged.
- **[Not measured]** On a device: the two card states in both themes, the
  sort menu in the list heading, the detail screen's new header with the
  back button, and the larger greeting next to the hero.

## 2026-10-05 (1.2.0 redesign — Batch 5: owner device feedback on Home and Review; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner saw Batch 4 on an iPhone 14
Plus (release build); its copy was approved.** Five items, each in its
own commit(s).

Visual only, plus one new analytics value (below). State, routing,
premium/quota checks and how the quota is spent, AI/proxy calls,
storage, event definitions and gamification math are unchanged. The
question screen, Profile and Topic Practice are not touched.

- **[1] Headings look thin on the device: diagnosis. Status: waiting for
  the device.**
  - **Observation (owner):** "GrammarLens", the Review title and the card
    titles look lighter than the mockup's 900.
  - **H2, ruled out:** a local style lighter than the theme. With the
    real Home and Review rendered, the resolved styles are:
    - "GrammarLens" 34 / w900 / −1.4;
    - "Review" 34 / w900;
    - the Daily Test and Review card titles 24 / w900; the used card's
      title 20 / w900;
    - the section titles 20 / w800; the weak spot titles 17 / w800;
    - "Mountain of Learning" 16 / w900.

    All are NunitoSans, from the theme, with no `fontVariations`.
  - **H3, not supported:** a rasterization or letter-spacing difference.
    The same text at the same settings has the same width in both
    renderers: "GrammarLens" at 34 / 900 / −1.4 is 215.4 px in the mockup
    (browser, Google Fonts Nunito Sans, measured with the DOM) and
    215.4 pt in Flutter (the bundled font, test engine).
  - **H1, plausible, needs the device:** iOS may not drive the variable
    font's `wght` axis from `FontWeight`.
    - Measured in the test engine: when a weight is requested above the
      instance being used, Skia adds synthetic bold. Weight 800 with
      `wght` 600 has the advance widths of 600 and 10 % more ink.
    - If iOS ignores `FontWeight`, every heading is drawn from the file's
      default instance, ExtraLight (200), thickened synthetically. That
      would look exactly like what the owner describes.
  - **(c) done:** the debug-only Theme Preview has a weight table. Rows
    200 / 400 / 600 / 700 / 800 / 900; columns `FontWeight` only,
    `FontVariation` only, both; each sample with its measured width.
    - The test engine gives the same width in all three columns, growing
      with the weight.
    - On the device, a `FontWeight` column that stays at one width
      confirms H1.
    - It is reached from Settings → Developer, which only debug builds
      show. Text rendering is the same in a debug build on the same phone.
  - **(b) on hold (owner).** Putting `fontVariations` in the text theme
    means every local `copyWith(fontWeight: …)` (85 in 36 files) must go
    through one helper. Otherwise the theme's `wght` wins: measured, 600 +
    `wght` 800 renders at 800. Three of those overrides are in
    question-screen files. The owner chose to check the table on the
    device first. The requested "fontWeight and fontVariations match"
    test belongs to (b) and waits with it.
- **[2] Review's "used today" card is navy and offers Premium.**
  - `AppPalette.button` (`#0D3B8F`) with white text, 10.30:1; secondary
    text `#DFE8FA` (new `AppPalette.onButtonMuted`), 8.37:1.
  - In dark mode the button's `#5C7CFA` edge: the navy is 1.77:1 on the
    dark page, the edge 4.97:1.
  - New: "Want more practice today?" and an orange "See Premium" button.
    - brandOrange with onOrange text: 6.93:1 light, 7.71:1 dark. Its
      edge against the navy: 3.95:1 light, 4.39:1 dark.
    - The dark button's blue edge is set off explicitly (a null side falls
      through to the theme).
    - It opens the existing Premium screen, and the entitlement is read
      again when it closes.
  - The available state stays orange. The states differ in text and icon
    too. Premium users still don't see the card.
  - **Analytics (owner's choice):** a new value of the existing
    `paywall_viewed` `source`: `review_quota`
    (`AnalyticsService.paywallSourceReviewQuota`). It keeps this entry
    point apart from `weak_spot_quota`. No new event or parameter;
    `analytics-plan.md` lists it.
  - **Copy:** the proposal is kept. "See Premium" names what opens, and
    "Want more practice today?" makes no claim about how much (Premium is
    10 sessions a day).
- **[3] Home's Review call-out is one tap target.**
  - One `InkWell` in one semantics button. "Go to Review" is now its label
    in the link colour, not a `TextButton`, so there is no button inside a
    button.
  - Taps at the corners and the centre all switch to Review (tested).
- **[4] Home's weak spot cards follow the mockup.**
  - A `withAction` variant of `WeakSpotCard`, Home only: the topic
    eyebrow when it differs, the title, the frequency as a muted line, and
    the action line.
    - A free user: a lock and "Practice with Premium".
    - A premium user: "Practice this".
  - No excerpt, no trailing chevron or tag. The action is part of the
    card's one tap target, so the tap does what it did: free → the paywall
    naming the weak spot (source `home`); premium → the weak spot's
    screen.
  - Review's cards are unchanged.
- **[5] A soft backlight behind Home's hero.**
  - Light: the card shadow brown `#483018` at 16 %. Dark: a warm glow,
    `#FF8A3D` at 22 % (`AppPalette.heroBacklight`). Static.
  - A radial gradient inside the hero's 108 pt square, fading out at its
    edge, so nothing clips it and it never reaches the greeting.
  - Behind the `Hero`, so the flight to the picker carries only the
    avatar.
- **[Copy] Old → new:**
  - Review, used card: new "Want more practice today?" and "See Premium".
  - Home weak spot cards:
    - the excerpt is no longer shown on Home;
    - the frequency is a plain line instead of a badge;
    - new action line: "Practice with Premium" (free), "Practice this"
      (premium); the Premium tag on these cards is gone;
    - Review unchanged.
  - Home Review call-out: "Go to Review" is the same text, now a label
    rather than a button.
- **[Tests]** `flutter analyze` clean; **1,568 passed, 0 failed** (1,559
  before this batch).
  - **New:**
    - the Theme Preview weight table (rows, columns, matching values);
    - the used card: navy, white text and the dark edge in both themes;
      See Premium opening Premium with `review_quota`;
    - the Home call-out: five tap points, one semantics button, nothing
      tappable inside;
    - the Home weak spot card: a tap on the title opens the same paywall,
      and there is no button inside;
    - the hero backlight: colour, bounds and clear of the greeting at 320
      and 430 pt, Large, both themes; not inside the `Hero`.
  - **Changed:**
    - `review_screen_test`, the used card's "no button" check: it used
      `find.byType(ButtonStyleButton)`, which matches no subtype, so it
      passed without checking anything. It now matches subtypes and
      expects exactly the See Premium button.
    - Two Home weak spot tests tap the action line instead of the excerpt
      the Home card no longer shows. The outcomes asserted are unchanged.
- **[Not measured]** On a device:
  - the weight table (H1);
  - the navy card and its orange button in both themes;
  - the hero's shadow in light mode, which is subtle at 16 %;
  - the Home weak spot cards and the call-out's ripple.

## 2026-10-05 (1.2.0 redesign — Batch 6: the font weight fix, the hero's shadow, tab transitions; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner saw Batch 5 on the device and
approved** the Review used card, Home's weak spot cards and the call-out.

State, routing, premium/quota checks, AI/proxy calls, storage, event
definitions and gamification math are unchanged.

- **[1] Font weight: H1 confirmed on the device, and fixed.**
  - **Diagnosis, in order** (Batch 5):
    - H2 (a local style lighter than the theme) was ruled out: the
      headings resolved to 800–900 from the theme.
    - H3 (rasterization or letter spacing) was not supported: "GrammarLens"
      at 34 / 900 / −1.4 measures 215.4 in both the mockup and Flutter.
    - H1 was left.
  - **Device evidence (owner, iPhone 14 Plus, debug build, the Theme
    Preview weight table).** The "FontWeight only" column kept one
    thickness and width from 200 to 900, while "FontVariation only" and
    "both" grew row by row. On iOS, `FontWeight` does not drive
    `NunitoSans-Variable.ttf`'s `wght` axis. All text was the default
    instance (ExtraLight 200) with synthetic thickening, and has been
    since 1.0.0. The test engine resolves weights, so no test could show
    it.
  - **Fix:**
    - `wghtFor()` and `TextStyle.withWeight()` in `theme.dart` set
      `fontWeight` and `FontVariation('wght', n)` together.
    - Every text theme style is built through it.
    - So is every local weight in `lib/`: **87 call sites in 35 files,
      36 `lib/` files in all** with `theme.dart`.
    - Converted by a script that rewrites `copyWith(…, fontWeight: X, …)`
      / `TextStyle(…, fontWeight: X, …)` into `….withWeight(X)…`, keeping
      the other arguments. Two `const` declarations became `final`; one
      `const Text` lost its `const`.
  - **Question-screen exception (owner-approved).** Only the weight token
    changed on six lines:
    - `practice_screen.dart:217, :235`;
    - `daily_test_screen.dart:328, :344`;
    - `question_app_bar.dart:122, :150`.

    The owner extended the original three: `:235`, `:344` and `:150` were
    the instruction (w700) and the counter (w700), and unconverted the
    instruction would have dropped to 400. Each of the three files also
    needed `import '../theme.dart';` for the helper. They render with
    their intended weights, unchanged.
  - **Kept raw, marked:** the Theme Preview table's FontWeight and "both"
    samples, which are what the device check reads.
  - **(f) Styles with no weight:**
    - the `Text` styles in `daily_test_screen`, `practice_length_picker`
      and the preview's width labels take the ambient `bodyMedium` weight
      together with its `wght` (tested);
    - Premium's text measuring merges the ambient style, and its styles
      carry `wght`;
    - the only one that would not inherit is a measuring fallback in
      `premium_screen.dart` used only without a theme.
  - **(h) No existing test changed.** The test engine already drew real
    weights. The overflow tests at 320 / 390 / 430 pt with Large text
    pass, and so do real-font renders of Home (390 light and dark, 320
    Large) and Review.
  - **Guard:** `test/font_weight_guard_test.dart`:
    - no raw `fontWeight:` in `lib/` outside the marked lines; checked to
      fail on a new raw override;
    - every text theme style's `wght` equals its weight, in both themes and
      all text sizes;
    - `withWeight` sets both;
    - an unweighted `Text` style inherits a matching pair.
  - **Roadmap:** a known issue, the same bug in 1.0.0 and 1.1.0; carrying
    the fix into 1.1.0 is the owner's decision, not done now.
- **[2] Home's hero: stronger in light, brighter in dark.** The owner did
  not notice the light shadow. Before → after:
  - **Light backlight:** `#483018` 16 % → **30 %**, its centre lower (0.12
    → 0.25).
  - **New light ground shadow** (`AppPalette.heroGround`): a blurred
    ellipse under the hero, 88 × 16 pt, `#483018` at **32 %**, σ 6. Its
    visible blur reaches about 2 pt past the square's sides and about 8 pt
    below it: inside the 8 pt gap to the greeting and the 12 pt gap to the
    card, and well inside the screen (tested at 320 and 430 pt, Large).
  - **Dark glow:** `#FF8A3D` 22 % → **30 %**; no ground shadow in dark.
  - Static. Beside the `Hero`, not in it.
  - Real-font before/after renders at 390 pt, light and dark, were
    compared.
- **[3] Tab switches fade through.** `TabFadeThrough` wraps the shell's
  `IndexedStack`, so every switch gets it: the nav bar, Home's call-out
  and Review's "Go to Daily Test".
  - The tab being shown fades in and settles from **0.98 scale over
    220 ms, `Curves.easeOut`**. The tab being left goes at once, so two
    tabs are never drawn together.
  - Nothing is rebuilt: State, scroll position and loaded data are kept
    (tested with the same State object and the same scroll offset).
  - The nav bar's selection updates at once. A second switch
    mid-transition restarts it for the new tab. With reduce motion it is
    immediate.
  - A tab switch fires no analytics event, before or after.
- **[Tests]** `flutter analyze` clean; **1,576 passed, 0 failed** (1,568
  before this batch).
  - New: `font_weight_guard_test.dart` (4) and `tab_fade_through_test.dart`
    (4). The hero test now also covers the ground shadow.
  - No existing assertion changed.
- **[Not measured]** On a device:
  - the headings and body text at their real weights (and any line that
    now wraps differently because the text is wider: the widget tests'
    overflow checks use the test font, which is wider still);
  - the hero in light and dark;
  - the tab fade's feel.

## 2026-10-05 (1.2.0 redesign — Batch 7: the hero's shadow, the tab slide, Profile; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner saw Batch 6 on the device and
approved** the font weights (they match the mockup), Large text (no
shifting) and the question screen.

State, routing, premium/quota checks, AI/proxy calls, the storage schema,
analytics event definitions and medal/score math are unchanged. The
question screen and Topic Practice are not touched.

- **[A1] Home's hero in light mode: one ground shadow** (owner: only the
  shadow under the feet). Before → after:
  - The round backlight (#483018 at 30 %, a radial gradient in the hero's
    square) is gone in light mode (`AppPalette.heroBacklight` is null
    there).
  - The ground ellipse is now the only shadow: **80 × 16 pt, #483018 at
    45 %, σ 5, 4 pt above the square's bottom** (was 88 × 16, 32 %, σ 6).
    Its visible blur stays inside the square's sides and about 6 pt below
    it (tested at 320 and 430 pt, Large).
  - It used to sit on top of the avatar's own ellipse (`AvatarTile`, black
    at 20 %, 70 × 17 pt, σ 8.6). A new `AvatarTile.groundShadow` flag
    leaves that one out under Home's light hero, so the feet get one
    shadow. Everywhere else the avatar keeps it.
  - Dark mode is unchanged: the glow (#FF8A3D at 30 %) and the avatar's
    own ellipse. Real-font renders at 390 pt: dark is pixel-identical,
    light differs only around the hero
    (`docs/design/1.2.0/batch7/hero_390_light_before_after.jpg`).
- **[A2] Tab switches slide like a pushed page** (owner: the transition
  Premium opens with). `TabSlideSwitcher` replaces Batch 6's
  `TabFadeThrough` over the `IndexedStack`.
  - **Values, from the iOS page route** (`CupertinoPageTransitionsBuilder`,
    the platform default for `MaterialPageRoute` on iOS, which pushes
    Premium): 500 ms; the new tab from a full width away with
    `Curves.fastEaseInToSlowEaseOut`; the old one a third of the width the
    other way with `Curves.linearToEaseOut`. The route's edge shadow is not
    copied.
  - Direction by tab order: to a tab on the right the content comes in from
    the right and the old leaves to the left; to the left, the mirror image.
  - It does the stack's job itself, since a slide draws two tabs: each tab
    has a fixed keyed slot and is `Offstage` when not in view (laid out,
    State and tickers kept, not painted, not hit, not in semantics; test
    finders skip it, as with an `IndexedStack`). Nothing is rebuilt; State,
    scroll position and data are kept (tested).
  - The nav bar does not move and its selection changes at once. Taps on
    the tab being left are swallowed during the slide. A second switch
    mid-slide starts from the tab selected last and lands on the tab
    tapped. Reduce motion: immediate. No edge swipe back.
  - Every switch goes through it: the nav bar, Home's Review call-out and
    Review's "Go to Daily Test".
- **[B] Profile matches the mockup** (`settings_screen.dart`,
  `monthly_medal_collection.dart`, `medal_badge.dart`). Presentation only:
  `_loadMedals`, the analytics view, the save path and the developer
  sections are as they were.
  - **Header** in the page, as on Review: "Profile" (`displaySmall`, 34 /
    900 / 1.10 / −1.1 at Medium) and "Your journey, your way.". The app bar
    is the status bar's height only.
  - **Identity card**: "Your companion", the hero centred in a 158 × 158
    box (the `Hero` to the picker kept, tag `avatarHeroTag`), "Change your
    avatar ›"; under a rule, "Your name", the name and "Edit".
  - **N8, the name in place**: Edit opens the field (focused, starting
    from the saved name), Save and Cancel in the same card. Save is off for
    an empty or blank name (`_canSaveProfile`, unchanged), as is the
    keyboard's Done. Cancel puts the saved name back and returns the focus
    to Edit. No length limit; a long name wraps. UI state only.
  - **Medal collection (Q7)**: a horizontal strip with no card, disc or
    fill behind the medals (78 pt discs in 92 pt slots, 16 pt apart). **The
    running month first, then the finished months newest to oldest, the
    Welcome badge last. This replaces N34** (Welcome first, then oldest to
    newest): the owner's Q7 decision (2026-10-05), so the month being
    climbed is where the eye starts and the history reads back in time.
    The running month without a tier shows its theme's Bronze at **.38**
    opacity (`MonthlyMedalCollection.runningFade`; other unearned medals
    keep .5); its label and "In progress" are not faded. "N earned" beside
    the title: the Welcome badge and every month with a tier, the running
    month included once it has one.
  - **N10, a medal's detail**: `showMedalDetail` kept, now a card: a close
    button, the medal at 156 pt, the month (or "Welcome"), "Earned" / "Not
    earned yet" with an icon, then the theme and tier, steps and points,
    and for the running month the next medal ("Reach T points to earn X."
    and, in bold, "N points to go."). **240 ms**: the card fades in
    (`easeOut`) and the medal grows from .5 (`easeOut`); with reduce motion
    it only fades. The focus moves to the close button and comes back to
    the medal that opened it. A tap outside closes it.
  - **N9, the progress card**, its own card under the strip: "‹Month›
    progress", the theme and active days, the points in an orange label,
    "Next medal ‹Tier›" with "score / threshold pts" and the bar towards
    it, the line under it, the three thresholds with their tier dots, and
    "Monthly total: score / max points". Every number from
    `MonthlyMedalRules` (`nextTier`, `threshold`, `maxScore`) and
    `MonthlyMedalProgress`; no rule added. Four states:
    - before Bronze: "N points to your first monthly medal";
    - Bronze: "Bronze earned · N points to Silver";
    - Silver: "Silver earned · N points to Gold";
    - Gold: "Top medal Gold", "score / max pts", a full bar and "Gold
      earned. That's this month's top medal." No count is ever negative
      (`nextTier` is always above the score; tested for two months).
    It replaces the shelf's "This month" bar (N33, N38).
  - **Appearance** is a card: "Theme" and "Text size" with icons, the
    Batch 2 segments, and "A little practice, every day.". Inside the card
    the theme control is 34 pt narrower, and at 320 pt "System" broke
    mid-word beside its icon; the icons now show only while the longest
    label fits beside one (measured with the real font: none at 320 pt,
    kept at 390 and 430 pt).
  - **App information**: Data and Credits in a card, each a 64 pt link row
    with a 34 pt icon tile, opening their screens as before. The Developer
    section and the Debug row are unchanged (debug builds only).
  - Not built (mockup preview tools): the collection picker and the sample
    past months.
- **[Copy] Old → new**
  - Profile title: the app bar "Profile" → the page title "Profile"; new
    "Your journey, your way.".
  - The section title "Profile" and the label "Avatar" → gone; new "Your
    companion".
  - "Change avatar" → "Change your avatar".
  - "Name" (label) → "Your name"; new "Edit", "Cancel". "Save", "Saving…"
    and the field's hint "Your name" are unchanged.
  - Snackbar "Profile saved." → "Name saved".
  - "Your medals. Tap one to see its month." / "Your medals will appear
    here once earned." → gone; new "N earned".
  - The bar's "This month", "N points", "‹Tier›" / "T" and "‹Theme› ·
    N / M points · N active days" → the progress card's "‹Month›
    progress", "‹Theme› · N active day(s)", "N" + "points" (or "point"),
    "Next medal ‹Tier›" / "Top medal Gold", "N / T pts", the four lines
    above, "‹Tier›" + "T pts", "Monthly total: N / M points". Its
    semantics label begins "‹Month› progress" instead of "This month".
  - Medal detail: the month as the title, then the theme · tier · steps ·
    points lines → title, new "Earned" / "Not earned yet", "‹Theme› ·
    ‹Tier› medal[ · in progress]", "N / D steps · N points", new "Reach T
    points to earn ‹Tier›." and "N points to go."; "No medal yet · in
    progress" → the status line. Welcome: "Welcome to the climb" →
    "Welcome", new "The beginning of your journey."; "Earned in ‹Month
    Year›" unchanged; its "Not earned yet" line → the status line. New:
    the close button's "Close" tooltip.
  - New: "Theme", "A little practice, every day.", "App information".
  - Unchanged: "Medal collection", "In progress", the slot labels ("Oct
    2026", "Welcome"), "Appearance", "Text size", the segment labels,
    "Data", "Credits", "Retry medal history", the slots' semantics labels.
- **[Deliberate departures from the mockup]**
  - Cards are the theme's `Card` (Q2: border token and elevation), not the
    mockup's CSS shadow; the name field is the app's input (radius 18, the
    Q3 edge), not the mockup's 12 pt tile field.
  - The running month's faded medal is also desaturated (N10's fade),
    not only at .38.
  - The detail is a centred card, not a sheet placed near the medal.
  - "Name saved" is the app's snackbar, not a line in the card.
  - The tier dots use the app's tier colours (`medal_tier_color.dart`).
  - The small 11–12 pt meta text scales with Small / Medium / Large.
  - The theme segments lose their icons where a label would break.
  - The progress lines after Bronze ("‹Tier› earned · N points to …") and
    at Gold are proposals: the mockup shows only the before-Bronze state.
  - The tab slide has no edge shadow.
- **[Tests]** `flutter analyze` clean; **1,612 passed, 0 failed** (1,576
  after Batch 6).
  - **New:** `tab_slide_switcher_test.dart` (9: the route values, both
    directions with positions at 250 ms, State and scroll kept, reduce
    motion, a second switch mid-slide, swallowed taps, the nav bar still);
    `profile_layout_test.dart` (18: the header style, the identity card and
    its Hero, N8 Save / Cancel / empty / blank / a long name, the medals
    from real data, the cards and the Data and Credits rows, 320 / 390 /
    430 pt × Large × light and dark with a long name and the editor open,
    clearing the nav bar at three widths); `profile_theme_segments_test.dart`
    (5, real font); in `monthly_medal_collection_test.dart`: Q7's order,
    no background, the .38 fade with full-strength text, `earnedCount`,
    240 ms and reduce motion, focus in and back, the running month's
    detail before Bronze / past Bronze / at Gold, the progress card's four
    states for two months (thresholds from the rule, no negative), its
    head and orange label, and its place under the strip;
    `avatar_tile_test.dart` (the `groundShadow` flag).
  - **Changed, with the reason:**
    - `tab_fade_through_test.dart` → `tab_slide_switcher_test.dart`: the
      transition it tested is replaced (A2).
    - `home_screen_test.dart`, the hero backlight test: light mode has no
      backlight now (A1); it checks the single ground shadow and the
      avatar's ellipse being off there, dark as before.
    - `monthly_medal_collection_test.dart`: N34's order test → Q7's; the
      caption checks removed (the caption is gone); `shelf().first/last`
      swapped where the order moved Welcome to the end; the detail lines
      updated to the new copy; the N33 / N38 bar tests replaced by the
      progress card's; "fits 320 pt" now checks one scrolling row.
    - `settings_screen_test.dart`: five tests open Edit before using the
      name field (it is behind Edit now; the assertions are unchanged);
      the empty-collection caption → "0 earned"; the medal race test finds
      the score by "Monthly total: …" instead of the old bar line; the
      avatar round-trip test checks the closed name row instead of a Save
      button that is no longer on screen; the section order test uses the
      new labels and includes the progress card.
    - `debug_sample_collection_test.dart`: the running month's points are
      found on the progress card ("Monthly total: …") instead of the bar's
      "N points".
  - Not a test change: the nav bar's own row overflows by 4 pt at 320 pt
    with Large text **in the test font** (wider than Nunito Sans), so
    Profile's overflow sweep runs without the shell; the real-font renders
    at 320 pt Large show no overflow.
- **[Renders]** `tool/design_measure/v120/` (README):
  `docs/design/1.2.0/batch7/profile_390_light_dark_detail_edit.jpg`.
- **[Not measured]** On a device:
  - the light hero's shadow strength;
  - the tab slide's feel (500 ms, as Premium's push), a quick second tap,
    and that each tab's scroll position survives;
  - Profile's cards, the 158 pt hero and its flight to the picker and
    back, the name editor with the keyboard, the strip's scrolling, the
    medal detail with and without Reduce Motion;
  - on Home in light mode, the end of the flight back from the picker: the
    flying avatar brings its own ellipse and lands on the hero's ground
    shadow, so two shadows may show for a moment.

## 2026-10-05 (1.2.0 redesign — Batch 8: owner device feedback on Batch 7; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner saw Batch 7 on an iPhone 14
Plus** and asked for five corrections, each in its own commit. No new
screen. State, routing, premium/quota checks, AI/proxy calls, the storage
schema, analytics event definitions and medal/score math are unchanged;
the question screen and Topic Practice are not touched.

- **[1] The nav bar rose with the keyboard** (editing the name on Profile).
  - **Cause:** not the shell reading `viewInsets`. app.dart wrapped the
    shell in a `Scaffold` with the default `resizeToAvoidBottomInset:
    true`; with the keyboard open it shrank its body, the shell's `Stack`,
    by the keyboard's height, and the bar, `Positioned` at the Stack's
    bottom, moved up with it.
  - **Fix, in the shell only:** `FloatingNavShell` is now its own root
    `Scaffold` with `resizeToAvoidBottomInset: false` (app.dart's Scaffold
    is gone). The bar keeps its place and the keyboard covers it. The
    inset still reaches each tab's own Scaffold (`BrandScaffold`), which
    resizes its list, so a focused field on any tab stays in view (Home and
    Review have no text field today). The name field's scroll padding
    (88 pt below) also brings the Cancel row into view.
  - Tests: Profile with a 336 pt keyboard inset (the bar's rect unchanged,
    under the keyboard's top; the field, Save and Cancel above it); the
    shell alone with a field in a tab.
- **[2] The medal detail is back to its pre-Batch 7 form.**
  `showMedalDetail` is as at `efa5b54`: the medal at 144 pt over the
  darkened screen, the month, theme, outcome and steps · points lines (the
  Welcome badge: "Welcome to the climb" and "Earned in …" / "Not earned
  yet"), a tap anywhere closes it, 200 ms, .8 → 1 `easeOut`, fade only with
  reduce motion. Batch 7's card, its texts ("Earned" / "Not earned yet" as
  a status, "Reach T points to earn …", "N points to go.", "The beginning
  of your journey.", the close button) and its focus handling are removed.
  The detail's unearned medal is again at .5. **Kept from Batch 7:** the
  strip (no background, Q7's order, the running month at .38), "N earned"
  and the separate progress card.
  - **Why:** the owner preferred the earlier detail on the device.
  - Tests: Batch 7's detail tests (240 ms, focus, the new lines) are
    replaced by the pre-Batch 7 ones, as written at `efa5b54`.
- **[3] Appearance segments: the selected fill covers its cell.**
  - **Cause:** the control was a tile with a 4 pt inset around a
    `SegmentedButton` whose segments used Material's padded tap target:
    each cell was 48 pt tall, the segment painted 40 pt in it, so the blue
    box sat inside a larger cell.
  - **Fix (`AppSegmentedButton`, so Theme and Text size alike):** the
    control is the tile itself (radius 14, no inset); the segments are at
    least 48 pt tall, set through the density (+8 pt; `SegmentedButton`
    does not pass `minimumSize` to its segments) with the tap target
    shrink-wrapped; the cells sit edge to edge. The selected fill meets
    the tile's edges and takes its 14 pt corners at either end; a middle
    fill has square corners (`SegmentedButton` clips rectangles to the
    control's shape). The 320 pt rule (no theme icons where a label would
    break) is kept, now measured against a third of the full width.
  - Renders, light and dark, before / after:
    `docs/design/1.2.0/batch8/segments_390_before_after_light_dark.jpg`.
  - Test: every segment, the selected one included, is the control's full
    height and a third of its width, in both themes.
- **[4] No navy edge on non-navy buttons in dark mode.** The theme's filled
  button carries the #5C7CFA edge (Q1) in dark mode; any `FilledButton`
  with another fill inherited it unless it turned it off.
  - **Scan** (every `FilledButton` in `lib/`):
    - had the edge, now none: Data's "Reset progress data" and the confirm
      button of `DestructiveDialogActions` (the reset confirmation, and
      the question screens' leave dialog, which use the shared widget; no
      question-screen file changed). Both use the new
      `destructiveButtonStyle()` in `theme.dart`;
    - already none: Review's orange "See Premium" (Batch 5);
    - the navy fill, the edge correct: all the others, among them Home's
      Daily Test button, Welcome's "Get started", Onboarding's "Continue",
      the profile Save, Premium, results, the debug panel's tonal button
      (the theme's navy too). Onboarding's selected goal and Review's used
      card are navy surfaces, not buttons, and keep their deliberate edge.
  - Test: `button_edge_test.dart`: in dark mode only navy-filled buttons
    have the edge (the theme's button, the dialog's Delete, the orange See
    Premium, Data's reset), none in light; checked to fail without the fix.
- **[5] Tab switches fade through again.** `TabFadeThrough` over the
  `IndexedStack` and its tests are restored as at `efa5b54` (220 ms
  `easeOut`, the new tab fades in from 0.98, the old one goes at once;
  immediate with reduce motion; the nav bar's selection at once; every
  switch: the nav bar, Home's call-out, Review's "Go to Daily Test").
  `TabSlideSwitcher` and its tests are removed, and the comments that
  named it say `IndexedStack` again.
  - **Why:** on the device the owner found the 500 ms horizontal slide
    exaggerated for tabs.
- **[Copy]** Back to the pre-Batch 7 detail texts (item 2); nothing else.
- **[Tests]** `flutter analyze` clean; **1,609 passed, 0 failed** (1,612
  after Batch 7).
  - New: the keyboard tests (2), the segment cell test (1),
    `button_edge_test.dart` (2).
  - Restored as at `efa5b54`: `tab_fade_through_test.dart` (4) and the
    medal detail tests; removed: `tab_slide_switcher_test.dart` (9) and
    Batch 7's detail tests.
  - Changed: none of the behaviour tests.
  - A lint fix in the keyboard tests went in its own commit.
- **[Not measured]** On a device:
  - the name editor with the keyboard: the bar hidden, the field and its
    buttons in view, the page after the keyboard closes;
  - the segments' look in both themes;
  - "Reset progress data" and the reset dialog in dark mode;
  - the tab fade (as approved after Batch 6);
  - the medal detail as before Batch 7.

## 2026-10-05 (1.2.0 redesign — Batch 9: the Review card's slide, Topic Practice; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner approved Batch 7 and its five
corrections on the device** (the keyboard and nav bar, the earlier medal
detail, the segments, the destructive button, the tab fade-through).

State, routing, premium/quota checks, AI/proxy calls, the storage schema,
analytics event definitions and gamification math are unchanged. The
question screen files are not touched.

- **[A] Home's "Go to Review" card slides; every other switch fades**
  (owner decision, made precise after Batch 8: the horizontal slide only
  for that card; the nav bar and Review's "Go to Daily Test" keep the
  220 ms fade-through).
  - **One switcher, two looks.** `TabSwitcher` replaces the
    `IndexedStack` + `TabFadeThrough` pair and is built on Batch 7's
    `TabSlideSwitcher` (`29d9ef7`): each tab in a fixed keyed slot,
    `Offstage` when not in view, so State, scroll position and data are
    kept as in an `IndexedStack`. The look is chosen per switch:
    `_switchTab(index, transition:)` in app.dart, fade by default; only
    Home's `onGoToReview` passes `TabTransition.slide`.
  - **Fade** (unchanged from Batch 6): 220 ms `easeOut`, the new tab from
    0.98 scale, the old tab at once.
  - **Slide: 320 ms, `Curves.easeOutCubic`** (Batch 7's was 500 ms with
    the iOS route's curves, which the owner found exaggerated). Both tabs
    move a full width together: Home leaves to the left, Review comes in
    from the right. The nav bar does not move and shows Review at once;
    taps on Home while it leaves are swallowed.
  - A nav bar tap during the slide stops it and fades to the tab tapped.
    Reduce motion: every switch immediate. No edge swipe back. Analytics
    and routing unchanged (a tab switch fires no event, as before).
  - Tests (`tab_switcher_test.dart`, grown from Batch 6's
    `tab_fade_through_test.dart`, renamed with the widget): the values;
    the fade (opacity mid-way, the old tab hidden at once, no sideways
    move); the slide (both positions at 160 ms from the curve); State and
    scroll kept through both; reduce motion for both; a nav bar tap
    mid-slide; swallowed taps; the bar still; and in the full app: the
    nav bar → fade, Home's card → slide with Review coming in from the
    right, Review's "Go to Daily Test" → fade.
- **[B] Topic Practice matches the mockup** (`topic_practice_screen.dart`;
  the owner approved the screen on 2026-10-05). Presentation only:
  `launchPracticeSet` (picker, consent, quota, generation), the loading
  state and the stats read on return are as they were.
  - **Header** in the page: Flutter's `BackButton` drawn as the mockup's
    44 pt bordered tile (radius 14), the "Premium access" label (brand
    orange, onOrange text, a check, 11 / 800, radius 9), the title
    "Topic Practice" (`headlineLarge`, 32 / 900 / 1.10 / −1.0 at Medium)
    and "Choose a topic to work on.". The app bar is the status bar only;
    no nav bar on this screen.
  - **"Premium access" is a status, not a control** (N19): no tap
    target, no paywall or lock on this screen. Who may open the screen is
    decided before it opens (Home's guard), and `launchPracticeSet` still
    checks entitlement and quota on every start.
  - **The list:** `SectionTitle('Grammar topics')` with "N topics" from
    `kTopics.length`; one card per `kTopics` entry, nothing hidden. A card
    is one tap target: the 38 × 38 icon tile (subtle surface, radius 12,
    the topic's own icon in the link colour), the title (`titleMedium`
    17 / 800, −0.25), the description (13 / 400), the status (11 / 600)
    and a link-coloured chevron; padding 15 × 17, radius 22, 12 apart.
    Long text wraps; no ellipsis anywhere.
  - **Status (N18, Q8):** "Not started yet" with no history, otherwise
    `formatTopicStatsLine(practiced, weakSpotCount)`, as before. The
    activity bar and its "Practice activity level" label are gone; no
    score, percentage, streak or level.
  - **Length picker:** the title "How many questions?" at the brief's 800
    (was 600, `practice_length_picker.dart`); layout unchanged, the slider
    and dial stay #B4C8FF in dark mode.
  - No search or filter.
- **[Copy] Old → new**
  - App bar title "Topic Practice" → the page title "Topic Practice".
  - New: "Choose a topic to work on.", "Premium access", "Grammar
    topics", "N topics" (with "1 topic" for one).
  - "Not started yet": same words, no longer italic. The stats line
    ("N practiced · N weak spots") is unchanged.
  - Removed: the activity bar's semantics label "Practice activity
    level".
  - Unchanged: the topic titles and descriptions, "Preparing your
    questions…", "How many questions?".
- **[Deliberate departures from the mockup]**
  - The topic descriptions stay `kTopics`' own, not the mockup's shorter
    lines: `proxy/src/topics.ts` mirrors them exactly and builds the AI
    prompt from its copy, so changing the client's would break that mirror
    and changing both would change the prompts.
  - The back button is Flutter's `BackButton` (its "Back" tooltip and the
    platform's back icon: a chevron on iOS), not the mockup's arrow: it is
    the control the app's tests and assistive technology already know.
  - "Grammar topics" is the app's `SectionTitle` (20 / 800), not the
    mockup's 16.
  - The status icon is an outline circle before the first practice and a
    check circle after (the mockup shows only the first).
  - The mockup's narrow-screen tweaks (a 35 pt tile, a 16 pt title) are
    not applied; sizes follow the text size setting.
  - No intermediate "Start practice" dialog: the mockup's dialog is a demo
    link, as the brief says.
  - The generating state is unchanged (a plain app bar over the loading
    view).
- **[Tests]** `flutter analyze` clean; **1,630 passed, 0 failed** (1,609
  after Batch 8).
  - New: `topic_practice_screen_test.dart` (13: the header's style; every
    topic in order with the real count; both status states and no bar;
    one tap target per card; a tap opens the existing length picker; no
    paywall or lock, the label not tappable; stats read again after a
    practice set; 320 / 390 / 430 pt × Large × light and dark with long
    stats, no overflow or ellipsis); the picker title's weight;
    `tab_switcher_test.dart` (above).
  - Changed, with the reason:
    - `tab_fade_through_test.dart` → `tab_switcher_test.dart`: the widget
      it tested became `TabSwitcher`; its fade checks are kept, the slide
      and wiring checks added.
    - `practice_launch_consent_test.dart`, `practice_launch_daily_cap_test.dart`,
      `practice_launch_free_tier_test.dart`: they tapped "the first topic
      card" as `find.byType(InkWell).first`, which is now the back button;
      they find the card by its key. Their assertions are unchanged.
- **[Renders]** `docs/design/1.2.0/batch9/topics_390_light_dark_started.jpg`
  (390 pt, light, dark, and light with two topics practised; real font).
- **[Not measured]** On a device:
  - the card's slide (320 ms) and a nav bar tap during it;
  - Topic Practice in both themes, the back tile, the iOS swipe back,
    long titles at Large text, the generating state;
  - the length picker's title.

## 2026-10-05 (1.2.0 additional screens — Batch 10: Question V2; awaiting the device check)

On branch `1.2.0`; not pushed. Package `docs/design/1.2.0-additional/`
(`5caf517`), Batch 0 report `ebd9b6c`. The question screen files were
opened for this batch only (the earlier "do not touch" rule is lifted for
it).

Unchanged: when answers are graded, the Skip rule, session lengths, the
result screens, the daily free right, quota use, AI/proxy calls, the Daily
Test's local grading, answer matching, analytics events and the storage
schema. Home, Review, Profile and Topic Practice are not touched.

- **[Product — owner] Decisions** (numbers from the Batch 0 report's §9):
  - O1: no screen-only `muted` / `info` overrides; `warm` / `onWarm` are
    added (`AppPalette`, no user yet).
  - O4: autocorrect, suggestions and smart punctuation stay off; the
    brief's "normal platform behaviour" covers Return, IME composing and
    selection only.
  - O5: the Daily Test's last button stays "Finish"; Topic Practice
    "Submit".
  - O6: a Topic Practice answer has at most 2,000 characters (the proxy's
    `MAX_TEXT_LENGTH`); the count shows only past 1,800.
  - O12: fill in the blank starts at one line, the other types at two;
    every type wraps and grows.
  - The primary action takes the mockup's colour.
  - Recorded for later batches (not built): the onboarding name stays
    required; the goal goes to analytics as `learning_goal` (option B);
    redeem code deferred; the paywall's trial-eligibility fix belongs to
    the Paywall batch (`roadmap.md`).
- **[Engineering] The cause of the sideways scroll:** both answer
  `TextField`s set no `maxLines`, so they were the default single line.
  Now `keyboardType: multiline`, `textInputAction: newline`, `minLines` 1
  or 2 by type, `maxLines: null` inside a bounded box.
- **[Engineering] What changed.**
  - `lib/widgets/question_view.dart` (new), shared by both screens:
    - `AnswerDrafts`: one `TextEditingController` per question ID (as
      before), plus one `FocusNode` and one answer `ScrollController` per
      session, made once. The single answer field keeps its focus node and
      only swaps its controller, so an open keyboard stays open on Next
      and Back; the field's scroll offset is saved per ID and put back.
    - `QuestionView`: the question card, "Your answer" with the keyboard
      control, the answer field, laid out by a `CustomMultiChildLayout`:
      the question gets its whole height while the answer keeps its
      minimum lines; the answer grows into the rest and then scrolls
      inside itself. A question that does not fit scrolls in its card,
      with a visible scroll bar and a fade with a chevron. When the
      answer's minimum would leave the question under 72 pt, the answer
      starts at one line for every type. The page never scrolls.
    - "Review answer" (or "Read full question" when the question does not
      fit) appears while the answer has focus and only unfocuses it.
  - `lib/widgets/question_app_bar.dart`: `QuestionHeader` (in the page,
    not an app bar) replaces `QuestionAppBar`: Back, the title (17 / 900,
    wraps), an optional subtitle, Close, over a 1 px `border` line.
    `HeaderIconButton` is 44 × 44 (was 40), the card surface, radius 13;
    with no callback it is drawn disabled at 40 % in the same place (was
    invisible).
  - `lib/widgets/practice_step_footer.dart`: a card-surface bar with a top
    line; Skip a link-coloured `TextButton` (was an `OutlinedButton` 100
    wide), at least 63 wide; the primary action brandOrange with onOrange
    text at 900, no edge, 48 tall (was the navy theme button, 52); 10 pt
    apart (was 12).
  - `practice_screen.dart`, `daily_test_screen.dart`: a zero-height app
    bar, the header, `QuestionView`, the footer. Back is disabled on the
    first question and while submitting; a second tap on Submit/Finish
    does nothing (`_submitting` / `_finishing` guards); Submit closes the
    keyboard. The Daily Test shows the same header while loading or on an
    error (was a separate close-only app bar).
  - `lib/theme.dart`: `AppPalette.warm` / `onWarm`.
- **[Colours on the question screen]**

  | Element | Colour |
  |---|---|
  | Next / Submit / Finish | brandOrange `#FF7A1A` / `#FF8A3D`, text `#241200` (6.93 / 7.71:1), no edge |
  | Disabled primary | `disabledFill` / `disabledLabel` (as every disabled button) |
  | Skip, "Review answer", "Read full question", the type label | linkAndActive (`secondary`, `#0D3B8F` / `#B4C8FF`) |
  | Counter pill | brandOrange, `#241200` text |
  | Back / Close tiles | cardSurface, textPrimary icon |
  | Answer edge | `inputBorder` (Q3) 1.5 pt; linkAndActive 2 pt while typing |
  | Exit dialog | unchanged (`DestructiveDialogActions`) |

- **[Copy] Old → new**
  - New: "Your answer" (label), "Write your answer…" (placeholder, was
    "Your answer"), "Review answer", "Read full question", the header
    subtitle "Practice" (Topic Practice only).
  - The counter "N / total" moved from under the app bar into the card.
  - Unchanged: the type labels, "Skip", "Next", "Submit", "Finish", the
    exit dialogs, "Reviewing your answers…", "Preparing today's test…".
- **[Deliberate departures from the mockup]**
  - **Subtitle "Practice", not "Topic Practice":** the screen is also a
    free user's daily weak-spot practice, and the paywall tells them Topic
    Practice is premium. The Daily Test has no subtitle.
  - **No "Rewrite" label:** the data has three types; their labels stay.
  - **The answer edge is Q3's `inputBorder`** (3:1), not the mockup's
    `border` line (1.41:1).
  - **The answer line is 44 pt tall** (its control's target) with gaps of
    4 and 0 instead of the mockup's 29 pt line with 12 and 4: about the
    same visible spacing.
  - **The keyboard control shows only while typing** (the mockup always
    shows it): without the keyboard it would do nothing.
  - **Autocapitalisation stays off** (the mockup's textarea has
    `autocapitalize="sentences"`), with O4.
  - **The exit dialog's copy is unchanged** ("Your progress will be
    lost."), not the mockup's "You can keep editing…".
  - Next is 48 tall (the mockup's 45, per the brief).
- **[Tests]** `flutter analyze` clean; **1,659 passed, 0 failed** (1,630
  after Batch 9).
  - New: `test/question_v2_test.dart` (19 definitions, 26 cases; real
    font): multiline for every type with its minimum lines; a long answer
    wraps with no horizontal scroll; growth, shrinking and inner scrolling
    with the question and actions in place; Return makes no submission and
    a line break stays; empty/whitespace keeps Next disabled; emoji and
    line breaks reach scoring as typed; the 2,000 cap and the counter past
    1,800; text, selection and scroll offset across Next → Back → Next;
    Back disabled on question 1 and never leaving; no scoring request from
    moving, focus or the keyboard control; "Review answer"; a short
    question whole at 390 × 844 with a 336 pt keyboard; a long question at
    320 × 568, Large, 260 pt keyboard: scrolls in its card, the fade, "Read
    full question" closes the keyboard; 320 / 360 / 390 / 430 pt × Large ×
    light/dark with the keyboard open: Skip, Next and the field above the
    keyboard, no exception; no second scoring request; answers kept after
    a failed submission; the Daily Test's field, "Finish", no read on
    moving, no double finish. Also 2 colour tests in
    `practice_step_footer_test` and a wrap test in
    `question_app_bar_test`.
  - Behaviour tests: no assertion changed. Finder-only changes (Skip is
    now a `TextButton`, `find.widgetWithText(OutlinedButton, 'Skip')` →
    `TextButton`): `daily_test_screen_test` (2), `first_launch_flow_test`
    (4), `first_launch_climb_test` (3), `practice_screen_keyboard_test`
    (1), `practice_step_footer_test` (5).
  - Look tests updated, with the reason:
    - `practice_step_footer_test`: "Skip is an outlined button" → a text
      button; "52 tall, 12 apart" → 48 and 10, Skip at least 63 wide; the
      disabled pairing is read from the footer's own style (it no longer
      uses the theme's navy button).
    - `question_app_bar_test`, rewritten for `QuestionHeader`: the title's
      centre on question 1 and 2 (kept); "Back reserves its 40 × 40
      footprint when hidden" → Back in place, disabled, with its
      semantics; "40 × 40" → 44 × 44; "only the N / total counter" → no
      counter in the header (it is in the card); the callbacks (kept).
  - The existing keyboard tests (`practice_screen_keyboard_test`) pass
    unchanged, including "no scrollable ancestor" and "the question's
    position is unaffected by the keyboard".
- **[Renders]** Real font, `tool/design_measure/v120/question_render_test.dart`
  (the keyboard drawn as a grey box): `docs/design/1.2.0-additional/batch10/`.
  Measured: the rewrite example is whole (0 pt hidden of 177) at 390 × 844
  with a 291 or 336 pt keyboard; at 375 × 667 with 260 pt, 97 of 177 pt
  scroll in the card; the long question at 360 × 740 with 300 pt, 199 of
  312; at 320 × 568 Large with 260 pt, 347 of 378, the answer at one line
  (51 pt).
- **[Acceptance checklist, "Soru V2"]** T = verified by an automated test;
  D = waits for the device; N/A = cannot apply.
  - Real system keyboard, no mock keyboard — T (no keyboard widget in the
    app); the real keyboard itself D.
  - Rewrite answer wraps, no single line/horizontal scroll — T.
  - Starts at 2 lines, grows, shrinks — T (fill in the blank at 1, O12).
  - Scrolls inside past the limit; question and actions stay — T.
  - Selecting/correcting the first word, copy/paste, editing the middle —
    D.
  - Return adds a line, no Next/Submit — T; IME composing — D.
  - Short/medium question whole with a standard keyboard — T at 390 × 844
    with 336 pt (and a render); the real keyboard height D.
  - Small screen + long question: readable, scrollable, "Read full
    question", no overflow/ellipsis — T.
  - Done/Review answer closes the keyboard and keeps the answer — T for
    "Review answer"; the keyboard's own Done key D.
  - Next → Back → Next keeps answers by ID — T (with selection and
    scroll).
  - Back disabled on question 1, never leaves the session — T.
  - × separate, confirmation kept — T (existing dialog tests).
  - Empty, whitespace, very long, line breaks, emoji — T.
  - Skip, Submit/Finish on the last, session lengths — T (existing).
  - No extra AI request, points or quota from moving or focus — T.
  - Loading/failure: no double submission, text kept — T.
  - Suggestion bar, keyboard heights, large text — T at fixed heights;
    the real suggestion bar D; **rotation N/A** (portrait only).
  - Android keyboard — **N/A** (iOS only).
- **[Not measured]** On a device (iPhone 14 Plus, and a small phone if
  available):
  - the real keyboard's height with autocorrect off (is the suggestion bar
    there?), and whether the rewrite question is whole above it;
  - typing a three-line correction, moving the caret to the first word,
    selecting and pasting, deleting back to one line;
  - the Turkish keyboard's composing and the emoji keyboard;
  - Next and Back with the keyboard open: it stays open, the caret where
    it was;
  - "Review answer" / "Read full question", the question's fade and
    scroll bar;
  - the orange Next and the disabled Back in both themes;
  - Large text at 320 pt (or the smallest phone available).

## 2026-10-05 (1.2.0 additional screens — Batch 11: two-step onboarding; a Question V2 revision; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner approved Batch 10 (Question V2)
on the device.**

Unchanged: routing, premium/quota checks, AI/proxy calls, the AI
permission mechanism, the Day-0 flow (the bundled set before the profile,
the climb, the first-day paywall, `onboarding_completed`'s moment, the
one-time flags), the existing analytics events, the storage schema (one
new stored value). Welcome, Home, Review and Topic Practice are not
touched; Profile only gets the name limit.

- **[A] Question V2 revision (owner).** A capital at the start of each
  sentence (`TextCapitalization.sentences`) for sentence writing and error
  correction, on both screens; fill in the blank stays without (its word
  usually goes into the middle of a sentence). Autocorrect, suggestions and
  smart punctuation stay off (O4). **Grading ignores case already:** the
  Daily Test's `normalizeAnswer` lowercases (`answer_matching.dart:21`,
  `answer_matching_test` "matching is case-insensitive"); Topic Practice
  is graded by the model, and a capital at a sentence's start is correct
  English.
- **[Product — owner] Decisions.**
  - **The name stays required.** The brief's "the name is optional" is not
    applied: Continue is disabled while the name is empty or only spaces;
    Profile still refuses an empty name.
  - O2: a name has at most 40 characters, in onboarding and Profile, with
    no visible counter.
  - O7: Welcome is unchanged; the two steps follow it.
  - **The goal goes to analytics** (Batch 0 report §3d, option B).
  - O1: no screen-only `muted` / `info`.
- **[Why the goal is sent now]** The question personalizes nothing. Until
  now it was stored on the device and read by nothing, so it told nobody
  anything; the package's copy ("Your answer helps us decide what to
  improve next") would have been untrue. The owner chose to send it as one
  closed-vocabulary user property, `learning_goal` = `exam_prep` / `work`
  / `general` / `skipped`, set once as onboarding completes and before
  `onboarding_completed`. No new event or provider; the name and free
  text are never sent. Installs that finished onboarding earlier are not
  back-filled: their `general` cannot be told apart from a choice.
- **[Engineering] What changed.**
  - `learning_goal.dart`: `learningGoalSkipped` (`'skipped'`), a fourth
    stored value in the existing `learning_goal TEXT NOT NULL` column (no
    schema change, no migration); `fromStored` reads it as null; anything
    else unknown keeps `general`, as builds before 1.2.0 will read
    `skipped`. Labels: "General fluency" → "Everyday confidence" (stored
    value still `general`), and the descriptions follow the mockup.
  - `user_profile.dart`: `learningGoal` is nullable (null = skipped);
    `maxNameLength = 40`.
  - `analytics_service.dart`: `setLearningGoalProperty`; set in
    `first_launch_flow.dart` right after the profile is saved, before
    `onboardingCompleted()`.
  - `avatar_carousel.dart`: optional `neighborScale` / `neighborOpacity`
    (defaults unchanged, so Profile's picker does not move) and an
    optional Previous/Next line with the caption "Name · N / 16"
    (44 pt targets, 220 ms ease-out, none with reduce motion).
  - `onboarding_screen.dart`: two steps inside the one screen, so
    `FirstLaunchFlow` keeps its single onboarding step and nothing is
    saved before the end (a back gesture on step 2 goes to step 1).
    - Step 1: the wordmark and "Step 1 of 2" with a two-part bar; the
      heading; the carousel (150 pt tiles, .72 / .48 neighbours, a warm
      glow behind, the Previous/Next line); the name card (radius 22,
      padding 19, 15 under 360 pt; field ≥ 52, radius 13, 40 characters,
      no counter, the Q3 edge); Continue.
    - Step 2: Back and "Step 2 of 2"; the companion at 48 pt with "One more
      thing, {name}."; the heading; three radio cards (radius 21, 12
      apart, ≥ 91 tall, 40 pt icon tile; selected: a 2 pt link-coloured
      edge on the info surface); the privacy line and "How AI feedback
      uses your answers"; Start my first test (disabled until a goal is
      chosen); Skip goal & start.
    - Main actions: brandOrange / onOrange, ≥ 54 tall, radius 17, 900, no
      edge; disabled: the app's pairing. Title 29 / 900 at Medium (the
      theme's 26 scaled, so it follows the text size); text wraps, no
      ellipsis.
    - "Your data & AI": a dialog (focus moves in, "Got it" autofocused,
      the page behind blocked, focus back on the link when it closes).
      Information only: it writes no AI permission and logs no
      `ai_consent_result`; Topic Practice still asks on its own
      (`ai_consent_screen.dart`).
  - `settings_screen.dart`: the name field takes the 40-character limit.
- **[Copy] Old → new**
  - Onboarding title: "Let's get started" → step titles "Meet your learning
    companion." / "What brings you to English?", with "A little practice.
    Every day." / "Help shape GrammarLens" above them.
  - New: "Five questions a day. A small step forward, together." ("Five"
    from `DailyTestSet.questionCount`), "Swipe to choose · Change it later
    in Profile", "A nickname is fine. It stays on this device.", "One more
    thing, {name}.", "Start my first test", "Skip goal & start", "How AI
    feedback uses your answers", the sheet's four rows, "Step N of 2".
  - "Why are you learning English?" / "This helps us suggest where to
    start." → "What brings you to English?" / "Choose what matters most to
    you. Your answer helps us decide what to improve next."
  - Privacy line: "Your name and goal stay on this device. If you use Topic
    Practice, your answers are sent to Anthropic (Claude) to give you
    feedback, and we ask first. Usage and crash data is collected." → "Your
    name stays on this device. Your goal is sent with app usage data, never
    with your name. Usage and crash data is collected." The AI sentence
    moved into "Your data & AI": "If you use Topic Practice, your answers
    are sent to Anthropic (Claude) to give you feedback. We ask for your
    permission first."; and "Your learning goal: Sent with app usage data,
    never with your name, to help us decide what to improve. It does not
    personalize your lessons."
  - AI permission screen, "What is never sent": "Your name, your learning
    goal or your avatar. Daily Test answers stay on your device." → "Your
    name or your avatar. Daily Test answers stay on your device." (The
    goal never goes to Anthropic either; the line was removed because it
    reads as "never sent anywhere".)
  - The goal "General fluency" / "Everyday confidence, no specific goal" →
    "Everyday confidence" / "General fluency, no specific goal"; "IELTS,
    TOEFL, or another English exam" and "Emails, meetings, and
    professional English" lose their serial commas.
- **[Deliberate departures from the mockup]**
  - The name is required: no "Optional" tag, no "You can continue without
    a name."
  - The wordmark is one colour: the mockup's orange "Lens" is 2.27:1 on
    the page, under 3:1 even for large text.
  - "Anonymous" is not used: Firebase links the property to its app
    instance id, so the copy says "never with your name" instead.
  - The name field's edge is Q3's `inputBorder`, not the mockup's `line`.
  - The caption counts all 16 companions ("Fox · 14 / 16"), not the
    mockup's three; the carousel loops as before.
  - The companion tile is the app's square avatar art at 150 pt, not a
    150 × 165 frame.
  - The radio mark is a Material icon (the app's icon family), not a
    browser radio.
  - "Got it" is the app's navy button (an information action, not the
    step's main action).
  - The privacy line keeps the facts that are true now (above), not the
    mockup's two short sentences.
- **[Tests]** `flutter analyze` clean; **1,687 passed, 0 failed** (1,659
  after Batch 10).
  - New (28 cases):
    - `question_v2_test`: capitals by type with autocorrect off (1); the
      Daily Test case also checks capitalisation.
    - `onboarding_screen_test`, rewritten (13 definitions, 20 cases, real
      font): the carousel above the name, no Done; every avatar reached
      with Next, the caption, the chosen ID saved; a swipe changes the
      saved avatar; an untouched carousel still saves one; the name
      required (empty, spaces) and Continue orange, ≥ 54, radius 17; trim,
      Unicode, 40 characters and no counter; the keyboard: field and
      Continue above it; step 2 copy (the old line gone, no "suggest");
      no default goal, Start disabled until chosen, checked semantics,
      cards ≥ 91; Skip → null / `skipped`; Back keeps name, companion and
      goal; the privacy line and the sheet's facts; 320 / 360 / 390 /
      430 pt × Large × light/dark, keyboard open on step 1, no overflow or
      ellipsis.
    - `first_launch_flow_test` (7): `learning_goal` for each of the four
      values, set once, with `onboarding_completed` once and no name in
      any event parameter or user property; a chosen goal then Skip stores
      `skipped`; "Got it" writes no permission and logs no
      `ai_consent_result`, focus in and back; leaving half way saves no
      profile, logs nothing, and the next launch starts at Welcome.
    - `analytics_service_test` (1): the four values, nothing else written.
    - `user_profile_test` (3): `skipped` round trip; every goal keeps its
      stored value; unknown or missing reads `general`.
  - Changed, with the reason:
    - `first_launch_flow_test`, `first_launch_climb_test`: the onboarding
      helper takes the second step (Continue, the goal, "Start my first
      test"); their assertions are unchanged, so the Day-0 order, climb,
      paywall and zoom are checked as before.
    - `widget_test`: "requires both a name and a goal before continuing" →
      a name for Continue, then a goal for Start (Skip present); the
      privacy-note test goes to step 2 first.
    - `onboarding_screen_test`: its five tests are kept in the rewrite
      except the privacy note's old wording.
    - `ai_consent_screen_test`: the "What is never sent" text, and no
      "learning goal" on the screen.
    - `profile_layout_test`: "no length limit" → at most 40, no counter,
      the capped name kept whole and wrapping.
    - `analytics_service_test`'s Firebase-limits test also sets
      `learning_goal`.
    - `app_resume_test` (1): a finished onboarding with the goal skipped
      opens Home, not Welcome, and a launch sets no `learning_goal`.
  - "Completed onboarding is not shown again" is the existing rule (a
    saved profile is the gate, `user_profile.dart`), now also checked with
    a skipped goal (above).
- **[Renders]** `tool/design_measure/v120/onboarding_render_test.dart` →
  `docs/design/1.2.0-additional/batch11/`: both steps at 390 pt, step 1
  with a 336 pt keyboard, the sheet, and 320 pt at Large (step 1 with a
  260 pt keyboard, step 2), light and dark, real font.
- **[Acceptance checklist, "Onboarding"]** T = automated test; D = waits
  for the device; not applied = owner decision.
  - Every companion swipeable, the centre larger, the ID saved — T.
  - Empty name → Continue works; nameless greeting — **not applied** (the
    name is required, owner); Unicode names kept — T.
  - Name keyboard: field and Continue reachable — T (fixed insets) + D.
  - Back between steps keeps name/companion/goal — T.
  - No default goal; skipping stored separately — T.
  - No personalisation promise — T.
  - The research data flow checked; the privacy text matches — done in
    the app (T); the privacy policy and App Privacy are the owner's tasks
    (roadmap, 1.2.0 pre-release checklist).
  - No new telemetry provider; no name or answer sent — T.
  - The AI sheet does not replace the permission — T.
  - Completion and reopening: the onboarding records right — T.
  - Test already done: no new right or session — T (existing Day-0 tests;
    the flow is unchanged).
- **[Not measured]** On a device:
  - the carousel at 150 pt: the drag, the snap, the Previous/Next move and
    the haptic; the warm glow in both themes;
  - typing the name with the keyboard open (the question and Continue in
    view), a Turkish name;
  - step 2's cards in both themes, the selected edge, Skip;
  - the sheet: opening, "Got it", where the focus lands;
  - the whole first launch once more: Welcome → two steps → the Day-0
    test → the climb → the first-day paywall;
  - Large text at the smallest phone available;
  - the sentence capital in Practice and the Daily Test, and none in fill
    in the blank.

## 2026-10-05 (1.2.0 additional screens — Batch 12: the paywall and the trial-eligibility fix; onboarding revisions; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner saw Batch 11 on the device** and
asked for two onboarding changes (part A).

Unchanged: the subscription service's purchase and entitlement logic
(only an eligibility query and a `pending` outcome added), quota, AI/proxy
calls, the storage schema, analytics event definitions, routing, the Day-0
paywall and its one-time flag, `premium_offer_card` and the Home/Review
Premium entries. No other screen changes.

- **[A] Onboarding (owner, after the device check).**
  1. The caption under the companion is its name only ("Fox", was "Fox ·
     14 / 16"): the carousel loops, so a position meant nothing. Screen
     readers hear "Fox, selected".
  2. On step 1 a tap anywhere outside the name field closes the keyboard
     and keeps the name and the companion; the keyboard's Done only closes
     the keyboard (it used to move to step 2). Continue is the only way on,
     so the companions can be looked at again after typing. With the
     keyboard closed the carousel's drag and Previous/Next work as before;
     a tap never changes the companion.
- **[Product — owner] Paywall decisions.**
  - **Redeem codes deferred:** no "Have a code?" and no code sheet. Apple
    offer codes work without any in-app UI (App Store account settings or
    the redemption URL); when the first campaign comes, "Have a code?"
    opens `presentCodeRedemptionSheet()`. Never a code check of the app's
    own (App Review 3.1.1).
  - O1: no screen-only `muted` / `info`; `warm` / `onWarm` are used (the
    Premium label, the saving badge).
  - O10: a pending purchase (Ask to Buy) has its own outcome and message.
  - O11: three companions, the user's in the middle.
  - Premium is capped at 5 sessions a day (`dailySessionLimit`); the page
    says so and never "unlimited".
  - The purchase button is the mockup's orange.
- **[Fixed] The trial promise (since 1.0.0; 1.1.0 has it too).** The button
  always read "Start free trial", the terms said "Free trial" even for a
  product with no introductory offer, and eligibility was never checked,
  so a user who had already had a trial (StoreKit grants one per
  subscription group) was still promised one.
  - `SubscriptionService.checkTrialEligibility` asks RevenueCat
    (`Purchases.checkTrialOrIntroductoryPriceEligibility`, verified in the
    `purchases_flutter` 10.10.1 source) per product: eligible; ineligible
    (also "no intro offer exists"); unknown (not configured, a failed
    call, or RevenueCat's own unknown, for which RevenueCat advises the
    regular price). The debug pricing preview counts as eligible.
  - The button, the plan cards and the terms all come from one object per
    plan (`_PlanTerms`), from the store product and the eligibility, so
    they always describe the same selected plan:

    | State | Button | Terms under it | Card detail |
    |---|---|---|---|
    | Eligible + intro offer | "Start my 7-day free trial" (the product's own length; a week shows as 7 days) | "7 days free, then $49.99 per year, auto-renews unless cancelled." | "7-day free trial" |
    | Not eligible, or no intro offer | "Subscribe for $49.99 per year" | "$49.99 per year, auto-renews unless cancelled." | "Billed yearly" / "Billed monthly" |
    | Eligibility unknown | "Continue with Annual" / "Continue with Monthly" | "$49.99 per year, auto-renews unless cancelled." | "Billed yearly" / "Billed monthly" |

    Every price, currency, period and length is the store's (the table's
    numbers are the live prices with the configured trials).
  - After a purchase: "Trial started — Topic Practice is unlocked." only
    when a trial was named; otherwise "Premium is active — Topic Practice
    is unlocked."
- **[Engineering] What changed.**
  - `subscription_service.dart`: `TrialEligibility`, `checkTrialEligibility`;
    `PurchaseOutcome.pending` for `paymentPendingError`.
  - `premium_screen.dart`, rebuilt to the mockup:
    - "GrammarLens" and Close (44 pt) in the page; the companion group
      (124 pt centre, 66 pt sides by fixed offsets from the user's avatar,
      no `Hero`, dropped under 700 pt tall as before); "GRAMMARLENS
      PREMIUM" on warm; the headline 28 / 900 (26 under 360 pt) scaled from
      the theme; the supporting line (a weak spot's "Practice …" as
      before), at least two lines tall so every entry point lays out the
      same.
    - Three benefits in one card (radius 23).
    - "Compare Free & Premium" (closed by default, a 44 pt target with its
      expanded state for screen readers) opens the existing comparison
      table unchanged, with its narrow-screen rule.
    - "Choose your plan": Annual and Monthly stacked, radio cards (radius
      19, ≥ 87 tall, 10 apart; selected: 2 pt link edge on the info
      surface, a filled radio mark); the total price big with "per year" /
      "per month"; the saving from the two prices on warm.
    - The fixed footer: the result of the last purchase or restore; the
      orange button (≥ 52, radius 17, an arrow, no navy edge); the terms;
      Restore Purchases, Terms of Service and Privacy Policy on one row
      (11 / 700, 44 pt targets); "Maybe later". Page edge 20 (15 under
      360 pt).
    - Kept: the legal links move to the end of the body when screen height
      / text scale < 400; at those sizes the footer is also capped at half
      the screen and scrolls inside itself (375 × 667 at 3x was 73 % of the
      screen, now 49 %).
    - A second tap while purchasing sends nothing (`_startPurchase`
      returns early); Restore ignores a second tap while restoring.
    - A pending purchase logs `purchase_started` and no `purchase_result`
      (it has no result yet); the event's vocabulary is unchanged.
- **[Copy] Old → new**
  - "Premium" (app bar) → "GrammarLens" in the page; new "GRAMMARLENS
    PREMIUM".
  - "Unlock personalized feedback" → "Turn your mistakes into progress."
  - "Practice the mistakes you actually make." → "Focused practice.
    Personal feedback. A little more confidence, every day." ("Practice
    {weak spot}." unchanged).
  - New benefits: "Understand your mistakes — AI feedback on every topic
    you practice, not just your free daily practice." / "Practice your weak
    spots — Go beyond your one free daily practice." / "Every topic, your
    own pace — All 5 topics · 3, 5 or 10 questions · up to 5 sessions a
    day." (counts from `kTopics`, `PracticeLength`,
    `freeDailyPracticeLimit`, `dailySessionLimit`). The mockup's "AI
    feedback explains what to improve." is not used: it read as AI being
    Premium-only.
  - "What's free, trial, and paid" (under the table) → "Compare Free &
    Premium" (above it).
  - New: "Choose your plan".
  - Plan cards: "$7.49 / month" + "Billed $89.99 annually." → "$89.99" +
    "per year" + the trial or "Billed yearly"; "$9.99 / month" + "Billed
    monthly." → "$9.99" + "per month" + the trial or "Billed monthly".
  - Button and terms: see the table above (was "Start free trial" and "7-day
    free trial, then $89.99 / year, auto-renews unless cancelled.").
  - "Something went wrong and the trial couldn't start." → "…and the
    purchase couldn't start." New pending message: "Waiting for approval —
    Premium starts once the purchase is approved. No charge until then."
  - Unchanged: "Restore Purchases", the restore results, "Purchase
    cancelled — no charge was made.", "Maybe later", "Continue", "Trial
    pricing isn't available right now", "Try again", the table.
- **[Deliberate departures from the mockup]**
  - No "Have a code?" (deferred).
  - "Terms of Service" and "Privacy Policy" in full, not "Terms" /
    "Privacy": the same links as before, and the footer tests keep them.
  - "Restore Purchases" keeps its title case.
  - The wordmark is one colour (orange "Lens" is 2.27:1).
  - The companions are the app's square avatar art (124 / 66 pt), not
    66 × 76 frames.
  - The not-eligible button names the price ("Subscribe for $49.99 per
    year") rather than the mockup's "Continue with Monthly", which the app
    keeps for the unknown case.
  - The terms are one sentence ("…, auto-renews unless cancelled."), not
    the mockup's two lines.
  - The plan cards come after the benefits and the comparison toggle, so at
    393 × 852 they are no longer in view without scrolling (the button and
    the terms are, in the fixed footer).
- **[Tests]** `flutter analyze` clean; **1,712 passed, 0 failed** (1,687
  after Batch 11).
  - New (25): part A (2: a tap outside closes the keyboard and keeps the
    name and companion, the carousel works after; Done only closes the
    keyboard). The paywall (23): not eligible (no trial anywhere, price and
    period for both plans); unknown (neutral button, no trial); eligible
    with no intro offer; other prices, euros and a two-week trial (nothing
    hardcoded); a double tap sends one request; pending (its message, no
    `purchase_result`); a purchase with no trial says Premium is active;
    restore found / not found; no code link or field, no "unlimited", the
    cap stated; benefits true to the tiers; `paywall_viewed` with all six
    sources; the centre companion for three avatars (124 / 66); 320 × 568,
    360 × 740, 375 × 667, 390 × 844, 430 × 932 × Large × light/dark with
    the comparison open (no overflow, nothing cut, button and terms on the
    first screen).
  - Changed, with the reason (`premium_screen_test`):
    - **Interaction only, assertions unchanged:** the table tests open
      "Compare Free & Premium" first (the table, the PREMIUM header at
      1.3x/2x, the free-value column ×6, the FREE header's centre, the
      strip fill ×2, the stacked layout group); where the footer scrolls
      (2x, 3x) `scrollUntilVisible` names the body's scrollable; purchase
      tests tap the button by key.
    - The table listing scopes "Practice your weak spots" to the table (a
      benefit has the same name).
    - The table's sizes: 320 @1x, 360 @1.15x and 393 @1.3x move from
      "keeps the table" to "stacks": the mockup's 20 pt page edge (18
      before; 15 under 360, 14 before) narrows the table by 4 pt; the rule
      (a table only where no label is cut) is unchanged.
    - New copy: the headline tests; "annual is preselected" (new wording,
      radio semantics); switching to Monthly (button, price and terms
      together); the annual card's big figure is the total (the brief);
      the $4.16 regression looks up "$49.99" (the savings assertion is
      unchanged); the monthly card; the success "Continue" test.
    - Stacked cards: "share bounds" → same width and left edge, 10 apart,
      ≥ 87, stable on selection; "the selected card keeps the card fill" →
      the selected card takes the info surface (the brief) with a 2 pt
      edge and a filled radio mark.
    - The companion group: five → three (O11), in all five hero tests.
    - "What's free, trial, and paid renders below the table" → the
      comparison toggle opens and closes, with its expanded state.
    - "At 393 × 852 the plan cards are fully visible above the footer" →
      the button and terms are on the first screen and the cards are
      reachable (the mockup puts the companions and the benefits first).
    - 375 × 667 Medium/Large: the footer and text-area assertions are
      unchanged (footer 176 pt, under the 31 %); "the whole table and the
      top of the plan cards are in view" → the headline and the benefits
      are; Restore Purchases is in the footer now.
    - The weak-spot geometry test reads the new headline; its geometry
      assertions are unchanged (the supporting line keeps two lines).
  - `onboarding_screen_test`: the caption is the name, with "…, selected"
    for screen readers.
  - `button_edge_test` (Batch 8) passes: the orange buttons have no edge.
- **[Renders]** `tool/design_measure/v120/paywall_render_test.dart` →
  `docs/design/1.2.0-additional/batch12/`: 390 pt annual, the plan cards
  with annual and with monthly selected, the comparison open, not
  eligible; 375 × 667; light and dark, real font.
- **[Acceptance checklist, "Paywall"]** T = automated test; D = device or
  sandbox; deferred = owner decision.
  - The user's companion always in the middle; no fixed Sloth — T.
  - Free weak-spot right and real Premium benefits — T.
  - Plan change updates price, period, button and terms together — T.
  - Price/currency and trial eligibility from the store; nothing
    hardcoded — T with fakes; the real store D (sandbox).
  - Success / cancel / error / pending and restore with the real service —
    T with fakes; D (sandbox, Ask to Buy).
  - Terms/Privacy open the real pages; close and "Maybe later" return — T
    (existing); the pages themselves D.
  - The code sheet with the keyboard; the page behind blocked — deferred.
  - Empty / loading / invalid / expired / used / ineligible / network
    states of a code — deferred.
  - The real source of codes decided; no fake check in the app — decided
    (Apple offer codes; nothing in the app); T (no code UI).
  - Offer terms and free period shown before confirming — deferred
    (Apple's sheet when it comes).
  - Closing the code sheet keeps the plan — deferred.
- **[Not measured]** On a device / in the sandbox:
  - a sandbox account that never had a trial: "Start my 7-day free trial",
    the annual purchase sheet's trial; then Monthly ("3-day");
  - a sandbox account that already had one: "Subscribe for …", no trial
    anywhere;
  - eligibility "unknown" in the real SDK (e.g. offline at open);
  - Ask to Buy in the sandbox: the pending message, then approval arriving
    through the entitlement listener (Home, Review);
  - cancel, a failed payment, Restore with and without a purchase;
  - the page in both themes on the iPhone 14 Plus and at 375 × 667, Large
    text, the comparison open and closed;
  - the two onboarding changes: a tap outside the name, the Done key.

## 2026-10-05 (1.2.0 additional screens — Batch 13: paywall footer rhythm, copy, pending analytics, wordmark trial; awaiting the device check)

On branch `1.2.0`; not pushed. **The owner approved Batch 12 on the
device.** Decision: the paywall's section order stays the mockup's
(companions → headline → benefits → Compare → plans); the plan cards being
below the first screen at Large text is accepted.

Unchanged: subscription logic, entitlement, quota, routing, the storage
schema, every other analytics event, every other screen.

- **[1] Paywall: one rhythm in the footer.**
  - **Before** (measured, real font): the button → terms 6 pt, terms →
    links 14.5 pt, links → "Maybe later" 27.5 pt, "Maybe later" → screen
    bottom 17 pt (375 × 667) / 51 pt (390 × 844, 34 pt home indicator).
    Each text button was a 44 pt box with its label centred, so two stacked
    targets always put ~27 pt between their labels.
  - **Now:** the links and "Maybe later" are drawn 30 pt tall and keep a
    44 pt target by taking taps in the space next to them that nothing
    else uses (`_TapArea`): the links reach 14 pt up, over the terms' lower
    edge and the 7 pt gap above them (and, when the three wrap, into the
    14 pt gap between rows); "Maybe later" reaches 14 pt down into the
    bottom margin, which is now a spacer inside the footer (the home
    indicator's inset + 4, at least 14). A tap there goes to the button
    under it. The targets stay edge to edge, none overlapping another.

    | | 390 × 844 Medium | 390 Large | 375 × 667 Medium | 375 × 667 Large |
    |---|---|---|---|---|
    | Footer height | 210 → 189 | 211 → 190 | 176 → 165 | 196 → 185 |
    | Terms → links | 14.5 | 13.5 | 14.5 | 13.5 |
    | Links → "Maybe later" | 27.5 → 13.5 | 25.5 → 11.5 | 27.5 → 13.5 | 25.5 → 11.5 |
    | "Maybe later" → screen bottom | 51 → 44 | 50 → 43 | 17 → 20 | 16 → 19 |
    | Targets (links, "Maybe later") | 44 × 44 | 44 | 44 | 44 |

    At 390 pt the space under "Maybe later" is mostly the home indicator
    (34 pt); its target reaches 10 pt into that zone, its text does not.
    At 320 × 568 the links wrap to two rows; every target is still 44 pt.
  - Tests: the footer test measures a target by hit-testing instead of the
    ink well's box (the assertion, ≥ 44 pt, is unchanged); "links
    directly under the disclosure" allows the links' target to start up to
    14 pt over the (non-interactive) terms. New: the gaps and a tap 13 pt
    above Restore (over the terms) and 13 pt below "Maybe later" reach
    their buttons. A measuring tool
    (`tool/design_measure/v120/paywall_footer_measure_test.dart`) and
    renders at 390 and 375 × 667, Medium and Large, light and dark:
    `docs/design/1.2.0-additional/batch13/`.
- **[2] Paywall copy:** "Trial pricing isn't available right now" →
  "Prices aren't available right now" (a trial is no longer promised to
  everyone). Tests: the four finders.
- **[3] Analytics: `purchase_result` outcome `pending`.** Ask to Buy or a
  deferred payment now logs `purchase_result` with `outcome = pending`
  (Batch 12 logged none); no new event or parameter. **No double count:**
  an approval that comes later reaches the app only as an entitlement
  change (RevenueCat's customer info → Home's and Review's access
  listeners), and nothing logs `purchase_result` there, so one attempt is
  one event; an approved pending purchase stays `pending` in analytics
  (RevenueCat records the transaction). `analytics-plan.md` updated.
  Tests: the parameter test for `pending`; the paywall's pending test
  expects one `purchase_result` with `pending`.
- **[4] Debug: a two-colour wordmark trial.**
  - `BrandWordmark` (new, `lib/widgets/brand_wordmark.dart`) draws every
    in-app "GrammarLens": Home's title, the onboarding header, the paywall
    header. The debug panel's "Two-colour wordmark" (section "Brand", off
    by default, memory only, debug and profile builds like the panel) turns
    "Lens" brandOrange (`colorScheme.primary`, #FF7A1A / #FF8A3D) on all of
    them at once, through a `ValueNotifier`, with no restart. Size, weight,
    letter spacing and width are the same (only a colour span); a screen
    reader hears "GrammarLens". In a release build it is always off.
  - Left alone: the launch screen and its iOS image (decision); Welcome,
    whose light page is the brand orange itself (an orange "Lens" there
    measures 1.00:1 and would vanish); the theme preview's font sample.
  - Contrast (information; a logotype is exempt from WCAG contrast):

    | | Light page #F3EFE6 | Light card #FFFBF4 | Dark page #151517 | Dark card #252528 |
    |---|---|---|---|---|
    | "Lens" (brandOrange) | 2.27:1 | 2.53:1 | 7.78:1 | 6.52:1 |
    | "Grammar" (textPrimary) | 14.96:1 | 16.64:1 | 15.51:1 | 13.00:1 |

    The three wordmarks sit on the page colour.
  - Tests (`brand_wordmark_test`, 7): off by default, one span, light and
    dark; on: "Grammar" inherits the text colour, "Lens" brandOrange, same
    width, one word for screen readers, and back off without a restart;
    a release build ignores the switch; the panel's switch drives a
    wordmark already on screen; every on-screen "GrammarLens" in `lib/`
    goes through the widget except the allowed files.
- **[Tests]** `flutter analyze` clean; **1,721 passed, 0 failed** (1,712
  after Batch 12).
- **[Not measured]** On a device:
  - the paywall footer at 390 pt and on a small phone: the spacing, and
    tapping just above Restore/Terms/Privacy and just below "Maybe later";
  - the two-colour wordmark in both themes on Home, onboarding and the
    paywall (Debug → Brand);
  - an Ask to Buy purchase in the sandbox: the `pending` event in
    DebugView, and no second event when it is approved.

## 2026-10-05 (1.2.0 — final pass: wordmark, headings, messages, text size, button inventory, renders; awaiting the device check)

On branch `1.2.0`; not pushed. The owner approved every screen of both
design packages on the device. Unchanged: state, routing, premium/quota,
AI/proxy, the storage schema, analytics event definitions, game math,
the pubspec version.

- **[1] Two-colour wordmark, permanent.** `BrandWordmark` always draws
  "Lens" in `colorScheme.primary`; the debug switch and its state are
  removed. The launch splash's wordmark is drawn by Flutter and the iOS
  launch image is the logo only (checked), so the splash is two-colour
  too; layout, size and animation unchanged. Welcome keeps one colour.
  **Proposal (not built):** two colours on Welcome in dark mode only
  (#FF8A3D on #121212, 7.9:1); light stays one colour (1.00:1).
- **[2] Thin headings** (all `withWeight`): Welcome title 700→900,
  results score band 700→900, loading message 600→800, AI consent title,
  avatar picker heading, premium offer card title 700→800, the length
  picker's selected length (a raw 19 pt style) 600→800. Left as approved:
  Home's greeting (600) and the question sentence (700). Not touched
  (the brief gives no target): the 16 `titleSmall` overrides in
  ai_consent, data (2), debug panel, home, onboarding (2), premium (2),
  settings (4), month card (3), medal preview.
- **[4b] Messages.** Root cause: the tab screens' messages are shown by
  the nav shell's root Scaffold, whose bar is a Stack overlay Flutter
  does not see — present since the floating bar, not caused by Batch 8;
  Batch 8 added that the Scaffold ignores the keyboard. `AppMessenger`
  now gives a tab-screen message a bottom margin from
  `NavBarClearance` (gap 16) or the keyboard + 16 while a field has
  focus, deciding one frame later when the keyboard is up (Profile's
  Save closes the editor). All 13 message calls go through
  `AppMessenger`. Results' bottom bar: still clear. Paywall: the button
  and renewal terms are never covered; Restore/Terms/Privacy and "Maybe
  later" are (pre-existing; reported, not changed). Dismiss target ≥ 44.
  Limit: a keyboard opened or closed while a message shows does not move
  it (tab screens only).
- **[4c] Text size.** Small/Medium/Large = 1.1/1.2/1.31 (Large: the same
  ratio, 1.2 × 1.2/1.1). Brief sizes at Small (replaces Q5). Layouts made
  to wrap: Home's Daily Test count box, nav tabs (Flexible), onboarding
  header (Wrap), results score band (grows); the paywall's supporting
  line measures two drawn lines. Real-font sweep
  (`tool/design_measure/v120/text_size_sweep_test.dart`, 5 sizes × 3
  text sizes × 2 modes): no exception, no ellipsis except the intended
  two-line weak-spot excerpt, plaque/nav labels/segments one line, answer
  and name fields above the keyboard. **Rule broken, not solved:** the
  paywall footer at 375 × 667 Large is 0.349 of the screen (0.462 at 1.6×
  system text); 320 × 568 is 0.40 at every size.
- **[Tests changed, with reasons]** `brand_wordmark_test` (switch tests
  removed; permanent two-colour and splash tests added; guard kept);
  `profile_layout_test`, `topic_practice_screen_test` (brief sizes at
  Small); `premium_screen_test` (footer-share tests at Small/Medium = old
  sizes; new Large test records 0.349/0.462); `first_launch_flow_test`,
  `debug_sample_collection_test` (`ensureVisible` before a tap: the test
  font is wider); new `app_messenger_position_test` (9).
- **[Tests]** `flutter analyze` clean; **1,730 passed, 0 failed**.
- **[3, 4] Button inventory and final-pass findings:** in the session
  report; renders in `docs/design/1.2.0/final-pass/` (default-medium/ for
  the approved screens at the new default).
- **[Not measured]** On a device: the wordmark in both themes incl. the
  launch screen; the new default and Large on every screen; "Name saved"
  above the nav bar; a message with the keyboard open on Profile; the
  "Profile → Data" arrow glyph on AI consent (missing in the test
  renderer).

## 2026-10-06 (1.2.0 final screens: closing fixes, Premium Review Suggested Focus, Data, Credits; awaiting the device check)

On branch `1.2.0`; not pushed. Package: `docs/design/1.2.0-final/`
(committed as delivered; the pre-commit hook passed, no `--no-verify`).
Acceptance, item by item: `docs/design/1.2.0-final/ACCEPTANCE-RESULTS.md`.

Unchanged: the free daily allowance and its counting, the consent
mechanism, the reset scope, subscriptions, routing, the storage schema,
analytics events, AI/proxy calls. No migration, no new event, no new
call.

**Owner decisions (2026-10-06):**
- The paywall footer at 375 × 667 with the new Large (0.349 of the
  screen, over the "a third" rule) is an **accepted exception**.
- Welcome in dark mode: the two-colour wordmark; light keeps one colour.
- The button rule: orange = a screen's one main forward action on a
  neutral surface; navy = actions on an orange surface and secondary,
  helper and exit actions; red = destructive. Exceptions: AI consent's
  "Agree and continue" stays navy (consent is not nudged); "Back to
  topics" and "Back to Home" stay navy (exits).
- Suggested Focus uses the app's navy (the Free "used" card's), not the
  package's #183854 / #203D57; American spelling ("Practice").
- Review top card height (asked during this batch): **Premium takes Free
  available's height; Free used keeps its own.** The two live Free cards
  were never equal (measured: available 199–240 pt, used 260–328 pt, the
  used card 59–110 pt taller at the same width and size), so "all three
  equal" and "the live Free size unchanged" could not both hold.

**Part A — closing fixes**
- **A1 buttons** (`forwardButtonStyle`, one shared style: brandOrange,
  onOrange label, no navy edge): Review's empty "Go to Daily Test", the
  length picker's "Start N questions", Daily Test results' "Start my
  climb" / "See your climb", the weak spot's "Practice this" / "Start
  free practice" / "Practice with Premium". Unchanged and navy: "Back to
  Home", the day-0 "Continue" (not in the list), "Try saving again",
  retries, AI consent. Test: `button_rule_test` (16).
- **A2 Welcome dark:** two-colour wordmark, page colour #151517.
- **A3:**
  - Card frames: **correction of the 2026-10-05 finding.** The results,
    Daily Test results and weak spot cards are already the theme's card
    (1 px `outlineVariant`, elevation 2). The "heavy dark outline" in the
    final-pass renders is how the test renderer draws a Material
    elevation shadow; Profile's device-approved card shows the same rim in
    the renders. No change.
  - Results: "Back to topics" in a fixed `BrandBottomBar` (shared with
    Daily Test results); navy, filled or outlined under the offer card;
    messages float above it (test `results_footer_test`).
  - Length picker: the sheet is the card surface (was white); the empty
    track is `outline`, 3.32:1 light / 4.50:1 dark (was 1.03:1); the
    selected length (titleLarge 800) and its line (bodySmall) follow the
    text size (were a fixed 19 and 13).
  - Loading: `PageLoading` keeps the page's own header (Topic Practice's
    back tile and title; the weak spot's title) instead of a centred app
    bar title.
  - AI consent: the Privacy Policy link starts at the text edge
    (`LegalLink.flush`), 44 pt target.
  - Device check only: AI consent's "Profile → Data" arrow glyph.

**Part B — Premium Review, Suggested Focus**
- **Weak spot identity (verified):** a weak spot is a
  `GROUP BY topic_id, error_type` of saved mistakes
  (`StorageService.getWeakSpots`): count = `COUNT(*)` (`frequency`), last
  seen = `MAX(timestamp)`, stable id = (topicId, errorType), unique per
  group. The list reads at most 10; the suggestion reads all
  (`StorageService.allWeakSpots`).
- Rule (`suggestedFocus`, pure): highest count → newest known last seen
  (before 2000 counts as unknown) → smallest id; a count under 1 is never
  chosen.
- Card: the shared `ReviewTopCard` shell (Free available, Free used,
  Premium); Premium is at least as tall as the Free available content at
  the same width and text size (`MatchHeight`), grows only for its own
  text (a long title wraps, never cut). Navy, the dark edge, "SUGGESTED
  FOCUS", the record's title, "Saved N times · Most repeated" ("Saved 1
  time"), an orange "Practice this weak spot".
- **Deviation:** the CTA opens the chosen weak spot's own screen, whose
  "Practice this" runs `launchPracticeSet` unchanged (permission, picker,
  quota, generation); the mockup does the same with a dialog. A double tap
  opens it once.
- States: no card until the entitlement answers; loading keeps the card's
  place (eyebrow and a progress mark, no topic or count); a failed read
  says "Your suggestion could not be loaded." with Try again; Premium with
  no weak spot gets "Your next step starts with practice." / "As you
  practice, …" / "Explore Topic Practice" (the existing Topic Practice
  screen); Free's empty state is unchanged. A reload keeps the list on
  screen, so the scroll position and the sort survive a return.

**Part C — Data**
- **Permission wording (verified):** a weak spot's "Practice this" /
  "Start free practice" goes through the same `launchPracticeSet` →
  `ensureAiConsent` and sends the same data as Topic Practice, so the
  brief's "Topic Practice …" was incomplete:

  | Brief / before | Now |
  |---|---|
  | "Topic Practice sends your typed answers and questions to Anthropic (Claude) to create feedback." | "Practice sessions send your typed answers and the questions to Anthropic (Claude) to create feedback." |
  | "On · Required for Topic Practice" | "On · Required for practice sessions" |
  | "Off · Topic Practice needs permission" | "Off · Practice sessions need permission" |
  | (live) "Topic Practice will ask again." | "Practice sessions will ask again." |
  | (live) "Send my practice answers to Anthropic (Claude)" / "Needed for Topic Practice. Daily Test works without it." | "Allow AI feedback" / the state line / "Daily Test works without this permission." |
- **Reset scope (verified, no contradiction):** `resetProgressData`
  deletes `error_entries` (every saved mistake, so every weak spot,
  Daily Test ones included) and `topic_practice_stats` (practice counts).
  It keeps the profile (name, goal, avatar), theme, text size, consent,
  Daily Test sets and completions, the climb, medals, the Welcome badge,
  one-time flags and today's quotas. Grey area, not changed: "practice
  history" may be read as including the Daily Test, which is kept.
- Copy: "Reset progress?" → "Reset your progress?"; the dialog text → the
  brief's two lines; "Cancel" / "Reset" → "Keep my progress" / "Reset
  progress data"; "Clears practice history and weak spots. …" → "Clear
  your practice history and saved weak spots." + "Your name, goal and
  theme stay as they are."
- The page's reset button is low-intensity: an `error` tint (8 %) over the
  card, a 40 % edge, an `error` label (5.47:1 light, 7.61:1 dark; the edge
  2.07 / 2.63:1, the label naming the button). The dialog's confirm stays
  full red. A second tap cannot stack a second dialog.
- New: a yes that could not be saved shows off with "Could not save this
  setting. Please try again." (the switch reads the stored decision back;
  the consent flow itself is unchanged).
- Review refreshes when its tab is shown again (existing behaviour).

**Part D — Credits:** back tile, "Credits", "Artwork and attribution.";
one card: "Avatar illustrations", "Adapted from Cute Animal 3D Icons by
Tran Mau Tri Tam, via Figma Community. Licensed under CC BY 4.0.", then
"Figma file" and "CC BY 4.0 license" rows with the existing URLs; no raw
URL in the text, no artwork. A link that cannot open says "Could not open
…" (`openLegalLink`, which now also catches a launcher error).

**Shared pieces:** `PageBackButton` / `PageHeader` (Topic Practice, Data,
Credits), `BrandBottomBar`, `PageLoading`, `ReviewTopCard` /
`MatchHeight`, `forwardButtonStyle`, `LegalLinkRow`.

**Tests changed, with reasons:**
- `data_screen_test`: the brief's copy and the reset button's new type
  (outlined, low-intensity; the old "destructive role" check now checks
  the tint, edge and label); the confirm is found inside the dialog (the
  page's button has the same label). Intent unchanged.
- `credits_screen_test`: rewritten for the brief's copy (the old sentence
  with raw URLs is gone by design); adds no-artwork, URL, error and
  overflow checks.
- `button_edge_test`: Data's page reset leaves the filled-button list;
  the orange forward style joins it. Same rule.
- `brand_wordmark_test`: + Welcome light/dark.
- New: `button_rule_test`, `results_footer_test`,
  `practice_length_picker_surface_test`, `page_loading_test`,
  `legal_link_alignment_test`, `data_screen_final_test`,
  `suggested_focus_test`, `review_suggested_focus_test`.

**[Tests]** `flutter analyze` clean; **1,850 passed, 0 failed** (1,730
after the final pass). Sweep (`final_screens_render_test`, 630 cases;
`final_pass_render_test` for the Part A screens, 330): no layout
exception. Renders: `docs/design/1.2.0-final/renders/`.

**[Not measured]** On a device: Premium Review (needs a Premium account
or the debug override) with a real weak spot set; the Data switch with
the system permission screen; the reset; both Credits links in Safari;
the dark Welcome; the AI consent arrow glyph; the new orange buttons in
both themes.

## 2026-10-06 (1.2.0 — the launch screen's wordmark at Home's weight; awaiting the device check)

On branch `1.2.0`; not pushed. Only `launch_splash.dart`; nothing else, no
behaviour change, the iOS launch image untouched.

- **Cause:** the splash draws its wordmark in a style of its own (a
  logotype, fixed like the logo, pinned in Batch 1) at weight **700**
  with −0.5 spacing per 34 pt, while Home's `BrandWordmark` uses
  `displaySmall` at **900** (`wght` 900) with −1.4. It went through
  `withWeight()` correctly; the value was simply lighter. Resolved,
  side by side (real font):

  | | size | weight / `wght` | letter spacing | width |
  |---|---|---|---|---|
  | Home, Small / Medium / Large | 34 / 37.1 / 40.5 | 900 / 900 | −1.4 | 215.4 / 236.3 / 259.4 |
  | Splash before | 42.5 | 700 / 700 | −0.625 (−0.015 × size) | 270.9 |
  | Splash now | 42.5 | 900 / 900 | −1.75 (−0.041 × size, Home's ratio at 34 pt) | 269.2 |
- **Fix:** weight 900 and Home's spacing ratio, still through
  `BrandWordmark` (it already was). Size stays 42.5 pt: at 900 with
  Home's spacing the wordmark is 1.7 pt narrower than before, so 320 pt
  keeps its 24 pt margins (25.4 pt). Height, gap and centering are
  unchanged (the existing layout and gate tests pass unmodified).
  Durations, curves and Reduce Motion unchanged.
- **Test:** `brand_wordmark_test`: the splash's weight, `wght` and
  spacing ratio equal Home's. Renders, before and after, light and dark:
  `docs/design/1.2.0-final/splash/`.
- **[Tests]** `flutter analyze` clean; full suite **1,851 passed, 0 failed** (1,850 before).
- **[Not measured]** On a device: the splash at 320 pt and with the larger
  system text; the hand-over to the first screen (the splash ignores text
  size, so nothing there should move).

## 2026-10-06 (1.2.0 — the paywall's annual card: the monthly equivalent and a struck reference price are back; awaiting the device check)

On branch `1.2.0`; not pushed. Changed: the annual plan card in
`premium_screen.dart`, a new helper (`lib/utils/monthly_equivalent.dart`)
and a new direct dependency, `intl`. Not touched: the button text, the
renewal terms, the "Save %" badge and its maths, the card's other texts,
colours, the rest of the layout, analytics, purchase and eligibility
logic.

- **Why it was gone.** 1.0.0 and 1.1.0 showed the yearly price as a
  per-month figure in large type. The 1.2.0 mockup shows the annual
  *total* large ("annual total big", Batch 0 report §4a "Plans"), and
  Batch 12 followed it, so the per-month figure disappeared. The owner
  does not want that, so it comes back, small.
- **What comes back (owner decisions, 2026-10-06).**
  1. **"≈ $4.17 per month"**, annual card only, in the left column on its
     own line under the detail line, in the same muted style
     (`labelSmall`, w600, `onSurfaceVariant`) as the detail and "per year".
     The detail line is unchanged with and without a trial ("7-day free
     trial" / "Billed yearly"). The line may wrap; the left column already
     wraps.
  2. **A struck-through reference price** above the big price in the right
     column (order: reference, big price, "per year"): twelve times the
     *monthly* product's price ("$71.88"), same muted style plus
     `lineThrough` in the same colour. Shown only when the "Save %" badge is
     shown too (and the annual price is a price); no badge, no monthly
     price or a formatting failure means no struck price.
  3. The billed price stays the most prominent price on the card (App Store
     3.1.2): neither new line is larger, bolder or higher in contrast than
     "per year".
- **Why the left column (a measured change of plan).** The first placement
  was the right column under "per year", as first decided. Measured with
  the real font it widened the right column ("≈ $4.17 per month" is far
  wider than "$49.99") and squeezed the left one: at 320 pt the card grew
  16–20 pt and wrapped, at 1.3x system text +28 pt, and at 3x the row
  **overflowed** (21 and 64 px; 6 existing tests failed). The left column
  has room and wraps by design, so the line moved there; the right column
  now has the same width as before. The owner's fallback (appending it to
  the detail line) was not needed.
- **Maths.** Computed from the store, never hardcoded: annual
  `StoreProduct.price` / 12 and monthly price × 12, in the product's
  `currencyCode`, formatted with `intl` for the device locale
  (`View.of(context).platformDispatcher.locale`; an unknown locale falls
  back to `en_US`). **Rounding: half up, in integer minor units**, so
  49.99 / 12 = 4.1658 shows "$4.17" and 59.99 / 12 shows "$5.00"; the
  number of decimals is `NumberFormat.simpleCurrency`'s (JPY 0, KWD 3).
  RevenueCat's `pricePerMonthString` is not used: it truncates (4.16), the
  same cause as the 2026-09-17 badge bug ("Save 30%" logic is unchanged,
  and still comes from the two raw prices). Price 0, no currency, a
  failing formatter: the line is not shown, never an error or a wrong
  figure.
- **`intl` added** (`^0.20.3`, a direct dependency; it was not in the
  pubspec or the lock). `pubspec.lock` changed by that one entry only; no
  other package was added or moved.
- **Semantics.** The annual card's label now reads, e.g., "Annual plan,
  $49.99 per year, approximately $4.17 per month, 7-day free trial,
  Save 30%, twelve months of the monthly plan cost $71.88". The struck
  price is described as the cost of paying monthly for twelve months, not
  as a "before discount" price. The monthly card's label is unchanged.
- **Measured** (real font, 375 / 390 / 320 pt, Large = the app's Large
  text size, x = system text scale on top; annual card height without →
  with the two new lines; `tool/design_measure/v120/paywall_monthly_line_measure_test.dart`):

  | Screen, text | Card | Footer | Right column | Overflow | Line wraps |
  |---|---|---|---|---|---|
  | 390×844 Medium | 87 → 94 | 190 → 190 | 68.4 → 68.4 | none | no |
  | 390×844 Large | 87 → 99 | 213 → 213 | 74.9 → 74.9 | none | no |
  | 375×667 Medium | 87 → 94 | 185 → 185 | 68.4 → 68.4 | none | no |
  | 375×667 Large | 87 → 99 | 233 → 233 | 74.9 → 74.9 | none | no |
  | 320×568 Medium | 87 → 94 | 229 → 229 | 68.4 → 68.4 | none | no |
  | 320×568 Large | 87 → 99 | 247 → 247 | 74.9 → 74.9 | none | no |
  | 390×844 Medium, x1.3 | 91 → 113 | 265 → 265 | 89.8 → 89.8 | none | no |
  | 390×844 Medium, x2 | 193 → 261 | 449 → 449 | 139.8 → 139.8 | none | yes |
  | 390×844 Medium, x3 | 650 → 950 | 398.5 → 398.5 | 211.1 → 211.1 | none | yes |
  | 375×667 Large, x3 | 1425 → 2030 | 323.5 → 323.5 | 230.8 → 230.8 | none | yes |

  The footer does not change anywhere, so the accepted 0.349 exception
  (375 × 667, Large) is not made worse. At the normal sizes the card grows
  by 7 (Medium) to 12 pt (Large). At x2 and x3 the cards were already
  very tall before the change (the right column's width squeezes the left
  one at those scales); the new line wraps there and the card grows
  further, with no overflow. The tool is kept: its siblings live in this
  folder.
- **Renders** (real font; trial and no trial; light and dark; Medium at 390
  and Large at 375 × 667): `docs/design/1.2.0-additional/batch14/`.
- **[Tests]** `flutter analyze` clean. New: `monthly_equivalent_test`
  (rounding boundaries 49.99 → 4.17, 59.99 → 5.00, an exact half, JPY, KWD,
  a German locale, unusable input, 5.99 × 12 = 71.88) and 10 in
  `premium_screen_test`: the line is on the annual card and not on the
  monthly one, its place and style; the struck price (71.88), its style
  and order, the right column not wider than the price; the detail line,
  the button, the terms and the badge identical with and without a trial;
  no badge → no struck price; no monthly price, no currency or a zero
  annual price → no line and no error; the Semantics label; the debug
  price preview shows both; euros. The 6 tests that failed with the first
  placement pass again.
- **[Not measured]** On a device or in the sandbox: the card with the real
  storefront prices and a non-USD storefront (the line's currency and
  locale formatting); VoiceOver reading the new label; the card at the
  system's largest text size.

## 2026-10-06 (1.2.0 visual assets — Batch 0 decisions and Batch 1: the screenshots' seeded learner, free and premium)

**Batch 0** (read and measured; report in the session, decisions by Ahmet
the same day):

- **Reuse the 1.1.0 pipeline** (`tool/screenshots/`: `capture.sh`,
  `capture_app.dart`, `capture_driver.dart`, `frame.py`). `screenshots/1.0.0/`
  holds only eight 600 × 1298 README copies (the 6.5" aspect), no iPad set
  and no framing tool; the 1.1.0 framer rebuilt that style and is the only
  one in the repository.
- **iPhone slot 6.5"** (1284 × 2778, an iPhone 14 Plus simulator), not
  6.9": 1.0.0 used it, and App Store Connect needs 6.5" only when 6.9" is
  missing. If a 6.9" slot is already filled in App Store Connect it must be
  replaced or cleared, or large iPhones keep the old set. The frame draws
  the 14 Plus's notch, not a Dynamic Island. **iPad 13"** (2064 × 2752,
  iPad Pro 13-inch (M5) simulator): the app is a native iPad app (portrait,
  full screen, a centred column capped at 640 pt), and the frames show it
  that way.
- **Simulator, not the owner's iPhone:** the status bar can be fixed
  (`simctl status_bar`), and the device holds real data.
- **The paywall** is captured in the simulator with the debug price fixture
  (`buildDebugFixtureOffering`: $5.99 / 3 days, $49.99 / 1 week, both
  eligible), so the trial line shows. RevenueCat in the simulator was not
  tried. The owner's open sandbox check on the device is the comparison;
  if they differ, the device wins. Paywall images go only to
  `subscription-review/` (one per subscription), never to the store set.
- **Order (owner, after the report):** iPhone 1 result, 2 Home (Glacier +
  Fox), 3 Question V2, 4 Review (free), 5 weak spot + "Practice this",
  6 Review (premium, Suggested Focus; **on hold** until Suggested Focus is
  checked on a device, owner approves at the final export), 7 Profile and
  the medal collection, 8 onboarding's goal step. No celebration frame.
  iPad: 5 frames, free. Review and Home, free and premium, also go to
  `case-study/`.
- **README:** the 1.2.0 hero and four frames on top; the 1.0.0 gallery
  stays below, labelled as a past version (the app's history is part of
  the case study).
- **Folders:** `screenshots/1.2.0/{store/iphone,store/ipad,subscription-review,readme,case-study}`;
  raw captures stay in `build/` (1.1.0's P8).
- **Final export after the device check** of the final pass and final
  screens; capturing may start before it (the run is one command).

**Batch 1: the seeded learner.**

- **`tool/screenshots/seed.dart`** (new): the seed moved out of
  `capture_app.dart` so a test can run it (`capture_app.dart` imports
  `flutter_driver`). Sam (made up), the **Fox**, exam prep.
- **Glacier Peak** by the simplest path that keeps Home and Profile in
  agreement: the month's **theme record**. The seed sets
  `StorageService.themeForNewMonthForTesting` to Glacier Peak before the
  month's first completion, which writes the month's record once; Home
  (`resolveClimbMonthTheme`) and Profile (`getClimbMonthThemes`) both read
  it. Not `CLIMB_DEBUG_THEME`: it is display-only (Profile's medals keep
  the recorded theme) and the driver's `release_look` step switches it
  off. The rotation itself is not changed.
- **Medal history:** the three months before the current one end on
  Bronze, Silver, Gold (with the run in October: July, August,
  September), each the middle of its tier's band, written as ordinary
  Daily Test completions and frozen by the app's own
  `finalizePastMedalMonths`. The tiers, names and medal art are the
  app's. Those months have no theme record, so they read as Green Slope,
  as on a real install. The current month continues (one step short of
  Halfway Hut, today's test live), as in 1.1.0. The debug panel's sample
  collection is no longer used.
- **Weak spots:** Modal Verbs three times (was once) and Tense Selection
  once, so Premium Review's Suggested Focus has one clear first choice;
  today's live wrong answer adds Gerund vs. Infinitive.
- **Free and premium:** `--dart-define=CAPTURE_PREMIUM=true` stores the
  debug entitlement override (`StorageService.setDebugAccessOverride`),
  which the app applies at launch (`_loadDebugAccessOverride`). Debug
  builds only; **no `lib/` change was needed.**
- **Nothing opens over Home:** besides the day-0 paywall and the first-run
  zoom, the seed now also claims the current month's zoom and month card
  (September is a finished month, so October's card would show).
- **The paywall's fixture** is switched on in `capture_app.dart` for every
  run.
- **For Batch 2:** `release_look` (hides Profile's Developer section) also
  ends Premium and the price fixture, so premium frames and the paywall
  must be taken before it. The driver's finders are 1.1.0's and are not
  updated yet.
- **Why it cannot reach a release build:** the files are under `tool/`
  and run only as a `flutter drive` target (a debug build); release builds
  start from `lib/main.dart`. Every switch they use (entitlement
  override, price fixture, theme seam) is gated by `kDebugMode` or is a
  test seam, and nothing in `lib/` imports `tool/`, now guarded by a test.
- **[Tests]** New `test/tool_import_guard_test.dart`: no `import`,
  `export` or `part` in `lib/` names `tool/`, the capture or seed files,
  or `package:flutter_driver` (the pattern was checked on sample lines).
  New `test/screenshot_seed_test.dart` (real SQLite, 9 tests): the
  learner; this month recorded as Glacier Peak and past months not; July
  to September Bronze, Silver, Gold and nothing left for the launch
  finalization; the January wrap into the previous year; one step short
  of Halfway Hut, today untaken, and today's result crossing no
  threshold; Suggested Focus is Modal Verbs ×3; the four one-time records
  claimed; free stores no override, premium stores one; an existing
  install is left alone. `flutter analyze` clean; full suite 1,880 passed.
- **[Not measured]** The capture run itself (Batch 2): the seeded app on
  the simulators, the driver against the 1.2.0 screens.
- **Past months' themes (owner, after Batch 1):** July, August and
  September are now recorded with three different themes, none of them
  Glacier Peak (this month's alone): Green Slope, Ember Peak, Red Canyon,
  so Profile's shelf shows three themes' medals. Still no `lib/` change:
  storage writes a month's record only while it is the current month, so
  each past month is seeded with `StorageService.clockForTesting` inside
  it and `themeForNewMonthForTesting` naming its theme, then both seams
  are put back (`try`/`finally`). The theme test now expects all four
  records (and the January wrap's four); a new test checks the clock is
  restored. Full suite 1,881 passed, `flutter analyze` clean.

## 2026-10-06 (1.2.0 visual assets — Batch 2: the driver on the 1.2.0 screens, the first raw capture; not framed)

- **Simulator:** an "iPhone 14 Plus" on iOS 26.5 created
  (`B20149D8-71AC-47EF-A018-AA187F194833`); the iPad stays the iPad Pro
  13-inch (M5). `capture.sh` now runs three fresh installs on the iPhone
  (free, `CAPTURE_PREMIUM`, `CAPTURE_WELCOME`) and one on the iPad (free),
  and writes `build/screenshots/1.2.0/raw/<device>/`; framing is a
  separate step.
- **`capture_driver.dart` rewritten for 1.2.0** (the owner's order):
  01 result, 02 Home (Halfway Hut label, replayed from the debug panel),
  03 question with the keyboard, 04 Review free, 05 weak spot (free:
  "Start free practice"; premium run: "Practice this", both kept for the
  owner's choice), 06 Review premium (Suggested Focus), 07 Profile and the
  medal collection (after `release_look`: no Developer section), 08
  onboarding's goal step (Sam, the Fox found by stepping the carousel,
  Exam prep chosen). Case study: `home-free`, `home-premium` (Review free
  and premium are 04 and 06). Subscription review: `paywall-annual`,
  `paywall-monthly`, taken before `release_look`.
- **First run hung** on "tap planCard_Monthly" for over 20 minutes (owner
  stopped it): the plan cards were below the fold and the tap had no
  timeout. Fixed: the paywall is scrolled to "Choose your plan" before
  both shots (prices, trial wording and the purchase button in one
  frame), and every driver call that can wait has a 20 s timeout (2 min
  for the connection and the first frame), so a stuck step fails the run.
- **"Slide to type"** covered the keyboard in 03 on the new simulator:
  the keyboard reads `com.apple.keyboard.preferences`, and `capture.sh`
  wrote only `com.apple.Preferences`; it now writes both.
- **Home's crop:** 1.1.0's rule (the whole mountain card above the nav
  bar, the bottom edge in a gap) scrolls the 1.2.0 iPhone Home by
  240.7 pt and cuts the Daily Test card at the top. Two more crops are
  captured for the owner's choice: `home-free-top` (no scroll) and
  `home-free-card-top` (the card at the top). The iPad needs 26.7 pt.
- **Second run:** exit 0, 15 iPhone (1284 × 2778) and 9 iPad
  (2064 × 2752) frames. Every frame opened and checked: only the made-up
  "Sam"; status bar 9:41, full signal and battery; no version number, no
  debug banner, no Developer section (07 on both devices).
- **Found:**
  - the simulator's PNGs **have an alpha channel**; the export must
    flatten them (`frame.py` already converts to RGB; the subscription
    review images are raw and need it too);
  - **iPad:** the status bar shows the run's real date ("Tue Oct 6"), and
    every iPad frame has iPadOS 26's **window resize handle** in the
    bottom-right corner: the app runs as a resizable window, the open
    1.1.0 question about the deprecated `UIRequiresFullScreen`;
  - the paywall shots show the foot of the headline under the top bar
    (the screen cannot scroll further);
  - 07 on the iPhone: the medal row scrolls sideways, July is cut at the
    right edge and the Welcome badge is off screen; the iPad shows all
    five.

## 2026-10-07 (1.2.0 visual assets — Batch 3: the owner's crops, the framed store set, subscription review images)

**Owner's decisions on the raw frames:** store 02 is the top of Home
with the Halfway Hut label (iPhone and iPad); the case study's free and
premium Home use the mountain card at the top (`home-free`,
`home-premium`); 05 is the free detail ("Start free practice"), the
premium one ("Practice this") goes to the case study; the iPad's resize
handle is painted over; the iPad's real date stays; the paywall
headline's edge is accepted. Also: 07 framed higher (Fox and name card,
shelf, October progress; Appearance out of frame) and the iPad's 07 from
the top; 03 types "to eat", as 01 shows.

- **Driver:** 03 types today's first answer (`answers.first`), so the
  frame matches 01's "You wrote: to eat" (the `first_correct` request is
  gone). 1.1.0's "clean Home scroll" is removed; Home is taken at its top
  (02) and with the mountain card at the top (`home-free`,
  `home-premium`). The debug panel's replay scrolls Home to the avatar,
  so the driver scrolls Home back to its top once the label is up, then
  takes 02 within the label's 2.7 s. 07: from Profile's top, scrolled
  only until `MonthlyProgressCard` ends 20 pt above the nav bar (iPhone:
  207.4 pt; iPad: 0, all of it fits). On the iPhone the Fox's ears are
  cut at the top and the top edge of the theme buttons shows under the
  nav bar: the Fox card, the shelf and the progress card do not all fit
  on 926 pt; this is the most even split.
- **`capture.sh`:** `RUNS` (default `free premium welcome`) limits the
  runs; only the runs taken replace their frames (the whole-folder delete
  is gone). Used here to retake the iPhone's free run after the 02 fix.
- **`frame.py` for 1.2.0:** writes `screenshots/1.2.0/store/iphone` (8),
  `store/ipad` (5) and `subscription-review` (2), and `overview.jpg`.
  - **06 is written as `06-review-premium-ON-HOLD.png`** until the owner
    approves it after Suggested Focus is checked on a device.
  - **iPhone 14 Plus notch** drawn instead of 1.1.0's Dynamic Island
    (about 162 × 33 pt, lower corners rounded; an approximation).
  - **iPad resize handle** (iPadOS 26, system chrome): a mid-grey neutral
    core in the corner triangle, grown by 2 px, each pixel filled with the
    mean of the first clear pixels to its left and above. Checked on page
    and keyboard backgrounds; a first version also caught the keyboard
    dismiss icon's black chevron and was narrowed. On the keyboard frame a
    faint trace stays at the key panel's edge, inside the area the frame's
    rounded corner cuts off. The iPadOS 26 window itself is now an open
    roadmap item.
  - **Every PNG is RGB:** the simulator's captures carry an alpha channel;
    the store frames and the two subscription review images are written
    without it (`sips -g hasAlpha`: no, all 15).
- **Captions** (`captions.json`): 01 "Every answer explained", 02 "Climb
  a new mountain each month", 03 "A new test every day", 04 "Your weak
  spots, tracked", 05 "Practice what you got wrong", 06 "Premium shows
  your next focus" (proposed, owner to approve), 07 "Collect every
  mountain", 08 "Set your goal in a minute". iPad: 01–04 as the iPhone,
  05 "Collect every mountain".
- **Checked:** every store and subscription review PNG opened: only the
  made-up "Sam", status bar 9:41 with full signal and battery, no version
  number, no debug banner, no Developer section, no resize handle on the
  iPad frames. Sizes 1284 × 2778 (iPhone) and 2064 × 2752 (iPad).
- **Owner's corrections after the framed set (2026-10-07):**
  - **The notch** was drawn as a pill pushed above the screen's edge, so
    its rounded top stuck out past the bezel. Now (`draw_notch`): 161 × 32
    pt on the 428 pt screen (the 13/14 notch, 26.8 mm on a 71.3 mm wide
    screen), centred; its top flat on the screen's top edge (and 2 px into
    the bezel, which closes a 1 px line the screen's rounded paste
    position left); lower corners 19 pt; 6 pt concave fillets where it
    meets the edge; drawn 4× and reduced. Measured on the raw status bar:
    the time ends at 77 pt and the icons start at 324 pt; the notch spans
    133.5–294.5 pt. Checked at 100 % on all eight iPhone frames (and both
    corners at 400 % on one).
  - **07 (iPhone):** back to "Medal collection" at the top, the Fox card
    out of frame (the notch cut the Fox's head). The iPad's 07 unchanged
    (from the top).
  - **02 (iPhone):** "Topic practice" fell across the screen's bottom
    edge under the nav bar. The driver now measures, with Home at its top,
    whether a heading crosses the bottom edge and, if so, scrolls just far
    enough for the whole heading to show between the nav bar and the edge
    (iPhone: heading 910.7–936.7 pt, edge 926, nav bar bottom 880:
    scrolled 14.7 pt; the wordmark stays clear of the status bar). The
    iPad needs no scroll. Checked on the framed image: the heading and its
    "Premium" pill are whole inside the screen's rounded corner.
  - Retaken with `RUNS=free … iphone`; the whole set reframed. Every PNG
    opened again; all 15 RGB, no alpha.
  - **Seen, not changed (owner's call):** the iPad's 02 also has a card
    title ("Gerund vs. Infinitive") across its bottom edge under the nav
    bar; the correction asked for the iPhone only.

## 2026-10-07 (1.2.0 visual assets — Batch 4: iPad 02, README, case-study images, App Store Connect slots)

- **iPad 02:** the bottom-edge rule now covers any line of text, not only
  "Topic practice": with Home at its top the driver measures the lines
  near the bottom (section headings, the topic card's text, each weak spot
  card's title, count line and action) and takes the smallest scroll, up
  to 40 pt, at which the screen's bottom edge cuts none of them (iPhone
  14.7 pt as before; iPad 10 pt: "Gerund vs. Infinitive" whole above the
  edge). Only the iPad's free run was retaken; the set reframed.
- **Case-study captures** (new runs, iPhone):
  - the welcome run goes on past 08 through the first day as a new user
    sees it: `day0-1-test` (the first question), `day0-2-result` (the
    Welcome celebration over the 4/5 result), `day0-4-paywall` (the day-0
    paywall, which opens by itself on Home 600 ms after the first climb),
    `day0-3-climb` (Home after it is closed, the Fox on step 1). This
    run's month is Glacier Peak too: `capture_app.dart` sets the same
    theme seam before the first completion;
  - `CAPTURE_PRACTICE_USED` (`RUNS=practice`): Sam, free, has used today's
    free practice (`recordFreePracticeStarted`), so Review offers Premium
    (`review-practice-used`, the site's `practice-offer-card`). It shows
    2 weak spots: no test is taken in this run.
- **`tool/screenshots/assets.py`** (new) writes `readme/` and
  `case-study/`. The site's current case-study images are raw app screens
  at 600 × 1298 webp, so the new versions are too (from the unframed
  captures, under the same names); comparisons put two screens side by
  side under a label. The 1.0.0 side is the site's own image, read from
  the site repository (read only, never written); its Home greets the
  owner by his real name, which is blurred. The hero and the OG candidate
  cut each phone out along its frame outline (frame.py's geometry) and
  give it its own shadow. The OG candidate reuses the current OG's
  headline ("Your personal grammar coach"); its subline ("A daily test,
  every answer explained, and a mountain to climb each month.") is new,
  for the owner to approve.
- **README:** the 1.2.0 hero (Result, Home, Question) and four frames
  (Review, weak spot, collection, goal) on top; the version table gains
  1.2.0; the 1.1.0 frames move to a "Previous version: 1.1.0" section and
  the 1.0.0 gallery is labelled "Previous version: 1.0.0"; v2 and v1 stay.
  06 is not in the README while it is on hold.
- **App Store Connect slots:** `screenshots/1.2.0/README.md` (which file
  goes to which slot, in which order; the subscription review images by
  product).
- **Checked:** every new image opened (the five iPad frames, the hero and
  four README frames, the nine single case-study images, the four
  comparisons, the OG candidate): only the made-up "Sam" (the 1.0.0 name
  blurred), no version number, no debug banner, no Developer section; all
  RGB, no alpha, at the sizes above.
- **After Batch 4 (owner, 2026-10-07):** the OG candidate's subline is
  approved; `day0-4-paywall` stays as it is (the top of the paywall).
  `compare-home-free-premium` is dropped: the two Homes differ only in
  the "Premium" lock and one card's action line, so the pair says
  nothing. The file is deleted, `assets.py` no longer writes it, and it
  is gone from `screenshots/1.2.0/README.md` (the `home-free` and
  `home-premium` captures stay in `build/` and are no longer used).
  README's status line brought to 7 October: 1.0.0 in review, 1.1.0 a
  release candidate, 1.2.0 in development with its device checks open,
  none of them released.

## 2026-10-07 (1.2.0 visual assets — device checks passed, 06 approved, the set final)

- **Device checks (owner, physical iPhone 14 Plus):** Premium Review's
  Suggested Focus; the sandbox paywall ("≈ $4.17 per month", struck
  "$71.88", the 7-day / 3-day trial lines, the same as the subscription
  review images); the final pass (wordmark, default text size); the final
  screens (button rule, Data, Credits). All passed; no screen changed.
  Not named in this check and still open: the paywall on a non-USD
  storefront, with VoiceOver and at the largest text size; dark Welcome's
  wordmark (A2); an account that already had a trial (eligibility).
- **06 approved:** `frame.py` writes `06-review-premium.png`; the "on
  hold" note is gone from the slot table. Reframed: every PNG and
  `overview.jpg` byte-identical to the committed set (compared by hash),
  only 06's name changed.
- **No recapture:** no captured screen changed, so the committed set is
  final. The main README keeps its four frames (06 not added, owner).
- Open: uploads to App Store Connect, the case-study images to the site,
  the iPadOS 26 narrow window, the version bump to 1.2.0 (not started).

## 2026-10-07 (1.2.0 release: version 1.2.0+5, release gates checked; 1.0.0's second rejection, 1.1.0 skipped)

On branch `1.2.0`; not pushed. No IPA built here: the owner builds and
uploads.

- **[Release — owner] 1.0.0's state.** Rejected a second time on
  2026-10-06 under Guideline 3.1.2(c): the App Store metadata had no
  Terms of Use / EULA link. The fix was metadata only, no new build: EULA,
  Privacy and Terms lines added to the description, answered in
  Resolution Center and resubmitted the same day. Waiting for review,
  manual release.
- **[Product — owner] Plan (replaces roadmap, "1.0.0's state and the
  submission path", 2026-10-03).** 1.0.0 is not withdrawn. 1.1.0 is
  skipped: it is never submitted, and everything in it ships in 1.2.0.
  1.2.0 goes to review as an update once 1.0.0 is approved. Roadmap
  version table (a 1.2.0 row added), the 1.1.0 release candidate section
  and the submission path updated; README's status line and version table
  too (they said "resubmitted 28 September" and "1.1.0 a release
  candidate").
- **[Release]** `pubspec.yaml` `1.1.0+4` → `1.2.0+5`. *Why 5:* the highest
  build in App Store Connect is 3 (`1.0.0+3`; the owner checked the
  TestFlight tab). `1.1.0+4` was set on 2026-10-04 but never built as an
  IPA or uploaded, so 4 would also be free; 5 leaves no question.
- **[Checked] Where the version appears.** Only `pubspec.yaml`:
  `Info.plist` reads `$(FLUTTER_BUILD_NAME)` / `$(FLUTTER_BUILD_NUMBER)`;
  the Runner target's `CURRENT_PROJECT_VERSION` is
  `$(FLUTTER_BUILD_NUMBER)`; `MARKETING_VERSION = 1.0` belongs to
  `RunnerTests`. The app shows no version (no `package_info_plus`, no
  version line in Settings or Credits); no test names one.
- **[Checked] Off in a release build** (each gate a compile-time
  constant, so the branch is compiled out, not hidden):
  - the debug panel: `settings_screen.dart` `!kReleaseMode && …` (debug
    and profile builds only);
  - the Developer section: `settings_screen.dart` `kDebugMode && …`;
  - the paywall price fixture: `SubscriptionService.debugFixtureOffering`
    returns null and its setter does nothing unless
    `debugModeForTesting` (`kDebugMode && DebugTools.enabledForTesting`);
  - the debug premium override: the same gate in `SubscriptionService`,
    and in `StorageService.getDebugAccessOverride` /
    `setDebugAccessOverride`; `app.dart` loads it only under `kDebugMode`;
  - `CLIMB_DEBUG_THEME`, `_DAY`, `_MILESTONE`, `_MONTH_CARD` and the
    panel's controls: `enabled: !kReleaseMode && …`;
  - the capture tools: `tool/screenshots/capture_app.dart` is its own
    `flutter drive --target`, debug only; nothing in `lib/` imports
    `tool/` (`test/tool_import_guard_test.dart`); `flutter_driver` is a
    dev dependency;
  - also raw error text on the Daily Test, the local data and onboarding
    resets, the standalone previews. `test/debug_tools_release_test.dart`
    covers the release behaviour.
- **[Checked] Release config.** `config/prod.json` has
  `PROXY_BASE_URL`, `APP_TOKEN` and `REVENUECAT_API_KEY` set (the
  RevenueCat key is the `appl_` production key); values not printed.
  `ITSAppUsesNonExemptEncryption = false`. Flutter 3.44.6, Xcode 27.0.
- **[Release] Steps for the owner** (as builds 2 and 3): `flutter pub
  get`, `flutter analyze`, `flutter test`, `./scripts/preflight.sh`, then
  `flutter build ipa --release --dart-define-from-file=config/prod.json`
  (no other define; default App Store export; automatic signing, team
  `37U9L67C2J`). Read back `CFBundleShortVersionString` 1.2.0 and
  `CFBundleVersion` 5 from
  `build/ios/archive/Runner.xcarchive/Products/Applications/Runner.app/Info.plist`,
  then upload `build/ios/ipa/grammar_lens.ipa` with Transporter.
- **[Open]** The TestFlight build and upload (owner). On the TestFlight
  build: the paywall with an account that already used a trial. Deferred
  to after the release (owner): the paywall on a non-USD storefront.
- **[Tests]** `flutter analyze` clean; full suite **1,881 passed, 0
  failed**.

## 2026-10-07 (1.2.0 visual assets — the iPhone set moves to 6.9": iPhone 17 Pro Max, Dynamic Island)

- **[Product — owner] Decision, after the set was closed.** The iPhone
  store set moves from the 6.5" slot (iPhone 14 Plus, notch drawn) to
  the 6.9" slot (iPhone 17 Pro Max, 1320 × 2868, Dynamic Island drawn).
  *Why:* the notched 14 Plus frame looks dated in the store; 6.9" is
  Apple's main iPhone slot and App Store Connect uses it for 6.5" too, so
  one set covers both; 1.0.0 is still in review, so there is time before
  the 1.2.0 submission. Images only: TestFlight build 5 is not affected.
  Roadmap: "Final export" reopened and closed again.
- **[Checked] Simulator.** iPhone 17 Pro Max on iOS 26.5 (the runtime
  `capture.sh` uses); `simctl io … screenshot` gives exactly 1320 × 2868
  (with an alpha channel, removed by `frame.py`, as before).
- **[Tooling]** `capture.sh`: the default iPhone simulator is the iPhone
  17 Pro Max. `frame.py`: the 14 Plus notch is replaced by
  `draw_island`, a pill 126.4 × 37.7 pt, its top 10.6 pt below the
  screen's edge, centred: measured on 1.1.0's committed 6.9" frame
  (`docs/design/release-1.1.0/screenshots/iphone/02-home.png`; 1.1.0's
  drawing code is no longer in the tree). `assets.py`: 600 × 1298 images
  are scaled to 600 wide and cut evenly at the top and bottom (1320 ×
  2868 is 1304 tall at that width), instead of being squeezed.
- **[Kept] Subscription review images.** The 14 Plus raw captures were
  moved aside to `build/screenshots/1.2.0/raw/iphone-6.5/` before the
  run; `frame.py` reads the paywall captures from there, so `annual.png`
  and `monthly.png` stay the 1284 × 2778 images compared with the sandbox
  paywall. Checked by hash: both, and the five iPad frames, byte-identical
  to the committed ones.
- **[Capture]** `capture.sh iphone`, all four runs (free, premium,
  welcome, practice), no errors; 18 raw captures, all 1320 × 2868.
- **[Checked] The owner's crops on the new screen height** (956 pt
  against 926 pt):
  - 02 Home: from the top, the Halfway Hut label showing. The driver
    measured the bottom edge at 956.0 pt cutting no line, so **no scroll**
    (the 14 Plus needed 14.7 pt). "Topic practice" and "Premium" are whole
    at the bottom, as before; under them about 4 px of the next card's
    top edge show, inside the frame's rounded corner. No half title.
  - 07 Profile: "Medal collection" at the top. **The bottom cut moved:**
    on the 14 Plus a section title showed half beside the nav bar and the
    Data row was cut; now the Data row is whole below the nav bar and only
    a few pixels of that title are left at its left edge.
  - 03 question: "to eat" typed, keyboard up. Unchanged.
  - Case study: `day0-4-paywall` now shows "Choose your plan" whole above
    the footer (it was cut through on the 14 Plus).
- **[Checked] Island and status bar, at 100%, on all eight frames:** the
  time ends 58.3 pt left of the island, the signal icon starts 28.8 pt
  right of it; nothing overlaps.
- **[Output]** `frame.py` then `assets.py`: `store/iphone/` (8, 1320 ×
  2868), `readme/` (hero and four frames), `case-study/` (12 webp and
  `og-candidate.png`), `overview.jpg`. Every image opened and checked:
  the stated size, RGB (no alpha), the made-up learner Sam only, status
  bar 9:41; the 1.0.0 side of `compare-home` keeps the owner's name
  blurred. `screenshots/1.2.0/README.md`: slot table now "iPhone 6.9"
  Display (1320 × 2868)", no separate 6.5" set.

## 2026-10-08 (Shared Daily Test timing: rationale recorded after the fact)

Docs only. **Recorded after the fact:** on 2026-09-22 the shared Daily
Test's timing was set as "after 4 weeks of proxy token-log data" (roadmap,
"Post-launch tasks", "Shared Daily Test"; `prd-v2.md` §13.12, update note).
On 2026-09-26 the work was moved into 1.1.0 without that data (entry
"1.1.0 shared Daily Test — owner decisions"), and no reason for skipping the
wait was written down (`docs/medium/01-cost-architecture-source.md` §7,
"Not found").

- **[Product — owner, stated 2026-10-04]** Two reasons:
  1. 1.0.0 was in review, and the next version was the gamification layer
     built on the Daily Test (Monthly Climb). Connecting it first to the old
     infrastructure and then to the new one would have meant doing the same
     work two or three times.
  2. The cost of generating one set per device could not be carried, and
     that limited the product's lifetime before it was even released. The
     data would have shown how large the cost was, not how it was
     structured.
- The token-log wait was not replaced by other data: no reading of live
  traffic is recorded (source file §7). This entry records the reasoning;
  it does not add evidence.
- **[Docs]** `docs/medium/01-cost-architecture-source.md` §7 keeps the
  timing item under "Not found" (the source was cut off at 2026-10-04's
  entries) and points to this entry.

## 2026-10-08 (Medium article 1 published)

Docs only.

- **[Writing]** First article of the Medium series, in Turkish: "Sıfır
  maliyetli dediğim ilk gün, maliyetin başladığı yerdi"
  (https://ahmet-tayfur.medium.com/s%C4%B1f%C4%B1r-maliyetli-dedi%C4%9Fim-ilk-g%C3%BCn-maliyetin-ba%C5%9Flad%C4%B1%C4%9F%C4%B1-yerdi-42f94d7fa634).
  Source: `docs/medium/01-cost-architecture-source.md`.
- **[Note] Where the article goes beyond the source file.** Three places
  are the owner's narrative or interpretation, not sourced facts:
  - the observation about AI apps on the market;
  - the "middle way" ("orta yol") framing;
  - the comparison of 2 × $1.72–1.86 with $3.54: a derived calculation.
    The source has the two figures separately (a free user who uses the
    Daily Test and the practice session daily, ≈ $1.72–1.86 a month on
    1.0.0, part estimate; net revenue of the annual plan, $3.54 a month;
    `prd-v2.md` §13.7); the comparison itself is not in the record.
- **[Docs]** README ("Case study and writing") links the article;
  roadmap's Medium item updated: article 1 published, next is article 2
  (App Review guideline 5.1.2(i)).

## 2026-10-09 (Firebase custom definitions confirmed; paywall trial check)

Docs only.

- **[Product — owner]** Firebase custom definitions checked in the console
  (Ahmet, 2026-10-09): the 1.1.0 dimensions `set_date`, `theme_id`,
  `variant`, `medal_tier`, `near_miss_shown`, `trigger`, `save_point` and
  `step` were registered on 2026-10-04 (event scope); the metric `open_ms`
  is registered; `learning_goal` (user scope) on 2026-10-06. The docs had
  them as not registered (the 2026-10-04 registration was never recorded).
  Roadmap and `analytics-plan.md` §9 corrected; nothing is left to register
  for 1.2.0. Not changed: DebugView passes and the developer-traffic filter
  stay open.
- **[Product — owner]** Paywall with a sandbox account that already used
  its trial, on TestFlight 1.2.0 (5) (Ahmet, 2026-10-09): no trial is
  promised, the price is shown directly, as expected. The trial-eligibility
  fix is now checked on a device, not only by automated tests.

## 2026-10-12 (Question screen — Batch 0 approved; B1: the topic tag; awaiting the device check)

On branch `question-screen` (from `1.2.0`); not in 1.2.0. Plan, Batch 0
measurements and the owner's decisions Q1–Q5: `docs/question-screen-plan.md`.

- **[Product — owner] Decisions on the Batch 0 report** (all in the plan):
  Q1 the tag is a chip after the type label, no "·"; Q2 the hint card's
  reveal closes the keyboard and reopens it, the layout held still (method
  to be approved before B2); Q3 Next on a multi-blank item only when every
  box is typed or "—"; Q4 the proxy's "at most 4 blanks" line built in B3,
  not deployed until the app release that ships multi-blank boxes; Q5 the
  hint handle in the "Your answer" row. Also: a sentence-initial no-article
  blank capitalises the next word; Skip keeping typed text recorded as an
  open roadmap item, not fixed here.
- **[Engineering] B1, the topic tag.**
  - `lib/data/topics.dart`: `topicByName(String)`, the `Topic` for a stored
    `TopicId.name`, or null.
  - `lib/widgets/question_view.dart`: `QuestionView.topic` (optional). The
    card's top row is a `Wrap` of the type label and the tag, with the badge
    top right; each piece sits centred in a line as tall as the badge, so a
    one-line row looks as before. The tag (`_TopicTag`): labelSmall 700,
    `onSurfaceVariant` on `surfaceContainerHighest`, a 1 px
    `outlineVariant` edge, radius 7; semantics "Topic: <title>". A title
    that does not fit goes to the second line whole; the type label is
    never cut.
  - `practice_screen.dart` passes the screen's topic;
    `daily_test_screen.dart` passes `topicByName(question.topicId)` (an
    unknown id shows no tag).
  - Unchanged: answers, grading, scoring, analytics, storage, layout rules.
- **[Measured]** Room for the tag on the first line and where each title
  wraps: the plan's §2 table (real font, Large). Tag contrast 8.23:1
  (light) and 7.75:1 (dark).
- **[Accepted cost — owner]** A wrapped tag adds about 25 pt to the card.
  Found by Batch 10's test "a short question … whole with the keyboard
  open (390 × 844, 336 pt keyboard)": with the error-correction question
  under "Gerund vs. Infinitive" (wraps at 390 Medium: 95 pt of room for a
  126.8 pt chip), 10.5 pt of the question now scrolls in its card, with the
  fade and "Read full question". The owner accepted it; the test now
  asserts "whole" with a tag that fits on line 1 (Articles) and a new test
  records the wrapped case (10.5 pt, the fade, "Read full question").
- **[Tests]** `flutter analyze` clean; **1,917 passed, 0 failed.**
  - New: `test/question_topic_tag_test.dart` (35 cases, real font):
    `topicByName` (every topic, unknown, empty); the tag after the label and
    before the badge on one centre line; semantics; no topic → no tag and
    the row as before; colours in light and dark, none of them the
    correct/incorrect ones; "Gerund vs. Infinitive" after "Find and correct
    the error" at 320 Large on line 2, whole, the badge top right; the same
    title after "Fill in the blank" at 390 Large on line 1; 320 / 375 / 390
    / 430 × Small / Medium / Large × light / dark × every type × every
    topic: no exception, the type label whole on one line, nothing under
    the badge; Practice shows its topic; the Daily Test shows each
    question's own topic and none for an unknown id.
  - Changed: `question_v2_test.dart`, as above (the reason is the accepted
    cost).
- **[Not checked]** On the owner's iPhone: the tag's look in both themes,
  the wrap at the larger text sizes, VoiceOver's "Topic: …".

## 2026-10-12 (Question screen — B1 device check passed)

Docs only.

- **[Product — owner]** B1, the topic tag, checked on the owner's iPhone
  (2026-10-12): the tags look good on both screens (Daily Test and
  Practice). Approved; B2 may start. Not named in the check, so still not
  recorded as checked on a device: the wrap at the larger text sizes and
  VoiceOver's "Topic: …".

## 2026-10-12 (Question screen — B2: the Daily Test's topic hint card; awaiting the device check)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §3 (item
2), updated in this batch.

- **[Product — owner] Q2 revised.** Holding the layout still while the
  keyboard closes was possible, but it would have freed space only below
  the "Your answer" row, under the finger, not above it where the card
  opens. So the keyboard stays up during the reveal (no closing, reopening
  or freezing), and the cards were shortened by the owner to fit above the
  row. On the smallest phones a card may cover more (below).
- **[Measured] Correction to the Batch 0 estimate.** The room above the row
  is the header plus the question card, so it follows the question's
  length, not the phone. Under the shortest possible question (one line, no
  scene), keyboard up: ~154 pt at Medium and ~157 pt at Large on 375, 390
  and 430 pt phones alike; ~95 pt at 320 × 568. Under a fallback pool
  question (scene, instruction, hint) at 375 × 667: ~195 pt.
- **[Product — owner] The fit, three decisions.**
  1. The guard measures under the shortest question, keyboard up, at
     375 × 667, Medium and Large. With the owner's first short texts Modal
     Verbs was 9 pt over at Medium, and Modal Verbs and Modal Past Forms
     13 pt over at Large; the owner replaced two bullets ("mustn't ≠ don't
     have to"; "must / can't have: sure it did / didn't"). After: every card
     142 pt at Medium (12 pt to spare) and 148 pt at Large (9 pt), on 375,
     390 and 430 pt phones.
  2. 320 pt phones: even over the row the cards were 34–92 pt too tall
     (Tense Selection at Large: 236 pt for 144 pt), so a card may reach down
     over the answer field and the Skip/Next bar, never under the keyboard,
     and is always whole on screen.
  3. The safety net stays general: on any phone, a card that does not fit
     above the row reaches down over it. After item 1 it does not trigger
     on 375 pt and wider phones at Medium or Large.
- **[Engineering] What changed.**
  - `lib/data/topic_hints.dart` (new): `kTopicHints`, the owner's texts
    verbatim, one list per `TopicId`; the card's title is the topic's.
  - `lib/widgets/topic_hint_card.dart` (new):
    - `TopicHintCard`: the title (labelMedium 800) and the points
      (bodySmall, "•"), `onWarm` on `warm` (7.96:1 light, 7.82:1 dark),
      radius 17, the card shadow.
    - `TopicHintHandle`: a 44 × 44 handle (a `warm` pill with a tips
      icon). A horizontal drag reveals the card in proportion to the
      distance, either way (full at 60 % of the row's width): a cover slides
      off it. Release: a critically damped spring back to 0 (instant under
      Reduce Motion), then the card is put away. A long-press shows it whole
      while held. The handle takes taps, so a tap on it does not reach the
      screen's tap-to-close-the-keyboard. Semantics: the title and every
      point, hint "Touch and hold to show".
    - The card is drawn through an `OverlayPortal`, at the row's width,
      placed by `_CardPlacement`: above the row; else over the row; else
      from below the status bar down as far as it needs, above the keyboard.
      It ignores pointers; the handle is drawn again on top of it. The
      status bar and keyboard are read from the overlay's `MediaQuery` (the
      Scaffold removes them from its body's).
  - `lib/widgets/question_view.dart`: `showTopicHint`; the handle sits in
    the "Your answer" row, before "Review answer" / "Read full question".
  - `lib/screens/daily_test_screen.dart`: `showTopicHint: true`. Practice
    has no handle.
  - Unchanged: the question's own `hint` line, answers, focus, the
    keyboard, grading, Monthly Climb, analytics (no event), storage.
- **[Tests]** `flutter analyze` clean; **1,932 passed, 0 failed.**
  - New: `test/topic_hint_card_test.dart` (15 cases, real font): every
    topic has a card; the texts verbatim; **the guard** (every card above
    the row and below the status bar under the shortest question, keyboard
    up, 375 × 667, Medium and Large); no handle on Practice; the Daily
    Test's 44 × 44 handle and no card at rest; VoiceOver reads the whole
    card; a drag reveals 25 % / 50 % in proportion, the distance counts
    either way, 100 % with no cover, the card above the row and the row
    unmoved; release springs closed (still there a frame later, gone when
    settled); Reduce Motion closes at once; a long-press shows it whole
    while held (after 2 s) and closes on release; a vertical drag scrolls
    the question and shows no card, also when it starts on the handle; the
    keyboard stays up through a tap, a drag and a long-press, the answer and
    its cursor kept, still question 1, no analytics event, and the answers
    handed over at the end unchanged; the safety net at 320 × 568 Small
    (over the row, the handle on top); at 320 × 568 Large, keyboard up,
    every card whole on screen with the handle on top.
- **[Not checked]** On the owner's iPhone: the drag's feel and the travel
  (60 % of the row), the spring, the long-press, the card and handle in
  both themes, the keyboard staying up, VoiceOver.

## 2026-10-12 (Question screen — B2 reworked: the hint slider; awaiting the device check)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §3,
rewritten in this batch.

- **[Product — owner] Device check of B2's first build: failed on design,
  not on code.** The lightbulb handle in the "Your answer" row did not read
  as something to drag, and the card covering the question card was worse.
  New design (owner, final): a full-width "slide to unlock" slider between
  the question card and "Your answer", part of the page; the card opens
  inline below it in proportion to the knob, pushing "Your answer" down,
  never covering or moving the question; release springs back; long-press
  shows it while held; the slider and card are hidden while the keyboard
  is up. Kept: the card texts, Daily Test only, no effect on score or
  state.
- **[Product — owner] 320 pt phones: no slider below 375 pt** (option c),
  recorded in the plan as a known limit (first-gen iPhone SE, SE 2/3 with
  Display Zoom). Measured at 320 × 568, keyboard down: under a
  fallback-pool question the room for the open card was ~100 pt, every
  card 42–133 pt too tall; under the shortest question, Tense Selection
  18 pt too tall at Large.
- **[Product — owner] Spacing (option a).** The fit check first failed one
  case: 375 × 667, Large, a fallback-pool question, every card 11 pt under
  the Skip/Next bar. The owner chose to tighten the spacing: the card's top
  and bottom padding 12 → 8 pt, the gap between track and card 8 → 4 pt.
  After: every case passes; the tightest is that same case, with 1 pt to
  spare (all margins in the plan §3 table).
  *(Corrected 2026-10-12, entry "the slider at 56 pt; the fit check
  corrected": the check measured against the bar, but the card was cut
  12 pt higher; in that case about 3 pt of the last line of text was cut.)*
- **[Engineering] What changed.**
  - `lib/widgets/topic_hint_card.dart`: removed `TopicHintHandle`, the
    `OverlayPortal`, `_CardPlacement` and the cover. New `TopicHintSlider`:
    the 48 pt track (`warm`, radius 24), the trail (`primary` at 32 %),
    "Slide for a hint" (labelLarge 800, `onWarm`, fading out by half way),
    the knob (a 48 × 48 target, a 40 pt `primary` circle,
    `keyboard_double_arrow_right_rounded` in `onPrimary`). The knob's
    horizontal drag sets the reveal (0–1, the knob's travel = track width −
    48); the card opens below with `Align(heightFactor)` in a `ClipRect`; a
    critically damped spring back to 0 on release (instant under Reduce
    Motion); a long-press springs to 1 while held. Taps on the knob are
    taken. Semantics: "Slide for a hint", the title and every point.
    `TopicHintCard`: padding 14 / 8 (was 14 / 12).
  - `lib/widgets/question_view.dart`: the handle is out of the "Your
    answer" row; a `hint` slot between the question and the row. The
    question's cap keeps only the closed slider (56 pt) free, so an opening
    card never moves the question; "Your answer" and the answer follow the
    slot's current height, past the bottom if they must, cut there by a
    bottom-only clip (the question card's shadow is not clipped). A new
    question's slider starts closed.
  - `lib/screens/daily_test_screen.dart`: `showTopicHint` is true only with
    no keyboard inset and a screen at least 375 pt wide, read above the
    Scaffold.
- **[Tests]** `flutter analyze` clean; **1,946 passed, 0 failed.**
  - `test/topic_hint_card_test.dart` rewritten (29 cases, real font): the
    texts verbatim and complete; no slider on Practice; the track 48 pt,
    full width, between the question card and "Your answer", the knob at
    its left end, the label and chevrons, `warm` / `primary`, not the
    semantic colours, no card at rest (light and dark); VoiceOver reads the
    whole card; left out with the keyboard up and back closed when it goes
    down; left out at 320, 360 and 374 pt, there at 375; the drag: knob at
    25 % → card 25 % open, label fading, at 50 % the label gone, the
    question card unmoved and "Your answer" pushed down by the open height,
    full at the end and no further, closed going back past the start;
    release springs back (moving a frame later, under 2 % after 300 ms,
    closed when settled); Reduce Motion; long-press whole while held (2 s)
    and closed on release; a vertical drag scrolls a long question and
    opens nothing, also from the knob; the answer, the question index, no
    analytics event and the answers handed over unchanged; **the fit check**
    (375 × 667, 390 × 844, 430 × 932 × Medium, Large × shortest, pool
    question: every open card whole above the Skip/Next bar, below the
    unmoved question card).
  - Removed with the old design: the keyboard-up fit guard, the safety-net
    and 320 pt placement tests, the handle tests.
- **[Not checked]** On the owner's iPhone: whether the slider reads as
  draggable, the knob's feel and the spring, the trail and label, the card
  opening inline, the slider leaving and coming back with the keyboard,
  both themes, VoiceOver.

## 2026-10-12 (Question screen — B2 device check passed; the slider tucks away with the keyboard; awaiting the device check)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §3.

- **[Product — owner] B2 (the reworked hint slider) passed the device
  check** on the owner's iPhone (2026-10-12): "I like the slider". One
  polish item before B3: the slider vanished at once when the keyboard came
  up.
- **[Product — owner] The polish.** With the keyboard opening, the slider
  slides up and tucks under the question card (drawn behind it) while its
  slot collapses and "Your answer" moves up with it; closing, the reverse,
  and it comes back closed. In step with the keyboard; Reduce Motion: at
  once. The question card never moves. A knob held when the keyboard opens
  closes the card first, with no stuck state.
- **[Engineering]**
  - The driver is the answer's focus, not the keyboard's inset: focus
    changes the moment the keyboard starts to open or close, while the
    inset's final height is unknown during opening and reaches 0 only at
    the end of closing. `QuestionView` runs a 250 ms `AnimationController`
    (`forward` out, `reverse` in; `easeOutCubic`, and its flip on the way
    in, so both directions start fast like the keyboard). Reduce Motion
    sets it at once.
  - The slot is `closedHeight × out` tall; the question's cap reserves the
    same, so "Your answer" follows smoothly. `_TuckUnder` sits the slider
    at the slot's bottom (`Align`, `heightFactor: out`), so the rest of it
    reaches up behind the question card, which is painted after it (the
    hint slot is now first in the layout's children). It ignores touches
    until all the way out, and keeps the same tree at every step so the
    slider keeps its state. At 0 the slot and the slider are gone; it is
    made again, closed.
  - `TopicHintSlider.collapsed` (true while the answer has focus): an open
    card closes at once, a held knob is let go, gestures are ignored.
  - `DailyTestScreen` no longer reads the keyboard inset; it offers the
    slider by screen width only (375 pt and up).
- **[Tests]** `flutter analyze` clean; **1,951 passed, 0 failed.** New in
  `test/topic_hint_card_test.dart` (5): opening (the track moves up frame
  by frame, behind the card's bottom edge, "Your answer" up with it, gone
  within 250 ms, the question card's rect unchanged throughout); closing
  (moving down frame by frame, untouchable on the way, back in place and
  closed); the slider painted before the question card; Reduce Motion (gone
  and back at once); a knob held when the keyboard opens (the card closed
  at once, a further drag opens nothing, back closed, no exception).
- **[Found, not changed]** Measured while testing: when the answer takes
  focus, the "Your answer" row grows from 44 to 48 pt (the "Review answer"
  button's 48 pt tap target), so the answer field moves down 4 pt. It is
  older than this work (Question V2, Batch 10, whose comment says the row
  keeps 44 pt) and happens without the slider too (measured at 374 pt).
- **[Not checked]** On the owner's iPhone: whether the slide matches the
  real keyboard's timing, the tuck under the card in both themes, Reduce
  Motion.

## 2026-10-12 (Question screen — B2 keyboard animation passed; the slider at 56 pt; the fit check corrected)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §3.

- **[Product — owner]** The B2 keyboard animation (the slider tucking
  under the question card) passed the device check on the owner's iPhone
  (2026-10-12).
- **[Product — owner] A thicker slider:** the track 48 → 56 pt, the knob
  scaled with it (48 pt, the same 4 pt inside the track; the chevrons
  22 → 26 pt). Nothing else changed.
- **[Correction] The earlier fit result was wrong.** The B2 rework's fit
  check (entry "B2 reworked") compared the open card's edge with the top of
  the Skip/Next bar, but the card was cut 12 pt higher, at the question
  area's padded bottom (`QuestionView`'s 12 pt bottom padding is outside
  its clip). So the case reported as "1 pt to spare" (375 × 667, Large, a
  fallback-pool question) actually cut about 3 pt off the last line of text
  in the 48 pt version the owner checked on the device; with the 56 pt
  track it would have cut 11 pt. Measured: the clip at y 588, the bar's top
  at 600, the last line's bottom at 599 (56 pt track).
- **[Product — owner] The fit rule is now "the hint text is never cut
  off"**, not "the card's edge is visible": the card's bottom padding and
  edge may go behind the bar.
- **[Engineering]** `QuestionView`: the open card's clip now ends at the
  top of the Skip/Next bar (`_BottomEdgeClipper(extra: bottomPadding)`, the
  12 pt bottom padding is free room for an open card); nothing changes at
  rest. `TopicHintSlider`: `trackHeight` 56, `knobInset` 4, chevrons 26 pt.
- **[Tests]** The fit check now asserts that each card's last line of text
  ends above both the Skip/Next bar and the question area's real clip edge
  (read from the `RenderClipRect`). All 12 cases pass; the tight one
  (375 × 667, Large, pool question) has 1 pt clear under the text and the
  card's edge 7 pt behind the bar (all margins in the plan §3 table).
  `flutter analyze` clean; **1,951 passed, 0 failed.**
- **[Not checked]** On the owner's iPhone: the 56 pt slider; the tight case
  (a 375 pt phone at Large text), if available.

## 2026-10-12 (Question screen — B3: multi-blank answer boxes, the proxy rule (not deployed), the "Your answer" row fix; awaiting the device check)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §1, §4–§7.

- **[Product — owner]** The B2 slider at 56 pt and the corrected fit
  check committed first (entry above). B3 approved with one change from
  the re-read: the answer counts as being edited while *any* box has focus
  (B2 made "being edited" drive "Review answer" and the slider's tuck, and
  it read only box 0); moving between boxes must keep "Review answer"
  steady. Also folded in, as its own commit: the "Your answer" row growing
  44 → 48 pt on focus (found in B2).
- **[Engineering] The "Your answer" row (own commit).** "Review answer" /
  "Read full question" now uses `MaterialTapTargetSize.shrinkWrap`: its own
  44 pt minimum is the target, so the row stays 44 pt and the answer field
  no longer drops 4 pt when the answer takes focus. Side effect, measured:
  the B1 wrapped-tag case (390 × 844, Medium, keyboard up) now has 6.5 pt
  of the question in its card's scroll, not 10.5 (`question_v2_test`
  updated).
- **[Engineering] B3, in three commits.**
  - `lib/utils/blanks.dart`: `blankPattern` and `blankCount`, the one rule
    (`FallbackPool.blankCount` delegates to it; the Daily Test gate is
    unchanged).
  - `lib/utils/blank_assembly.dart`: `BlankAnswer` (typed text or "no
    article"; an empty box is never "no article"), `blankSourceText` (the
    context, the instruction, or both joined, whichever holds the blanks),
    `assembleBlanks`: each box trimmed; a no-article blank removed with the
    space after it (or before it), no double space; a removed blank that
    started a sentence (start of text, after a line break, `.` `?` `!`, or
    an opening quote; not after an apostrophe) capitalises the next word;
    typed case kept; an empty box keeps its `____`; every box empty → `''`
    (a skipped item).
  - `lib/widgets/blank_colors.dart`: the four colours (orange, blue, teal,
    violet; light and dark), contrast in the doc comment.
  - `lib/widgets/question_view.dart`:
    - `AnswerDrafts.items(items)`: per item one controller and one
      no-article flag per box (`boxCountFor`: 2–4 blanks of a
      `fill_in_blank` → that many, else 1); four shared focus nodes and
      answer scroll controllers (node 0 is the old `focusNode`);
      `answerFor` (text, or the assembled sentence), `isComplete` (Q3),
      `hasFocus`, `focusedBox`, `unfocus`; `leave(id, nextId:)` moves
      focus to box 0 when the focused box does not exist on the next
      question; `restore` puts the focused field back on the keyboard in
      the same frame (a new field does not open the keyboard for an
      already-focused node, so Next/Back between questions with different
      box counts dropped it; Flutter hides a departing field's keyboard only
      after the frame unless another one takes it).
    - `QuestionView` listens to all four nodes; "being edited" is any box.
    - The sentence: each blank's underscores drawn transparent with a 3×
      underline in its colour (same width, so lines wrap as before),
      tinted while its box has focus; semantics "blank n of N".
    - `_BlankBoxes`: the boxes below "Your answer", 8 pt apart, in their
      own scroll view; the answer area's minimum is one box and a 14 pt
      peek of the next (one box in the compact case). Each box: 1.5 pt edge
      in its colour, 3 pt while focused; one line that wraps; 100
      characters, no counter; Return → next box, "done" on the last closes
      the keyboard; autocorrect, suggestions, smart punctuation and
      capitals off; semantics "Blank n of N". `articles` only: a 44 × 44
      "—" button (semantics "No article", toggled) that clears the text and
      sets "— no article" on a tinted fill; typing or a second tap clears
      it.
  - `practice_screen.dart`, `daily_test_screen.dart`: `AnswerDrafts.items`,
    Next from `isComplete`, `leave(…, nextId:)`, `unfocus()`. The answers
    map still gets what `onChanged` sends (the sentence for a multi-blank
    item), so scoring and the saved error entry carry the completed
    sentence. Daily Test: always one blank, so one box, as before.
- **[Engineering] The proxy rule (own commit, not deployed).**
  `GENERATION_SYSTEM_PROMPT` (practice generation only) gains "A
  fill_in_blank item has at most 4 blanks." before "Return only the
  structured output". The Daily Test prompts, the shared gate and the
  scoring prompt are unchanged. **Not deployed** (Q4): it goes out only
  with the app release that ships the boxes.
- **[Tests]** `flutter analyze` clean; **1,991 passed, 0 failed.** Proxy:
  typecheck clean, **393 passed**.
  - `test/question_answer_row_test.dart` (3): the row 44 pt and the field
    in place when "Review answer" appears, Small / Medium / Large; the
    control still at least 44 × 44.
  - `test/blanks_test.dart` (3): the rule; context then instruction;
    `FallbackPool.blankCount` the same.
  - `test/blank_assembly_test.dart` (14): the plan's three worked
    examples; 2–4 blanks; trimming; no-article in the middle, at the end
    and before punctuation, at a sentence start (plain, `?`, `"…`, `“…`,
    after a line break) with the capital, and not after an apostrophe;
    typed case kept; all empty → `''`; partial keeps `____`; `isFilled`;
    `blankSourceText`.
  - `test/multi_blank_test.dart` (20, real font): box counts (1, 2, 3, 4,
    5 → 1, error correction → 1); one blank keeps the single field and no
    colours; boxes below the sentence in order with matching underline and
    edge colours, 1.5 / 3 pt, the 100 cap (light and dark); the palette's
    3:1 on card and page, no semantic colour; VoiceOver labels; the focused
    blank tinted; 4 boxes at 375 × 667 Large with the keyboard: no
    overflow, the last box scrolled into view; "—" only on articles, 44 ×
    44, clears text, typing clears it, an empty box is not "no article",
    toggles; Next only when every box is typed or "—" (spaces do not
    count), Skip always; the completed sentence in the scoring call and in
    the saved error entry; a skipped multi-blank item sends `''`; boxes and
    "no article" kept across Next and Back; the keyboard kept from box 3 to
    a one-box question and from box 2 to box 2 across Next and Back (both
    fail without the `restore` fix, checked); Return through the boxes and
    "done" on the last; "Review answer" in place every frame (20 frames
    each) through two Returns and two taps between boxes, and closing the
    keyboard from box 4.
  - `proxy/test/practice_prompt.test.ts` (2): the practice prompt has the
    rule; the Daily Test and scoring prompts do not.
- **[Not checked]** On the owner's iPhone: the boxes and colours in both
  themes, the underlines, the "—" button, Return through the boxes with the
  real keyboard, the keyboard staying up across Next and Back, the row no
  longer jumping on focus. A live multi-blank practice item needs the proxy
  rule deployed or an item the current prompt happens to make with 2–4
  blanks; neither is done.

## 2026-10-12 (Question screen — debug multi-blank practice sets for the B3 device check)

On branch `question-screen`. Debug and profile builds only.

- **[Product — owner]** A debug-only way to see the multi-blank boxes on a
  device: until the proxy rule is deployed, a live practice set rarely has
  more than one blank. Same gating as the Debug panel; 2, 3 and 4 blanks;
  an articles question with sentence-initial and mid-sentence no-article
  blanks; a non-articles multi-blank question (no "—").
- **[Decision — scoring is real, through the proxy]** Why: the one open
  question B3 leaves is how the live scorer treats a completed sentence as a
  `fill_in_blank` answer (plan §5: its `correctedAnswer` may come back as
  the words only); a stub would not show it. The cost: one scoring call per
  finished debug session (one unit of the device's proxy quota, a fraction
  of a cent), the AI consent check as in a real session, and the results
  screen saving that session's mistakes and practice count in the local
  profile like any session (the Debug panel's "Reset local data" clears
  them). No session is counted at launch (the debug set is not generated,
  so `recordSessionStarted` and the free practice count are not touched).
  Analytics are off outside release builds by default (P11).
- **[Engineering]**
  - `lib/utils/debug_practice_sets.dart` (new): `DebugPracticeSets`.
    `articles` (topic `articles`): 2 blanks (one starting the sentence:
    "____ honesty matters to her, so she gave me ____ honest answer."), 3
    ("We had ____ lunch at ____ small café near ____ station."), 4 ("____
    sun was setting when ____ old man sat down on ____ bench and opened
    ____ newspaper."). `gerundVsInfinitive`: 2 and 3 blanks with the verb in
    brackets. Ids start with `debug_`.
  - `lib/screens/debug_panel_screen.dart`: optional storage, analytics and
    subscription services; with them, a "Multi-blank practice" section with
    two buttons that run `ensureAiConsent` and push `PracticeScreen` with
    the set, its topic and a `ClaudeService()`.
  - `lib/screens/settings_screen.dart`: the Debug row hands the panel its
    services. The row itself is unchanged: `!kReleaseMode &&
    DebugTools.enabledForTesting`, so a release build has neither the
    panel nor the sets (only reachable from it).
- **[Tests]** `flutter analyze` clean; **1,999 passed, 0 failed.** New:
  `test/debug_practice_sets_test.dart` (8): the articles set has 2, 3 and 4
  boxes, a sentence-initial and a mid-sentence blank; the gerund set is
  multi-blank and not articles; ids unique and `debug_`; no section
  without services; each button opens Practice with boxes, "—" only on
  articles; with no consent yet the consent screen comes first.
  `settings_screen_test`: the panel opened from Settings has the services.
  `debug_panel_test` ("the reset brings the app back to Welcome"): scrolls
  the reset button wholly into view before tapping (the new section moved
  it down; the other reset test already did this).
- **[Not checked]** On the owner's iPhone: everything in B3's list, now
  reachable through these sets; what the live scorer returns for a
  completed sentence.

## 2026-10-12 (Question screen — B3 device check passed)

Docs only.

- **[Product — owner]** B3, the multi-blank answer boxes, passed the
  device check on the owner's iPhone (2026-10-12), through the Debug
  panel's multi-blank practice sets. The proxy rule ("A fill_in_blank item
  has at most 4 blanks.") stays **not deployed** until the app release
  that ships the boxes.

## 2026-10-12 (Question screen — the hint slider on Practice too; awaiting the device check)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §3.

- **[Product — owner]** New scope: the topic hint slider on Practice as
  well, with the same slider and cards (the Practice set's topic), the same
  behaviour (tucked under the question card while any answer box has
  focus, none below 375 pt, no effect on scoring or state).
- **[Measured before building]** On Practice, with the slider switched on
  temporarily (then restored), the fit rule ("the hint text is never cut
  off") held everywhere but one case: 375 × 667, Large, a realistic
  one-box question, the last line cut by 1 pt; the same case on the Daily
  Test had 1 pt to spare. Cause, measured: Practice's header is 62 pt, not
  60 (its "Practice" subtitle). **Owner decision (a):** the gap above the
  slider 8 → 6 pt on both screens.
- **[Engineering]**
  - `TopicHintSlider.gap` 6 (was 8).
  - `PracticeScreen` passes `showTopicHint` for screens 375 pt and wider,
    as `DailyTestScreen` does. The rest was already shared in
    `QuestionView`, including "any box has focus" for the tuck.
  - **A bug found by an existing test (`question_v2_test`, "a short
    question and its instruction are whole with the keyboard open"),
    fixed in the code, test unchanged:** the question card's fade ("more
    below") stayed on after the slider tucked away, though nothing was
    hidden any more. The tuck animation rebuilds only the layout, not the
    state that schedules the "does the question still overflow?" check, and
    the card listened only to scrolls. It now also listens to
    `ScrollMetricsNotification`, so a change in what the card can show
    reads the fade again. This was on the Daily Test too since the tuck
    animation (no test looked at the fade there).
- **[Tests]** `flutter analyze` clean; **2,025 passed, 0 failed.**
  - No Practice layout test changed because the slider is now visible: all
    passed as they were once the fade bug was fixed.
  - Replaced in `test/topic_hint_card_test.dart`, because the scope
    changed: "not on Practice" → "on Practice too, with the set's topic,
    between the question card and 'Your answer'" (its card shows the
    Practice topic's title).
  - New there: on Practice the slider tucks away while a box of a 4-blank
    question has focus and comes back closed; none on a 374 pt Practice
    screen; the Practice fit check (24 cases: 375 × 667, 390 × 844,
    430 × 932 × Medium, Large × shortest and realistic, 1 and 4 boxes):
    the open card's last line whole above the Skip/Next bar and the clip,
    the question card unmoved.
  - The final fit table for both screens is in the plan §3; tightest: 3 pt
    (Daily Test) and 1 pt (Practice, one box), 375 × 667, Large, a
    realistic question.
- **[Not checked]** On the owner's iPhone: the slider on Practice (single
  answer, multi-blank boxes, error correction, sentence writing), its tuck
  with the boxes, the 6 pt gap on both screens, and the fade now clearing
  when the slider tucks away.

## 2026-10-12 (Question screen — Practice slider passed; "—" placeholder and tap-a-blank; awaiting the device check)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §4,
"Polish after the B3 device check".

- **[Product — owner]** The hint slider on Practice passed the device check
  on the owner's iPhone (2026-10-12). Two polish items from that test:
  first-time users will not know "—" means "no article", and a learner
  should be able to tap a blank to answer it.
- **[Measured before building]** "Type, or tap — for no article" in an
  answer box (its text area: the box less 26 pt padding and the 44 pt "—"
  button): 237 pt at Large, for 273 pt at 375 pt (fits) and 222 pt at
  320 pt (does not); "Type, or tap — for none" 200 pt. The question's lines
  are 25–29 pt tall (Small–Large), so a 44 pt tap area reaches about 8 pt
  into the lines above and below.
- **[Product — owner] Decisions:** the short placeholder only where the
  long one does not fit on one line; 44 pt tap areas with overlaps split
  down the middle (accepted: a tap in those 8 pt bands opens the blank's box
  instead of closing the keyboard); a test that a tap away from any blank
  still closes the keyboard.
- **[Engineering]** `lib/widgets/question_view.dart`:
  - `_BlankBoxes`: an articles box's placeholder from
    `_articlesHint`, which measures the long text with the box's real
    width and the text scaler and falls back to the short one.
  - `_BlankTapLayer` (new) around the question card's content, for
    `fill_in_blank` only: after layout it reads each blank's boxes from the
    question's `RenderParagraph`s (`getBoxesForSelection`, via keys on the
    main text and the instruction), grows each to 44 × 44 at least around
    its centre, splits overlaps between two blanks (between lines at the
    midpoint of their centres' heights, on a line at the midpoint across),
    and lays tap-only `GestureDetector`s over them; they scroll with the
    text and are re-read after every build. A tap focuses the blank's box
    (`focusNodes[i]`), or the single field; the field opens the keyboard
    and scrolls itself into view. Blanks are numbered across the main text
    and the instruction in reading order, as the boxes are. The blanks'
    look is unchanged (coloured on multi-blank Practice, plain elsewhere).
  - `_QuestionContent.hasScene` / `mainTextOf`: the main-text rule, now
    shared with the layer.
- **[Tests]** `flutter analyze` clean; **2,039 passed, 0 failed.** New:
  `test/blank_tap_test.dart` (14, real font): the placeholder (375 pt
  Large long; 320 pt Medium long; 320 pt Large short, the box still one
  line; other topics and the single field "Write your answer…"); a tap on
  each of four blanks in turn focuses its own box, with the keyboard, the
  box in view above the Skip/Next bar (375 × 667, Large, keyboard up); the
  areas at least 44 pt wide and no two blanks' areas overlapping; a single
  blank's area 44 pt tall; one blank on Practice and on the Daily Test
  (plain text kept) focuses the single field; no areas on error
  correction; a tap on the scene's first word, outside every area, still
  closes the keyboard; a drag that starts on a blank scrolls a long
  question and focuses nothing; the hint slider still opens and closes, and
  a blank is still tappable after it. No existing test changed.
- **[Not checked]** On the owner's iPhone: the placeholder's wording, how
  the tap areas feel next to the words above and below, the keyboard and
  scrolling when tapping a blank on a small phone.

## 2026-10-12 (Question screen — tap-a-blank passed; the articles hint in two parts; awaiting the device check)

On branch `question-screen`. Plan: `docs/question-screen-plan.md` §4,
"Polish after the B3 device check".

- **[Product — owner]** Tap-a-blank passed the device check on the owner's
  iPhone (2026-10-12). The articles placeholder did not: "Type, or tap —
  for no article" in italics read as two clauses split by a dash, not as a
  pointer to the "—" button. New design (owner): a two-part empty-box hint,
  "Type an article…" on the left in the placeholder style and, quieter,
  "no article →" on the right against the button ("none →" where it does
  not fit; the left shortened only if even that does not fit); both go
  when the box has text or is set to "—"; other boxes keep "Write your
  answer…".
- **[Measured]** At 320 / 375 / 390 / 430 pt × Small / Medium / Large,
  the text room (box less 26 pt padding and the 44 pt button) is 222 /
  273 / 288 / 328 pt. "Type an article…" is 116 / 126 / 138 pt, "no
  article →" 65 / 71 / 78, "none →" 39 / 43 / 47 (Small / Medium /
  Large), with an 8 pt gap. Both full everywhere but 320 pt, Large (2 pt
  short), where "none →" is used (29 pt spare); the left is never
  shortened. The table is in the plan.
- **[Engineering]** `lib/widgets/question_view.dart`: an empty articles box
  uses `InputDecoration.hint` with `_ArticlesHint`, a baseline row: the
  left (answer style, `onSurfaceVariant`, one line, ellipsis as a last
  resort) and the right (bodySmall 600, `onSurfaceVariant`) at the end,
  next to the button. `_BlankBoxes.articlesHintParts` picks the variant
  by measuring with the text scaler: full left with "no article →", else
  with "none →", else a shorter left with "none →". The field fades the
  hint out while it has text, as any hint; a "no article" box shows
  "— no article" as before. The single-string placeholder and its
  fallback are removed.
- **[Tests]** `flutter analyze` clean; **2,049 passed, 0 failed.**
  `test/blank_tap_test.dart`: the placeholder group rewritten (the design
  changed): at each of the 12 width × size cases both boxes show "Type an
  article…" and the expected right text, the right one ending against the
  "—" button (within 16 pt), at least 8 pt apart, on one line, the left
  not cut, the old text gone; both fade out with text and with "—" (the
  other box keeps its hint) and come back when empty or "—" is turned off;
  other topics and the single field keep "Write your answer…".
- **[Not checked]** On the owner's iPhone: whether "no article →" reads as
  pointing at the "—" button, in both themes.

## 2026-10-12 (Question screen — the two-part articles hint passed; the branch's work closed)

Docs only.

- **[Product — owner]** The two-part articles hint ("Type an article…" …
  "no article →") passed the device check on the owner's iPhone
  (2026-10-12). With it, every item of the question screen work is checked
  on the device: the topic tag, the hint slider (Daily Test and Practice,
  its keyboard animation, the 56 pt track), the multi-blank boxes,
  tap-a-blank and the articles hint.
- **[Docs]** Roadmap: the question screen section marked done, with what
  shipped on the branch and the open items kept: the proxy rule committed
  but not deployed until the release that ships the boxes; Skip still
  sends typed text. Two stale lines corrected there: the slider's keyboard
  animation was still "awaiting the device check" (it passed, entry "B2
  keyboard animation passed"), and the B1 wrapped-tag cost is 6.5 pt since
  the "Your answer" row fix (was 10.5). Plan: a "Final state" section at
  the top; item 2's "Daily Test only" marked as replaced.
- **[Not done]** The branch is not merged anywhere and no release carries
  it yet.

## 2026-10-12 (Question screen — Skip discards what was typed; awaiting the device check)

On branch `question-screen`, before it is merged and shipped as 1.3.0
(owner, 2026-10-12).

- **[Product — owner]** Closes the roadmap's open item "Skip sends typed
  text to scoring": Skip discards whatever was typed for the question
  (every box of a multi-blank question, and any "—" no-article state), and
  the question counts as skipped everywhere: the scoring payload, the
  results, saved error entries, the practiced count. Practice and the Daily
  Test. Back to a skipped question shows empty boxes.
- **[Found before building]** Both screens wired Skip to the same
  `_advance` as Next, which leaves the answers map alone. Practice: a
  typed-then-skipped answer (or a multi-blank question's partly assembled
  sentence) was scored, saved as a mistake when wrong, and counted as
  practised. **The Daily Test had the same issue:** it grades locally and
  treats only an empty answer as skipped (`DailyTestAnswerResult.from`), so
  typed text was graded, could become a "Needs work" error entry, and
  counted as answered (a set whose every question was skipped after typing
  still made a Monthly Climb step).
- **[Engineering]**
  - `AnswerDrafts.clear(id)`: every box of the question emptied (with a
    valid collapsed selection, as a new draft has), every "no article"
    turned off, its saved scroll offsets dropped.
  - `PracticeScreen._skip` and `DailyTestScreen._skip`: clear the draft,
    remove the question's answer, then move on as before (Skip on the last
    question still submits / finishes). Guarded by `_submitting` /
    `_finishing`, as Next is. Next is unchanged.
- **[Tests]** `flutter analyze` clean; **2,055 passed, 0 failed.**
  - New `test/skip_discards_test.dart` (6, real font): Practice, a single
    box typed then skipped: an empty answer in the scoring call, no mistake
    saved for it, practised count 1 of 2, the answered question unaffected;
    the same with a multi-blank question (text and "—"); Back after Skip
    shows empty boxes, no "— no article", Next disabled; an answer kept
    with Next survives Back. Daily Test: typed then skipped is graded as
    skipped, an answered one is graded; Back after Skip shows an empty
    field. The first five fail with the old Skip (checked by putting it
    back for one run).
  - Changed, because of this change: `topic_hint_card_test` ("changes
    nothing…") typed an answer and reached the end by Skipping every
    question, including the answered one; it relied on Skip keeping the
    text. It now leaves that question with Next. What it tests (the slider
    changes nothing) is unchanged.
- **[Docs]** Roadmap: the open item closed (question screen section and
  backlog); the release set to 1.3.0. Plan: "Final state" records Skip
  (Q3's "Skip keeps its current behaviour" superseded).
- **[Not checked]** On the owner's iPhone: typing, Skip, Back on both
  screens; the results screen showing "Skipped".

## 2026-10-12 (Question screen — Skip fix device check passed)

Docs only.

- **[Product — owner]** Skip discarding what was typed passed the device
  check on the owner's iPhone (2026-10-12), on Practice and the Daily Test.
  Every item on `question-screen` is now checked on the device. The branch
  ships as 1.3.0.

## 2026-10-12 (1.3.0 release: version 1.3.0+6, release gates checked; 1.2.0 never submitted)

On `main`, after `question-screen` is merged (the owner runs git). No IPA
built here: the owner builds and uploads.

- **[Product — owner] Plan (replaces 2026-10-07's).** 1.0.0 is still in
  review. 1.2.0 (build 5, on TestFlight) is never submitted: 1.3.0
  replaces it as the first update. 1.3.0 = 1.2.0's redesign (with all of
  1.1.0) + the question screen work (`docs/question-screen-plan.md`,
  "Final state"): the topic tag; the topic hint slider on the Daily Test
  and Practice; multi-blank answer boxes with the "—" no-article button,
  its two-part hint and tap-a-blank; Skip discarding typed text; the fixes
  found on the way. Every item passed the owner's device check on the
  branch.
- **[Release]** `pubspec.yaml` `1.2.0+5` → `1.3.0+6`. *Why 6:* the highest
  build in App Store Connect is 5 (`1.2.0+5`, uploaded to TestFlight; the
  owner's trial check ran on it, 2026-10-09).
- **[Docs]** Roadmap: the version table (1.2.0 never submitted, a 1.3.0
  row; the 1.2.0 row also said build 5 was not uploaded, corrected); a
  "1.3.0 release checklist" with the proxy rule's deploy day, the open
  1.2.0 items carried over, the store screenshot question and the What's
  New text. README: status line and version table.
- **[Checked] Where the version appears.** Only `pubspec.yaml`:
  `Info.plist` reads `$(FLUTTER_BUILD_NAME)` / `$(FLUTTER_BUILD_NUMBER)`;
  the Runner target's `CURRENT_PROJECT_VERSION` is
  `$(FLUTTER_BUILD_NUMBER)`; `MARKETING_VERSION = 1.0` belongs to
  `RunnerTests`. The app shows no version. (Unchanged since 1.2.0.)
- **[Checked] Off in a release build**, as listed for 1.2.0, plus the
  question screen's one debug addition: the Debug panel's "Multi-blank
  practice" sets (`DebugPracticeSets`) are referenced only from
  `DebugPanelScreen`, which is reachable only through Settings'
  `!kReleaseMode && DebugTools.enabledForTesting` row, so both are
  compiled out.
- **[Checked] Release config.** `config/prod.json` has `PROXY_BASE_URL`,
  `APP_TOKEN` and `REVENUECAT_API_KEY` set (the RevenueCat key is the
  `appl_` production key); values not printed.
  `ITSAppUsesNonExemptEncryption = false`. Flutter 3.44.6.
- **[Release] Proxy:** the practice prompt's "A fill_in_blank item has at
  most 4 blanks." reaches `main` with the merge but is **not deployed**. It
  deploys on the day 1.3.0 goes live (roadmap, 1.3.0 checklist); until
  then no proxy deploy from `main` may carry it.
- **[Release] Steps for the owner** (as build 5): `flutter pub get`,
  `flutter analyze`, `flutter test`, `./scripts/preflight.sh`, then
  `flutter build ipa --release --dart-define-from-file=config/prod.json`
  (no other define; default App Store export; automatic signing, team
  `37U9L67C2J`). Read back `CFBundleShortVersionString` 1.3.0 and
  `CFBundleVersion` 6 from
  `build/ios/archive/Runner.xcarchive/Products/Applications/Runner.app/Info.plist`,
  then upload `build/ios/ipa/grammar_lens.ipa` with Transporter.
- **[Open]** The TestFlight build and upload (owner); the 1.3.0 checklist.

## 2026-10-16 (Proxy rule deployed; old branches deleted; 1.3.0 is the first public release)

Docs only here. The deploy and the branch deletions were done by the owner.

- **[Product — owner] Plan (replaces 2026-10-12's).** 1.0.0 will never be
  released. 1.3.0 build 6 (`1.3.0+6`) is the first public release and is
  in App Store review. 1.3.0 is a first release, not an update, so the
  1.3.0 checklist's What's New item is dropped.
- **[Release — owner] Proxy deployed** from `main` after `npm ci`,
  `npm test` and `npm run typecheck` passed: Worker version
  `6ad41711-04ed-4867-bb11-3a3e2ede53c5`. It carries the practice prompt's
  "A fill_in_blank item has at most 4 blanks." (`proxy/src/anthropic.ts`),
  on `main` since the `question-screen` merge. The 2026-10-12 rule (deploy
  it on the day 1.3.0 goes live, and no proxy deploy from `main` before
  then) is removed: it kept multi-blank sets away from 1.0.0's single
  answer box, and 1.0.0 will never be released.
- **[Owner — git] Branches deleted**, locally and on GitHub: `1.1.0`,
  `1.1.0-design`, `monthly-climb-v2`, `1.2.0` and `question-screen`. Each
  was fully merged (`git branch -d` accepted every one). `main` is the only
  branch.
- **[Docs]** Roadmap: the version table (1.0.0 never released; 1.3.0 in
  review as the first public release) and a note on branches. The 1.3.0
  checklist: the proxy item ticked with the version id and the wait rule
  removed; the What's New item dropped; TestFlight build 6 ticked (build 6
  is in review, so it was built and uploaded). The question screen
  section: the proxy rule deployed, the branch merged and deleted.
- **[Docs]** README: the status line and the version table follow the new
  plan (1.3.0 in review as the first public release; 1.0.0 never
  released).
- **[Open]** README, outside the status line and the version table: the
  shared Daily Test's cost line still says "1.0.0 devices keep their
  per-device cost until they update", and the known-flaw section still
  says "1.1.0 ships with it" and "the first job after 1.1.0". *(Closed the
  same day: next entry.)*

## 2026-10-16 (README's cost and known-flaw lines; the 1.3.0 screenshot item ticked)

Docs only.

- **[Docs]** README, the two lines left open above: the shared Daily
  Test's cost line now says 1.0.0 will never be released, so no released
  app generates per device, and 1.3.0 carries the shared Daily Test from
  the never-submitted 1.1.0. The known flaw: 1.3.0, the first public
  release, ships with it; fixing the live sets (P14) is the first job
  after 1.3.0. The rest of both paragraphs unchanged.
- **[Docs]** Roadmap: the 1.3.0 checklist's App Store screenshots item
  ticked. The new 1.3.0 set from build 6 is in `screenshots/1.3.0/`
  (commit `15195af`): iPhone 6.3" and 6.9" (8 each) and iPad 13" (6), with
  the question screen in 02, 04 and 08; slots and captions in
  `screenshots/1.3.0/README.md`.
- **[Open]**
  - `screenshots/1.2.0/marketing/` stays untracked; it goes into the
    planned repo cleanup (owner).
  - The README's images are still the 1.2.0 set (its status line says
    so).
  - The roadmap still calls P14 "the first job after 1.1.0" (the 1.1.0
    release candidate section and "Known flaws"); the README now says
    after 1.3.0.

  *(All three settled the same day: next entry.)*

## 2026-10-16 (Store uploads confirmed; P14 after 1.3.0; the repo cleanup's list)

Docs only.

- **[Product — owner]** The 1.3.0 screenshots and both subscription review
  screenshots were uploaded to App Store Connect on 2026-10-16 and are in
  the 1.3.0 submission.
- **[Product — owner]** P14 (other accepted answers on the live shared
  sets, server side) is the first job after 1.3.0. Whether it comes before
  or with 1.4.0 is decided when 1.4.0 is planned.
- **[Docs]** Roadmap, 1.3.0 checklist: "Carried over from 1.2.0" split in
  two. The App Store Connect uploads are ticked; the privacy policy's
  learning-goal wording stays open (the owner's confirmation covered the
  uploads only). P14 annotated where the roadmap calls it "the first job
  after 1.1.0": the 1.1.0 release candidate section and the P14 entry
  under "1.1.0 side tracks" (the previous entry named "Known flaws" for
  the second; that section only says the live sets wait for P14). The
  README already says after 1.3.0.
- **[Open]**
  - The planned repo cleanup (owner): `screenshots/1.2.0/marketing/`
    (untracked) and the README's images, still the 1.2.0 set.
  - The privacy policy's learning-goal wording (1.3.0 checklist).
    *(Closed the same day: next entry.)*

## 2026-10-16 (Site: privacy policy's learning-goal wording and support answers live)

Docs only here. The site work was done by the owner in the site
repository.

- **[Product — owner]** The privacy policy's learning-goal wording is live
  on the site, "Last updated" 16 October 2026 (site commits `e87b2f2`,
  `de5aa31`, `7e8ae6c`). The support page's deletion and Restore answers
  were updated too.
- **[Docs]** Roadmap: the 1.3.0 checklist's "Carried over from 1.2.0"
  privacy policy item and the 1.2.0 checklist's "Privacy policy" item
  ticked. The live text is not compared here with the wording proposed in
  the 1.2.0 item.
- **[Open]**
  - The planned repo cleanup (owner): `screenshots/1.2.0/marketing/`
    (untracked) and the README's images, still the 1.2.0 set.
  - The 1.2.0 checklist's other privacy item, "Privacy policy wording"
    (the app says "practice sessions" send answers to Anthropic; check the
    policy says the same), is still open and is not on the 1.3.0
    checklist.

## 2026-10-23 (1.4.0 scope decided (owner))

Docs only. No code, proxy or config changed.

- **[Product — owner]** 1.4.0 scope decided: seven interface languages
  (ja, ko, es, pt-BR, tr, ar with RTL, de; English default and fallback;
  no separate language for India), questions and all AI explanations stay
  in English, language-neutral proxy prompts (quality measured before the
  Daily Test prompt is deployed), a practice model measurement
  (`claude-sonnet-4-6` vs `claude-sonnet-5-5`, `low` / `medium` effort for
  scoring), one small widget without a streak, AI-only translations with
  a back-translation check on the paywall, the AI permission screen and
  onboarding's "Your data & AI" text. P14 is developed now and deployed
  right after 1.3.0 is live; no proxy deploy while 1.3.0 is in review.
  Decisions D1–D7 with their reasons and the ordered work list (Phases 0
  and 2–6) in [`1.4.0-plan.md`](1.4.0-plan.md); every item planned, not
  started.
- **[Docs]** Roadmap: a 1.4.0 row in "Version naming" (1.3.0's row
  unchanged). In the 1.2.0 pre-release checklist, three items marked from
  existing records: the subscription review screenshot upload (done in
  1.3.0), the App Store screenshots upload (superseded by the 1.3.0 set)
  and TestFlight build 5 (uploaded; the trial check ran on it 2026-10-09;
  superseded for release by build 6). The checklist's other open items
  stay open.

## 2026-10-23 (1.4.0 plan: the three open questions answered (owner))

Docs only. No code, proxy or config changed.

- **[Product — owner]** The 1.4.0 plan's three open questions:
  - The interface language is sent as the `ui_language` user property
    (B3), so practice completion can be compared by language (D2's
    review). The owner registers it as a user-scoped custom dimension
    before the 1.4.0 release.
  - Keyboard folding is part of D3: `foldKeyboardVariants`
    (`lib/utils/answer_matching.dart`) and its proxy copy
    (`proxy/src/shared_daily_test.ts`) are generalized to the seven
    languages' keyboards (full-width Latin letters and spaces, accented
    letters, smart quotes and apostrophes), one rule for client and proxy;
    the approach is proposed in Batch 0.
  - If the shared cron always sends `promptVersion: 2`,
    `DAILY_TEST_SYSTEM_PROMPT` is removed with the old route; verified in
    the route removal's Batch 0 (Phase 3).
- **[Docs]** `1.4.0-plan.md`: D2, D3, B3 and Phase 3 updated; "Phase 1 —
  scope decisions: done 2026-10-23 (D1–D7)" replaces "there is no Phase
  1"; the open questions section records the answers. `analytics-plan.md`:
  `ui_language` in §3, the limits table and §9 (planned, not implemented,
  not registered). Roadmap: the two P14 notes that waited for the 1.4.0
  plan point to D7; "Next build after 1.3.0 build 6 (version not set)" is
  now "1.4.0 (planned)" with a link to the plan.

## 2026-10-23 (1.4.0 Phase 0: iPad window clean, App Privacy and Notes for Review updated)

Docs only. No code, proxy or config changed.

- **[Product — owner]** iPad narrow-window check (audit finding #5):
  iPadOS 27 simulator, iPad Pro 13-inch, `main`, dev config. Window
  shapes: full screen, iPhone width, the narrowest, wide and short, live
  resizing. Screens: onboarding, Daily Test (hint, multi-blank, keyboard),
  the result screen, the paywall, Home, Review → AI permission →
  practice, Profile, and the narrowest window at the Large text size.
  Clean. Not checked on a real iPad.
- **[Product — owner]** App Privacy updated: the Analytics purpose added
  to Purchase History and to Device ID; User ID not declared (RevenueCat's
  documentation says it is not needed for an anonymous ID). Coarse
  Location is open (owner's decision).
- **[Product — owner]** Notes for Review updated: how a weak spot is
  created, the AI permission covering every practice session, the AI
  running through our server, no hidden features, Premium's 5 sessions a
  day.
- **[Docs]** The `strings` check on the release IPA (audit finding #10)
  moves to the 1.4.0 release build (Phase 5): build 6's archive is no
  longer on the owner's machine. Plan Phase 0 updated ("iPadOS 26+ (tested
  on 27)"); roadmap's iPadOS 26 window item ticked, its App Privacy item
  annotated (still open), the AOT `strings` note annotated; the audit file
  gets an English "Status updates" section (#3, #5, #10, Notes for
  Review).
- **[Open]** Coarse Location in App Privacy (owner). How the learning goal
  is declared in App Privacy is not recorded.

## 2026-10-23 (1.4.0 B1: audit fixes #6, #7, #19 and the release IPA check)

No proxy change, no deploy (1.3.0 is in review).

- **[Engineering]** Audit #6: `PracticeScreen._submit` reads the AI
  permission (`getAiConsent()?.allowsSending`) again just before
  `scoreAnswers`. Without it (withdrawn, no record, or an unreadable
  record: fails closed) nothing is sent, no request is made so no quota is
  spent, the answers stay on the screen, and a message says they were not
  sent and points to Profile → Data. Regression tests in
  `test/practice_submit_consent_test.dart`.
- **[Engineering]** Audit #7: the snackbars in `practice_launch.dart` and
  `practice_screen.dart` use `userFacingErrorMessage` (in
  `claude_service.dart`): a `ClaudeApiException`'s own message, or
  "Something went wrong. Please try again." for anything else; no Dart
  class name on screen. The `notConfigured` message now reads "Practice
  is not available right now. Please try again later."; the setup steps
  go to `debugPrint` in debug builds only.
- **[Engineering]** Audit #19: stale comments corrected
  (`subscription_service.dart`: the RevenueCat project and both
  subscriptions exist; `app_links.dart`: the pages are live).
- **[Engineering]** Audit #10: `scripts/release_ipa_check.sh` unzips a
  release IPA into a temporary folder, prints version and build from
  `Info.plist`, and searches `App.framework/App` with `strings` (and as
  UTF-16, since Dart stores a string with a non-Latin-1 character such as
  an em dash that way) for the audit's debug texts; it fails on a hit, or
  if a control string every release build carries is missing. Step 6 of
  the release steps in `docs/development.md`. Not run: no IPA on this
  machine.
- **[Tests]** Three test fakes that submit a practice set now return a
  granted permission; the config test expects the user-facing message.
  `flutter analyze` clean; 2066 tests passed.
- **[Open]** Device check (owner): the permission copy, the Privacy
  Policy / Terms rows, #6 and #7.

## 2026-10-31 (1.4.0 B8: partial multi-blank answers and per-blank "You wrote"; awaiting the device check)

Plan: `docs/1.4.0-plan.md` D8 (Batch 0 report approved the same day with
every recommended option). No proxy change, no deploy (1.3.0 is in review).

- **[Product — owner]** On a multi-blank question Submit/Next is enabled
  once **at least one** box is typed or set to "—"; this replaces Q3
  (2026-10-12, "every box"). An empty box is an answer in itself: it goes
  to scoring as its `____`, so the scorer and the error profile see which
  blanks the learner did not know. "You wrote" shows the learner's answers
  per blank, not the prompt with the answers injected.
- **[Engineering] Batch 0 findings, cited in the plan:** `isComplete` has
  two readers (the footers' `primaryEnabled` on Practice and the Daily
  Test); every skip test is "trimmed answer is empty", so a partial answer
  is answered everywhere (scorer, practiced count, error saving, the card's
  own skipped state, analytics); the proxy accepts the string unchanged and
  only an *empty* answer is special-cased in the prompt; the Daily Test
  matcher gives `fallback` for a leftover blank and every Daily Test source
  has one blank anyway.
- **[Engineering]** `AnswerDrafts.isComplete`: `any` instead of `every`;
  `blankAnswers(id)` public. `ItemFeedback.fromJson(hasUnfilledBlank:)`,
  set by `scoreAnswers` from `blankPattern`: `isCorrect` forced false, the
  error type kept. `BlankAnswer` JSON (`{"text": …}` / `{"noArticle":
  true}`); `ErrorEntry.userBlanks`; `error_entries.user_blanks TEXT`,
  schema **v24** (the step creates the table first for a database without
  it, then `_addColumnIfMissing`). `PracticeScreen._blankAnswers()` at
  Submit → `ResultsScreen.blankAnswers` → the error entry and the card.
  `MistakeBreakdown.blankAnswers`: `_BlankRows` (3 pt bar in
  `blankColors(brightness)[i % 4]`, "—", "Left blank" muted, VoiceOver
  "Blank n: …") inside the "YOU WROTE" box; the prompt through
  `colouredBlanks`, the question card's span builder moved to
  `blank_colors.dart`. The weak-spot detail passes `mistake.userBlanks`.
- **[Tests]** `flutter analyze` clean; **2083 passed** (was 2066).
  `multi_blank_test`: the Q3 test replaced by the any-box rule and the
  regression (a 4-blank item with 3 boxes filled is submittable; the wire
  format keeps exactly one `____`); per-blank saving, a partial answer's
  empty box saved empty, a single-box answer saving null.
  `claude_service_test`: the guard (two items, with and without an error
  type) and an answer without a blank keeping the verdict.
  `blank_assembly_test`, `error_entry_test`: JSON round trips, null and
  malformed input. `storage_service_migration_test`: v23 → v24 (old row
  null, new row round-trips, replay, fresh install).
  `mistake_breakdown_test`: rows in both themes, colours matching the
  prompt's blanks, the muted "Left blank", VoiceOver labels, old rows and
  single entries unchanged. Three schema-version assertions bumped to 24.
- **[Not checked]** On the owner's iPhone: a partial submit end to end,
  the rows and the coloured prompt in both themes on Results and in Review.

## 2026-10-31 (1.4.0 B9: AI feedback formatted for reading; awaiting the device check)

Plan: `docs/1.4.0-plan.md` D9. Client only: no proxy change, no prompt
change, no deploy.

- **[Product — owner]** Long practice feedback (one 10–14 line paragraph
  today) is split into paragraphs, the closing sentence set apart, and
  quoted examples emphasised. A stopgap until the scorer returns
  structured per-blank feedback with the D3/D4 measurement: one pure
  function over the string and one widget, easy to delete; stored
  plain-text feedback keeps rendering.
- **[Engineering]** `lib/utils/feedback_format.dart`: `splitSentences`
  (`.`/`!`/`?` outside parentheses, optional closing quotes or brackets,
  whitespace, then a capital or an opening quote; not after e.g., i.e.,
  etc., vs.), `emphasizeQuotes` (single and double quotes; opens at the
  start or after whitespace, a bracket, a double quote or a dash; closes at
  the first matching quote followed by the end, whitespace or punctuation;
  same sentence, at most 80 characters; an apostrophe after a letter never
  opens), `formatFeedback` (one paragraph per sentence from three
  sentences; `hasClosing` from four). `lib/widgets/feedback_text.dart`:
  paragraphs 10 pt apart, a 1 pt `outlineVariant` rule above the closing
  paragraph, emphasis `withWeight(FontWeight.w700)` in the surrounding
  colour. Used at the two sites: `MistakeBreakdown`'s explanation and the
  weak-spot detail's "Saved feedback" panel.
- **[Engineering] Sentence-count edge on existing texts:** every bundled
  explanation and comment (the fallback pool's 7 sets, day 0, the
  screenshot seed; 137 texts) is one or two sentences (131 / 6), so none
  splits and none gets the rule; no text changes through the formatter.
  The one composed text that reaches three is the Daily Test's
  keyboard-variant card (the two-sentence note plus the question's
  explanation): three paragraphs, no rule. Its test now checks the three
  pieces in order instead of one joined string.
- **[Tests]** `flutter analyze` clean; **2112 passed**.
  `feedback_format_test`: the real sample (four paragraphs, the eleven
  emphasised spans, the text intact), the split rules (parentheses, a mark
  before a closing quote, an opening quote starting a sentence, the four
  abbreviations, a lowercase word after a mark, blank text), the paragraph
  counts (one, two, three sentences, empty), the emphasis cases ("I don't
  think it's 'fine'." → only 'fine'; "The learners' books were 'lost'." →
  only 'lost'; "He said 'it's okay' here." → the phrase; an unbalanced
  opening quote plain; a double-quoted span; curly quotes; the first
  closing-shaped quote closes; over 80 characters plain; spans put back
  together). `feedback_text_test`: four paragraphs and the rule's place,
  three without the rule, one paragraph findable as its text, weight 700
  in the body colour in both themes, `MistakeBreakdown` using it.
  `weak_spot_detail_screen_test`: the panel and the card each with the
  rule. `daily_test_result_screen_test`: the keyboard-variant card's three
  pieces.
- **[Not checked]** On the owner's iPhone: a long practice feedback on
  Results and in Review, both themes; the rule and the emphasis at the
  Large text size.

## 2026-10-31 (1.4.0 B9 device check passed; B10: word-level difference and the quote chip; awaiting the device check)

Plan: `docs/1.4.0-plan.md` D10 (Batch 0 report approved the same day with
every recommended option and one amendment: chips and pills split per
word). Client only: no proxy change, no deploy.

- **[Product — owner]** B9 checked on the iPhone 14 Plus (release):
  paragraphs, the closing rule and the quote emphasis render in light and
  dark; the weight-only emphasis does not separate from the body on the
  dark surface. B8's rows were not yet seen on a fresh record (the device's
  entries predate B8 and render the old way, as designed). B10 decided:
  the differing words between "You wrote" and "Corrected" highlighted on
  every card (old records and blank-less questions included), with a noise
  guard so a rewritten sentence does not become a wall of colour; the quote
  emphasis replaced by a subtle chip that does not rely on weight.
- **[Engineering] `lib/utils/answer_diff.dart`** (pure): `splitToken`
  (lead / core / trail), `compareKey` (quotes straightened, lowercased,
  outer marks stripped; empty without a letter or digit),
  `longestCommonSubsequence` (O(n·m), backtracked), `diffAnswer`:
  assembled mode when the prompt has a blank and an in-order alignment
  matches ≥ 80 % of its non-blank tokens (prompt text never painted;
  parenthesised prompt hints left out of the diff; the prompt key keeps
  parentheses), simple mode otherwise; the noise guard (share > 40 % on a
  side with ≥ 6 words), the length guard without a prompt (answer ≥ 1.5×
  the correction and ≥ 6 words; "at least", since case 1 without its
  prompt is exactly 1.5×), nothing painted with an empty side. On the
  device cases: case 1 paints changing · to · join · staying against to ·
  change · joining · to · stay; case 2 to · hold · staying against holding
  · to · stay; the prefixes, the hints and case 2's "and" plain.
- **[Engineering] `lib/widgets/inline_marks.dart`:** `InlineMark` and
  `markedSpans`: one baseline-aligned `WidgetSpan` per word (outer corners
  rounded, inner edges square), so a marked phrase wraps like text;
  `plainTextOf` reads a marked span back as words.
  `MistakeBreakdown`: `_DiffText` renders each box through `Text.rich`
  with its painted words as pills ("You wrote": `incorrectBackground` fill,
  `onIncorrectBackground` text and a 1.5 pt underline; "Corrected": the
  inverse, `onCorrectBackground` fill with `correctBackground` text), the
  plain `Text` when nothing is painted, a semantics label of the plain
  sentence; on a per-blank record B8's rows stay and only "Corrected" is
  painted. `FeedbackText`: chips (`onSurface` at 12 % light / 14 % dark,
  radius 4, 3 pt padding, weight 600) instead of weight 700, each
  paragraph with a semantics label of its text. Measured ratios in the
  plan (D10).
- **[Tests]** `flutter analyze` clean; **2138 passed** (was 2112).
  `answer_diff_test`: the tokens, case 1 (painted words, the plain prefix
  and hints, the text intact, the share), case 2 and case 2 with a box
  left blank, the 44 % rewrite plain, the mild rewrite, "goed"/"went",
  "speaks"/"speak", the single-box fill against a full sentence plain,
  identical texts, the length guard, empty sides, the LCS on two 60-word
  lists. `mistake_breakdown_test`: case 1 on an old record in both themes
  (fills, text colours, the underline, the text intact, VoiceOver), a new
  record (rows plus "Corrected"), the rewrite plain, one word, a skipped
  question. `feedback_text_test`: the chips in both themes (fill, alpha,
  weight, colour, radius), a phrase split per word with the outer corners
  rounded, the real case 1 feedback at 320 pt and Large with no overflow
  and one word per chip. `test/support/rich_text_support.dart`:
  `findPlainText`, `textAt`, `marksIn`; the Daily Test result and
  weak-spot detail tests that found a paragraph by its full text now read
  the spans.
- **[Not checked]** On the owner's iPhone: a fresh multi-blank Practice
  with one box left blank (B8's rows, first time on a device), both
  highlighted boxes on an old and a new record, the chips in both themes,
  and the Large text size at the narrowest layout reachable.

## 2026-10-31 (1.4.0 B10 device check: two defects; B10.1 fixes them; re-check open)

Plan: `docs/1.4.0-plan.md` D10 (B10.1 notes). Client only, no proxy
change.

- **[Product — owner]** B10 checked on the iPhone 14 Plus (light and
  dark, Large text). Defect 1: on the record whose stored prompt has a
  context line without a blank ("Choose the correct form — gerund or
  infinitive — for each gap.") above the two-sentence instruction, "You
  wrote" painted "Complete these two sentences", "(hold)" and "and"; the
  four-blank record painted correctly. Defect 2: a multi-word chip, pill
  or underlined difference rendered as separate boxes with unmarked gaps,
  one paragraph of the four-blank record as about 25 chip pieces.
- **[Engineering] Diagnosis, defect 1 (confirmed before the fix).** The
  alignment ratio ran over the whole stored prompt, but the answer was
  assembled from the blank-bearing line only (`blankSourceText`), so the
  context line's tokens never matched. Measured with the real stored
  prompt: 0.692 over the whole prompt (under 0.8 → simple mode, which
  paints exactly the observed words: the prefix, "hold" from the hint,
  "and", and "staying" without "stay"); 1.0 over the instruction line. The
  four-blank record passed by a hair: with a ten-word context line its
  ratio is exactly 0.800. The Batch 0 prototype and the B10 tests passed
  because their fixtures used the instruction line alone as the prompt.
- **[Engineering] Fix, defect 1.** `diffAnswer` tokenises the prompt per
  line and flags the tokens of lines that hold a blank; the alignment
  still runs over every prompt token (a context the answer does include
  is prompt text too), but the ratio counts the blank-bearing lines only,
  the same rule as `blankSourceText` (context, instruction, or both when
  both have blanks). `AnswerDiff.promptMatchRatio` exposes it. Ratios per
  record, before → after: case 2 (two-line stored prompt) 0.692 → 1.0;
  case 1 (instruction only, as in the B10 fixture) 1.0 → 1.0; case 1 with
  a ten-word context line 0.800 → 1.0; a prompt whose two lines both carry
  blanks 1.0 → 1.0.
- **[Engineering] Fix, defect 2.** `markedSpans`: every piece but the last
  carries its trailing space inside its `WidgetSpan` (no plain space span
  between pieces), so the fill and, in "You wrote", the underline continue
  across the gap; inner edges square, outer corners rounded; the phrase
  still wraps at word boundaries. `MistakeBreakdown._DiffText` groups
  consecutive painted words with nothing between them into one phrase (a
  trailing or leading mark such as a comma breaks the strip). Applied to
  the chips in `FeedbackText` and both difference marks.
- **[Tests]** `flutter analyze` clean; **2144 passed** (was 2138).
  `answer_diff_test`: case 2 with its stored two-line prompt (ratio 1.0,
  assembled, the expected words), case 1 with a context line (1.0), the
  instruction alone (1.0), both lines with blanks (1.0), a long blank-less
  context over a short instruction (1.0, the left blank unpainted).
  `mistake_breakdown_test`: the stored case 2 record paints only to ·
  hold · staying and holding · to · stay; the "to join" and "to change"
  phrases are continuous strips with the underline through the space.
  `feedback_text_test`: a three-word chip's pieces touch (right edge equals
  the next left edge on the same line); the 320 pt / Large no-overflow test
  kept. `test/support/rich_text_support.dart`: `markRect`,
  `expectContinuousMark`.
- **[Not checked]** Re-check on the owner's iPhone: the two-line record
  with only the learner's words painted, a multi-word chip and pill as one
  strip, and the B10 list (a fresh multi-blank Practice with one box left
  blank for B8's rows, both highlighted boxes on an old and a new record,
  the chips in both themes, the Large text size at the narrowest layout).

## 2026-10-31 (1.4.0 B10.1 re-check passed; B10.2 polish: no underline, outer-edge padding; awaiting the device check)

Plan: `docs/1.4.0-plan.md` D10 (B10.2 notes). Client only, no proxy
change.

- **[Product — owner]** B10.1 re-checked on the iPhone 14 Plus (light and
  dark): the two-line record paints only the learner's words, and phrases
  read as one strip. Two polish items: the "You wrote" underline collides
  with descenders and makes the misspelt word harder to read; word gaps
  inside a strip are wider than normal text ("to  hold", "'to  +  verb'").
  B8's rows on a fresh record are still unseen.
- **[Engineering] Underline removed.** The "You wrote" pill keeps the
  `onIncorrectBackground` text; its fill is `incorrectBackground` with 15 %
  of `onIncorrectBackground` over it (`MistakeBreakdown.userMarkFill`),
  since the plain tint measured 1.25:1 against the box and the underline
  had made up for it. Measured: light `#E1C2C1`, text on fill 8.19:1, fill
  on the `surface` box 1.66:1; dark `#563434`, 6.38:1 and 1.73:1 (the
  undarkened fill: 10.87 / 1.25 light, 9.0 / 1.23 dark). Text on fill
  stays well above 4.5:1 in both themes.
- **[Engineering] Inner padding.** Cause confirmed in `markedSpans`: the
  3 pt (chips) or 2 pt (pills) horizontal padding was applied on both
  sides of every piece, on top of the space carried inside the piece, so
  each inner edge added two paddings to the gap. Now the padding sits on
  the first piece's left and the last piece's right only; inner edges get
  none, so the gap between two pieces is exactly the space in the piece's
  style. The corners are unchanged.
- **[Tests]** `flutter analyze` clean; **2145 passed** (was 2144).
  `mistake_breakdown_test`: the two fill colours asserted; the pill style
  has no underline; the gap inside "to join" and "to change" is one space
  of the pill's style within a pixel. `feedback_text_test`: the gaps
  inside "'decided to change'" are one space of the chip's style; the inner
  piece's text spans its whole box, the first piece has the 3 pt on its
  left only. `test/support/rich_text_support.dart`: `expectOneSpaceGap`
  (a `TextPainter` in the piece's style for the space width; the first
  occurrence of each word, since a box may hold the same word twice).
- **[Not checked]** On the owner's iPhone: the darker fill without the
  underline in both themes, the word gaps inside strips, and B8's rows on
  a fresh multi-blank Practice with one box left blank.

## 2026-10-31 (1.4.0 B9–B10.2 device checks passed; B8 rows still open)

Plan: `docs/1.4.0-plan.md` D9, D10 and the work list. Docs only: no code,
no proxy change, no deploy (1.3.0 is in review).

- **[Verified — owner]** B9, B10, B10.1 and B10.2 checked on the iPhone
  14 Plus (release build, light and dark, Large text), 2026-10-31. The
  two-line record paints only the learner's words (B10.1 defect 1 fixed);
  multi-word chips and pills are one continuous strip (defect 2 fixed);
  the darker "You wrote" fill without the underline reads well, and the
  word gaps inside a strip are normal (B10.2). Nothing further to change
  in B9 or B10.
- **[Not checked]** B8's per-blank "You wrote" rows on a fresh multi-blank
  Practice with one box left blank: the day's free practice quota was used
  before that check, so the rows and the coloured prompt in both themes on
  Results and in Review remain unseen. The owner checks on 2026-11-01. B1's
  device check (audit #6, #7, the permission copy, the Privacy Policy /
  Terms rows) is also still open.
- **[Docs]** `1.4.0-plan.md`: the status line, D10's device-check bullet,
  the B8 and B10 work-list entries. `roadmap.md`: the 1.4.0 row's status
  and the B10 bullet under "1.4.0 (planned)".

## 2026-10-31 (Server package: Batch 0 approved; decisions recorded; the cron found silent since 2026-10-22)

Plan: `docs/1.4.0-plan.md` (the new D11 section and the Phase 3 list);
report: `docs/1.4.0-server-batch0-report.md` §5 (the decisions under each
item) and §6 (the order of work and the design constraint). Docs only in
this entry; no deploy (1.3.0 is in review).

- **[Decision — owner]** The Batch 0 report is approved with the §5
  decisions: `explanation` stays for live clients and `summary` +
  `blanks[]` are added; a published set may be annotated in place (additive
  patch, `checkedAt`); both P14 gates behind one constant; `review:{date}`
  with no automatic pull; prompt v3 includes the reported-speech sentence;
  the legacy prompt stays; the full labelling set; a **30 USD** cap and a
  separate key; the folding's client half with B3. Additions:
  `claude-haiku-5-5` cells in the D4 matrix; prompts in their own module,
  the harness parameterised by provider and model id, the labelled sets in
  the repo, no multi-provider layer.
- **[Found — read-only KV]** While exporting the live sets for the
  measurement: the newest published set is `set:2026-10-25` (generated
  2026-10-22, attempt 1); `attempts:2026-10-28` … `attempts:2026-11-03` are
  all `{count: 3}`; there is no set for 2026-10-26 or later. **The cron
  has published nothing since 2026-10-22; learners have had the fallback
  pool since 2026-10-26.** KV holds no reason (a rejection code or an
  upstream failure is only in the `shared_set_generation` log lines);
  `/health` answers 200. Reported to the owner; the cause is read from the
  Cloudflare dashboard's logs (Workers → grammarlens-proxy → Logs, event
  `shared_set_generation`, fields `outcome`, `reason`, `failure`,
  `stop_reason`) before anything else is decided. Not part of this package.
- **[Data]** `proxy/eval/data/live-sets/set-<date>.json`: the 30 live sets
  in KV (2026-09-26 … 10-25; three are prompt v1), fetched read-only with
  `wrangler kv key get`, kept in the repo as measurement input (the owner's
  design constraint). 150 questions; none carries `acceptedAnswers`.

## 2026-10-31 (Server package step B: the test sets and the owner's label sheets; no API call)

Report: `docs/1.4.0-server-batch0-report.md` §3.1, §6 step B. Nothing
calls Anthropic; `wrangler kv key get` read the live sets.

- **[Engineering]** `proxy/eval/lib/datasets.ts` (pure builders) and
  `npm run eval -- sets` (the writer) build `proxy/eval/data/` from inputs in
  the repo: **S-pool scoring** (130 labelled answers from the pool: 35 keys,
  12 owner-accepted, 83 predicted wrong), **S-pool gate** (the 10 owner
  corrections mapped to the live questions, 12 accepted answers a checker
  should rediscover), **S-live** (the 20 prompt-v2 live sets the owner has
  not reviewed, 2026-09-29 and 10-07 … 10-25: 100 questions on a blind
  sheet with letter-prefixed random keys, a fixed seed, and a mapping kept
  apart), **S-synth** (166 answers of known quality: 105 keyboard variants
  over eight classes rotated three per question, 5 contractions, 1
  spelling, 35 near-misses, 20 multi-blank cases over the five debug items,
  each with a per-blank truth and a review line), and the S-gen / S-free
  sheet templates. A sheet the owner has started is never rewritten.
- **[Owner — to do]** `proxy/eval/data/README.md`: label
  `s-live/labels.csv` (≈ 65–70 min; `accept_also` is the gate's truth, so
  fill it on `ok` rows too), review `s-synth-review.md` (≈ 15 min;
  disagreements go to `s-synth-exclusions.txt`). After the generation calls
  in step E: S-gen (150 rows, ≈ 50 min) and S-free (75 rows, ≈ 20 min:
  **cut to the D3-prompt cells, owner 2026-10-31**). In all ≈ 2 h 30 min.
  The cost table (report §3.4) re-estimated for 75 scoring calls per cell:
  ≈ $15, ≈ $24 with the scoring repeat.
- **[Tests]** `proxy/test/eval_datasets.test.ts`: the assembly rule (empty
  box keeps its blank, no-article removal and capitalisation), the eight
  transforms and the rotation, contractions (never `'s` / `'d`), spellings,
  the near-miss rules, S-pool counts and shapes, the gate mapping and its
  failure on a missing question, S-live selection and the deterministic
  sheet, S-synth's unique ids, review notes and multi-blank verdicts.

## 2026-10-31 (Server package step C: P14, D3 and D11 built and tested; nothing deployed)

Report: `docs/1.4.0-server-batch0-report.md` §1–§4, §6 step C. Plan:
`1.4.0-plan.md`, Phase 3. No proxy deploy and no live prompt change (1.3.0 is
in review): the cron keeps sending prompt v2 without a check until the
measurement passes and the owner deploys.

- **[Engineering] Prompts module (design constraint).** The five system
  prompts moved byte for byte into `proxy/src/prompts.ts`, apart from the
  request builders in `anthropic.ts`; every request fingerprint unchanged by
  the move (`test/prompts.test.ts` pins that no prompt text remains in the
  builders).
- **[Engineering] P14, annotate-after-publish.** `shared_generation.ts`: the
  hourly run does one thing: the annotation of the nearest published set
  without `checkedAt` (one call per checker of the gate, `MAX_CHECKS_PER_DATE`
  2, a lease of the checkers' timeouts plus 30 s, `attempts:{date}` gains
  `checks`), else one generation as before. `shared_check.ts`:
  `ANNOTATION_GATE` (`agreement`: Opus 5.5 + Sonnet 5.5 must both propose an
  answer; `single_review`: Opus 5.5 alone), `annotateQuestion` /
  `annotateSet` (add-only: agreed alternatives, agreed moves of acceptable
  wrong answers with at least one wrong answer kept; nothing written when the
  explanation excludes the candidates or there are more than two; an
  alternative that is the original, still a wrong answer, or not plain is
  dropped; every doubt and every refusal is a finding), `isAdditivePatch`.
  The set is re-read right before the write and written only if unchanged
  and the patch additive; `checkedAt`, `checkVersion`, `checkGate`,
  `checkModels` stamped; findings to `review:{date}` (14 days). Kill switch
  `SHARED_SET_CHECK_ENABLED` (wrangler.jsonc `"true"`, tests `"false"` unless
  they turn it on). Log line `shared_set_annotation`: fixed fields and counts,
  never a text. The "write-once" rule and its test now read "two writes,
  never a third" (`proxy/README.md`).
- **[Engineering] D3.** `GENERATION_SYSTEM_PROMPT`, `SHARED_CHECK_SYSTEM_PROMPT`
  and the scoring prompt's keyboard paragraph made language-neutral;
  `SHARED_DAILY_TEST_SYSTEM_PROMPT_V3` = v2 with the neutral first sentence
  and the reported-speech time-frame sentence in rule 1 (v2 kept buildable
  for the comparison; the legacy prompt untouched, owner decision);
  `SharedPromptVersion` 1 | 2 | 3, `SHARED_PROMPT_VERSION` 3, the v3 request
  pinned (`d5c83865`), the cron's request re-pinned (`80b1fa85` →
  `2bfd39d1`), `CHECK_VERSION` 2 (`b6509a7e`). Folding:
  `foldKeyboardVariants` on the proxy now maps the eight classes of the
  report's §2.2 (full-width ASCII and ideographic space, the precomposed
  Latin letters of es/pt-BR/de/tr with ß/æ/œ, dotless i, the quotation marks
  and apostrophes `normalizeAnswer` does not straighten, NBSP and the
  zero-width and direction marks, dashes, Arabic digits and punctuation,
  the Spanish inverted marks, one trailing full-width mark), collapses
  doubled spaces and may change the length; the contract is
  `proxy/test/fixtures/keyboard_folding.json` (43 cases in nine groups, the
  Dart test reads it from B3; the old Turkish fixture cases still pass).
  Gate rule `correct_answer_not_plain` (none of the 185 live and pool keys
  fails it). The 2026-09-29 comparison's V3 test now compares against a v2
  request explicitly.
- **[Engineering] D11, proxy half.** The scoring prompt asks for `blanks`
  (one entry per blank of a fill_in_blank prompt in order, else one entry:
  index, the correct form, accepted, a one-sentence note) and `summary`
  (two sentences at most); both required in the schema;
  `scoreMaxTokensFor` (400 per item, never under 2,048, cap 8,192).
  `src/score_feedback.ts` checks the fields against the request before the
  response goes out: a count or index that does not match the prompt's
  blanks (the app's `_{2,}` rule; one entry for every other item) removes
  `blanks` and `summary` from that item; `isCorrect` is set to
  `every(accepted)` when the model contradicts its own entries; the six
  fields every client reads are otherwise untouched. Log line
  `score_feedback`: counts only.
- **[Engineering] D11, client half** (built by a forked agent from the
  report's §4.3–4.6; verified here: `flutter analyze` clean, **2171 tests
  passed**, was 2145). `BlankFeedback`; `ItemFeedback.summary` /
  `.blanks`, parsed only when the list is well formed with indexes 0 … n − 1;
  `fromJson(userBlanks:)`: an unfilled box forces its entry to not accepted
  and `isCorrect` becomes "every entry accepted" when the snapshot lines up,
  else today's rule; `scoreAnswers(blankAnswers:)` passes the B8 snapshot
  (the request is byte-identical). `error_entries.feedback_json TEXT`,
  schema **v25**, one JSON object `{summary, blanks}`, null on old rows.
  `MistakeBreakdown`: on a structured multi-blank record each row shows the
  learner's text, an arrow and the correct form (muted with a check when
  accepted, the "Corrected" green when not) and its note; a single entry's
  note replaces the paragraph; the summary renders through `FeedbackText`;
  the B10 diff is not run on a structured record; old records unchanged.
  Decisions the fork took: a verdict list that does not line up with the
  boxes renders as an old record; row spacing 10 pt with notes; VoiceOver
  labels on B8's pattern. **Not checked on a device.**
- **[Tests]** Proxy: **495 passed** (was 409 at the start of the day),
  `npm run typecheck` clean. New: `prompts.test.ts`, `score_feedback.test.ts`,
  `eval_datasets.test.ts`; annotation decision tests in
  `shared_check.test.ts` (gates, agreement, moves, the cap, the exclusions,
  the plain rule, the findings, `isAdditivePatch`); cron annotation tests in
  `shared_generation.test.ts` (one call per checker, the stamps, the review
  record, single review, the production gate, the order check-then-generate,
  the switch, the lease and the cap, a timeout, a set changed under the
  checkers, the TTLs, the log's fixed fields, no quota); D3 tests (v3
  against v2, the fixture's 43 cases, idempotence, `correct_answer_not_plain`,
  the Turkish-free prompts); D11 route tests (the schema's required fields,
  the budget, a repaired response end to end).
- **[Not done]** Steps D and E wait for the owner's labels. Commits: the
  owner's (the files per step are listed in the hand-over).

## 2026-10-31 (Cron outage: the 06:07 UTC run tailed; the running version dated; hypotheses ranked)

Read-only: `wrangler tail`, `wrangler deployments list`, `wrangler versions
list`, `wrangler kv key get`. No deploy, no KV write, no deletion.

- **[Found]** The 06:07 UTC run: `outcome: ok`, 590 ms wall, 1 ms CPU, no
  log line, no exception. Every date in its horizon (2026-10-31 … 11-03) is
  at the cap of 3 generation attempts, so the run only read KV. The paid
  attempts of a date happen at 00:07, 01:07 and 02:07 UTC on the day it
  enters the horizon (its lease stamps: the third attempt of 11-03 was at
  2026-10-31 02:07:15 UTC); their reasons are only in those runs' log lines
  (Cloudflare dashboard, Workers Logs, event `shared_set_generation`, and the
  `anthropic_failure` line's `httpStatus` / `errorType`).
- **[Found]** The code has not changed since the 2026-10-16 deploy
  (`6ad41711…`), which generated the sets of 2026-10-20 … 10-25 on
  2026-10-17 … 10-22 without a failure. The only version since is a
  **Secret Change on 2026-10-31 02:15:39 UTC** (`e8cb33cf…`, same code): a
  secret (`ANTHROPIC_API_KEY` or `APP_TOKEN`) was replaced this morning,
  eight minutes after the day's third failed attempt. So the environment
  changed around 2026-10-23, not the Worker.
- **[Hypotheses, ranked]** (1) **Key or credits:** the key the Worker held
  stopped working around 2026-10-23 (revoked, expired, a spend limit) and
  was replaced today; if so, Practice and scoring failed for every user over
  the same days, the Anthropic Console shows no usage from this key between
  2026-10-23 and this morning, and the dashboard logs show `upstream_failed`
  with `http_error` 401 or 400 (`authentication_error` /
  `invalid_request_error` for billing). (2) **Model-side rejection** of the
  cron's request only (`claude-sonnet-5-5`, adaptive thinking, `effort: low`,
  the v2 `anyOf`/`const` schema): Practice would have kept working
  (`claude-sonnet-4-6`, no thinking); the logs show `http_error` 400 with
  `invalid_request_error`, or `invalid_json_content` with
  `stop_reason: max_tokens` and ≈ 15,000 output tokens per attempt in the
  Console. (3) **The gate rejecting every set:** 27 consecutive `rejected`
  lines with the same `reason`; the least likely, since the generator and
  the gate did not change.
- **[What decides it, no code]** The owner's Console check (usage by model
  and day since 2026-10-20; the key's status), the dashboard logs for one
  of the 00:07–02:07 UTC runs, and what the 02:15 secret change was. **If
  (1):** the fix is already in place for new attempts; the blocked dates
  (2026-11-01 … 11-03, attempt records written 10-29 … 10-31, expiring
  7 days later) stay on the fallback pool unless their `attempts:*` records
  are deleted, after which the cron regenerates them within three hours; a
  KV deletion is the owner's act. **If (2):** the smallest change is in
  the request shape, decided from the error type; proposed after the logs
  are read, not before. **If (3):** the reason code names the rule.
- **[Next attempt]** 2026-11-01 00:07 UTC (03:07 local): the first
  attempt for 2026-11-04 with the new secret. A read-only tail of that run
  shows the outcome live.

## 2026-10-31 (Incident: the Worker's Anthropic key expired on 2026-10-22; nine days without AI calls; found and closed 2026-10-31)

- **[Start]** 2026-10-22. The `ANTHROPIC_API_KEY` secret of the proxy had
  been created with a 30-day expiry and expired that day. The last shared
  set published is 2026-10-25, generated 2026-10-22 00:07 UTC, just before
  the expiry; the first attempt for 2026-10-26 failed on 2026-10-23 00:07
  UTC, and every attempt since (three per date, 00:07–02:07 UTC on the day
  a date enters the horizon) failed the same way.
- **[Detection]** 2026-10-31, in two steps. The owner noticed the key had
  expired and replaced it at 02:15:39 UTC (the Secret Change version
  `e8cb33cf…`; the new key expires at the end of December 2026). The outage's
  extent was found independently the same morning while exporting the live
  sets read-only from KV for the measurement: no `set:*` after 10-25,
  `attempts:*` at the cap for 10-28 … 11-03; confirmed by a read-only tail
  of the 06:07 UTC run (nothing to do: every date at the cap) and by the
  deployment history (code unchanged since 2026-10-16; the only version
  since is the secret change).
- **[Duration]** Nine days, 2026-10-22 to 2026-10-31 02:15 UTC.
- **[Impact]** Every Anthropic call from the proxy failed: **Practice
  generation and scoring were unavailable to every user**, and the cron
  published nothing. The shared Daily Test fell to the bundled fallback
  pool for the dates **2026-10-26 … 2026-10-31** (served) and would have for
  **2026-11-01 … 2026-11-03** (already at the attempt cap at detection; see
  the fix). No public users yet: 1.3.0 is in App Store review, so the
  learners affected were the owner's own devices. **Near miss for App
  Review:** a reviewer opening Topic Practice between 2026-10-22 and 10-31
  would have seen "Something went wrong" on every attempt, and a Daily Test
  from the fallback pool, with nothing in the app to say why; a rejection
  for a non-working feature was one review session away.
- **[Root cause]** A key expiry nobody was watching, and no signal in the
  system that distinguishes "every upstream call fails" from a quiet hour:
  the cron logs each failed attempt and then stops at the cap; `/health`
  answers 200 regardless; the only visible trace was the fallback share in
  `daily_test_completed.set_source` in Firebase, which nobody looked at.
- **[Fix]** The key replaced (owner, 02:15 UTC). New attempts use it from
  the next date to enter the horizon (2026-11-04, at 2026-11-01 00:07 UTC).
  The dates still at the cap, 2026-11-01 … 11-03, are regenerated once the
  owner deletes their `attempts:*` records (the commands are in the
  hand-over; one date per hourly run, so about three hours). 2026-10-31's
  own record is left: the day is half over on the fallback pool for every
  device that opened it, and a set published now would reach only later
  readers.
- **[Prevention]** `1.4.0-plan.md` Phase 3, **P15**: `/health` reports the
  last publish date and the last upstream outcome; a distinct cron event
  after N consecutive failed attempts; a notification on it if the free plan
  offers one, else an external uptime check on `/health` plus the Firebase
  fallback share. **Owner policy:** the production key is created without an
  expiry and rotated manually; the measurement key is separate and
  short-lived. The "cron silent" finding of the morning's entries is closed
  by this one.
- **[Verified — read-only tail, 2026-10-31 07:07 UTC]** The owner deleted
  `attempts:2026-11-01` … `11-03` at 06:29–06:3x UTC. The 07:07 run made
  attempt 1 for 2026-11-01: **the Anthropic call succeeded with the new key**
  (`anthropic_usage`: 2,962 input / 1,377 output tokens, `end_turn`,
  12.2 s; `claude-sonnet-5-5`, `low`, prompt version 2), and the gate
  **rejected the set** (`fill_in_blank_missing_blank`, the generator fault
  of quality report §16.6: a fill-in question with no blank in the text the
  learner sees). No set written; attempt 2 follows at 08:07 UTC, then the
  other two dates one per hour. 7 of the 30 live sets had needed more than
  one attempt before, so one rejection is the ordinary bad day, not a second
  fault. The key incident is closed; the publication is confirmed in the
  next entry when it lands.
- **[Verified — read-only tail, 2026-10-31 08:07 UTC] `set:2026-11-01`
  published** on attempt 2 (`anthropic_usage` 2,962 in / 1,419 out,
  `end_turn`, 10.3 s; `shared_set_generation` `outcome: published`,
  `attempt: 2`). The cron is back to normal; 2026-11-02 and 11-03 follow at
  09:07 and 10:07 UTC, one per run. The dates 2026-10-26 … 10-31 stayed on
  the fallback pool, as recorded above.

## 2026-10-31 (Server package step D: the final cost table from the built request bodies; the labels in; waiting for the owner's go)

Report: `docs/1.4.0-server-batch0-report.md` §3.4a (the table, the run order,
the drop order) and §3.1 (label provenance); the measurement report
template at `docs/1.4.0-measurement-report.md`. No API call.

- **[Owner]** Labelling done 2026-10-31: `s-live/labels.csv` 100 rows (93
  `ok`, 3 `minor`, 4 `defect`: 2 `original_not_wrong`, 2
  `wrong_answer_acceptable`, 1 `multiple_answers`; `accept_also` on 31
  rows), verified to parse with every key intact; S-synth reviewed with no
  exclusions. **Provenance recorded:** the labels were written by Claude in
  the owner's Cowork session and reviewed by the owner, who confirmed every
  `defect` and `accept_also`; the measurement report states the limitation
  (labels and measured models share a model family) and keeps the owner's
  line as "rater disagreement".
- **[Engineering]** The baseline prompts kept byte for byte as
  `GENERATION_SYSTEM_PROMPT_LIVE_2026_10` and `SCORING_SYSTEM_PROMPT_LIVE_2026_10`
  (`src/prompts.ts`, never used by a route); `PracticeVariant` /
  `ScoringVariant` seams on the two builders (`buildGeneratePracticeSetBodyFor`,
  `buildScoreAnswersBodyFor`; the routes send `PRODUCTION_*`, pinned
  unchanged); `claude-haiku-5-5` priced in `matrix.ts`;
  `eval/lib/measurement.ts`: the cells (C1–C8, G-A–G-F, DT v2/v3 × six dates,
  the gate over 30 sets × 2 checkers × 2 repeats, the S-free writer), the
  grouping of answers into calls (no two answers of one question per call),
  the calibrated token estimate, the cost table, the cap logic with the drop
  order; `npm run eval -- measure --dry-run`.
- **[Result]** 1,377 planned calls; **≈ $14.9 without the scoring repeat,
  ≈ $24.8 with it**, against the $30 cap; inputs estimated at 2.33
  characters per token (calibrated on the measured v2 request, which counts
  the structured-output grammar, so an upper bound). Drop order: the repeat,
  the second gate repeat, C6, C5, the gate's Sonnet checker; the baseline is
  never dropped. Run order: generation → S-free → Daily Test check → gate
  (≈ $4.9) → **pause for the owner's S-gen / S-free labels** → scoring → the
  repeat as the cap allows → analyze → **pause for the decisions**.
- **[Tests]** Proxy **503 passed** (was 495); `npm run typecheck` clean.
  `eval_measurement.test.ts`: the routes unchanged by the seams, the live
  scoring variant byte-equal to the 2026-10 request, a thinking cell's
  shape, the calibration bound, no two answers of one question per call,
  the plan's counts per stage, every model priced, the drop order and the
  baseline kept.
- **[Not done]** No call runs before the owner's go on §3.4a. The runner's
  stages are built in step E after the go, before the first call.

## 2026-10-31 (Server package step E: the go; the scoring repeat narrowed to C1, C4, C8; stage 1 built; the production key, environment only)

Report: `docs/1.4.0-server-batch0-report.md` §3.4a (the table refreshed, the
drop order), §6 step E; `proxy/eval/data/README.md` ("Running the
measurement"); `docs/1.4.0-measurement-report.md` (the shared-key note).

- **[Decision — owner]** Go for the run as tabled, with the scoring repeat
  covering **C1, C4 and C8 only** (the production baseline, the expected
  production cell, the Haiku candidate): ≈ $17.7 in all instead of ≈ $24.8;
  the repeat drops first in the order C8, C4, C1, then the second gate
  repeat, C6, C5, the gate's Sonnet checker; the baseline is never dropped.
  **The run uses the production `ANTHROPIC_API_KEY`**, no separate key: read
  from the environment only, never written to a file, a log, a report or a
  commit; the measurement report notes that production and measurement
  spend share one key, so the Console's October/November usage includes
  about 19 USD of measurement.
- **[Engineering]** `npm run eval -- measure run [--out DIR]`
  (`eval/run.ts`): the key from `process.env` only (`.dev.vars` is not
  read); every file write and every log line goes through a check that
  refuses content containing the key; calls with two retries on 429 / 529
  / 5xx, five in flight, 600 s timeout; the cap checked before every call
  (spent + estimate × 1.25 ≤ $30, else `skipped_budget`); records
  (`records.json`, with the parsed outputs for the later analysis) and
  `progress.log` (counts and numbers only) in `eval/out/measure-<ts>/`,
  resumable by `--out`. Stage 1: generation (30) → the S-gen items read
  from the outputs (`sGenItemsFrom`, malformed entries dropped and counted)
  → the S-free writer over the D3 cells' items, targets alternating
  (`claude-sonnet-5-5`, `low`, five items per call) → the two blind sheets
  and the items into `eval/data/s-gen/` and `eval/data/s-free/` (committed
  with the labels; the cell and the writer's target only in the mapping
  files) → the Daily Test v2/v3 check (12) → the gate (120) → the stage
  report (`stage1-report.md`: per group calls, ok, failed, skipped, tokens
  and cost estimated → measured). Stage 2 (scoring, the repeat) and
  `analyze` are built during pause 1.
- **[Tests]** `eval_measurement.test.ts`: the repeat cells and their drop
  order, the item reader, the S-free selection, calls and answers, the two
  sheets (blind, deterministic, letter-prefixed keys), the stage report.
- **[Not done]** The run itself: the key is not in this session's shell, so
  stage 1 is launched where the owner exports it (`proxy/eval/data/README.md`,
  "Running the measurement"); the measured spend against the estimate is
  reported from `stage1-report.md` when it lands.

## 2026-10-31 (Measurement stage 1 run: a workspace-less key refused everything, then 177 of 177 calls ok, $4.94 against $4.92; the sheets written; paused for the labels)

Report: `docs/1.4.0-server-batch0-report.md` §3.4a, §6 step E;
`docs/1.4.0-measurement-report.md` (the key row); `proxy/eval/data/README.md`.

- **[Incident, small]** The first launch (`eval/out/measure-2026-10-31T07-57-30-575Z`)
  made 162 calls and every one came back **HTTP 400
  `invalid_request_error`** in 0.2 s with 0 tokens: nothing billed. The
  runner recorded only the error type, so the cause took a second round:
  a one-call probe (`npm run eval -- measure probe`, added then) returned
  the API's message: *"This API key is not scoped to a workspace, so this
  request must include the anthropic-workspace-id header with the ID of
  the workspace to use. Add the header, or use an API key that is scoped
  to a workspace."* The key typed into the shell was an organisation-level
  key. **Fix (owner):** a new key scoped to the Default workspace; the
  probe then answered normally. So the measurement runs on a **separate,
  workspace-scoped key after all**, not the production key; the shared-key
  note in the report template is replaced. **Harness change:** every
  `http_error` now stores the API's `message` (first 300 characters, never
  the key) in `records.json` and `progress.log`, read through
  `readApiError` with a test.
- **[Run]** Relaunched from the owner's own Terminal:
  `eval/out/measure-2026-10-31T08-04-39-515Z`, 08:04–08:13 UTC, **177 of
  177 calls ok, measured $4.94 against $4.92 estimated** (generation 30,
  S-free writer 15, Daily Test v2/v3 12, gate 120). Per group the
  estimate's inputs ran high for the generations (≈ 1,017 estimated,
  802–1,043 measured) and on the mark for the shared-set bodies; outputs
  ran low for the generations (≈ 420–580 measured against 1,100–1,500
  estimated) and high for the Sonnet 5.5 checker (≈ 2,650 against 2,000).
  No key material in any output file (checked).
- **[Sheets — owner]** `proxy/eval/data/s-gen/labels.csv`: **150 rows**
  (25 per cell: 60 `sentence_writing`, 60 `error_correction`, 30
  `fill_in_blank`; ≈ 50 min). `proxy/eval/data/s-free/labels.csv`: **75
  rows** (38 written to be wrong, 37 to be correct; ≈ 20 min). The cell
  and the writer's target are only in the `mapping.json` files. An
  optional third sheet, `s-dt/labels.csv` (the 60 questions of the twelve
  v2/v3 Daily Test sets, blind; ≈ 40 min), gives the v2/v3 check owner
  labels; without it that check rests on the gate pass rate and the
  checker findings.
- **[Not done]** Stage 2 (scoring, the repeat) runs after the labels;
  `analyze` writes the measurement report. Both built during the pause
  (next entry).

## 2026-10-31 (Measurement: stage 2 and analyze built during the labelling pause; the optional Daily Test sheet; a stage-1 draft of the report)

Report: `docs/1.4.0-server-batch0-report.md` §6 step E;
`proxy/eval/data/README.md` ("Now" and "Then"); the draft
`docs/1.4.0-measurement-report.md`. No API call in this entry.

- **[Engineering]** `eval/run.ts`: the measurement commands share one
  `MeasureRun` (the run folder, the records, the cap check before every
  call, the key-hygiene writer and logger). `measure score --out DIR
  [--dry-run]`: stage 2, refused while an S-gen or S-free row is unlabelled
  (the owner's order: labels first); the S-free truth is the owner's
  verdict; the eight scoring cells over the same calls, then the repeat in
  the order C1, C4, C8 so the drop order holds under the cap;
  `stage2-report.md`. `measure analyze --out DIR`: joins the records with
  the sheets and their mappings and writes `docs/1.4.0-measurement-report.md`
  (`eval/lib/analysis_measurement.ts`, pure): the limitation and the
  spend first; per scoring cell agreement, false "correct" of the wrong
  answers, false "needs work" of the right ones, by set and by type, the
  repeat's self-agreement; the disagreement line against C1 with who was
  right; the rater line (S-free: owner verdict vs the writer's target;
  S-live: final labels only, no rate); the keyboard classes with the
  near-miss line; D11's raw fields (presence, length, consistency,
  per-blank agreement, note and summary lengths); the generation cells
  with the owner's labels and the proxy's own checks; the Daily Test v2/v3
  gate pass per version; the P14 gate computed with the production
  `annotateSet` for both gates, precision and recall against the truth,
  findings per code, checker agreement and repeat stability, and **every
  written answer outside the owner's truth as a table for the owner to
  judge** (the go/no-go). `measure dt-sheet --out DIR` writes the optional
  blind Daily Test sheet; `eval/data/s-dt/labels.csv` (60 rows) exists.
- **[Found in the stage-1 draft]** The gate, from the 120 checks over the
  30 live sets (27 with truth): the agreement gate writes 37 accepted
  answers, 14 of the 20 on questions with truth are in it (70 % precision),
  15 of the owner's 49 accepted answers found (31 % recall); single review
  36 written, 67 % / 31 %; 23 and 22 written answers fall outside the truth
  and wait for the owner's judgment, among them the reported-speech
  "would → will" of 2026-10-04 and 10-22 (the owner kept "would" as the
  textbook form on 2026-10-04). Opus 5.5's proposals agreed with Sonnet
  5.5's on 81 %; proposal sets identical across the two repeats on 81 %
  (Opus) and 74 % (Sonnet) of 150 questions; `checker_verdict` on 95
  question-reviews, `wrong_rule` on 73. Daily Test: v2 passed the gate on 5
  of 6 dates (one `fill_in_blank_missing_blank`), v3 on 4 of 6 (one
  `fill_in_blank_missing_blank`, one `wrong_answer_count`); no language
  named in any output; inputs 2,875 / 2,913, outputs 1,488 / 1,361. Read
  as a screen, not a verdict: six sets a side.
- **[Tests]** Proxy **512 passed**; `npm run typecheck` clean. New
  `eval_analysis_measurement.test.ts`: cell metrics against a truth,
  the disagreement line, the report's limitation and rater text, the gate's
  precision, recall, findings, cost and the outside-truth list for both
  gates; `readApiError` in `eval_measurement.test.ts`.
- **[Owner — to do]** `s-gen/labels.csv` (150), `s-free/labels.csv` (75),
  optionally `s-dt/labels.csv` (60); then stage 2 in the key-holding
  shell, then `analyze` (commands in the data README).

## 2026-10-31 (Measurement run complete: 1,002 calls, $15.08; the report written; the owner's decisions open)

Report: `docs/1.4.0-measurement-report.md` (written by `npm run eval --
measure analyze` from `eval/out/measure-2026-10-31T08-04-39-515Z`); plan:
`1.4.0-plan.md` Phase 3; `1.4.0-server-batch0-report.md` §6 step E.
Nothing deployed.

- **[Run]** Stage 2 (owner's Terminal, 08:28–09:01 UTC): 825 of 825
  scoring calls ok, $10.14 measured against $12.82 estimated; the whole
  run **1,002 of 1,002 calls, $15.08** against $17.69 estimated and the $30
  cap, nothing dropped. The owner labelled all three stage-1 sheets,
  S-dt included (S-gen 137 ok / 9 ambiguous / 2 other / 1 unnatural / 1
  blank count; S-free 40 correct / 35 wrong, the writer's target overruled
  on 3; S-dt 55 ok / 1 minor / 4 defect).
- **[Results, headline]** Scoring agreement with the labels over 371
  answers: **C8 (Haiku 5.5 `low`, D3 + D11) 97.8 %**, 0 false "correct",
  3.9 % false "needs work", $0.0015 a call; C2 (Sonnet 4.6, D3 + D11)
  95.9 %; C4 (Sonnet 5.5 `low`, D3 + D11) 95.4 %; C1 (production today)
  93.3 %; the live prompt on the current models is poor on S-synth (C3
  72 %, C6 75 %, C7 77 %): the keyboard paragraph of D3 is what carries
  them. Every cell marks every near-miss wrong; false "correct" is 0–3 of
  166 wrong answers in every cell. Medium effort buys nothing over low
  (C5 = C4). The repeat agrees with itself on 97.8–98.9 %. D11's fields
  came back complete in every D3 + D11 cell (`blanks` present and the right
  length 100 %; `isCorrect` consistent 98.6–100 %; per-blank agreement on
  the multi-blank truths 91–98 %; no summary over two sentences but 1–4
  of 370). Generation: Sonnet cells 23–24 of 25 `ok`; Haiku 19 `ok` on
  the live prompt (5 ambiguous), 23 on D3. Daily Test v2 vs v3 on six
  dates: gate 5 of 6 vs 4 of 6, owner defects 1 vs 3 of 30 questions, no
  language named; a screen, six sets a side. P14 gate over the 30 live
  sets (27 with truth): agreement gate 37 written, precision 70 % (14 of
  20), recall 31 % (15 of 49), 23 outside the truth for the owner to judge
  (the reported-speech "would → will" among them); single review 36 / 67 %
  / 31 % / 22; the two checkers agreed on 81 % of Opus's proposals;
  repeat stability 81 % (Opus) and 74 % (Sonnet).
- **[Not done]** The owner's decisions (report §6): practice generation
  and scoring model and effort; D3 + D11 shipping; the P14 gate after the
  23 written answers are judged; prompt v3 (the evidence is a six-set
  screen and leans against v3; six more dates cost ≈ $0.25). The run
  folder stays out of the repo (`eval/out/` is not committed); the labelled
  sheets and the report are committed with the owner's next commits.

## 2026-10-31 (Measurement decisions: practice generator and gate set; three tested-rule filters; the second look at Haiku; v3 still open)

Report: `docs/1.4.0-measurement-report.md` §5–§7 (regenerated by
`measure analyze`); plan: `1.4.0-plan.md` Phase 3; data:
`proxy/eval/data/gate-judgments.json`, `proxy/eval/data/README.md`.
Nothing deployed.

- **[Decision — owner]** Scoring: D3 + D11 as built, effort `low`;
  candidate `claude-haiku-5-5` (C8) pending a second look;
  `claude-sonnet-5-5` `low` the fallback behind one constant
  (`PRODUCTION_SCORING`, still `claude-sonnet-4-6` until the look is done).
  Practice generation: `claude-sonnet-5-5`, `low`, the D3 prompt
  (`PRODUCTION_PRACTICE`; the practice body now thinks, 2,048 + the
  headroom). P14 gate: single review (Opus 5.5) + the weekly review
  (`ANNOTATION_GATE = 'single_review'`). Of the 23 written answers outside
  the truth none was wrong English; 17 may be written, 6 defeat the tested
  rule: the unshifted "will" on four backshift items, "will" for the
  deduction "must", and "an orange" for "a oranges".
- **[Engineering] Three decision rules** (`shared_check.ts`, run after the
  plain-key rule, each a finding): `alternative_unshifted` (a
  reported-speech item whose key carries a shifted modal or going-to form
  rejects an alternative that keeps any unshifted modal form; the
  auxiliary pairs only like for like), `alternative_defeats_rule` (a
  deduction "must", read from the explanation or hint, rejects a prediction
  form), `alternative_changes_other_words` (`error_correction`: an
  alternative that loses a word the key keeps outside its edited span). A
  first version of the third rule compared edit spans and rejected "was not
  able to find" for "could not find"; replaced by the kept-words rule before
  anything was recorded. The checker prompt is unchanged (the rules are the
  proxy's; a prompt change would be `CHECK_VERSION` 3 and a re-pin).
- **[Verified offline]** `measure analyze` applies the owner's judgments
  (`gate-judgments.json`: 17 right join the truth, 6 wrong are the go/no-go
  count) and re-runs the decision on the stored checker outputs: **all six
  judged-wrong answers are filtered**; the agreement gate would now write 29
  answers, all in the truth (recall 30 of 66); single review 27, 25 in the
  truth, recall 26 of 66, **two outside the truth and unjudged** (Sonnet 5.5
  had not proposed them, so they were never in the 23): "insisted that I do"
  (2026-09-28) and "'ve been working" (2026-10-08). The third rule also
  filtered three answers the owner has not judged: "have to wear" for
  "must wear" and "have to switch off" for "must switch off" (2026-10-08,
  10-20: the error was "must to", the alternative also swaps the modal), and
  "I have stayed at this hotel since Monday" for the key "I have been
  staying …" (2026-10-09: the key's minimal edit of "am staying" keeps
  "staying", which the alternative loses; the owner's pool corrections
  accepted the simple form in two like cases). By the owner's wording (a
  change of the tested word rather than the error) all three are
  rejections; they are listed in §5 for the owner's confirmation, and the
  third shows the rule's edge: it cannot tell a noun's number from a verb's
  aspect.
- **[Engineering] The second look** (decision 1): `measure analyze` also
  writes `second-look-C8.md` into the run folder: the 8 answers C8 marked
  "needs work" against the truth and the 21 where C8 and C1 differ, each
  with the question, the learner's answer, the truth, both verdicts and both
  explanations, an "Owner:" line to fill. No API call.
- **[Engineering] Prompt v3** (decision 4): `measure dt-more --out DIR`
  generates six more dates per version (2026-11-05 … 11-10, 12 calls,
  ≈ $0.25, the key from the environment) into the same run folder and
  writes the blind `s-dt-2` sheet; `analyze` reads both Daily Test sheets
  and now splits the owner's labels into gate-passing sets and all sets.
  **The S-dt oddities, answered:** the placeholder item (key equal to the
  original, one "placeholder" wrong answer) is v3's 2026-10-15 set, and the
  two blank-less fill-ins are v2's 2026-10-13 and v3's 2026-10-11; **the gate
  rejected all three sets** (`wrong_answer_count`;
  `fill_in_blank_missing_blank` twice). They are on the sheet because the
  sheet was built from every generated set, as E's label sheet was; the
  report's new "gate-passing sets" column is the comparison as published.
- **[Report]** §6, the cost model from this run's measured calls:
  generation $0.0078 per 5-item set, scoring $0.0015 (Haiku) or $0.0187
  (Sonnet 5.5) per 5-answer call; a 5-question session ≈ $0.009 with Haiku,
  ≈ $0.026 with Sonnet 5.5; per user per month: free ≈ $0.17 / $0.48,
  Premium light ≈ $0.28 / $0.79, Premium heavy (the cap) ≈ $1.40 / $3.97;
  1,000 users at an **assumed** mix (90 % free, 8 % light, 2 % heavy) plus
  the shared Daily Test with its check ≈ $203 / $573 a month, ceilings
  (every user on the full quota every day). The owner's own planning mix
  replaces the assumption in `COST_SCENARIOS`.
- **[Tests]** Proxy **519 passed**; `npm run typecheck` clean. New
  `shared_check_rules.test.ts` (the three rules, their non-firing cases,
  the gate choice); the measurement tests moved to the new constants.

## 2026-10-31 (Prompt v3: six more dates per version generated; s-dt-2 sheet written)

- **[Run — owner's Terminal]** `measure dt-more`, 09:26 UTC: 12 of 12 calls
  ok (2026-11-05 … 11-10, v2 and v3, the live generator), $0.24; the run
  folder stands at **$15.32**. `proxy/eval/data/s-dt-2/labels.csv`: 60 rows,
  blind (the version and date in `mapping.json`). Open: the owner labels it
  (≈ 40 min) and does the second look at C8; `measure analyze` then rewrites
  the report with both Daily Test sheets.

## 2026-10-31 (Second look done: Haiku 5.5 is the scoring model in the constant; the five gate answers right; s-dt-2 labelled)

Report: `docs/1.4.0-measurement-report.md` §2, §4, §5, §7 (regenerated);
data: `proxy/eval/data/second-look-C8.md` (the owner's verdicts),
`gate-judgments.json`; plan: `1.4.0-plan.md` Phase 3 and the P13 item.
Nothing deployed.

- **[Decision — owner]** `claude-haiku-5-5`, `low`, D3 + D11 is the
  production scoring model (`PRODUCTION_SCORING`); `claude-sonnet-5-5`
  `low` the fallback (`FALLBACK_SCORING`); one constant to swap. The
  second look: of C8's 8 "needs work" verdicts against the truth, 2 are
  C8's errors (pool fb02_3 "the"; "bouğht" misread as a tense error, as C1
  did), 1 an edge case both got wrong, 3 carry no verdict because the pool
  key is defective (fb06_2 "has the sun"; **a P13 pool correction is to
  rewrite the question so the natural answer is "gets sun"**), 1 shows C8
  inconsistent with its own nbsp verdict on a question whose "one modal
  verb" contradicts its own key, 1 is a defensible owner label both missed.
  Of the 21 differences, **C8 right on 19, C1 on 2**. Recorded in the
  report's §2: production today states a false rule ("afford takes -ing"),
  argues with itself inside an explanation, and penalises non-Turkish
  keyboard variants as spelling errors: the D3 motivation, evidenced.
- **[Decision — owner]** The five remaining gate answers are right and may
  be written ("insisted that I do the washing-up", "'ve been working",
  "have to wear", "have to switch off", "I have stayed at this hotel since
  Monday"); the kept-words rule over-filters on aspect and is kept, the
  edge recorded. `gate-judgments.json` holds 28 verdicts (22 right, 6
  wrong).
- **[Owner]** `s-dt-2/labels.csv` labelled: 55 ok, 4 minor, 1 defect,
  `accept_also` on 17; the same provenance as the other sheets.
- **[Engineering]** `measure analyze` no longer rewrites
  `second-look-C8.md` once it exists (the owner's verdicts live in it); the
  committed copy is `eval/data/second-look-C8.md`. The scoring route's
  body now thinks (budget + headroom), pinned in `index.test.ts`.

## 2026-10-31 (Prompt v2 vs v3 read on twelve dates a side; the gate confirmed clean; the commit list handed over)

Report: `docs/1.4.0-measurement-report.md` §4, §5. Nothing deployed.

- **[Result] v2 vs v3, gate-passing sets only** (the comparison as
  published): v2 11 of 12 sets passed the gate, 55 questions labelled by the
  owner **53 ok / 2 minor / 0 defect**; v3 10 of 12 passed, 50 questions
  **45 ok / 3 minor / 2 defect**. Over all generated sets: v2 57 / 2 / 1, v3
  53 / 3 / 4 (the three oddities of the morning all sit in rejected sets).
  No language named in any of the 24 outputs; v3's outputs are shorter
  (1,376 against 1,436 tokens). v3's two published defects: a deduction
  item where "should" and "will" fit as well as the key (2026-10-12,
  `modalVerbs`) and a predicted wrong answer that is acceptable ("the 9:15
  train", 2026-11-06, `articles`); neither is a reported-speech item whose
  time frame the new sentence governs, so nothing links v3's extra sentence
  to them. **Reading:** v3 leans worse on every count by one set or two
  questions, within what 50-odd questions a side can hide (two defects in
  50 against none in 55 is not a significant difference); no mechanism in
  the two changes explains the lean; the neutral wording is a 1.4.0
  requirement. The owner decides whether v3 ships with D3; the measurement
  is a screen, and the live `review:{date}` findings after P14 are the
  longer measurement.
- **[Verified offline]** With the 28 judgments applied, the P14 gate
  writes 27 answers under single review, all in the truth, none judged
  wrong, none outside; recall 28 of 71 (the truth grew by the owner's 22
  judged-right answers); agreement would write 29 / 30 of 71. Cost per set
  $0.04 (single) / $0.07 (agreement).
- **[Tests]** Proxy **519 passed**; `npm run typecheck` clean; `flutter
  analyze` clean and 2171 Flutter tests (unchanged since the D11 client
  half). `eval/out/` is ignored by `proxy/.gitignore`; the committed copies
  of what belongs in the repo are under `proxy/eval/data/`.

## 2026-10-31 (Decision: prompt v3 ships with D3, on a 14-day condition)

- **[Decision — owner]** Prompt v3 ships with D3 as built
  (`SHARED_PROMPT_VERSION = 3`), on the twelve-date screen of the
  measurement report §4. **Condition:** after the deploy, the first 14 days
  of `review:{date}` findings are compared with v2's measured rate (0
  defects in 55 gate-passing questions); if v3 is worse,
  `SHARED_PROMPT_VERSION` goes back to 2 in one deploy. Version 2 stays
  buildable (its fingerprint pin and the V2 constant remain). Recorded on
  the constant and in `1.4.0-plan.md`. No other change; the four commits
  stand as listed in the hand-over. Nothing deployed.

## 2026-11-02 (B3 and B2 Batch 0 report written and approved; B8 device check passed; B10.3 bridge rule; D11 note)

Report: `docs/1.4.0-b3-batch0-report.md`; plan: `docs/1.4.0-plan.md`
(status, B2, B3, B8, B10, D11). No proxy change, no deploy (1.3.0 is in
review).

- **[Docs]** The Batch 0 report for B3 (translation infrastructure) and
  B2 (the hint card gives the answer away), read-only: about 460
  user-visible strings in the shipped UI code plus 39 screen-reader
  labels, 93 with placeholders, 16 hand-built plurals and three English
  month-name tables; nothing in `lib/` is model-facing; the l10n
  architecture (`gen-l10n`, one ARB per locale, `context.l10n`, an
  `AppLanguage` enum, a `language_settings` row at schema v26, a Language
  row under Appearance, language-code-only resolution of the system
  locale); the RTL sites that must mirror (the hint slider, the climb
  score bar, the practice length labels, nine `centerLeft` alignments; the
  arrow icons mirror by themselves, verified in the SDK) and what stays as
  drawn (the mountain scene); a seven-batch B4 plan behind a guard test
  with a shrinking pending list; the Dart folding plan against
  `proxy/test/fixtures/keyboard_folding.json` (43 cases; applied in the
  Daily Test matcher only, never before the scorer request, which the proxy
  expects raw); `ui_language` as the resolved language, set at startup, on
  change and on a device-language change, no event; the B2 rule (example
  verbs that occur in the question removed from the Gerund vs. Infinitive
  verb-list lines; 5 of 40 bundled questions change their card, the other
  four topics never do); nine open questions.
- **[Product — owner]** All nine options approved as proposed. Order:
  B10.3, then B2 (its own commit), then B3 in three commits.
- **[Product — owner]** B8's device check passed: the per-blank rows on a
  fresh multi-blank Practice.
- **[Engineering] B10.3, the bridge rule** (`lib/utils/answer_diff.dart`).
  On the owner's device an error correction, "She finally to decide
  applying for the management position…" against "She finally decided to
  apply…", painted "decide applying" and "decided" / "apply" but left both
  "to" plain: the LCS had matched the learner's displaced "to" with the
  correction's, although the infinitive marker was the point. After the
  LCS, a matched pair is painted on both sides when, on either side, its
  token is a short function word (`bridgeWords`: to, a, an, the, of, in,
  on, at, for; or any compared word of at most `bridgeMaxLength` = 3
  letters) lying between two painted words; a run of such words ("to
  the") counts as one, and the pass repeats until nothing changes. The
  inline marks already render consecutive painted words as one strip, so
  nothing changed there. Two choices to note: bridged words do not count
  towards the noise guard's changed share (they are the same word on both
  sides, not a difference; the guard is computed before the bridge), and a
  pair whose answer token is prompt text in an assembled answer is left
  alone (D10: prompt text is never painted). Results: the device case
  paints "to decide applying" ↔ "decided to apply", one strip a side,
  share 2 of 13; case 1's "to join" ↔ "joining" leaves "a study group"
  plain; "I bought a laptop yesterday" ↔ "I bought a laptop at the store
  yesterday" keeps "a" plain; "I go to the shopping" ↔ "I went to the
  shop" closes the two-word run; "She enjoys to swim in the sea" ↔ "She
  enjoys swimming in the sea" leaves "in" plain.
- **[Tests]** `test/answer_diff_test.dart`: the device case with and
  without its prompt, the strip shape, the share, case 1's "a", the shared
  "a", the two-word run, the single-neighbour case. `flutter analyze`
  clean; **2178 tests passed**.
- **[Product — owner]** Seen on the device: on a multi-blank record a
  blank the learner got right shows no mark in "Corrected" (B10 paints
  only changes). The owner expects a per-blank ✓ / ✗ with the correct form
  beside each row: D11's structured display, already built on the client,
  live once the proxy half deploys after 1.3.0's approval. Recorded under
  D11 in the plan; no change to B10.
- **[Open]** B10.3 device re-check (owner): the record above on Results or
  in Review. Then B2.

## 2026-11-02 (1.4.0 B2: the hint card leaves out the question's own verb; awaiting the device check)

Plan: `docs/1.4.0-plan.md` B2; Batch 0: `docs/1.4.0-b3-batch0-report.md`
§7, §8 Q5 (approved 2026-11-02). No proxy change, no deploy.

- **[Engineering]** `lib/data/topic_hints.dart`: `kTopicHints` stays the
  owner's text verbatim; `kHintExampleLines` names the lines that list
  examples after a label (Gerund vs. Infinitive lines 0–2: "+ -ing", "+
  to", "Meaning changes"); `hintPointsFor(topic, questionText)` removes
  from those lines every example whose word occurs in the question text,
  whole word and case-insensitive, in any form of `hintWordForms` (the
  word, -s, -es, -ed, -d, -ing, -e dropped before -ing, the doubled final
  consonant, y → -ies / -ied, and the irregular "kept"). A line that loses
  every example keeps its label alone. `QuestionView` passes the item's
  context, instruction and hint, so the card and the slider's VoiceOver
  label (which joins the points) both change, on Daily Test and Practice.
  The card only gets shorter, so the 375 × 667 fit checks still hold.
- **[Result]** On the 40 bundled questions **six** Gerund vs. Infinitive
  cards change, not the Batch 0 report's five: that count matched exact
  words only and missed "I decided ___ (ask) for a refund" (fb05_5; the
  card listed "decide" under "+ to", a real give-away) and the "wants" in
  fb02_5. The six: day-0 q1 (avoid), fb02_5 (avoid, want, decide), fb03_3
  (enjoys), fb04_5 (avoid), fb05_5 (decide; and stop, from "stopped" in
  the scene, harmless), fb07_2 (enjoy). The other four topics' 35 cards
  are unchanged. The report's §7.1 carries the correction.
- **[Tests]** New `test/topic_hints_test.dart`: the recorded case, the six
  changed ids, the five pool cards line by line, the other day-0 cards
  unchanged, the inflections, whole words only, the label-alone line, the
  preposition line, the other topics. `topic_hint_card_test.dart`'s
  VoiceOver test now expects the card as filtered for its "I enjoy ____"
  item. `flutter analyze` clean; **2187 tests passed**.
- **[Open]** Device check (owner): day 0's first question (reset
  onboarding from the debug panel) shows "+ -ing: enjoy, finish, keep";
  B10.3's re-check from earlier today is still open too. Then B3.

## 2026-11-02 (1.4.0 B10.4: no word diff on per-blank records; awaiting the device check)

Plan: `docs/1.4.0-plan.md` B10, D11. No proxy change, no deploy.

- **[Product — owner]** From the device: on a multi-blank record the
  "Corrected" box painted the word diff against the learner's assembled
  sentence, which reads wrong: a right blank ("retaking") shows no mark,
  a misspelt one ("to recieve") paints only "receive". The learner expects
  the correct form per blank, which is D11's data and cannot be derived on
  the client. **Decision:** on records with two or more per-blank rows,
  "Corrected" renders plain; the rows stay; single-box and sentence-type
  records keep the diff. With D11's structured fields the rows get the
  correct form and a ✓ / ✗ (already built, live after the proxy deploy).
- **[Engineering]** `MistakeBreakdown`: the diff runs only when the record
  has no per-blank rows (`!perBlank`), besides the existing conditions.
- **[Tests]** `test/mistake_breakdown_test.dart`: the four-blank record
  paints nothing in "Corrected" (replacing B10's "paints only Corrected"
  test), the device's two-blank shape likewise, a single-box record with
  one per-blank entry still paints both boxes; the D11 test's old-row half
  now expects "Corrected" plain. `flutter analyze` clean; **2189 tests
  passed**.
- **[Open]** Device checks (owner): B10.4 on a multi-blank record, B10.3
  and B2 on their records.

## 2026-11-02 (1.4.0 B3, commit 1 of 3: l10n plumbing, the language setting, `ui_language`, the guard test; awaiting the device check)

Plan: `docs/1.4.0-plan.md` B3; Batch 0: `docs/1.4.0-b3-batch0-report.md`
(approved 2026-11-02, every option of §8). No proxy change, no deploy.

- **[Engineering] Plumbing.** `flutter_localizations` added and `generate:
  true` set; `l10n.yaml` writes `AppLocalizations` to `lib/l10n/generated/`
  (ignored by git, regenerated by every `pub get`, run, build and test;
  §8 Q6), with `required-resource-attributes` so every key carries the
  description B5's translation reads. `lib/l10n/app_en.arb` holds the five
  strings of the new language screen; everything else moves in B4.
  `lib/l10n/l10n.dart`: the `context.l10n` extension; `AppLanguage`
  (System default and the eight languages, each with its locale, its
  endonym, its stored value and its analytics value; one `pt` text for
  Brazilian Portuguese, analytics `pt-BR`, §8 Q1); `resolveAppLocale`
  (the device's preferred list in order, language code only, English when
  nothing matches) and `effectiveAppLocale`.
- **[Engineering] The setting.** `language_settings (id, language)`,
  schema **v26** (`CREATE TABLE IF NOT EXISTS` in `onCreate` and the
  v25 → v26 step; no row is System default; an unknown value reads as
  System default). The app root holds the choice, loads it with the theme
  and text size, resets it with "Reset local data", and gives
  `MaterialApp` the delegates, the supported locales, the locale when a
  choice is pinned, and `resolveAppLocale` as the list-resolution callback;
  a change is a root `setState`. Profile's Appearance card gets a
  **Language** field under Text size (the segmented buttons' surface,
  height and radius; the current choice and a chevron; one VoiceOver
  button "Language, System default"), opening `LanguagePickerScreen`:
  the page header ("Language", "Questions and feedback stay in
  English."), then "System default" with the resolved language under it
  ("Now: English") and each language under its own name, radio marks, a
  tap that applies and goes back (§8 Q3). The new screen reads every
  string from the ARB and is held to the guard from the start.
- **[Engineering] `ui_language`.** `AnalyticsService.setUiLanguageProperty`;
  the root sets it after the stored choice loads (or fails to), on every
  change, and in `didChangeLocales` while the locale is not pinned. The
  value is the language shown, never "system" (§8 Q4); in this build
  always `en`. `analytics-plan.md` §3, the limits table and §9 now say
  "implemented, not registered". **Owner:** register `ui_language` as a
  user-scoped custom dimension before the 1.4.0 release.
- **[Engineering] The guard** (`test/l10n_guard_test.dart`, report §4.1):
  a scanner over `lib/` that reads string literals properly (raw and
  triple-quoted strings, escapes, `${…}` interpolations with their own
  nested strings) and flags prose or any text passed to `Text(`,
  `TextSpan(text:` or a `label:` / `title:` / `hintText:`-style argument;
  comments, SQL (statements and uppercase-keyword fragments), URLs and
  asset paths, `// l10n-guard: <reason>` lines, and arguments of
  `debugPrint`, `assert`, `RegExp`, keys, analytics calls and programmer
  errors are skipped. Two bugs found and fixed while building it: a
  "no semicolon since the call" exclusion hid every string after a
  `ValueKey(` in a widget tree (now: only while the call's parentheses are
  still open), and the open-paren count did not stop when the call closed;
  both have scanner tests. Not scanned: `lib/l10n/`, the debug screens and
  previews, the day-0 and pool content (D2), the hint cards (§8 Q2), the
  generated data tables. **51 files** are on the pending list; a hit
  anywhere else fails, and a listed file that is already clean fails too,
  so the list only shrinks. Known gaps of a lexical tripwire: one-word
  labels held in lists or enum constructors (the avatar names, the medal
  tier names) are not flagged; B4 moves them anyway, from the report's
  inventory.
- **[Departures from the report]** (1) The picker offers only the
  languages whose strings exist (`AppLanguage.available`, from the
  generated supported locales): until B5 that is System default and
  English, and choosing a language without strings could only show
  English under another name; each ARB file added makes its language
  appear with nothing else to change. (2) For the same reason
  `CFBundleLocalizations` in `Info.plist` moves to B5 (iOS would offer a
  per-app language the app cannot show yet). (3) `context.l10n` falls back
  to the English strings when no delegate is in the tree, so the ~150
  widget tests that pump a screen in a bare `MaterialApp` keep working
  through B4; the app's own `MaterialApp` always has the delegate, pinned
  by `test/l10n_app_test.dart`. (4) `intl` is constrained to `^0.20.2`, not
  `^0.20.3`: `flutter_localizations` pins the SDK's 0.20.2 and the app uses
  only `NumberFormat.simpleCurrency` and `localeExists`. (5) No
  untranslated-messages file: gen-l10n cannot write it before `build/`
  exists, and B5's completeness check compares the ARB keys in a test.
- **[Tests]** New: `l10n_test.dart` (resolution, the effective locale,
  `AppLanguage`, the English fallback, the picker), `l10n_app_test.dart`
  (the delegate in the app, `ui_language` at startup and after a device
  change, a stored choice without strings, Profile → Language → English
  stored and reported), `l10n_guard_test.dart`; the v25 → v26 migration;
  `ui_language` in the analytics wrapper and limits tests; three migration
  tests pinned to version 25 now expect 26. `flutter analyze` clean;
  **2218 tests passed**.
- **[Open]** Device check (owner): Profile → Appearance → Language, the
  picker, light and dark, at Large text. Then B3 commits 2 (the folding)
  and 3 (the RTL preparation).

## 2026-11-02 (1.4.0 B3, commit 2 of 3: the client half of the keyboard folding)

Plan: `docs/1.4.0-plan.md` B3, D3; Batch 0:
`docs/1.4.0-b3-batch0-report.md` §5, §8 Q8; the proxy half:
`docs/1.4.0-server-batch0-report.md` §2.2 (built 2026-10-31, not
deployed). No proxy change, no deploy.

- **[Engineering]** `lib/utils/answer_matching.dart`: the six-letter
  Turkish table is replaced by the proxy's eight-class table
  (`KEYBOARD_VARIANT_FOLD` in `proxy/src/shared_daily_test.ts`): dotless ı;
  the precomposed Latin letters with a diacritic, `ß` → `ss`, `æ` → `ae`,
  `œ` → `oe`; four apostrophe look-alikes and six quotation marks; six
  dashes; the Arabic comma and question mark and the ideographic full
  stop; `¿ ¡` removed; the non-breaking and ideographic spaces; the
  zero-width characters, direction marks and the byte-order mark removed;
  plus the full-width ASCII and the two Arabic digit rows by range. The
  fold runs over code points (`runes`; the proxy's `Array.from`), collapses
  the spaces a mapping doubled, trims, and drops one trailing `.`, `!` or
  `?` when the input ended with a full-width or Arabic mark. The invisible
  and look-alike characters are written as `\u` escapes in the source.
- **[Engineering] The note** (report §5.2, §8 Q8): the fold can change
  length, so characters are no longer paired by position. The note names
  the learner's characters whose fold differs, in order, once each:
  `You typed "ı", "ü" — your keyboard's versions of "i", "u". Not a
  grammar mistake.`; for added characters `Your keyboard added "¡" — not a
  grammar mistake.` (an invisible mark is named "an invisible
  character"); both clauses when both happen; more than three characters
  are shown as three and "…" (a full-width answer). When the learner's
  answer has nothing to name (only a non-plain key can cause that; every
  key is plain), a general sentence. Still two sentences, so B9's
  formatter lays the composed card out as before.
- **[Unchanged on purpose]** Where the fold applies: only
  `checkDailyTestAnswer`'s keyboard-variant branch and its folded pass over
  the accepted answers. Not in B8's blank guard, not in "You wrote", not
  before the scorer request: `/v1/score-answers` takes the answer as typed
  and does not fold; the D3 scoring prompt's keyboard paragraph is what
  makes the model tolerate variants.
- **[Tests]** `test/shared_grading_fixture_test.dart` reads
  `proxy/test/fixtures/keyboard_folding.json`: the nine class names, all
  43 cases, every expected value a fixed point; the proxy suite already
  reads the same file. `answer_matching_test.dart`: the note's clauses,
  singular and plural, full-width answers and the trailing full-width
  mark, an added and an invisible mark, `ß` against `ss`, a Hangul answer
  stays wrong, a full-width accepted answer, code points over UTF-16
  units; the old non-plain-key case now expects the general sentence. New
  `plain_keys_test.dart`: every day-0 and pool key and accepted answer
  folds to itself (the gate rule's client twin). Two result-screen tests
  look for the new wording. `flutter analyze` clean; **2275 tests
  passed**.
- **[Open]** Device check (owner): a Daily Test answer typed with a
  Japanese full-width keyboard or with an accent shows "Correct" and the
  note. Then B3 commit 3 (the RTL preparation).

## 2026-11-02 (1.4.0 B3, commit 3 of 3: the RTL preparation; B3 built)

Plan: `docs/1.4.0-plan.md` B3; Batch 0:
`docs/1.4.0-b3-batch0-report.md` §3, §8 Q7. No proxy change, no deploy.

- **[Engineering] Mirrored** (start/end instead of left/right):
  - The hint slider (`topic_hint_card.dart`): the trail, the label and
    the knob are `PositionedDirectional` from the start edge; the drag
    counts towards the far end (left under RTL); the knob shows
    `keyboard_double_arrow_left_rounded` under RTL (the right-pointing icon
    has no `matchTextDirection`, so it is picked by hand).
  - The climb score bar: the fill from `AlignmentDirectional.centerStart`,
    the ticks and tier labels from the start edge.
  - The practice length labels: from the start edge, centred by half
    their width towards it, so they stay on the mirrored `Slider`'s stops.
  - The question view: the header's line alignment and the "more below"
    row (`bottomEnd`, end padding).
  - The paywall: the comparison's label cells (`fromSTEB`,
    `centerStart`) and the retry button (`centerEnd`); its corner radii
    are symmetric and stay.
  - Onboarding (2), Profile's medal retry, the result score band:
    `centerStart`. The mistake card's check icon: start padding.
  - The tab slide: `SlideTransition` gets the ambient direction, which
    negates the offset under RTL.
  - `TextPainter`s that measure interface text (the paywall's five,
    Profile's theme-segment fit, the result band) take
    `Directionality.of(context)`. The launch splash (outside `MaterialApp`,
    the brand) and the question view's two (English content) keep LTR.
- **[Engineering] English stays left to right** (§3.3): a small
  `EnglishContent` widget (`Directionality(ltr)`) wraps the question text
  and its instruction and hint lines (not the header with the type label,
  topic tag and counter), the answer field and the blank boxes, the
  mistake card's prompt, the contents of "You wrote" and "Corrected" (not
  their labels), the structured single note, and `FeedbackText`. Known
  limits for B6: the "Left blank" row text and the field's placeholder sit
  inside the LTR content and will align left in Arabic; the Review card
  excerpts and the "Also correct" lines are not wrapped yet.
- **[Stays as drawn]** The Monthly Climb scene (image, trail, camera,
  pawn, save points), the welcome screen's artwork, the brand mark,
  wordmark and splash, the medals and avatars.
- **[Tests]** New `test/rtl_test.dart` under a forced RTL `Directionality`
  (no Arabic strings until B5): the knob starts at the right end with left
  chevrons; dragging left opens the card and dragging right does not; the
  score bar fills from the right and Bronze is the rightmost label; the
  length labels are the LTR positions reflected about the slider, within
  half a point; the question text, the answer field, the mistake card's
  prompt and boxes and the feedback paragraphs are LTR while the counter,
  the "YOU WROTE" label and the surroundings are RTL; LTR unchanged.
  `tab_switcher_test.dart`: the slide mirrored under RTL. `flutter
  analyze` clean; **2284 tests passed**.
- **[Status]** B3 is built (three commits). Device checks open (owner):
  commit 1's Language screen and commit 2's folding; commit 3 has nothing
  visible in English and is checked on a device with Arabic in B6. Next:
  B4 (strings to the ARB, seven batches behind the guard).

## 2026-11-02 (1.4.0 B4.1: Shell and Profile strings to the ARB)

- **[Engineering]** App shell, Profile, Data, Credits, the AI permission screen, the avatar picker and the goal / practice-length / sort labels moved to `app_en.arb` (98 keys, English unchanged; model labels via `lib/l10n/labels.dart`, bold names via `emphasizedSpans`, the Developer section and names kept out with new guard block markers; `{count}` medals as an ICU plural; the theme-icon fit measures the widest localized label); guard pending list 51 → 42; `flutter analyze` clean, 2284 tests passed.

## 2026-11-02 (1.4.0 B4.2: onboarding strings to the ARB)

- **[Engineering]** Onboarding, Welcome and the first-launch flow moved to `app_en.arb` (31 keys, English unchanged; the privacy note and "Your data & AI" rows now functions of the strings; "Step {step} of {total}"; the number-word table gone, "Five questions a day." pinned to `DailyTestSet.questionCount` by `test/onboarding_l10n_test.dart`, since gen-l10n allows only =0/=1/=2 plural cases; the guard no longer reads an escape such as `\n` as a letter); pending list 42 → 39; `flutter analyze` clean, 2285 tests passed (one run hit a flake in `debug_panel_test`'s real-SQLite reset, green alone and in three full runs).

## 2026-11-02 (1.4.0 B4.3: the question flow's strings to the ARB)

- **[Engineering]** The question view, hint slider, session header and footer, Daily Test and Practice screens, practice launch and length sheet, both results screens, the mistake card and blank labels moved to `app_en.arb` (82 keys, English unchanged; `colouredBlanks` and `questionTypeLabel` take the strings from their callers; the keyboard-variant note is now data on the match, `KeyboardVariantNote`, rendered by `keyboardVariantNoteText` with the same sentences; the question and length counts as ICU plurals; `PracticeScreen.notSentMessage` and `MistakeBreakdown.leftBlankLabel` replaced by their keys); pending list 39 → 26; `flutter analyze` clean, 2285 tests passed.

## 2026-11-02 (Git rule change: Claude Code commits and pushes)

- **[Product — owner]** Claude Code may now run `git add` of the exact files it lists, `git commit` and `git push`; `reset --hard`, rebase, force pushes, branch deletion and anything that discards work stay with the owner. Recorded in `docs/AGENTS.md` ("Git"). B4.4–B4.7 run back to back, one commit per batch, one push at the end.

## 2026-11-02 (1.4.0 B4.4: Home, Review, weak spots, Topic Practice and the topic titles to the ARB)

- **[Engineering]** Home, the greeting, Review, the weak-spot card and screen, Topic Practice, the Premium pill, the free-practice line and `text_format`'s dates and counts moved to `app_en.arb` (93 keys, English unchanged; relative dates, frequencies, topic stats and free-practice counts as ICU plurals; the topic titles and descriptions moved off `Topic` into `topic.title(l10n)` (§8 Q2); a weak spot's "rule is its topic" check now compares the humanized slug with the humanized topic id, pinned equal to the English titles by `test/l10n_labels_test.dart`, and such a weak spot shows the translated topic title; `HomeGreeting` takes its localized forms as parameters); pending list 26 → 16; `flutter analyze` clean, 2288 tests passed.

## 2026-11-02 (1.4.0 B4.5: medals and Monthly Climb strings to the ARB)

- **[Engineering]** The medal shelf and progress card, the month card, the medal celebration, the climb card, mountain and score bar moved to `app_en.arb` (65 keys, English unchanged; the three hand-written month tables replaced by `DateFormat` in the interface locale (`monthName`, `monthYear`, `monthYearShort`; intl's bundled date symbols loaded on first use so a screen built outside the app's delegates still formats); theme names and taglines and the medal tier names moved off `ClimbTheme` and `MedalTier` into `title(l10n)` / `tagline(l10n)` / `label(l10n)`; the save point names stay as English identities (the `save_point` analytics value) with a display label from the strings; points, steps, active days and the near-miss line as ICU plurals; `MedalCelebration`'s factories take the strings); pending list 16 → 8; `flutter analyze` clean, 2288 tests passed.

## 2026-11-02 (1.4.0 B4.6: the paywall's strings to the ARB)

- **[Engineering]** The paywall, the results offer card and the legal links moved to `app_en.arb` (79 keys, English unchanged; every legal-weight string's description flags it for D6's back-translation check; `_PlanTerms` keeps the billing and trial periods as data, a count and a `PeriodUnit`, and builds "per year", "7-day", "7 days", the billing line, the button and the renewal terms from ICU plurals, so "is this the yearly plan" no longer compares an English word; plan card keys use a fixed id, not the label; the saving percent split from its label; the "one free daily practice" and "3, 5 or 10" phrasing from the strings; `openLegalLink` takes its failure message; the debug RevenueCat fixture marked with guard block markers); pending list 8 → 4; `flutter analyze` clean, 2288 tests passed.

## 2026-11-02 (1.4.0 B4.7: service errors, the carousel, avatar names; the pending list deleted)

- **[Engineering]** `ClaudeApiException` gains a `reason` (not configured, timeout, unreachable, unreadable shared set, device or global quota from the proxy's `scope`, a bare status, or the proxy's own message); `userFacingErrorMessage(error, l10n)` shows the app's sentence for a known reason and the proxy's message only as the fallback, the English sentences identical to before; the snackbar's Dismiss, the avatar carousel and the 16 avatar names (`avatar.name(l10n)`; `semanticLabel` stays the English identity), the medal detail's barrier label; the wordmark and the identity lists marked with guard block markers (29 keys); the guard's pending list (51 → 0) is deleted and `barrierLabel`, `helpText`, `errorText` join its argument list; `flutter analyze` clean, 2288 tests passed.

## 2026-11-02 (1.4.0 B4 finished: the device pass)

B4.1–B4.7 committed one by one and pushed together (hashes in the next entry's report). `lib/l10n/app_en.arb` holds 477 keys; the guard fails on any hard-coded interface text in `lib/`; every batch kept English output unchanged (the tests that find widgets by their English text pass unchanged, plus per-batch checks that every pre-move string is in the ARB or deliberately kept).

- **[Open — owner] One device pass** (English, light and dark, Large text on one screen at least): onboarding (reset it from the debug panel: Welcome, both steps, "Your data & AI", the name card), day 0's Daily Test to its results and the Welcome badge's celebration; Home (greeting with the name, the Daily Test card before and after, the topic strip, the weak spots, the Monthly Climb card's plaque, month and steps chips); a Daily Test with a full-width or accented answer (the keyboard note) and a multi-blank question (the hint slider, "— no article", the blank boxes); Topic Practice → the length sheet ("Start 5 questions") → a practice session → results (score band, mistake cards, the offer card on a free account); Review (the daily practice card, the suggested focus, the sort menu, a weak spot's screen with "Saved feedback" and "Recent mistakes"); Profile (medals with "In progress", the progress card, a month's medal detail, Appearance with Language, Data, Credits, the legal links); the paywall from Home (plan cards with trial and renewal lines, Compare Free & Premium, Restore); the month card from the debug panel; an offline practice attempt (the "Couldn't reach the practice service" snackbar). What to look for: no missing or changed English text, no `null`, no raw key, nothing cut off that was whole before.

## 2026-11-02 (1.4.0 B5 Batch 0 report written; waiting for the owner)

- **[Docs]** `docs/1.4.0-b5-batch0-report.md`, read-only: the translation method (key by key from `app_en.arb` and its descriptions; feature names, the brand and fixed names verbatim), one language per commit in the order tr, de, es, pt, ja, ko, ar; the back-translation check on 83 keys (the 32 flagged in B4 and 51 that complete the AI permission screen, "Your data & AI", the Data screen's AI card and the paywall) by a subagent that sees only the target strings, one table per language in `docs/translations/`; the 31 plural keys and Arabic's six categories; Turkish suffixes, German and Arabic agreement around placeholders; the code's fixed concatenations and list separators; register per language; Latin digits for Arabic dates; the 13 length-sensitive sites and a layout test per locale at 320 × 568 and Large (with the limit that Nunito Sans has no CJK or Arabic glyphs in tests); the completeness test (same keys and placeholders, Arabic plural forms, names verbatim, no value left in English but an allowlist, a script check for ja/ko/ar); `CFBundleLocalizations` after the last language; the owner's device check. Eight open questions. No code, no translation.

## 2026-11-02 (1.4.0 B5: Batch 0 approved; the groundwork and Turkish; paused for the owner's read)

Plan: `docs/1.4.0-plan.md` B5; Batch 0: `docs/1.4.0-b5-batch0-report.md` §8 (decisions recorded there).

- **[Product — owner]** Every option of §8 approved, with one change: **Japanese and Korean use the name honorific**, "{name}さん" and "{name}님", wherever the learner's name is addressed. **Why:** both markets expect it; a bare name reads rude or odd. One pause added: after Turkish, for the owner's read.
- **[Engineering] Groundwork.** Two keys: `listSeparator` (", "), now used by the paywall's "3, 5 or 10" and the three VoiceOver lists, and `greetingName` ("{name}"), the addressed name, passed into the greeting on one line and on two (`HomeGreeting.addressedName`) and into onboarding's "One more thing"; dates through `DateFormat` with `useNativeDigits = false` (Latin digits in every language, §8 Q4). `test/l10n_completeness_test.dart`: the same keys as English and values only, the same placeholders (ICU argument names, not plural case bodies), plurals stay plurals, Arabic's six plural forms, the feature names, brand and fixed names verbatim ("Review" only where the description calls it the feature, since it is also an English verb), no value left in English but an allowlist with reasons, a script check for ja/ko/ar, the picker offers exactly the shipped languages, each translation loads. `test/l10n_layout_test.dart`: the 13 fixed-width sites (bottom navigation, Profile's segmented buttons and language field, the hint slider label, the Premium pills, the paywall's plan cards and stacked comparison, the climb plaque and chips, the score bar's tier labels, the medal shelf's month labels, the question header, the length sheet's button, the greeting) at 320 × 568 and Large in every Latin-script language, failing on a layout exception or a one-line label wider than its box; a self-check proves it catches a cut label. The B3 picker tests now follow the shipped languages instead of "English only".
- **[Translation] Turkish** (`lib/l10n/app_tr.arb`, 479 keys, values only): "sen", friendly; feature names in English with an apostrophe before a suffix ("Daily Test'e başla"); no case ending ever attached to a placeholder; "yapay zekâ" for AI; prices as "{price} / {period}", "%{percent} tasarruf". Completeness and layout tests pass; every fixed site fits at 320 pt, Large.
- **[Back-translation]** `docs/translations/back-translation-tr.md`: the 83 keys, back-translated blind by a subagent that saw only the Turkish; same-model-family caveat stated. 79 matched on the first pass; four revised and back-translated again: `dataAiWhat` (an ambiguous scope: the learner seemed to write the questions too), `dataAiOff` ("ask for permission" → "permission is required"), `dataAiDailyTestNote` (a stray "too"), `paywallBilledEvery` ("every 3 months" phrased as "at 3-month intervals").
- **[Tests]** `flutter analyze` clean; **2321 tests passed**.
- **[Open — owner]** Read `app_tr.arb` (and sign off the back-translation table). Then de, es, pt, ja, ko, ar, one commit each, and `CFBundleLocalizations` last.

## 2026-11-02 (1.4.0 B5: the owner's decisions from the Turkish device pass)

- **[Product — owner]** (1) Turkish onboarding asks "Neden İngilizce öğrenmek istiyorsun?". (2) **Topic titles stay English** in every language (Gerund vs. Infinitive, Modal Verbs, …): they name English grammar points and match the hint cards and the questions; descriptions are translated; reverses B3's Batch 0 §8 Q2 on titles. (3) **Feature names are translated** from now on, the same word every time; only the brand stays (GrammarLens, Premium); Turkish: Günlük Test, Konu Pratiği, Aylık Tırmanış, Tekrar (the tab, the screen title, every mention); reverses D6's feature-name rule; **why:** the names are functions, not brands, and "Review" or "Daily Test" carry no meaning for a learner in the other six languages. (4) The paywall copy stays as it is in B5; "paywall copy, all languages" goes into Phase 6 (the three benefit lines read flat in English and Turkish; revisit with conversion data). (5) Device observation: the question instructions generated with the questions stay English, as D2 decides.
- **[Engineering]** `app_en.arb`'s descriptions carry the new rule (the four `feature*` keys, the 29 descriptions that cited the old one, the topic titles); `app_tr.arb` updated (35 values); `test/l10n_completeness_test.dart`: the verbatim check covers the brand (and still the names of others the text must name exactly: Anthropic, Claude, Figma Community, IELTS, TOEFL, since the consent text names the recipient), a new check that each language calls every feature by its `feature*` word wherever the English names it, the topic titles on the same-everywhere list instead of the feature names; `plan` D6 and D2, the Batch 0 report, Phase 6. The nine changed Turkish strings in the back-translation set were back-translated again, blind, all matching (`docs/translations/back-translation-tr.md`).
- **[Engineering]** Debug panel: **Preview onboarding** (debug and profile builds, owner item 6): the real Welcome and onboarding screens, data sheet included, with no storage or analytics service, so nothing is saved or sent and first launch is untouched; finishing or leaving returns to the panel (`lib/screens/onboarding_preview.dart`, `test/onboarding_preview_test.dart`, `docs/development.md`). Added before German so the owner can read onboarding in each language as it lands.

## 2026-11-02 (1.4.0 B5: German)

- **[Engineering]** `app_de.arb`, 479 keys, "du"; feature names Tagestest, Themenübung, Monatsaufstieg, Wiederholung; topic titles English. The blind back-translation (`docs/translations/back-translation-de.md`) found the trial lengths without a singular ("1 Wochen"): they are ICU plurals now, and `test/l10n_completeness_test.dart` lets a translation add a plural the English does not need (never drop one); `test/l10n_test.dart` pins the one-unit forms. 74 of 83 matched first time, nine revised. Completeness and layout tests (320 pt, Large) pass for German.

## 2026-11-02 (1.4.0 B5: Spanish)

- **[Engineering]** `app_es.arb`, 479 keys, "tú", neutral Latin American; feature names Test diario, Práctica por temas, Ascenso mensual, Repaso; topic titles English. The blind back-translation (`docs/translations/back-translation-es.md`) found the proposed "Prueba diaria" colliding with the free trial ("prueba gratuita"), so the Daily Test is "Test diario"; prices read "cada {period}", since "por 3 meses" reads as a one-off. 66 of 83 matched first time, seventeen revised. Trial lengths are plurals, as in German.

## 2026-11-02 (1.4.0 B5: Portuguese)

- **[Engineering]** `app_pt.arb`, 479 keys, Brazilian Portuguese, "você"; feature names Teste diário, Prática por tema, Escalada mensal, Revisão; topic titles English. The free trial is "período grátis", not "teste grátis", so it does not share the Daily Test's word (the collision the Spanish check found). Blind back-translation (`docs/translations/back-translation-pt.md`): 78 of 83 matched first time, five revised. Completeness and layout tests (320 pt, Large) pass.

## 2026-11-02 (1.4.0 B5: Japanese)

- **[Engineering]** `app_ja.arb`, 479 keys, です・ます, the name addressed as "{name}さん" through `greetingName`; feature names デイリーテスト, トピック練習, 月間クライム, 復習; topic titles English; `listSeparator` "、". Blind back-translation (`docs/translations/back-translation-ja.md`): 71 of 83 matched first time, twelve revised (scope of "you entered", who asks for permission, "improve the app", full です・ます sentences). The completeness test passes, the script check included; the layout test does not cover Japanese script, so overflow at 320 pt and Large text is for the device pass.

## 2026-11-02 (1.4.0 B5: Korean)

- **[Engineering]** `app_ko.arb`, 479 keys, 해요체, the name addressed as "{name}님" through `greetingName`; feature names 데일리 테스트, 주제별 연습, 월간 등반, 복습; topic titles English. Particles after placeholders are avoided or fitted to the fixed text they take. Blind back-translation (`docs/translations/back-translation-ko.md`): 76 of 83 matched first time, seven revised, among them a real particle error ("문제을") and "{period}마다", which broke on one-unit periods and is now a label. The completeness test passes; the layout test does not cover Korean script, so overflow is for the device pass.

## 2026-11-02 (1.4.0 B5: Arabic)

- **[Engineering]** `app_ar.arb`, 479 keys, Modern Standard Arabic, masculine generic; every plural message has zero, one, two, few, many and other; Latin digits (a new test in `test/l10n_test.dart` checks month-and-year dates in every shipped language); feature names الاختبار اليومي, تدريب الموضوعات, التسلق الشهري, المراجعة, never after the merging preposition لـ, so the one-name check holds. Blind back-translation (`docs/translations/back-translation-ar.md`): 75 of 83 matched first time, eight revised, among them a definiteness error in "Continue with the {plan} plan" (the plan names are definite now). The completeness test passes; the layout test does not cover Arabic script, so overflow and the mirrored layout are for the device pass and B6.

## 2026-11-02 (1.4.0 B5: iOS localizations)

- **[Engineering]** `ios/Runner/Info.plist` gets `CFBundleLocalizations` (en, ja, ko, es, pt-BR, tr, ar, de), so iOS offers GrammarLens's language under Settings → GrammarLens → Language; Xcode's `knownRegions` lists the same. A test in `test/l10n_test.dart` pins the eight shipped languages across the delegate, the picker and the plist (pt as pt-BR). Added after the last translation, as the Batch 0 report planned, so iOS never offered a language without strings.

## 2026-11-02 (the stalled real-SQLite debug-panel test)

- **[Engineering — diagnosis]** "in the app (real SQLite) the reset brings the app back to Welcome" (`test/debug_panel_test.dart`) failed or stalled in two full-suite runs and never alone. Both hypotheses held, as two separate defects:
  1. **A race in the reset (the app).** `StorageService.resetAllLocalData` closed the connection, then deleted the file. A read that arrived in between (Profile's loads still running when the reset starts) reopened the file, and the delete then closed that new connection under it: "This database has already been closed". `test/storage_reset_race_test.dart` reproduces it on the old code every time (reads issued during the reset, 20 rounds). Fix: while the reset runs, `_database` waits for it, so a read opens the fresh database afterwards. Debug-only path (the reset is not in release builds).
  2. **A zone-bound connection (the test).** After the reset the app reopens the database inside the widget test's fake-async zone; that connection's internal futures belong to that zone. The test's last line read it from `runAsync` (real async), which waits on fake-zone microtasks nobody flushes: a stall, depending on whether the connection's lock was held at that moment. A first fix that closed the storage from a tear-down `runAsync` turned it into a stall every run (three runs, ten minutes each), which confirmed it. Fix: each test closes the app's connection in its own zone while pumping (`closeInZone`) and checks the file through a fresh connection; the wait for Welcome polls (up to 10 s) instead of a fixed real-time budget. `StorageService.close()` added (`@visibleForTesting`).
- **[Engineering — check]** Ten runs of the file under CPU load and two full-suite runs chained after `flutter analyze` (the setting of both failures), each under a watchdog: 10 of 10 file runs passed (14 s each), both suites passed (2407 tests, 84 s); no stall, no failure. Not quarantined; the earlier "known flake" note is closed.

## 2026-11-02 (Proxy deployed: D3, D11, P14; the non-expiring key; P15 moved after launch)

1.3.0 build 6 was approved by App Review on 2026-11-02 (release manual, not yet pressed), which ends D7's deploy freeze.

- **[Release — checklist]** Provenance: `main` at `7098555`; the last commit touching `proxy/` is `0fcfed3` (2026-10-31); the 2026-10-16 deploy (`6ad41711…`) was built from `c75dd6d`. Production values shipped: `SHARED_PROMPT_VERSION` 3 (was 2); `PRODUCTION_SCORING` `claude-haiku-5-5` low, D3 + D11 (was `claude-sonnet-4-6`, the live prompt); `FALLBACK_SCORING` `claude-sonnet-5-5` low, D3 + D11; `PRODUCTION_PRACTICE` `claude-sonnet-5-5` low, D3 (was `claude-sonnet-4-6`); `SHARED_GENERATOR` `claude-sonnet-5-5` low (unchanged); `ANNOTATION_GATE` `single_review` (Opus 5.5); `SHARED_SET_CHECK_ENABLED` "true" (new; absent on the live version, so off until now); `SHARED_DAILY_TEST_ENABLED` "true", `GLOBAL_DAILY_LIMIT` 300 and `DEVICE_DAILY_LIMIT` 15 unchanged. The live version's vars matched `wrangler.jsonc` (no dashboard edit overwritten). The 1.3.0 client stays compatible: the D11 scoring schema still requires every field build 6 reads (`itemId`, `isCorrect`, `correctedAnswer`, `explanation`; `errorType` and `rule` optional), and build 6's `ItemFeedback.fromJson` reads by key, so `summary` and `blanks` are ignored. **The legacy `/v1/generate-daily-test` route is untouched:** its request body, built under `c75dd6d` and under `HEAD` for counts 1–10, is byte-identical (`claude-sonnet-4-6`, the same prompt and schema), and its validation, quota, `callAnthropic` and legacy filter are unchanged. Its removal stays a separate item.
- **[Release — owner] Secret:** a new non-expiring production `ANTHROPIC_API_KEY`, set by the owner in his own Terminal (`npx wrangler secret put ANTHROPIC_API_KEY`; the key never passed through the session): Secret Change version `17dc11c8-d282-40d5-8f45-ff4d7c0dc74d`, 2026-11-02 18:09:41 UTC. `APP_TOKEN` unchanged (it must match build 6). The old key (expiring end of December) is the owner's to revoke after the smoke test.
- **[Release] Verified before deploy** from `main`: `npm ci`; `npm test` 519 passed (20 files); `npm run typecheck` clean (worker and eval); `wrangler deploy --dry-run` 94.39 KiB / 23.83 KiB gzip.
- **[Release] Deployed** with `npx wrangler deploy` from `main` at 2026-11-02 18:10 UTC: **Worker version `18d87c6b-5f7b-4290-a08b-f07a32565511`**, custom domain `api.ahmettayfur.com`, cron `7 * * * *`.
- **[Decision — owner] P15 is not in this deploy:** it becomes its own item after launch, with its own Batch 0; the plan line that said it ships with D3/D11 is corrected. `/health` stays the plain 200 until then.
- **[Verified — read-only]** `GET /health`: 200, `ok`. `GET /v1/shared-daily-test/2026-11-02` without the app token: 401 `unauthorized` (the route is up and enforces the token; the token is a build-time value, not held by the session, so the authenticated read is the device smoke test's); `set:2026-11-02` in KV: 5 questions, prompt version 2 (generated before the deploy). Every date of the horizon (11-02 … 11-05) was already published with v2, so the **first v3 set is 2026-11-06**, generated from 2026-11-03 00:07 UTC.
- **[Verified — tail of the 19:07 UTC run]** `outcome: ok`, 6 ms CPU, 19.6 s wall, no exception. The P14 step ran for the first time: `check_shared_daily_test` (Opus 5.5) 2,694 in / 1,418 out, `end_turn`, 18.5 s; `shared_set_annotation` for 2026-11-02 `outcome: annotated`, `single_review`, `check_version` 2, `added` 0, `moved` 0, `findings` 6. KV: `review:2026-11-02` written (`wrong_rule` 2, `checker_verdict` 2, `explanation_excludes_alternative` 1, `original_not_wrong` 1; nothing written to the set), `set:2026-11-02` stamped `checkedAt` 19:07:15 UTC, `checkVersion` 2.
- **[Next — owner]** Step D: the smoke test on TestFlight 1.3.0 build 6 (a Topic Practice or weak-spot session scored by the new proxy, a Daily Test answer with a keyboard variant, Restore Purchases), then Release in App Store Connect.

## 2026-11-02 (1.3.0 released; the 14-day v3 watch opened)

- **[Release — owner] Smoke test on TestFlight 1.3.0 build 6 passed**, against proxy version `18d87c6b`: the Daily Test and a Topic Practice session scored by the new proxy without issues (the structured feedback arrived and build 6 rendered it as before); a dotless-ı answer ("wrıting") was accepted with the keyboard note; Restore Purchases reported no previous purchases.
- **[Release — owner] 1.3.0 released 2026-11-02:** Release pressed in App Store Connect on the day of the approval at **22:35 local (19:35 UTC)** (manual release). Build 6 (`1.3.0+6`), Worker version `18d87c6b-5f7b-4290-a08b-f07a32565511`. Recorded in the roadmap's version table and its 1.3.0 checklist.
- **[Watch — opened] The 14-day v3 watch** (the condition in `SHARED_PROMPT_VERSION`'s comment, owner 2026-10-31): the first 14 v3 sets, **2026-11-06 … 2026-11-19** (2026-11-06 is the first date generated with prompt v3; it enters the horizon at 2026-11-03 00:07 UTC), are compared with v2's measured rate, **0 defects in 55 gate-passing questions** (`1.4.0-measurement-report.md` §4). Inputs: each date's `review:{date}` findings from the single-review gate, the weekly review, and the owner's reading of any question flagged; a defect is a question the owner judges defective in the published set. **If v3 is worse, `SHARED_PROMPT_VERSION` goes back to 2 in one deploy** (version 2 stays buildable). **Threshold (owner, 2026-11-02), so the review is mechanical:** over the 14 v3 sets (about 70 questions), **2 or more owner-confirmed defects → `SHARED_PROMPT_VERSION` back to 2 in one deploy; exactly 1 → the watch is extended by one week (the sets 2026-11-20 … 11-26, reviewed 2026-11-27); 0 → v3 stays.** Reviews due 2026-11-13 (sets 11-06 … 11-12) and **2026-11-20** (the decision, after the 11-19 set). Phase 6 carries the item.
- **[Docs]** `1.4.0-plan.md` Phase 6: the post-launch checklist (owner's items, dated), with the v3 watch and the old key's revocation added.

## 2026-11-02 (Owner decisions: the v3 watch threshold; the widget to 1.5.0)

- **[Product — owner] The v3 watch threshold**, so the reviews are mechanical: over the 14 v3 sets, 2 or more owner-confirmed defects → revert to v2 in one deploy; exactly 1 → one more week; 0 → v3 stays. Written into the watch entry above and the plan's Phase 6.
- **[Product — owner] B7, the home-screen widget, moves out of 1.4.0 to 1.5.0**; D5 carries over unchanged. 1.4.0 ships the seven languages, the B8–B10 question-flow work, B2, the D11 client half and the audit fixes. Updated: the plan's status line, D5 and Phase 2; the roadmap's version table (the widget out of the 1.4.0 row, a 1.5.0 row added).
- **[Release — owner]** The release time: Release pressed at 22:35 local (19:35 UTC) on 2026-11-02; added to the release entry above and the roadmap.

## 2026-11-03 (Post-launch housekeeping: README to 1.3.0, the marketing folder, the App Store page findings)

Docs and assets only. No app code, proxy or config changed.

- **[Docs]** README: the App Store badge and link at the top; status "1.3.0 — live since 2026-11-02"; the hero and frames are now the 1.3.0 App Store set (`screenshots/1.3.0/readme/`: hero from store frames 01–03, frames 04–08 at 600 px, store order and captions; how they are made in `screenshots/1.3.0/README.md`); the 1.2.0 hero and frames moved into a "Previous version: 1.2.0" block above 1.1.0 and 1.0.0. Version history: 1.3.0 live since 2026-11-02, 1.0.0 never released. Decision 2's cost line gains the measured per-session cost with Haiku 5.5 scoring (≈ $0.009 per 5-question session, offline run of 2026-10-31, list prices, not real users; `1.4.0-measurement-report.md` §2, §6). Decision 3 now says P14 is live (single review, ≈ $0.04 per set; offline precision 27 of 27, recall 28 of 71), so most right alternatives are still graded as wrong.
- **[Repo cleanup]** `screenshots/1.2.0/marketing/` (untracked): the final launch artwork, version 5 (the last revision; no record names a final), moved to `screenshots/1.2.0/marketing-final/` with a README: `grammarlens-launch-v5-three-iphone17promax-warm.png` (1729 × 910) and `grammarlens-launch-v5-three-iphone17promax-warm-og-1200x630.jpg`. Nothing deleted by Claude. **The owner's delete list** (all in `screenshots/1.2.0/marketing/`, untracked, ≈ 5.5 MB): `generation-prompt-v4.txt`, `generation-prompt-v5.txt`, `generation-prompts-v2-v3.txt`, `grammarlens-launch-v2-midnight.png`, `grammarlens-launch-v2-midnight-og-1200x630.jpg`, `grammarlens-launch-v3-progress.png`, `grammarlens-launch-v3-progress-og-1200x630.jpg`, `grammarlens-launch-v4-three-iphone17promax.png`, `grammarlens-launch-v4-three-iphone17promax-og-1200x630.jpg`; then the empty folder.
- **[Findings — owner]** Four findings on the live App Store page, recorded in `1.4.0-plan.md` Phase 4 (and a closing check in Phase 5): the age rating questionnaire to be answered again (13+ from "infrequent contests" looks wrong; 4+ if the answers allow); the Support URL to be checked; Mac and Apple Vision availability off until tested (the page shows "Designed for iPad. Not verified for macOS."); the "Sixteen study buddies" claim checked: build 6 and `main` have 16 avatars (`Avatar.count`), all selectable, so it holds.
- **[Open]** The owner's deletes above; the README badge image to be checked on GitHub (Apple's badge server could not be reached from the session).

## 2026-11-03 (1.4.0 B5 device pass and B6 closed, no fixes)

Docs only.

- **[Device check — owner] The language device pass on the iPhone 14 Plus passed for all seven languages:** Turkish read in full; German, Spanish and Portuguese with no raw keys and no overflow; Japanese and Korean with no overflow; Arabic mirrored correctly, with the English content left to right. The debug panel's Preview onboarding was used for each language.
- **[Decision — owner]** B6 (the Arabic RTL pass and the narrow-screen / large-text checks) is closed with no fixes needed; B3's RTL preparation is checked with it.
- **[Docs]** `1.4.0-plan.md`: B5's device item done, B6 ticked; Phase 6's repo cleanup ticked (the owner deleted `screenshots/1.2.0/marketing/`). Roadmap: a B5/B6 entry under "1.4.0 (planned)" and a note on B3's RTL commit.
- **[Open]** B5: the owner's sign-off on the seven back-translation tables is not recorded.

## 2026-11-03 (1.4.0 release prepared: version 1.4.0+7, steps and What's New drafts; not built)

No IPA built and nothing uploaded: the owner builds.

- **[Release]** `pubspec.yaml` `1.3.0+6` → `1.4.0+7`. *Why 7:* the highest build in App Store Connect is 6 (`1.3.0+6`, live). Checked: the version lives only in `pubspec.yaml` (`Info.plist` reads `$(FLUTTER_BUILD_NAME)` / `$(FLUTTER_BUILD_NUMBER)`; no test or `lib/` file pins it); `config/prod.json` has `PROXY_BASE_URL`, `APP_TOKEN` and `REVENUECAT_API_KEY` set (values not printed); `ITSAppUsesNonExemptEncryption = false`; Flutter 3.44.6.
- **[Docs]** `docs/1.4.0-release-steps.md`: the open items that block Submission; the build (`flutter pub get`, `flutter analyze`, `flutter test`, `./scripts/preflight.sh`, `flutter build ipa --release --dart-define-from-file=config/prod.json`); reading version and build from the archive's `Info.plist`; `./scripts/release_ipa_check.sh` on the IPA; `CFBundleLocalizations` in the bundle; Transporter; the App Store Connect checklist for a localized update (version 1.4.0, eight localizations, the four page findings, App Review); What's New drafts in the eight languages from the ARB terms (AI drafts, not native-reviewed). Plan Phase 5's version item ticked; roadmap's "1.4.0 (planned)" line updated.
- **[Open — owner]** The build and upload; the items in the steps file's §0 (device checks for B1–B4 and B10.3/B10.4, the back-translation sign-offs, `ui_language` in Firebase, the Phase 5 checks); Phase 4's localized screenshots and descriptions.

## 2026-11-03 (Release-steps ticks; back-translation sign-off; B5 closed)

Docs only.

- **[Product — owner]** `ui_language` is registered in Firebase as a user-scoped custom dimension.
- **[Device check — owner]** Passed on 2026-11-02/03: B2 (the hint card), the Language screen and the keyboard note (B3), the B4 English pass and B10.4. *(The owner's update of 2026-11-03; the earlier dated entries for these items still end with "[Open] device check".)* To be seen on build 7: B10.3 and B1's audit items. Ticked in `1.4.0-release-steps.md` §0.
- **[Product — owner] Back-translation sign-off:** all seven tables approved as they stand; every revised row matched on its blind second pass; the same-model-family caveat stays. "Owner sign-off: done 2026-11-03" added to each `docs/translations/back-translation-*.md`. **B5 closed** (plan ticked; roadmap's B5/B6 entry and the release steps updated).

## 2026-11-03 (The debug-panel real-SQLite test stalled again under load: the remaining cause, fixed)

- **[Found — owner]** In the owner's full `flutter test` run on 2026-11-03 (machine under load), "in the app (real SQLite) the reset brings the app back to Welcome" (`test/debug_panel_test.dart`) hung for over four minutes; alone with `--timeout 90s` it passed. The 2026-11-02 fix did not hold under load.
- **[Reproduced]** The test file under 12 CPU-burning processes, with step markers: **2 of 4 runs stalled**, both after the app's connection was "closed" and before the test's fresh read of the file returned. `flutter test --timeout 120s` did not end the stall (a 300 s watchdog did), so a `@Timeout` would not have turned it into a failure.
- **[Cause]** `StorageService.close()` and `resetAllLocalData()` closed only a connection that had finished opening. After the reset the still-mounted app reads again; if that open was still in flight when the test closed the storage, `close()` closed nothing, and the open then completed in the widget test's fake-async zone. sqflite takes a per-path lock for every `openDatabase` and `deleteDatabase` (`sqflite_common` `factory_mixin.dart`), so the test's fresh connection (from `runAsync`) or the next test's `setUp` delete waited on a fake-zone open nobody pumped. Load makes the Welcome wait end sooner, so the open is more often still in flight.
- **[Fix — app]** `StorageService` keeps the open in flight (`_opening`); `close()` and `resetAllLocalData()` wait for it before closing, so nothing they ran past stays open. Concurrent first reads now share one open (sqflite returned the same instance before; no behaviour change). `isOpen` added (`@visibleForTesting`). Production reads are otherwise unchanged; `close()` is test-only and the reset is debug-only. *(Correction, 2026-11-03: this fix (`8d4183b`) is **not in build 7**, which the owner built from `c37757a` before it was committed; the session's report said it would be. Next entry.)*
- **[Fix — test]** The two real-SQLite tests unmount the app before closing; `closeInZone` closes until the storage stays closed across a pump (work the app queued before unmounting can reopen it), at most ten rounds; the fresh read of the file runs in the test's zone too. Every wait on the database is bounded (about 12 s) and fails with a reason instead of hanging.
- **[Tests]** `test/storage_reset_race_test.dart`: "close() while an open is in flight leaves nothing open" and "a reset while an open is in flight leaves nothing open" (20 rounds each); **both fail on the old code** (round 0: a connection still open after `close()`), pass with the fix.
- **[Checked]** Under the same load: the test file **12 of 12** runs passed (15–20 s each); **two full suites after `flutter analyze`** (clean), **2409 tests passed** each, 170 s and 169 s; no stray test processes. Not quarantined, no skip, no load flag: not needed.

## 2026-11-03 (Build 7 built and uploaded; its source commit; the fix not in it)

- **[Release — owner]** Build 7 (`1.4.0+7`) built and uploaded to TestFlight on 2026-11-03 at about 01:54 local. `release_ipa_check.sh` on the IPA passed: version 1.4.0, build 7; the control string found; none of the four developer-tool strings found.
- **[Release — source]** From the git history and the artifacts: the archive is dated 01:52:32 and the IPA 01:53:06; the last commit before them is **`c37757a`** (01:47:16), so build 7 is `main` at `c37757a` (the owner builds in this checkout). The owner's note puts it before `c37757a`; `c95258e` and `c37757a` are docs only, so the app code is the same either way: `lib/`, `ios/`, `assets/` and `pubspec.yaml` are unchanged from `3c7a4f9` (the version bump) through `c37757a`. The one uncommitted change at build time was temporary debug output in `test/debug_panel_test.dart`, not compiled into the app; `lib/services/storage_service.dart` was edited about 02:00.
- **[Release — scope]** **The `StorageService` open/close fix (`8d4183b`, 02:12) is not in build 7.** Acceptable: `close()` is test-only (`@visibleForTesting`), `resetAllLocalData()` is debug-only (a no-op in release builds), and the shared first open is behaviour-neutral (sqflite returned the same instance per path before). It ships in the next build if Phase 5 needs one, otherwise in 1.4.1.
- **[Release — owner, lessons]** The first archive failed with the Crashlytics upload-symbols script missing until the Swift packages were resolved: `cd ios && xcodebuild -resolvePackageDependencies -workspace Runner.xcworkspace -scheme Runner && cd ..` before `flutter build ipa`. Flutter's App Settings Validation prints the version and build, so reading them with PlistBuddy is optional.
- **[Docs]** `1.4.0-release-steps.md`: status, build 7's source, the fix not in it, the package resolve step, the optional PlistBuddy read, the IPA check result, the test count by commit. Roadmap's "1.4.0 (planned)" line; plan Phase 5: the `strings` check ticked, TestFlight build 7 uploaded (device check open).

## 2026-11-05 (1.4.0 submitted for review)

Docs only here. The App Store Connect work was done by Codex (API) and the owner (interface).

- **[Release — owner]** 1.4.0 (build 7, `1.4.0+7`, source `c37757a`) submitted for App Store review on 2026-11-05 at 20:3x local; release manual. Not approved yet.
- **[Release — Codex, API]** Eight localizations (en-US, tr, de-DE, es-MX, pt-BR, ja, ko, ar-SA) and 112 screenshots (8 iPhone 6.9" and 6 iPad 13" each) uploaded and read back: every field, file order, MD5 and delivery state (`screenshots/1.4.0/asc/read-back.md`); header v5 on all eight (`header-v5-read-back.md`). Search-results artwork cancelled, not uploaded. en-US's copied 6.3" set removed from 1.4.0 only. Those read-backs were taken before the submission, in `PREPARE_FOR_SUBMISSION`.
- **[Release — owner]** Age rating re-answered to 4+. Coarse Location added to App Privacy (Analytics, not linked, no tracking). Mac and Apple Vision availability kept, which replaces the 2026-11-03 plan to switch both off until tested; neither platform has a recorded test. Notes for Review updated (`screenshots/1.4.0/asc/review-notes.txt`).
- **[Docs]** Roadmap's version table; `1.4.0-release-steps.md` status and §4; `1.4.0-plan.md` status, Phases 4 and 5; Phase 6 gains the privacy policy additions.
- **[Open]**
  - Privacy policy additions for `ui_language` and the IP / approximate-region sentence (owner, on the website now).
  - No result on record at the submission for the B10.3 re-check, B1's audit items on build 7, the Phase 5 device check or the paywall on a non-USD storefront; they stay unticked until the owner reports them.
  - Which localization India's store shows (D1): no record.
  - The `StorageService` fix (`8d4183b`) is not in build 7, as recorded on 2026-11-03.

## 2026-11-05 (README refreshed for the 1.4.0 submission)

Docs and assets only.

- **[Docs]** README: the status line (1.3.0 live, 1.4.0 submitted); the 1.4.0 header and six en-US frames (`screenshots/1.4.0/readme/`, downscaled: the source header is 4.2 MB and the frames 1.5–3 MB); feature copy from the approved en-US description (`screenshots/1.4.0/asc/metadata.json`); an interface languages section; a 1.4.0 row in the version table; the 1.3.0 set kept as "Live version"; a Stack and a Docs section; two more key decisions. The shields.io badge stays: Apple's official file is still not in the repository.
- **[Checked against the request, written as the record shows]**
  - No "decline" for analytics: a release build always sends it (`AnalyticsGate`), with no in-app switch. What can be declined or withdrawn is the AI permission. The README says so.
  - Feature names are translated, topic names are not (owner, 2026-11-02, B5), so the decision line says that.
  - The subscription is "Premium" in the app and on the store, not "Pro".
  - Haiku against Sonnet 5.5: "about a third" holds for a whole 5-question session (≈ $0.0093 against ≈ $0.0264; `1.4.0-measurement-report.md` §6); agreement was 97.8 % against 95.4 % (§2), not equal; the labels' model-family limit (§0) is stated.
  - `FALLBACK_SCORING` is one constant to swap by hand, not an automatic failover.
  - "(working title)" and the "language pairs" line are in `docs/prd.md` (title; MVP out-of-scope list), not in the README; the PRD is left as written.

## 2026-11-05 (P16: raw screenshot sets out of git, after the release)

Docs only. Nothing is rewritten or deleted by this entry.

- **[Decision — owner]** Pushing `main` on 2026-11-05 published about 842 MB of screenshot history (`screenshots/1.4.0`'s raw per-locale sets, 36 Codex commits); the public repository is now about 1.1 GB, above GitHub's 1 GB recommendation. **P16, only after the 1.4.0 release is live:** zip the raw sets and attach them to a GitHub Release; remove them from history with `git filter-repo`, keeping `screenshots/1.4.0/readme/`, `product-page/header.png` and `asc/*.md` / `asc/*.json`; force-push once with the owner present, **the single sanctioned exception to the no-force-push rule**; add to `docs/AGENTS.md` that raw App Store screenshot sets never go into git, only README-sized copies do.
- **[Decision — owner]** Deleting `~/GrammarLens-backup.git` moves from "on or after 2026-11-09" to after P16 is done.
- **[Docs]** Roadmap, "Post-launch tasks": P16 and the moved backup item, with what to settle first (noted, not decided). `1.4.0-plan.md` Phase 6 and `case-study-material.md` follow. The `docs/AGENTS.md` rule is P16's last step, not added yet. The review notes (`screenshots/1.4.0/asc/review-notes.txt`) now hold the text as submitted (previous commit); `asc/read-back.md`'s match line is about the version read back before the owner's edits.

## 2026-11-05 (Paywall on the Turkish storefront: checked)

- **[Device check — owner]** TestFlight 1.4.0 (7) showed a USD price on the paywall while Apple's purchase sheet showed TRY; the live 1.3.0 on the same iPhone shows TRY on the paywall. Sandbox storefront, not a formatting bug: `priceString` and `currencyCode` still come from the store product between `b7b89b8` (1.3.0) and `c37757a` (build 7), and the debug price fixture is not in the IPA. **One real difference found:** B3 moved `intl` from 0.20.3 to 0.20.2 (`flutter_localizations` pins it), so the two derived lines (the monthly equivalent, the struck twelve-month price) show "TL" in 1.4.0 where 1.3.0 shows "₺"; amounts and separators are the same. Run against both versions outside the repository, not seen on a device. Rule added to `docs/AGENTS.md`: TestFlight paywall prices come from the sandbox storefront; judge currency on the App Store build only.

## 2026-11-05 (The paywall's lira symbol fixed on main, for 1.4.1; not in build 7)

- **[Fix]** `lib/utils/monthly_equivalent.dart`: a small map of symbols `intl` has wrong at the version this app can use (TRY → "₺"); those currencies format through `NumberFormat.currency` with that symbol, every other currency stays on `NumberFormat.simpleCurrency`. Placement stays the locale's (`₺166,67` in `tr_TR`, `166,67 ₺` in `de_DE`). `intl` itself cannot move: `flutter_localizations` pins it.
- **[Tests]** `test/monthly_equivalent_test.dart`: TRY in `tr_TR` and `de_DE` for both derived lines, no "TL" in five locales, USD and EUR unchanged. Without the map the test fails on `TL166,67`. `flutter analyze` clean; **2411 tests passed**. Not checked on a device.
- **[Docs]** Roadmap: a 1.4.1 row and section, with this fix and the storage reset gate fix (`8d4183b`), both done on `main`, not shipped. No version bump yet.

## 2026-11-17 (UI polish built on branch `ui-polish`; not merged, not shipped)

The design handoff in `docs/design/ui-polish/handoff/` (`SPEC.md` v9,
`TASK.md`) implemented in one run on branch `ui-polish`, batches B0–B11.
The full record, every decision and every gap: `PROGRESS.md` there.

- **[Built]** Foundations (colour tokens, motion tokens, haptics map, the
  9 heroes × 6 poses, retired heroes moved to Fox); shared components
  (pressable buttons and cards, step bar, score ring, skeletons, the Daily
  Test card, the ticket, the score capsule, sheets, the companion dialog,
  the error state, the one snackbar); launch and onboarding (splash,
  welcome, the turntable and the wheel, name, goal, getting ready, this
  month's mountain); the Daily Test with per-question Check graded on the
  device against the set's key, new results, Welcome badge and medal;
  Home (capsule, Daily Test card, mountain with bubble, free ticket, topic
  showcase or Premium practice card, rest scene once every daily right is
  used), the first climb's camera, the month recap and new mountain;
  Review with the ticket, inline mistakes and the sort sheet, the weak spot
  screen; practice (topics, length, consent, preparing, question, AI wait,
  results, limit sheet); the paywall as one page with the exit reminder
  and the Premium on screen; Profile (stage, name sheet, medals layer,
  language, data, credits); a dark / Arabic / largest-text / Reduce Motion
  sweep.
- **[First-wave topics]** Conditionals, Passive Voice, Prepositions,
  Relative Clauses, Comparatives & Superlatives are in the app's topic
  data (titles, descriptions in 8 languages, hint cards) and the proxy's
  topic table, behind flags that are off (`kFirstWaveTopicsEnabled`,
  `FIRST_WAVE_TOPICS_ENABLED`). Tests cover both states. The proxy was not
  deployed; no generation or measurement script was run.
- **[Rules kept]** Points, steps, medals, the free ticket's count, the
  session cap, the AI permission and the paywall's purchase / restore /
  legal lines work as before; the Daily Test's points shown during Check
  equal what the completion stores. No new analytics events, no new data
  collected, no new package, no version change.
- **[Decisions to review]** Listed in `PROGRESS.md` (D0-x … D10); the main
  ones: no mastery strips (no stored count, D6-1); the first tab is called
  "Climb" (D5-2); the first climb's camera takes the place of Home's
  in-card first-run zoom (D5-3); the month change is full screen (D5-4);
  the paywall's comparison is always on the page (D8-1); the exit reminder
  once per session (D8-2).
- **[Verified]** `flutter analyze`: no issues; `flutter test`: all passed
  (counts in `PROGRESS.md`); proxy `tsc --noEmit` and the topic-related
  vitest files passed locally. Every in-scope board captured on the iPhone
  18 Pro simulator (iOS 27.2) through a debug-only board gallery
  (`tool/ui_polish/`), compared with its board; the comparison table is in
  `PROGRESS.md`.
- **[Not verified]** Nothing is checked on a physical device. Arabic and
  the largest text size are checked by tests, not by captures. Real
  purchases, real AI generation and the proxy were not exercised.
- **[Open]** Merge into `main` and a device pass are the owner's; the
  `product.yaml` "planned" line for the UI polish still says "not started"
  (TASK §7 allows only the `recent` entry in this run).


## 2026-11-17 (UI polish fix round 1 on branch `ui-polish`; not merged, not shipped)

- **[Product]** The owner kept D5-1, D5-2, D5-3, D5-4, D6-3, D7-2, D8-1,
  D8-2 and D8-3 as built, deferred the mastery strips (D6-1 / D7-1) to a
  separate feature, and asked for a fix round on the same branch before
  their device test. Merging waits for that test.
- **[Engineering]** Profile's medal strip became the board's thick shelf
  (at most three medals, newest first, the running month a locked slot,
  "See all" to the medals layer, which now lists newest first); the ribbon
  reads "Climbing with <Hero> · since <month year>" from the first Daily
  Test already on record (no new data); R02's ring matches the board and
  its number rolls; after a wrong answer the book flies to the Review tab's
  place; the hint knob nudges, a focused blank breathes, the next step on
  the mountain pulses, the recap's medal lines glow, the paywall's plans and
  rows enter in turn, the focus card glints, medals fly between the shelf,
  the layer and the detail, whose numbers count up; the language options
  take keyboard focus again.
- **[Engineering]** V05-Goal's capture "hang" (B11) was the capture
  script's race (Continue tapped before it was enabled, no driver timeout),
  not the app: the real onboarding flow was walked on the simulator without
  a hang. Script fixed, every driver step now times out, V05 recaptured.
- **[Verified]** After the last code change: `flutter analyze` no issues;
  `flutter test` 2493 passed, 0 failed. The 15 changed boards recaptured on
  the iPhone 18 Pro simulator; B11's comparison now has 65 of 65 boards
  matching. Nothing checked on a device; no proxy change, no deploy, no new
  package, no version change, no new data stored.
- **[Open]** Device pass and merge are the owner's; details and the
  remaining decisions in `docs/design/ui-polish/handoff/PROGRESS.md`
  ("Fix round 1").

## 2026-11-17 (home-screen widgets and daily reminders on branch `widgets-notifications`; not merged, not shipped)

- **[Product]** The owner split the widgets (W01) and the reminders (N01,
  N02, N03, V24's switch) out of the UI polish into their own task
  (`docs/design/ui-polish/handoff/TASK-widgets.md`), on a worktree branched
  from `ui-polish`, with fixed decisions: no new package (our own
  `MethodChannel`), App Group `group.com.ahmettayfur.grammarlens`, the
  extension `com.ahmettayfur.grammarlens.widgets`, at most one reminder a
  day in a fixed priority, nothing leaving the device, no new analytics.
- **[Engineering]** iOS: `GrammarLensBridge` (App Group files, widget
  reloads, `grammarlens://daily-test | home | review` links, cold and warm,
  through Flutter's scene-delegate hook), `ReminderScheduler`
  (`UNUserNotificationCenter`: local calendar triggers, the companion as an
  attachment, nothing shown in front, taps → links), Runner's App Group
  entitlement and URL scheme; the `GrammarLensWidgets` WidgetKit extension
  ("Climb" small + medium, "Tip" medium; payload schema 1; an hourly
  countdown and the midnight "waiting" entry) added by
  `tool/ios/configure_xcode_project.rb` (the `xcodeproj` gem; no signing
  settings).
- **[Engineering]** Dart: the pure payload builder (texts from the ARB
  files, the tip from the top weak spot's hint lines, the mountain cropped
  around the avatar's trail point), `WidgetSync` writing images and
  `payload.json` to the App Group; the pure seven-day reminder planner and
  `ReminderSync`; `DeviceSync` runs both at launch, on resume and after the
  storage writes that change them (`StorageService.onChanged`); reminder
  settings in a new table (DB v27); N01, N03 (Profile → Notifications) and
  V24's row; 48 new strings in all 8 languages.
- **[Verified]** `flutter analyze` and `flutter test` at every step (final
  numbers in `PROGRESS-widgets.md`); Swift RunnerTests (bridge, payload,
  timeline, reminder requests, `ImageRenderer` snapshots of every widget and
  state, including the Dart builder's fixtures); on the iPhone 18 Pro
  simulator: the App Group payload written by the real app, the widgets
  added from the system gallery in their waiting and done states, a widget
  tap opening the Daily Test, cold and warm links, N01 / N03 / V24 and the
  iOS dialog, **a real reminder delivered** ("Fox is waiting at First
  Camp …"), Arabic + dark + the largest text on N01, N03, V24 and the
  widgets.
- **[Not verified]** Nothing on a device (signing, App Group provisioning,
  widgets and reminders on a real phone). On the simulator a delivered
  reminder's tap did not open the app and the companion thumbnail did not
  show, though iOS stored the attachment.
- **[Found]** `flutter build ios --simulator` fails on this machine before
  any code (Flutter 3.44.6 vs. Xcode 27.2's `lipo -verify_arch`); single-
  simulator builds work. The disk filled during a build (308 MB free); only
  this run's own build folder was removed.
- **[Open]** Owner steps (signing the extension, registering the App
  Group, the device check) and the merge with `ui-polish`'s fix round 2
  (V24f also needs the reminder row) are listed in `PROGRESS-widgets.md`.

## 2026-11-17 (UI polish fix round 2 on branch `ui-polish`; not merged, not shipped)

- **[Product]** After the owner's first device test (iPhone 14 Plus), SPEC
  v10 and `FIX2.md`:
  - a fourth goal, School & university (`learning_goal` = `school`);
  - the free users' rest scene leads to Premium (V24f → V24s → V13r →
    PW05r). The paywall opens only from "Wake <Hero> up", with source
    `rest_scene`;
  - getting ready lasts at least 4 s.
- **[Engineering]** The companions' loops now follow the boards'
  keyframes as minimums. The main cause of "they don't move" was amplitude
  (wave ±1°, no idle float, cheer hopped once and then barely breathed);
  the paywall trio had no loop at all. Paywall CTA shine and pulse, the
  V13c table, Profile's ribbon, PF02's order (the Welcome badge sat after
  every year) and counters are now as the boards.
- **[Engineering]** PF04: the keyboard inset was added twice, so with a
  real keyboard the sheet filled the screen. V06: the flag stood on the
  climb's flag point on the trail, not the summit; now its foot is the
  trail's last point in image coordinates for every mountain scene. Home's
  greeting is one line, scaling down to 70 % instead of wrapping. V15's
  pawn clears the nav bar at first view on 6.7" and 6.9" (measured; no
  camera change).
- **[Disk]** Before 6.5 GiB free, after 11 GiB: `flutter clean`, this
  repo's DerivedData, `simctl delete unavailable` (nothing). A report-only
  table of the rest is in PROGRESS.md; nothing of the widgets session was
  touched.
- **[Verified]** After the last code change: `flutter analyze` no issues;
  `flutter test` 2482 passed, 0 failed. Every changed board and the four
  new ones (V24f, V24s, V13r, PW05r) captured on the iPhone 18 Pro Max
  simulator (5 gallery runs, 0 failed boards); B11's table has 69 of 69
  matching. Item 1 has "-t2" captures as motion evidence. Nothing checked
  on a device.
- **[Open]** The owner's device checks (PROGRESS.md "Owner device
  checks": Reduce Motion first), decisions F2-1 to F2-12, the merge.

## 2026-11-17 (UI polish + widgets integrated on branch `ui-polish-widgets`; not on `main`, not shipped)

- **[Engineering]** `INTEGRATE.md`: `widgets-notifications` merged into a
  new branch from `ui-polish` (`--no-ff`, merge `c3d9cba`). Conflicts in the
  eight ARB files (merged by key; no key on both sides), the rest scene,
  Home and this log, each resolved keeping both sides. One semantic
  conflict: the widgets branch's N01 test expected the reminder row on a
  free user's rest scene, which fix round 2 had made V24f; the row now sits
  under V24f's Premium card. The schema goes from 1.4.0's v26 to v27 in one
  step; a new test opens a database built from 1.4.0's own `onCreate`
  (frozen from `c37757a`) and checks every row survives (the retired hero
  becomes Fox, reminders read as never asked).
- **[Engineering]** The pawn: on 6.1"–6.3" phones the full mountain window
  put the pawn under the floating nav bar on first view (day 0: 31 pt under
  at 390 × 844, 14 pt at 402 × 874, 149 pt on the iPhone SE). Home now fits
  the window on first view so the pawn and the next step's ring stay 16 pt
  above the bar on every day of the month (303 / 299 / 319 pt there, 160
  on the SE, which is not covered but has 12.6 pt; 6.7" and 6.9" keep
  350). V24f's "Wake <Hero> up" was under the bar on the same phones; the
  free scene now shrinks just enough to keep it on the first view, and the
  reminder row scrolls in below it.
- **[Engineering]** The widgets now use the app's Nunito Sans (the font
  file and its OFL licence in the extension, the system font as the
  fallback for Japanese, Korean and Arabic). `TASK-widgets.md` was already
  English. Found in the smoke walk and fixed: getting ready's goal chip
  showed the work icon for every goal.
- **[Verified]** `flutter build ios --release --no-codesign`: built
  (50.0 MB, the widget extension inside, arm64); the Flutter 3.44.6 / Xcode
  27.2 `lipo` problem only hits the generic simulator build. After the last
  code change: `flutter analyze` no issues; `flutter test` 2630 passed; Runner + widget extension simulator build succeeded; Swift RunnerTests 22 passed, 0 failed (with the widget snapshots and a font test). A fresh-install walk on the simulator from
  Welcome to Home, then the free rest scene → N01 → "Wake Cat up" → V13r (no
  purchase); captures in `build/integration-captures/`.
- **[Not verified]** Anything on a device. The owner's ordered checklist,
  with the Xcode steps for the extension's team and App Group and the
  release command, is `docs/design/ui-polish/handoff/DEVICE-CHECKS.md`.
- **[Disk]** 7.1 GiB free before, 14 GiB after the allowed cleanup
  (`flutter clean` in both folders, their three DerivedData folders).

## 2026-11-18 (UI polish fix round 3 on branch `ui-polish-widgets`; not on `main`, not shipped)

- **[Engineering]** Fix round 3 (`docs/design/ui-polish/handoff/FIX3.md`,
  SPEC v11), after the owner's device test of the integrated build
  (iPhone 14 Plus, release). Record: `PROGRESS.md` "Fix round 3" (each
  item's cause, fix and tests; decisions F3-1 to F3-26).
- **[Engineering]** Bugs. Day 0 showed the Welcome badge before the
  results: the result screen opened it as a layer the moment the save
  landed; now the results come first and "Climb my first step" opens the
  badge (V10 → V11 → V12). N01 opened only after another tab switch: Home
  never re-read the free ticket when it became the visible tab again, and
  the soft ask was checked only inside `build`; Home now re-reads on
  becoming visible and checks after the frame that shows the rest scene.
  Both have app-level regression tests.
- **[Engineering]** Board fixes: V24f and V24 full-bleed with the night
  sheet attached (measured at six sizes and two text sizes); V05b's bar;
  the goal cards' tilt by position; one button shine (the device's "small
  square" was the band laid out inside the label); white switch thumbs
  from the theme; the summit flag on each mountain art's measured apex
  (`tool/scene_art/summit_apex.py`); one V18 loading screen for topic and
  weak-spot practice; the expression kit everywhere (the dialogs' cloud,
  wrong answers' oops).
- **[Engineering]** Owner decisions of SPEC v11: the splash takes 2.2 s on
  the first launch; the name screen's companion asks, listens and greets
  (new strings in 8 languages); V12's bubble right above the companion;
  the paywall reads first view → Free vs Premium → plans ("Compare plans",
  8 languages); the Profile ribbon follows the screen width; pose changes
  cross-fade in `CompanionView`.
- **[Engineering]** Dark mode from the theme (SY03): text tokens with light
  counterparts on dark surfaces (navy text → #9DB8FF, right/wrong chips as
  dark tints with light text), about sixty uses moved to them, and a test
  that measures every text and icon pair in both themes (4.5:1 / 3:1).
  Every gallery board captured in dark and looked at; the two still hard
  to read were fixed. Found on the way: B5's switch style made every build
  of the theme unequal, so `AnimatedTheme` animated on each rebuild; fixed.
- **[Verified]** After the last code change: `flutter analyze` no issues;
  `flutter test` 2742 passed; Swift RunnerTests 22 passed, 0 failed (with
  the widget snapshots); Runner + widget extension simulator build
  succeeded; `flutter build ios --release --no-codesign` built Runner.app
  (50.1 MB, arm64, 1.4.0 (7)) with the extension. A driven smoke walk of a
  first install on the iPhone Air simulator (a local stand-in for the
  practice proxy, no AI call): results before the badge, then Review, the
  free ticket on a practice and back to Home, where the rest scene and N01
  were on screen at once (A2).
- **[Not verified]** Anything on a device. The owner's second pass, in
  order, is the first section of `DEVICE-CHECKS.md`.
- **[Disk]** 8.5 GiB free before, 19 GiB after the allowed cleanup
  (`flutter clean`, this project's DerivedData folders); the disk filled
  once mid-run and was freed the same way.

## 2026-11-18 (UI polish fix round 4 on branch `ui-polish-widgets`; not on `main`, not shipped)

- **[Engineering]** Fix round 4 (`docs/design/ui-polish/handoff/FIX4.md`,
  SPEC v12), after the owner's second device pass (iPhone 14 Plus, release,
  Turkish, a larger text size). Record: `PROGRESS.md` "Fix round 4" (each
  item's cause, fix and tests; decisions F4-1 to F4-13).
- **[Engineering]** V24f fits one screen at 390 × 844 and up at the default
  and the next text size (no scroll extent; the reminder row 8 pt above the
  nav bar; measured at six sizes and three text sizes): the sheet starts at
  the board's place, a compact header and Premium card, a 44 pt reminder
  row. The campfire stands at the companion's front right on its foot line
  (40 % flame in two layers, a warm ground glow); late in the month the
  art's sky continues above its edge so the camp keeps its place. V24
  (Premium) shares the camp, header and row.
- **[Engineering]** The paywall footer is the board's compact one (about
  150 pt; "Restore · Terms · Privacy" on one row, the full price line, the
  button with only its pulse) and "Maybe later" is gone everywhere (the
  close button is the way out); the board's top row (Close and the chip)
  puts "Compare plans" on the first view of every phone.
- **[Engineering]** Widgets v12: the tip widget shows the user's own latest
  mistake (the sentence struck through and corrected, under a rule with
  its key words in a pill), a different weak spot each day; tapping it
  opens that weak spot in Review (a new `grammarlens://weak-spot` link);
  every widget has a designed dark variant. The data is Review's own,
  written to the App Group on the device; nothing new is collected.
- **[Engineering]** Profile's month progress card as on V23 (score capsule,
  ten segments, tier marks at their places). Props placed by each hero's
  head, measured from the images (`tool/scene_art/companion_heads.py`).
  Forward buttons give a light haptic, never two (Check keeps only its
  right / wrong feedback). V20 and V18 centred; V20's last checklist item
  waits for the result. Upper case by language (Turkish İ).
- **[Verified]** After the last code change: `flutter analyze` no issues;
  `flutter test` 2807 passed; Swift RunnerTests 23 passed, 0 failed (64
  widget snapshots, light and dark); the Runner + widget extension
  simulator build succeeded (`xcodebuild`; the `flutter build ios
  --simulator` wrapper stops on Xcode's "Could not compute dependency
  graph" for its generic destination, recorded in PROGRESS); `flutter build
  ios --release --no-codesign` built Runner.app (50.3 MB, arm64, 1.4.0 (7))
  with the extension. A driven smoke walk of a fresh install in Turkish on
  the iPhone 18 Pro simulator (a local stand-in for the practice proxy, no
  AI call): the sweat drop by the head, results before the badge, the
  paywall without "Belki sonra" and its X opening V13b, V20 centred with
  the last item waiting and "GERİ BİLDİRİMİN YOLDA", N01 at once over the
  rest scene ("TİLKİ RÜYASINDA…"), then V24f on one screen (a drag does not
  move it). The iPad paywall's first view captured.
- **[Not verified]** Anything on a device. The owner's third pass, in
  order, is the first section of `DEVICE-CHECKS.md`.
- **[Disk]** 16 GiB free before, 17 GiB after the allowed cleanup (`flutter
  clean`, this project's DerivedData folder).

## 2026-11-18 (UI polish fix round 5 on branch `ui-polish-widgets`; not on `main`, not shipped)

- **[Engineering]** Fix round 5 (`docs/design/ui-polish/handoff/FIX5.md`,
  SPEC v13), after the owner's third device pass (iPhone 14 Plus): the
  paywall footer and V24f on one screen confirmed; a new V24f panel chosen
  on the canvas; a clearer month progress card asked for; some paywalls
  closed with a swipe. Record: `PROGRESS.md` "Fix round 5" (each item's
  cause, fix and tests; decisions F5-1 to F5-19).
- **[Engineering]** V24f's panel is the ticket deck: the title, today's
  free ticket used (the app's ticket made small, with the time to the next
  one) and the Premium card with a deck of four of the app's tickets ("NEXT
  UP", the weak spot, "+4 / TODAY") over "Wake Fox up". V24 (Premium) has
  its own board's done tiles and step-bar card again. Both panels end just
  above the nav bar and the scene fills the rest (no empty band, no scroll
  from 390 × 844 up at the default and next text size); the night panel is
  the same in light and dark.
- **[Engineering]** Profile's month progress card shows the medals on the
  bar: the points with "/ 300" and the distance to the next medal, a 0–300
  bar split at 75 / 150 / 225, each medal over its gap (earned: colour and
  a tick), a dot at the points; the fill runs part by part.
- **[Engineering]** The paywall closes only with its X, wherever it opens:
  six entry points used page routes whose iOS edge swipe closed it, and the
  rest scene's route closed with a system back; the paywall now blocks
  both itself. Each entry point has a test.
- **[Verified]** After the last code change: `flutter analyze` clean,
  2863 Flutter tests and 23 Swift tests (64 widget snapshots) pass, the
  simulator build with `xcodebuild` and the release build (`--no-codesign`,
  50.3 MB, with the widget extension) succeed; `flutter build ios
  --simulator` still hits Xcode's "Could not compute dependency graph", as
  in round 4. A Turkish smoke walk on the simulator from a fresh install
  reached the new rest-scene panel on one screen, Profile's new card and
  the paywall from Wake, which stayed through edge swipes and a drag down
  and closed with X.
- **[Not verified]** Anything on a device. The owner's fourth pass is the
  first section of `DEVICE-CHECKS.md`.
- **[Disk]** 16 GiB free before, 14 GiB after the builds, 18 GiB after the
  allowed cleanup (`flutter clean`, this project's DerivedData folders).

## 2026-11-18 (First-wave topics: the quality measurement's tooling, phase A; no API call)

- **[Decision]** The owner decided the five first-wave practice topics ship
  in 1.5.0, after a quality measurement and his review of a sample
  (`docs/TOPICS.md`). They stay switched off until then
  (`kFirstWaveTopicsEnabled`, `FIRST_WAVE_TOPICS_ENABLED`).
- **[Engineering]** `npm run eval -- topics --dry-run | topics run [--out
  DIR]` in `proxy/eval` (`lib/topics_measurement.ts`, `lib/topics_checks.ts`,
  two commands in `run.ts`): 6 Topic Practice sets of 5 questions per new
  topic and 3 of `articles` as a control through the live practice path
  (the production prompt, model and effort), with the first-wave topics
  known for that request only: a third parameter on
  `buildGeneratePracticeSetBodyFor`, the routes unchanged. A practice
  question has no answer key, so one harness call per set writes the key, a
  second correct answer when one exists and typical learner mistakes; every
  built answer is scored by the production scoring cell (`claude-haiku-5-5`,
  `low`, D3 + D11); five automatic checks run on every question (topic, one
  natural answer per blank, duplicates, length and level, the hint card
  against the key). It reuses the 1.4.0 measurement's call, retry, spend
  accounting, resumable folder, `progress.log` and key check.
- **[Cost]** The dry run: 198 calls, estimated $1.30 (limit for the dry
  run $12.00); hard cap $15.00 of measured spend, checked before every
  call; $10.41 if every call wrote all its `max_tokens` allows.
- **[Verified]** `npm run typecheck` clean; `npm test` 585 passed (62 new,
  no network). The run's path rehearsed on a local stand-in for `fetch`: a
  run with failed calls ends "incomplete", the same folder run again makes
  only the missing calls, a third run makes none; the key reaches no file
  and no log.
- **[Not verified]** Anything against the real API: no call was made from
  this session. The paid run is the owner's, from his own Terminal
  (`proxy/eval/README.md`, "Owner checklist — first-wave topics").
- Record and decisions T-1 to T-11: `docs/1.5.0-topics-progress.md`.

## 2026-11-18 (First-wave topics: the owner's run; phase B, the report and the blind label sheet; no API call)

- **[Measured]** The owner ran the measurement from his Terminal
  (`proxy/eval/out/topics-2026-11-18T16-35-34-632Z`): 189 calls, all ok,
  $0.76 of the $15.00 cap ($1.30 estimated), 5 min 32 s. 33 sets, 165
  questions; 32 sets passed the gate (one Conditionals fill-in-the-blank
  question has no blank); 464 built answers for 164 questions.
- **[Decision]** Owner, 2026-11-18 (`docs/TOPICS.md`, phases B and C
  rewritten): every question is labelled, not a sample of 50 (with 10 per
  topic, 0 defects of 10 still leaves a true rate of up to 26 % open; with
  30, one defect passes and two fail); the built answers are labelled too,
  because their truth is by construction; the sheet is blind.
- **[Engineering]** `npm run eval -- topics analyze --out DIR`
  (`proxy/eval/lib/topics_analysis.ts`, `topics_sheet.ts`), no API call and
  no change to the run's files. It writes `docs/1.5.0-topics-report.md`
  (counts and rates only; it refuses to write a report that holds a
  question, an answer or a sheet key) and, into the run folder, which is not
  in the repository: `sheet/questions.txt` (the hint cards, then every
  question in mixed order under an opaque key with its built answers under
  shuffled letters), `sheet/labels.csv` (to fill), `private/sheet-mapping.json`
  and `private/details.txt` (the gate, the flags, the scorer's verdicts and
  explanations, the resembling questions side by side; not opened before
  the sheet is filled). A sheet that exists is read back and checked, never
  rewritten.
- **[Finding]** Duplicates: every resembling pair is across sets, none
  inside a set; Conditionals 15 of 30 questions (one group of 5 reaching
  into 5 of 6 sets), Prepositions 11, Relative Clauses 7, Comparatives &
  Superlatives 7, Passive Voice 2, the control 0 of 15. From the code: on
  the live path two Topic Practice requests for one topic and length are
  the same request byte for byte (the app sends `deviceId`, `topicId`,
  `count`; no seed, no earlier question, no list to avoid), so only the
  model's sampling makes two sets differ. Nothing was changed.
- **[Finding]** The scorer against the built answers, truth by construction:
  the five new topics 96.4 % agreement (406 of 421), false "correct" 0.8 %,
  false "needs work" 7.1 %, 10 of the 15 disagreements on second answers;
  the control 86.0 % (37 of 43), 5 of its 24 mistakes called correct. Not a
  verdict before the labels.
- **[Verified]** `npm run typecheck` clean; `npm test` 620 passed (35 new,
  no network); the run folder's own files byte for byte unchanged.
- **[Not verified]** Any question's quality: nothing is labelled yet. The
  sheet is labelled in the owner's Cowork chat (Claude first, the owner
  spot-checks); phase C follows.
- Record and decisions T-12 to T-22: `docs/1.5.0-topics-progress.md`.

## 2026-11-18 (First-wave topics: the labels and phase C, the pass criteria per topic; no API call)

- **[Decision]** Owner, 2026-11-18 (`docs/TOPICS.md`, phase C rewritten): a
  question with more than one right answer is not a defect for that reason
  (the scorer is a model and matches no key); the labels mark such questions
  with a note starting `multi:` and lesser blemishes with `minor:`. The risk
  moves to the scorer and is shown per topic.
- **[Measured]** The sheet is filled: 165 of 165 questions and their 464
  built answers, labelled by Claude in the owner's Cowork chat and checked
  by the owner. 4 questions are defects (1 of them had failed the gate), 18
  are noted `multi:`, 6 `minor:`; 6 built answers are `unsure`.
- **[Result]** The owner's three criteria per topic (at most 5 % defective
  questions after the gate; scoring agreement at least 95 %; false "correct"
  at most 2 %):
  - Passive Voice: 0 of 30; 82 of 82; 0 of 51. **Passes.**
  - Prepositions: 0 of 30; 81 of 83 (97.6 %); 0 of 48. **Passes.**
  - Relative Clauses: 0 of 30; 89 of 90 (98.9 %); 0 of 51. **Passes.**
  - Conditionals: 1 of 29 (3.4 %); 75 of 80 (93.8 %); 2 of 46 (4.3 %).
    **Fails** on agreement and on false "correct".
  - Comparatives & Superlatives: 1 of 30 (3.3 %); 80 of 81 (98.8 %); 1 of 47
    (2.1 %). **Fails** on false "correct", by one answer.
  - The control, Articles (live), for reference: 1 of 15 (6.7 %); 40 of 42
    (95.2 %); 2 of 22 (9.1 %). Fails two.
  - The five new topics together: agreement 407 of 416 (97.8 %), false
    "correct" 3 of 243 (1.2 %), false "needs work" 6 of 173 (3.5 %).
- **[Finding]** Conditionals fails on one structure: 5 of its 30 questions
  are about mixed conditionals, which the topic's description and hint card
  do not name; both false "correct" verdicts, the defect after the gate and
  the question without a blank are among them. Comparatives & Superlatives
  fails by a misspelt superlative the scorer accepted while giving the right
  spelling; with 47 answers labelled wrong the 2 % line allows none. In 3 of
  the run's 5 false "correct" verdicts the scorer's own explanation or
  corrected answer contradicts its verdict. Of the 34 second answers the
  writer built for the new topics, 9 are labelled wrong.
- **[Finding]** More than one right answer: on the right answers of the 18
  `multi:` questions the scorer said "needs work" 2 times of 28, against 4
  of 145 on the other questions of the new topics. The answers to accept
  that nobody built (10 questions) were never scored.
- **[Engineering]** `topics analyze` does phase C when the sheet is complete
  (`proxy/eval/lib/topics_labels.ts`): the report's label sections, the
  pass criteria in whole numbers, and `second-look.md` in the run folder
  (every answer where the scorer and the labelled truth differ, the unsure
  answers, the defect questions; an "Owner:" line per entry). The causes and
  proposed fixes are hand-written in
  `proxy/eval/data/topics/phase-c-findings.md` and put into the report as
  they are. No prompt, no hint card, no flag and no record of the run was
  changed; `sheet/labels.csv` is only read.
- **[Proposal]** Not built: a generation-only note that keeps mixed
  conditionals out of Conditionals, with a re-measurement of that topic
  alone (this run: $0.14, 30 questions to label); one sentence in the
  scoring prompt (a misspelling in the tested form is a mistake; the verdict
  follows the scorer's own correction), checked against the 464 labelled
  answers (about $0.17, no new labels); set variety by a scenario theme the
  Worker gives each set (`docs/1.5.0-topics-set-variety.md`: no app change,
  no new data, under 1 % more per set, all ten topics).
- **[Verified]** `npm run typecheck` clean; `npm test` 647 passed (27 new,
  no network); the sheet and the run's own files byte for byte unchanged; no
  question, no built answer and no sheet key in the commits (one labeller's
  note of 34 characters stood as an example string in a test in `f911919`
  and was replaced in `a7ccf77`).
- **[Not verified]** Any proposed fix. The owner decides which topics go on
  to release prep, which fixes are made, and the set-variety option.
- Record and decisions T-23 to T-33: `docs/1.5.0-topics-progress.md`.

## 2026-11-18 (First-wave topics, phase C2: the Conditionals generation note and the re-measurement's tooling; no API call)

- **[Decision]** Owner, 2026-11-18 (`docs/TOPICS.md`, "Phase C2"): fix
  Conditionals as phase C proposed and measure that topic again. His
  decisions on Comparatives & Superlatives, set variety and the scoring
  prompt are open.
- **[Engineering]** The fix, in the Worker's source, not deployed: a topic
  may carry a generation-only note (`generationNote` in
  `proxy/src/topics.ts`), and the practice request's topic line ends with it
  (`proxy/src/anthropic.ts`). Conditionals has one: "Use the first, second
  and third conditional only; no mixed conditional (a past condition with a
  present result, or a present condition with a past result)." No other
  topic has one and no other request changed; the system prompt, the scoring
  prompt and the hint card are as they were. The note is not in the app and
  is never returned to it. `FIRST_WAVE_TOPICS_ENABLED` and
  `kFirstWaveTopicsEnabled` stay `false`.
- **[Engineering]** `npm run eval -- topics --dry-run --only conditionals`
  and `topics run --only conditionals [--out DIR]`: a run folder of its own
  (`topics-conditionals-…`, with a `run.json` that says what it measures), 6
  sets, the answers, the scoring, the checks. The $15.00 cap is on the
  measurement as a whole: the earlier runs' measured spend is read from
  their folders and counted as spent before every call. `topics analyze` on
  that folder writes its blind sheet (keys that are not the first run's),
  the private files, and a section "Re-measurement: Conditionals" after the
  first run's part of `docs/1.5.0-topics-report.md`, with the first run's
  Conditionals figures beside each table and the count of questions the
  hint-card check still marks as a mixed conditional; the first run's
  sections are not touched and keep the section when they are written again.
- **[Cost]** The dry run: 36 calls, estimated $0.24; with the first run's
  $0.76 the measurement comes to $1.00 of $15.00; worst case $1.89 for this
  run.
- **[Finding]** From the code, nothing changed: a fill-in-the-blank practice
  item without a blank is shown as a normal question with one short answer
  box, and nothing on the live path stops it (the prompt asks for at most 4
  blanks, not at least one; the schema cannot require one; the Worker
  returns a practice set as the model wrote it; the app's parser accepts
  it). The first run had one such question in 33 sets. Proposed, not built:
  the Worker removes such an item from the practice response, as the legacy
  Daily Test route already removes a correction without its sentence.
- **[Verified]** `npm run typecheck` clean; `npm test` 672 passed (25 new,
  no network). The five live topics' and the other four first-wave topics'
  requests are byte for byte what they were (fingerprints taken before the
  change, in the test); the route still refuses the first-wave ids. The
  re-measurement's path was rehearsed on a local stand-in for `fetch`: the
  run, a resume, a wrong-topic resume refused, the sheet, the report
  section before and after labels. The first run's records, sheet and
  labels are unchanged, and `docs/1.5.0-topics-report.md` was not changed.
- **[Not verified]** Whether the note keeps the generator to the three
  types, and whether Conditionals passes with it: no API call was made. The
  run is the owner's, from his Terminal (`proxy/eval/README.md`, "Owner
  checklist — Conditionals re-measurement").
- Record and decisions T-34 to T-44: `docs/1.5.0-topics-progress.md`.

## 2026-11-19 (First-wave topics, phase C3: the Conditionals result, the final configuration in the Worker's source, its measurement's tooling; no API call)

- **[Measured]** The owner ran the Conditionals re-measurement
  (`proxy/eval/out/topics-conditionals-2026-11-19T03-29-29-295Z`, 35 calls,
  $0.13; the measurement has spent $0.89 of $15.00) and its 30 questions
  were labelled in his Cowork chat. **Result: 0 of 27 defective questions
  after the gate (pass), agreement 71 of 74, 95.9 % (pass), false "correct"
  1 of 41, 2.4 % (fail): the topic fails by one answer.** The generation
  note kept mixed conditionals out (none by either count, against 4 and 5 in
  the first run). Not in the criteria: 3 of its 6 fill-in-the-blank items
  had no blank, and one scenario came back in all six sets.
- **[Decision]** Owner, 2026-11-19 (`docs/TOPICS.md`, "Phase C3"): items
  without a blank get a Worker guard and a prompt line; set variety option A
  for all ten topics, now; Comparatives & Superlatives is not waved through:
  the scoring prompt gets the two proposed changes as a candidate; the
  configuration that will ship is measured once more as a whole, the five
  live topics included.
- **[Engineering]** In the Worker's source, not deployed:
  - the practice route removes a `fill_in_blank` item that has no blank and
    serves the rest (`practice_filter.ts`); only an emptied set is refused;
    counts only are logged;
  - the generation prompt's line on blanks: "A fill_in_blank item has 1 to 4
    blanks, and each blank is written as a run of underscores (____).";
  - every practice set gets a scenario theme (`practice_theme.ts`): one of
    the Daily Test's 14, stepped from the device id, the day and the
    device's request count, which the quota check already reads; the last
    line of the user prompt: `Scenario theme for this set: "<theme>". Set
    every item in a different everyday situation within that theme.` The app
    sends what it sent; a client cannot name the theme;
  - a scoring prompt candidate beside the production prompt (the production
    prompt plus two paragraphs: a misspelling in the tested form is a
    mistake; the verdict follows the scorer's own correction), selectable by
    the measurement only.
  `FIRST_WAVE_TOPICS_ENABLED` and `kFirstWaveTopicsEnabled` stay `false`;
  the app was not changed.
- **[Engineering]** `npm run eval -- topics final --dry-run | topics final
  run` (all ten topics, 6 sets each with the final request and a theme per
  set, the guard applied, the checks on all 60 sets, answers and scoring for
  the five new topics on 6 sets and the five live ones on 3, every built
  answer scored with both prompts) and `topics rescore [--dry-run]` (the 464
  + 75 labelled answers scored again with the candidate, and its section of
  the report). `topics analyze` on the final folder writes the blind sheet
  and a "Final configuration" section after the earlier ones.
- **[Cost]** The dry runs: `topics final` 465 calls, estimated $2.28;
  `topics rescore` 146 calls, estimated $0.18; together $2.46, the
  measurement then at about $3.36 of $15.00. The worst case (every call
  writing all its `max_tokens`) is over the cap for the first time; the
  check before each call holds the cap.
- **[Finding]** From the app's code, unchanged: a practice set that arrives
  a question short works (the screen takes its count from the set), the
  loading line names the requested number and can be one too high, and an
  empty set would break the screen, so the guard refuses a response it has
  emptied. Proposed for the app, not built: treat an empty practice set as a
  failed generation.
- **[Verified]** `npm run typecheck` clean; `npm test` 706 passed (34 new,
  no network). A released app's request still works through the route;
  consecutive requests of one device get different themes; the scoring
  route sends the production prompt. Both commands and the analysis were
  rehearsed on a local stand-in for `fetch`. The earlier run folders'
  records, sheets and labels are unchanged.
- **[Not verified]** Whether the line on blanks, the themes and the
  candidate do what they are for: no API call was made. The two runs are the
  owner's (`proxy/eval/README.md`, "Owner checklist — final configuration").
- **[Legal]** No change needed: the app sends what it sent, nothing new is
  stored, no service is added.
- Record and decisions T-45 to T-62: `docs/1.5.0-topics-progress.md`.

## 2026-11-19 (First-wave topics: the final configuration measured and labelled; the scoring candidate recommended against; no API call)

- **[Measured]** The owner ran both commands: `topics rescore` (146 calls,
  $0.20) and `topics final run` (453 calls, $1.43; 60 of 60 sets, 300 items,
  none removed by the guard, 651 built answers, each scored with both
  prompts). The measurement has spent $2.52 of $15.00. The sheet's 225
  questions were labelled in his Cowork chat: 3 defects, 17 built answers
  `unsure`.
- **[Result]** The owner's three criteria per new topic, production scoring
  prompt (defective questions at most 5 %; agreement at least 95 %; false
  "correct" at most 2 %):
  - Passive Voice: 0 of 30; 82 of 82; 0 of 48. **Passes** (as in the first
    run).
  - Relative Clauses: 0 of 30; 91 of 91; 0 of 49. **Passes** (as in the
    first run).
  - Prepositions: 1 of 30; 81 of 82 (98.8 %); 1 of 48 (2.1 %). **Fails** on
    false "correct", by one answer.
  - Comparatives & Superlatives: 0 of 30; 81 of 83 (97.6 %); 1 of 48
    (2.1 %). **Fails** on false "correct", by one answer.
  - Conditionals: 1 of 30; 82 of 85 (96.5 %); 2 of 45 (4.4 %). **Fails** on
    false "correct"; both answers mix two conditional types, as did every
    one of this topic's 5 false "correct" verdicts over three runs (5 of
    132).
  - With the candidate prompt the same two topics pass and the same three
    fail (Prepositions with 3 of 48).
  - Live topics, for reference: Gerund vs. Infinitive and Tense Selection
    pass; Modal Verbs (false "correct" 1 of 23), Modal Past Forms (1 defect
    of 15) and Articles (agreement 35 of 38, false "correct" 3 of 24) do
    not.
- **[Result]** The practice-path changes: no fill-in-the-blank item without
  a blank in 300 (4 in the 195 before); no question of a new topic
  resembling another (15, 11, 7, 7 and 2 in the first run); 3 defects in 225
  questions.
- **[Result]** The scoring prompt candidate, on the 1,163 labelled answers
  both prompts scored (first run, Conditionals re-measurement, final run):
  agreement 1,137 (97.8 %) → 1,126 (96.8 %); false "correct" 14 → 16 of
  661; false "needs work" 12 → 21 of 502; of 31 answers judged differently
  the candidate has the label's verdict on 10. **Recommended against,** in
  whole and for its verdict rule (the model does not keep it); the spelling
  sentence fixed its one case and is unproven alone. The candidate stays the
  measurement's variant; the production scoring prompt is unchanged.
- **[Finding]** The production scorer left 3 of 651 answers without a usable
  verdict (a response that answered one of three items; one that answered
  under an id that was not asked).
- **[Finding]** From the code, nothing changed: Modal Past Forms is
  described to the generator as "will → would, can → could" (the Worker's
  topic table and the app's description), while the app's hint card teaches
  modal + have + past participle; the generator does what the description
  says, and did so before any theme (1.4.0's measurement, 30 questions, none
  with modal + have). Proposals in the progress doc; the owner chooses.
- **[Finding]** From the code, nothing changed: the practice prompt asks for
  "a sentence containing exactly one grammar mistake" and nothing more, so
  two Conditionals corrections gave a sentence that was already correct; the
  shared Daily Test's prompt has had the rule "the original must be clearly
  wrong" since September. A wording for practice is proposed, not applied.
- **[Engineering]** `topics analyze` on the final folder: both prompts held
  to the same answers, the comparison over every labelled run, the findings
  from `proxy/eval/data/topics/final-findings.md`; in the run folders the
  second-look file with both prompts and `changed-verdicts.md` (final and
  rescore folders).
- **[Verified]** `npm run typecheck` clean; `npm test` 712 passed (6 new, no
  network); every run folder's records, sheets and labels unchanged; no
  question, answer or sheet key in the report or in the commits.
- **[Not verified]** Any proposal: none was built. Nothing is deployed.
- **[Legal]** No change needed.
- Record and decisions T-63 to T-70: `docs/1.5.0-topics-progress.md`.

## 2026-11-19 (First-wave topics, phase C4: the scoring prompt's second round, its tooling and the pooled reading; no API call)

- **[Owner decisions]** The first scoring candidate is dropped, in whole and
  in its verdict rule. Agreement and false "correct" are read on all
  labelled answers pooled over the first run, the Conditionals
  re-measurement and the final run; the defect criterion stays on the final
  configuration's questions. One more round for the scorer, with no new
  labels (T-71 to T-73).
- **[Engineering]** Three candidates beside the production scoring prompt
  (`proxy/src/prompts.ts`, `SECOND_ROUND_SCORING` in `proxy/src/anthropic.ts`),
  none live: S, a short paragraph on spelling (a misspelling in the tested
  form is a mistake, the keyboard variants stay acceptable); T, one on
  conditional types (each clause judged against the time the sentence gives
  it; a result that also says up to when it holds stays correct); ST, both.
  Each is the production prompt byte for byte with the addition after it.
  No example in either: no phrase of them occurs in a labelled question or
  answer.
- **[Engineering]** `topics rescore` is now this round
  (`proxy/eval/lib/topics_round2.ts`): every stored scoring call of the
  three labelled runs again, once per candidate, the same answers per call;
  one folder, resumable, under the cap on the whole measurement. When
  complete it writes the report's section "The scoring prompt, second round"
  (the three criteria per new topic pooled, for the production prompt and
  each candidate; per topic and per run; the verdicts each candidate
  changed, towards the label and away) and, in the run folder,
  `changed-verdicts.md`. The first candidate's folder is refused for a run
  and still read by `topics analyze`.
- **[Engineering]** A report section now counts the spend of the run
  folders started before its own, so writing an earlier section again after
  a later run gives the same number; the cap before a call counts every
  folder, as before.
- **[Dry run]** `topics rescore --dry-run`: 960 calls (320 a candidate),
  about $1.19; with the $2.52 spent, about $3.70 of $15.00; worst case
  $9.54 with the earlier runs.
- **[Measured, from stored verdicts]** The production prompt on the pooled
  reading: Passive Voice (0 of 99 false "correct"), Prepositions (1 of 96)
  and Relative Clauses (0 of 100) pass all three criteria; Conditionals
  fails (5 of 132, 3.8 %; agreement 228 of 239) and Comparatives &
  Superlatives fails by one answer (2 of 95, 2.1 %).
- **[Finding]** From the code, nothing changed: when the scorer leaves an
  answer of a set out, the Worker passes the response on and the app shows
  a result without that question (four cards and a score out of 4 for five
  questions; nothing saved for it); feedback under an id that was not asked
  is shown as a skipped card without its question. No crash, and no log
  line. A check with one retry in the Worker is proposed, not built.
- **[Docs]** `proxy/eval/README.md`: "Owner checklist — scoring prompt,
  second round".
- **[Verified]** `npm run typecheck` clean; `npm test` 723 passed (11 new, no
  network); the whole command rehearsed against a local stand-in (made-up
  key, no network, scratch folder and a scratch copy of the report); the
  run folders' records, sheets and labels unchanged; no question, answer or
  sheet key in the commits.
- **[Not verified]** What any candidate does: the owner's run is the first
  time. Nothing is deployed; both first-wave switches are false.
- **[Legal]** No change needed.
- Record and decisions T-71 to T-86: `docs/1.5.0-topics-progress.md`.

## 2026-11-19 (First-wave topics, phase D: the owner's decision, the topics switched on in the app and in the Worker's source, three small fixes; nothing deployed)

- **[Measured]** The owner ran the scoring prompt's second round: 960 calls,
  $1.31; the measurement is closed at $3.83 of $15.00. Production · S · T ·
  ST, false "correct": Conditionals 5 · 4 · 2 · 5 of 132, Comparatives &
  Superlatives 2 · 3 · 3 · 4 of 95, Prepositions 1 · 2 · 3 · 2 of 96;
  everything labelled 14 · 13 · 15 · 16 of 661, agreement 1137 · 1130 ·
  1132 · 1134 of 1163. T helps Conditionals and costs the other topics; no
  candidate is better overall.
- **[Owner decisions]** All five first-wave topics ship in 1.5.0 with the
  production scoring prompt as it is; no candidate becomes the production
  prompt. Passive Voice, Prepositions and Relative Clauses meet all three
  criteria on the pooled reading; Comparatives & Superlatives (2 of 95) and
  Conditionals (5 of 132) are over the false "correct" line and ship on the
  owner's acceptance, not as a pass. Three small fixes ship with it; the
  Modal Past Forms hint card is rewritten; four things wait until after
  1.5.0 (T-87 to T-92).
- **[Engineering, Worker, not deployed]** `FIRST_WAVE_TOPICS_ENABLED = true`.
  The scoring route asks the scorer once more when a response leaves an
  answer without a usable verdict or carries an entry that belongs to no
  answer (`proxy/src/score_retry.ts`); a second incomplete response is a 502,
  so the app keeps the answers on the screen instead of showing a result a
  question short. Not repeated when the first call took more than 18 s (the
  app waits 40 s). The quota is counted once. Log line `score_incomplete`,
  counts only.
- **[Engineering, app]** `kFirstWaveTopicsEnabled = true`: ten cards on
  Topic Practice, all ten in Home's showcase. A weak spot keeps its own
  topic on Review and on Home (`topicOfWeakSpot`; five lookups knew only the
  Daily Test's five and fell back to Gerund vs. Infinitive). The copy that
  counts topics already took the real number: it says 10 in the eight
  languages. The Daily Test keeps its five topics.
- **[Fix, app]** The practice loading screen says "Writing your questions on
  <topic>…", with no number, in the eight languages (a set can arrive a
  question short). An empty practice set is a failed generation: the app's
  general sentence, no session counted.
- **[Copy]** The Modal Past Forms hint card (English, as every card): "could
  / would: the past of can / will", "Reported: "I can" → she said she
  could", "modal + have + past participle: past events", "must have: sure ·
  should have: regret". The harness's copy is in step.
- **[Docs]** `docs/1.5.0-topics-report.md`: the closing "Decision" section
  (the report's tooling keeps it last). `proxy/README.md`: "Owner checklist —
  deploy for 1.5.0 (first-wave topics)": what goes live, the checks right
  after, how to go back. `DEVICE-CHECKS.md`: "First-wave topics (1.5.0) —
  after the Worker's deploy", T-1 to T-8. Two dated notes in the spec.
- **[Verified]** The proxy: typecheck clean, `npm test` 737 passed (30
  files); `wrangler deploy --dry-run` builds 104.46 KiB and uploads nothing.
  The app: `flutter analyze` no issues, `flutter test` 2890 passed. Swift
  RunnerTests: 23 tests, 0 failures (iPhone 18 Pro simulator). `flutter
  build ios --release --no-codesign`: built, 50.4 MB, arm64, with the widget
  extension, 1.4.0 (7).
- **[Not verified]** Nothing on a device, nothing against the live Worker,
  no screen looked at in a simulator. Nothing was deployed; no API call; no
  version bump; not merged into `main`.
- **[Legal]** No change needed: no new data, no new service.
- **[Next, the owner's]** The deploy, then the device checks, then the merge
  and the 1.5.0 build.
- Record and decisions T-87 to T-110: `docs/1.5.0-topics-progress.md`.

## 2026-11-19 (UI polish fix round 6 on branch `ui-polish-widgets`; the Worker deployed for 1.5.0 by the owner; not on `main`, not shipped)

- **[Owner]** Deployed the Worker for 1.5.0: version
  `a3f736ef-0877-4200-b0b2-a996ef20cca0` (the earlier one,
  `18d87c6b-5f7b-4290-a08b-f07a32565511`, is the rollback point); `/health`
  answered `ok`, a Conditionals practice request `200`. Installed the build
  of `ui-polish-widgets` over his test build. On the phone: the ten topic
  cards show, practice sets of the new topics generate and are scored,
  their weak spots appear in Review. He found one flow defect and two
  things to look into (`docs/design/ui-polish/handoff/FIX6.md`).
- **[Fix, app]** The day's step plays before the rest scene. With the
  practice allowance used before the Daily Test (free: the ticket;
  Premium: every session), Home showed the rest scene as soon as the test
  was saved and the step was never seen. Now Home keeps the mountain, the
  pawn walks, a save point shows its light and its name, the pawn rests
  for 1 s, and the rest scene fades in over Home (400 ms; 150 ms under
  Reduce Motion). N01 opens when the scene stands. Leaving Home once the
  walk has begun shows the scene on return; no step to show brings it at
  once; the other order is unchanged. SPEC v14, §1.8.
- **[Fix, app]** Review's inline mistake. A multi-blank practice answer is
  stored as the whole line that holds the blanks, instruction and
  bracketed cues included; the card walked the answer and the correction
  in step, so the wrong word landed in the wrong place and the rest of the
  line was appended struck through. The card now follows the diff's own
  alignment; nothing stored changes, so the records on phones are drawn
  right. The older topics' multi-blank lines could show the same and are
  covered.
- **[Fix, app, found by the smoke walk]** Review's weak spots are read
  again when Review is the top route again: after a practice started with
  the ticket, "Back to topics" showed the old list.
- **[Measured, not changed]** The Daily Test card's companion: filmed on
  the simulator, the hop is drawn as specified (16.3 pt up every 1.2 s,
  back on the ground after 0.58 s, not clipped). Whether that is large
  enough at this size is the owner's call.
- **[Verified]** After the last code change: `flutter analyze` clean, 2925
  Flutter tests and 23 Swift tests pass, the simulator build with
  `xcodebuild` and the release build (`--no-codesign`, 50.3 MB, with the
  widget extension, 1.4.0 (7)) succeed. Two smoke walks on the simulator in
  Turkish as a free user, the practice on a local stand-in (no AI call):
  the ticket first, then the Daily Test (the step walks, the pawn rests,
  the rest scene follows 5.9 s after "See your climb" on a save point day,
  N01 over it); and a fresh install in the other order (the rest scene
  with N01 at once, as before).
- **[Not verified]** Anything on a device. The owner's check is the first
  section of `DEVICE-CHECKS.md`, "Fix round 6 — the next morning".
- **[Not done]** No deploy, no API call, nothing under `proxy/` changed, no
  version bump, not merged into `main`.
- **[Disk]** 18 GiB free before, 17 GiB after the builds and the walks.
- Record and decisions F6-1 to F6-14:
  `docs/design/ui-polish/handoff/PROGRESS.md`, "Fix round 6".

## 2026-11-21 (1.5.0 release preparation, part 1: merged into `main`, version `1.5.0+8`; not built for the store, not submitted)

- **[Owner]** Reported his device checks of 19 to 21 November and gave
  his word for the merge and the version bump: the day's step plays
  before the rest scene; Review's inline mistakes on the new topics seen
  (2026-11-19); the reminders arrive and the widgets work; the Daily Test
  card's companion stays as specified; everything else works, not
  itemised. Recorded at the top of
  `docs/design/ui-polish/handoff/DEVICE-CHECKS.md` (on the branch, before
  the merge).
- **[Merge]** `ui-polish-widgets` merged into `main` with `--no-ff`
  (`423560e`), no conflict: `main` had nothing the branch lacked (the
  November fixes, `8d4183b` and the lira symbol, were already in it).
  The branch stays.
- **[Version]** `1.5.0+8` (`a266f60`). The built product reads 1.5.0 (8)
  for the app and for the widget extension. 1.4.1's two fixes ship inside
  1.5.0.
- **[Verified on `main`]** `flutter analyze` clean; `flutter test` 2925
  passed; Swift tests 23 passed; the simulator build with `xcodebuild`
  and `flutter build ios --release --no-codesign` (50.3 MB, with the
  extension) succeed; `preflight.sh` passes. `main` pushed.
- **[Tool]** `scripts/release_ipa_check.sh` also checks the widget
  extension: present, the same version and build as the app, and the App
  Group in both signatures (`080f3d1`; tested on IPAs made from the
  release build, not on a store IPA).
- **[Read]** Against 1.4.0's source (`c37757a`): no new Dart, pod or Swift
  package; new are the widget target, the App Group entitlement on both
  targets and the `grammarlens` URL scheme. Nothing of a new kind is
  collected, sent or shared (local reminders, widgets fed on the device);
  `product.yaml` `legal` unchanged.
- **[iPad tour, simulator]** iPad Pro 13-inch and iPad mini, light and
  dark, English (and Turkish and Arabic on the 13-inch), the practice on a
  local stand-in (no AI call); driver `tool/ui_polish/ipad_tour_driver.dart`
  (`064d630`). No blocking finding, so no fix. For the owner: sheets (N01,
  the length picker) and the mountain intro keep their old colours when
  the system appearance changes while they are open; Welcome and the Day 0
  results use the full iPad width; on a second day N01 opens before the
  day's step walks. Upside-down portrait not walked.
- **[Owner's correction during the run]** Fewer simulators: the mini got
  one fresh-install walk only; the other walks ran on the 13-inch only; no
  further build; simulators shut down, the stand-in stopped.
- **[Disk]** 11 GiB free at the start, 15 after the allowed deletions,
  6.5 at the end: the two iPad simulators' new data (about 7.5 GB) is not
  an allowed deletion.
- **[Not done]** No `flutter build ipa`, no upload, no TestFlight, no App
  Store Connect call, no deploy, nothing under `proxy/`, no API call, no
  signing change. Store texts and screenshots not started.
- Record and decisions R-1 to R-8: `docs/1.5.0-release-progress.md`; the
  owner's steps: `docs/1.5.0-release-steps.md`.

## 2026-11-21 (Fix round 7 on `main`: N01 after the day's step, sheets follow an appearance change; version unchanged, not built for the store)

- **[Owner]** Decided to fix two findings of the iPad tour before the store
  build (`docs/design/ui-polish/handoff/FIX7.md`).
- **[Fix, app]** N01 after the day's step. On a second day, "See your climb"
  brought Home with N01 already open; the pawn walked only after it was
  closed. N01 waited only for `_climbAnimating`, which the climb load sets
  after several awaits, so it opened in that window (reproduced in a test
  before the change). It now waits while today's step is pending or
  walking, until the arrival and what follows it (a save point's name, a
  month card) have ended, then the same 1 s beat as fix round 6; on a rest
  day it still follows the rest scene. With no step to show, or a failed
  climb load, it opens at once; it is never lost. SPEC v15, §1.8.
- **[Fix, app]** The app's sheets (N01, the length picker, the name, the
  sort, the time wheel, the daily limit) follow an appearance change while
  open: `showAppSheet` fixed the opener's card colour as the route's
  background; the surface is now painted in the sheet's own build. The
  mountain intro, listed with it, was not a defect (the tour's capture was
  taken before the redraw); a test holds it. Scrims and the toast's
  background are left (readability unaffected).
- **[Verified]** `flutter analyze` clean; 2939 Flutter tests (14 new) and 23
  Swift tests pass; the simulator build and the release build
  (`--no-codesign`; app and widget extension 1.5.0 (8)) succeed. A walk on
  the iPhone 18 Pro simulator in Turkish, a second day: the step, Halfway
  Hut's name, the beat, then N01 6.0 s after the tap; with N01 open the
  appearance switched to dark and back and the sheet followed.
- **[Simulators]** The two iPad simulators of part 1 erased (not deleted);
  one simulator booted at a time; none left booted by this run; the owner's
  "BirdPerch" simulator untouched.
- **[Disk]** 5.7 GiB free at the start, 13 after the erase, 12 at the end
  (after the allowed deletions).
- **[Not done]** No store build, no upload, no submission, no deploy, no API
  call, no signing or version change. Nothing on a device.
- Record and decisions R-9 to R-15: `docs/1.5.0-release-progress.md`, "Fix
  round 7".

## 2026-11-23 (1.5.0 App Store Connect draft upload and verification)

- **[App Store Connect]** The owner uploaded build 8 earlier. After the
  dry run and the owner's approval, the iOS 1.5.0 draft was created and
  build 8 attached. The draft is `PREPARE_FOR_SUBMISSION` with manual
  release.
- **[Store page]** Descriptions and What’s New were uploaded in eight
  locales. The six iPhone and six iPad screenshots in each locale were
  uploaded and ordered (96 total). The shared header was uploaded once
  and placed in all eight locales. 120 inherited placements were
  detached from the draft while their library assets were retained.
- **[Review]** Notes for Review were uploaded and matched exactly. Contact
  and demo account settings were preserved. App Store Connect reported
  0 attachment(s) on the draft.
- **[Verified]** The API read-back passed. It checked the texts, screenshot
  order, checksums and processing states, and the eight header associations.
  Live 1.4.0 remained in distribution with its original text and screenshot
  counts. Dry run and read-back are under `screenshots/1.5.0/asc/`.
- **[Next, the owner]** Review any App Store Connect prompts and submit the
  draft. The API run did not submit or release the version.
- **[Screenshots, after the read-back]** The owner had a small revision made
  to the first iPhone 6.9" screenshot (`01-feedback.png`) in seven locales
  (en-US, de-DE, es-MX, pt-BR, ja, ko, ar-SA) at about 14:36Z, after the
  read-back of 14:18Z, and replaced those seven screenshots by hand in App
  Store Connect. Not verified through the API; `read-back.json` keeps the
  checksums of the files it verified. Turkish and all iPad files were
  unchanged.
- **[Submitted]** The owner checked the draft in App Store Connect (App
  Privacy unchanged, no export compliance question) and submitted 1.5.0
  (build 8) for App Review on 2026-11-23, about 18:05 local. Release:
  manual. `product.yaml`: `versions.in_review: 1.5.0` on his word.
- **[Clean-up]** On the owner's request, the iteration material of this
  release that is not tracked in git was deleted to free disk space: the
  screenshot drafts under `docs/product/store-150-*`, the previews and
  alternatives in `screenshots/1.5.0/revizyon-11/` (the 96 store images
  and `header.png` kept), two unused task files, and the build captures
  and simulator build products under `build/` (the store archive and IPA
  of build 8 kept until the release).

## 2026-11-24 (1.5.0 approved and released)

- **[Released]** App Review approved 1.5.0 (build 8) on 2026-11-24; the
  owner released it the same day (manual release). 1.5.0 is live on the
  App Store. Recorded on 2026-11-26 from the owner's report.
  `product.yaml`: `versions.live: 1.5.0`, `in_review` empty, on his word.
- **[Next]** The proxy's Anthropic API key expires at the end of December
  2026 and must be renewed. `build/ios/archive` and `build/ios/ipa` of
  build 8 are no longer needed.


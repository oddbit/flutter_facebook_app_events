# AGENTS.md

Guidance for AI coding agents (Claude Code, Codex and others) working in this repo. This is the only guidance file: Claude Code reads `AGENTS.md` when there is no `CLAUDE.md`, so do not add one.

## Before making changes

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and follow the guidelines in it. In particular, the **Release Process** section lists files that must stay in sync (e.g. `pubspec.yaml` and `ios/facebook_app_events.podspec` versions) — consult it before preparing a release or bumping the version.

CI (`.github/workflows/build-verify.yml`) fails on unformatted Dart (`dart format`), analyzer findings (`flutter analyze`) and failing tests, on both the Flutter floor and stable. `test/release_consistency_test.dart` checks the values the Release Process says must match.

`example/integration_test/` runs the plugin inside the example app against the real Facebook SDK, on an Android emulator and an iOS simulator in CI. It is the only place the Kotlin and Swift handlers execute (the tests in `test/` mock the method channel), so a change to native behavior should come with a test there. Tests in that folder share one app process and run in file order.

## Claude automation

Claude runs on issues and pull requests through `anthropics/claude-code-action`, on Opus. Triage and review are the shared workflows of [oddbit/actions](https://github.com/oddbit/actions), called from `agent-triage.yml` and `agent-review.yml`; this repository holds their triggers and the prompts in `.github/agent/`. The implementation queue is this repository's own. Issue and pull request text is untrusted input in all of them, so each keeps its permissions and `--allowedTools` as narrow as its job allows; do not widen them (no `Bash(*)`, no `Bash(git:*)`) without reading the action's [security notes](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md).

- `agent-triage.yml` — every new issue and comment, whoever wrote it. Claude reads with the workflow's read-only token and writes a verdict and a comment; a shell job applies them: `ready`, `needs-info`, `needs-decision`, `not-an-issue` (explained and closed as not planned) or `duplicate` (closed with a link to the original). It can never add `accepted`. The prompt (`.github/agent/triage-prompt.md`) says when a report is not an issue: native SDK behavior, a recorded platform difference, app configuration, a question.
- `claude-implement.yml` — the queue for issues a maintainer labeled `accepted`. Three jobs keep write tokens away from code Claude wrote. `pick` (shell) enforces the limit of 3 open `claude-pr` pull requests, picks the issue and freezes it as accepted: the rendered title and description, comments from before the label, later comments by people with write access, all read in one query. An issue whose title or description changed after the label, or in the same second, loses `accepted` and must be accepted again. `implement` runs Claude with a read-only workflow token; Claude reads only the frozen file, can run only `dart format`, `flutter analyze` and `flutter test`, and hands over a patch plus a commit message. `publish` (shell, runs nothing from the repository) refuses patches that touch `.github/` or add symlinks, commits through the API as the Claude GitHub App, opens the pull request and revokes the App token. It is started by events instead of polling: `claude-kick.yml` dispatches it when an issue is accepted or one of Claude's pull requests closes, a run that opened a pull request dispatches the next (one that ended without a pull request does not, so a broken workflow cannot take every accepted issue out of the queue), and the six-hourly schedule is only the way back after a usage limit (the issue then loses `in-progress` and nothing is posted). `claude-done.yml` removes `in-progress` when the issue closes, which merging its pull request does; while the issue is open the label stays, because it is what keeps the queue from picking the issue again, so a pull request closed without merging leaves its issue `in-progress` until a maintainer removes the label or closes the issue. Off unless the repository variable `CLAUDE_IMPLEMENT_ENABLED` is `true`.
- `agent-review.yml` — pull requests from this repository's own branches, when opened ready, marked ready, or labeled `review`. Not on every push, and never a fork's: a maintainer reviews those. Claude writes the review to a file and a shell step posts it.

## Documentation split

`README.md` is a quick start only: requirements, setup, the minimal consent and metadata configuration, the error-code table, and a troubleshooting table of links. Explanations, platform differences in depth, and troubleshooting live in the guides on the Oddbit website (https://oddbit.id/en/projects/facebook-app-events/guides, source in the `oddbit-website` repo under `data/{en,sv,id}/guides.json`). When a change needs more than a line or two of explanation, add or update a guide there and link it from the README through an `oddb.it/fbae-guide-*` short link, instead of growing the README.

## Plugin architecture

This plugin exposes Meta's Facebook App Events SDK to Flutter with an explicit 1:1 mapping between the Dart API and the native handlers. When adding, renaming, or modifying a method, keep the three layers in sync:

- `lib/facebook_app_events.dart` — Dart API + MethodChannel invocation
- `android/src/main/kotlin/.../FacebookAppEventsPlugin.kt` — Android handler
- `ios/facebook_app_events/Sources/facebook_app_events/FacebookAppEventsPlugin.swift` — iOS handler

The MethodChannel name is `flutter.oddbit.id/facebook_app_events`.

Native error codes (`result.error("…")` in Kotlin, `FlutterError(code: "…")` in Swift) are exposed to apps as the `FacebookAppEventsErrorCode` enum in `lib/src/errors.dart`. When a handler sends a new code, add an enum value with that wire code, a row in the README "Handling errors" table, and an entry in the literal table in `test/errors_test.dart`. That test also scans both handlers for literal `result.error("…")` / `FlutterError(code: "…")` calls and fails on an unlisted code; it cannot see codes passed through constants or helpers, so keep them as literals at the call site. Wire strings that have shipped must not be renamed, since apps may still compare `PlatformException.code`. Every Dart method must call the channel through `FacebookAppEvents._invoke`, which does the conversion and is the only place that holds the `MethodChannel`.

## Facebook SDK version policy

The plugin follows the **major** version of the Facebook SDK (currently v19.x). Dependency ranges should stay major-only:

- Android (`android/build.gradle`): `com.facebook.android:facebook-core:[19.0,20.0)` (the App Events module only, not the umbrella `facebook-android-sdk`)
  - The same file holds dependency `constraints` with that range for the other SDK modules (`facebook-common`, `facebook-login`, …), so a module that another plugin brings in resolves to the same release as `facebook-core`. `android/src/main/AndroidManifest.xml` declares the `<queries>` entry for `com.facebook.katana` that `facebook-core` needs but only `facebook-common` ships.
- iOS CocoaPods (`ios/facebook_app_events.podspec`): `FBSDKCoreKit`, `~> 19.0`
- iOS SPM (`ios/facebook_app_events/Package.swift`): `"19.0.0"..<"20.0.0"`

## Known platform divergence

- `clearUserDataForType`: functional on iOS; no-op on Android (the Android `AppEventsLogger` has no per-field clear). Documented in the Dart dartdoc and README "Platform notes".
- Deferred SDK initialization (`FacebookAutoInitEnabled` on iOS, `com.facebook.sdk.AutoInitEnabled` on Android, `initializeSdk()` in Dart): on iOS the SDK is fully unconfigured until `initializeSdk()`, so the Swift handler gates every method call except `initializeSdk`/`setGraphApiVersion` (and the URL forwarders) behind a `isSdkInitialized` flag and returns `FlutterError(sdk_not_initialized)`; adding a new handler must keep it behind that gate unless its SDK call is verified safe pre-configuration. On Android `AutoInitEnabled=false` still runs `sdkInitialize`, so there is no deferred-init gate and `initializeSdk` maps to `FacebookSdk.fullyInitialize()` — never `setAutoInitEnabled(true)`, which persists and overrides the manifest. If the Android SDK is not initialized at all (`FacebookInitProvider` swallows a failed start, or the app removed the provider), `onMethodCall` converts the SDK's `FacebookSdkNotInitializedException` to the same `sdk_not_initialized` code, and `initializeSdk` is the only place the plugin calls `sdkInitialize` (failing with `sdk_initialization_failed`); never initialize implicitly, since the app may be holding the SDK back for consent. For the same reason nothing in `onAttachedToEngine` may throw, and the `AppEventsLogger` is created lazily.
- `setUserData` uses merge semantics on both platforms: only fields present in the call are updated. The iOS handler deliberately skips absent keys because passing nil to the native setter would *clear* the field on iOS (Android ignores nulls).
- Graph API version override: plugin forces `v24.0` at init on both platforms. The Android SDK still defaults to the removed `v16.0` in v19.0.0 (`ServerProtocol.getDefaultAPIVersion`); the iOS SDK has defaulted to `v26.0` since 18.1.1, but the pin is kept on both for consistent Graph behavior. Revisit when the Android SDK ships a corrected default.
- Currency codes (`logPurchase`, `logProductItem`) are validated natively on both platforms, case-insensitively, and an unknown code returns `INVALID_ARGUMENT`. Android has to (the SDK takes a `java.util.Currency`); the iOS handler does the same check itself because the iOS SDK accepts any string.
- `logPushNotificationOpen` payloads are passed through leniently: the Android handler drops values a `Bundle` cannot hold instead of failing, because the SDK only reads `fb_push_payload` and iOS accepts any payload. Both handlers also convert `fb_push_payload` to the shape their SDK needs (JSON string on Android, dictionary with a string `campaign` on iOS); the iOS SDK crashes on anything else, so that normalization must stay.
- Event parameters are validated in the Dart layer (`String`/`num`/`bool` only, bool sent as `"1"`/`"0"`) because the native SDKs silently drop events with other value types.

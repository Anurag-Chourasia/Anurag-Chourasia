# iOS Ecosystem Architecture & Principal Engineering Guide

**Author:** Anurag Chourasia — iOS Engineer (4.7+ Years Experience)
**Scope:** 3 SwiftUI Host Applications (**MyTV**, **ShowBook**, **Motivation Daily**) · 10 Shared Swift Packages (**SPMs**) · Centralized DevOps & Governance Tooling
**Toolchain:** Swift 6 (`-strict-concurrency=complete`) · Xcode 27.1 · SwiftLint 0.65.1 (Strict) · iOS 17.0+ / iOS 27.0 Simulator

---

## Table of Contents
1. [Executive Summary & Design Philosophy](#1-executive-summary--design-philosophy)
2. [5-Tier Ecosystem Dependency Architecture](#2-5-tier-ecosystem-dependency-architecture)
3. [Deep Dive: Shared SPMs (All 10 Packages)](#3-deep-dive-shared-spms-all-10-packages)
4. [Deep Dive: Clean Architecture + MVVM & File Scopes](#4-deep-dive-clean-architecture--mvvm--file-scopes)
5. [Deep Dive: Host Applications & Runtime Data Flows](#5-deep-dive-host-applications--runtime-data-flows)
6. [Deep Dive: Cross-App Identity, Security, SSO & Edge Cases](#6-deep-dive-cross-app-identity-security-sso--edge-cases)
7. [Principal Engineering Reasoning (Trade-Offs & Decisions)](#7-principal-engineering-reasoning-trade-offs--decisions)
8. [DevOps, Release Candidate, Rollback & Quality Gates](#8-devops-release-candidate-rollback--quality-gates)
9. [Frequently Asked Questions (FAQs)](#9-frequently-asked-questions-faqs)

---

## 1. Executive Summary & Design Philosophy

This ecosystem demonstrates how three independent consumer iOS apps (**MyTV**, **ShowBook**, and **Motivation Daily**) share **ten independently versioned Swift Packages** without coupling to each other, leaking third-party SDKs, or compromising testability.

The architecture is built around five non-negotiable invariants enforced by automated scripts in CI:
1. **Unidirectional Dependency Hierarchy**: Host Apps -> Feature SPMs -> Design SPMs -> Infrastructure SPMs. Lower layers never import upper layers; `Domain/` and `Data/` never import `SwiftUI`, `UIKit`, or `AppKit`.
2. **Protocol-Isolated Vendor Boundaries**: Third-party SDKs (such as `supabase-swift`) are hidden behind pure Swift protocols (`AuthBackend`). Host apps never `import Supabase`.
3. **KeyPath-Driven UI Ergonomics**: All strings (`Text(\.signIn)`), spacing (`.padding(\.sixteen)`), radii (`.cornerRadius(\.eight)`), and colors (`.foregroundStyle(\.action)`) resolve via Swift KeyPaths. Raw UI literals fail `swiftlint --strict` and `check_design_tokens.py`.
4. **Strict Component Sizing Budgets**: Views (`<= 100` lines), atomic components (`<= 70`), ViewModels (`<= 200`), and UseCases (`<= 50`) prevent monolithic files and exponential Swift type-checker compile times.
5. **Deterministic Offline Verification**: Every network, clock, queue, and persistence seam is injectable, enabling `Showcase` demo schemes and 100% deterministic unit, smoke, snapshot, performance, and integration lanes without live network dependencies.

---

## 2. 5-Tier Ecosystem Dependency Architecture

```mermaid
flowchart TD
    subgraph Tier1 ["Tier 1: Host Applications (Clean Architecture + MVVM)"]
        MyTV["MyTV (com.anurag.myTV)"]
        ShowBook["ShowBook (com.anurag.demo.ShowBook)"]
        MotDaily["Motivation Daily (com.anurag.MotivationDaily)"]
    end

    subgraph Tier2 ["Tier 2: Feature & Identity SPMs"]
        AuthKit["AuthKit (0.29.1) — Protocols & SessionManager"]
        AuthSupa["AuthKitSupabase — Private Supabase Adapter"]
        AuthUI["AuthKitUI — AppAuthGate, AuthView, Settings"]
        DevKit["DeveloperProfileKit (1.6.1) — Developer Profile & Links"]
        AuthSupa -.->|implements| AuthKit
        AuthUI --> AuthKit
    end

    subgraph Tier3 ["Tier 3: Design & Localization SPMs"]
        UIComp["UIComponentsKit (1.13.0) — Atomic & Molecular Views"]
        Tokens["DesignTokensKit (1.27.0) — KeyPath Tokens & BrandPalettes"]
        Loc["LocalizationKit (0.13.0) — 538 Keys, 100% Coverage"]
        UIComp --> Tokens
        UIComp --> Loc
        AuthUI --> UIComp
        AuthUI --> Tokens
        AuthUI --> Loc
        DevKit --> UIComp
        DevKit --> Tokens
        DevKit --> Loc
    end

    subgraph Tier4 ["Tier 4: Platform & Infrastructure SPMs"]
        Net["CommonNetworkingKit (2.1.0) — HTTP, Retry, Redaction"]
        Found["FoundationKit (0.3.0) — Logger, Clock, Formatters"]
        Haptics["HapticFeedbackKit (2.0.0) — MainActor Haptics + macOS No-Op"]
        Net --> Found
        AuthKit --> Found
    end

    subgraph Tier5 ["Tier 5: Test & Fixture SPMs (Test / Debug Only)"]
        Snap["SnapshotTestKit (1.1.0) — Scene-Hosted RGBA Comparison"]
        Stub["AppStubData (1.1.0) — Offline JSON Catalogs"]
    end

    Tier1 --> Tier2
    Tier1 --> Tier3
    Tier1 --> Tier4
    Tier1 -.->|Test / Debug Only| Tier5
```

---

## 3. Deep Dive: Shared SPMs (All 10 Packages)

### 3.1 Infrastructure Tier

#### **`FoundationKit` (`v0.3.0`)**
- **Purpose**: Cross-cutting platform primitives with zero UI or network dependencies.
- **Key Abstractions**:
  - `UnifiedLogger`: Structured `os.Logger` wrapper with category/subsystem isolation.
  - `AppClock` / `SystemClock`: Injectable time abstraction so TTLs, debouncing, and recovery expiry tests run deterministically without `sleep()`.
  - `MainQueueDispatching` / `MainQueueDispatcher`: Deterministic main-thread scheduling seam.
  - `ByteCountFormatterFactory`: Shared locale-aware cache-size formatting (used in Developer Settings & Disk Caches).
- **Verified Gate**: `27/27` tests passing (`-strict-concurrency=complete`), `98.93%` line coverage (Gate `>= 90.0%`).

#### **`CommonNetworkingKit` (`v2.1.0`)**
- **Purpose**: Domain-agnostic HTTP/REST transport and image-fetching engine.
- **Key Abstractions**:
  - `HTTPClient`: Async/await `URLSession` wrapper with RFC-compliant status validation, typed HTTP error mapping, and jittered exponential backoff.
  - `HTTPLogger`: Privacy-preserving request/response logger that redacts `Authorization`, `Cookie`, and sensitive headers.
  - `ImageDataFetcher` / `DefaultImageDataLoading`: Concurrent image fetching with cancellation propagation and in-flight deduplication.
- **Verified Gate**: `32/32` tests passing, `97.10%` line coverage (Gate `>= 95.0%`).

#### **`HapticFeedbackKit` (`v2.0.0`)**
- **Purpose**: `@MainActor`-isolated haptic feedback extracted from `MyTV`.
- **Key Abstractions**:
  - `HapticService` protocol (`selection()`, `impact(_:)`, `notification(_:)`, `prepare(_:)`, `play(_:)`).
  - `HapticServiceImpl`: Lazily retains `UIKit` feedback generators on iOS (`#if canImport(UIKit)`) and compiles as a safe no-op on macOS for headless `swift test`.
  - `NoOpHapticService`: Deterministic silence for Previews and tests.
- **Verified Gate**: `8/8` macOS `swift test` + `10/10` iOS Simulator `xcodebuild` tests (`SWIFT_STRICT_CONCURRENCY=complete`).

### 3.2 Design & Localization Tier

#### **`DesignTokensKit` (`v1.27.0`)**
- **Purpose**: System-wide visual contract for spacing, corner radii, typography, SF Symbols, and dynamic brand palettes.
- **Key Abstractions**:
  - `DesignTokensTheme` & `BrandPalette` (`.myTV`, `.showBook`, `.motivationDaily`).
  - SwiftUI `View` and `Image` KeyPath extensions (`.padding(\.sixteen)`, `.cornerRadius(\.eight)`, `.foregroundStyle(\.action)`, `Image(systemName: \.personCropCircleBadgeExclamationmark)`).
- **Verified Gate**: `33/33` tests passing, `98.05%` line coverage (Gate `>= 90.0%`).

#### **`LocalizationKit` (`v0.13.0`)**
- **Purpose**: Compile-time-safe string resolution across `en`, `fr`, and `ar` (with RTL layout direction).
- **Key Abstractions**:
  - `LocalizationController` & `LocalizationProviding` (runtime locale switching without process restart).
  - Generated KeyPath structs (`CommonStrings`, `MyTVStrings`, `ShowBookStrings`, `MotivationStrings`) via `Scripts/generate-localization.sh`.
  - `538` localized keys covering UI, errors, staged password change, reset links, Cross-App SSO, and associated-account deletion warnings.
- **Verified Gate**: `50/50` tests passing, **100.00%** line & region coverage (`2170/2170` lines, Gate `100.0%`).

#### **`UIComponentsKit` (`v1.13.0`)**
- **Purpose**: Stateless, token-driven atomic and molecular SwiftUI components.
- **Key Abstractions**:
  - `ComponentTheme` + `SemanticColors` injected at each app's root (`myTVApp`, `ShowBookApp`, `MotivationDailyApp`).
  - Shared views: `CatalogTile`, `CatalogLayoutMenu`, `SurfaceCard`, `LoadingOverlayView`, `ErrorView`, `EmptyStateMessageView`, `ShowcaseBadgeView`.
  - Enforced by `check_architecture.py` guard tests (`10/10` passing).
- **Verified Gate**: `25/25` tests passing, `87.78%` line coverage (Gate `>= 85.0%`).

### 3.3 Feature & Identity Tier

#### **`AuthKit` (`v0.29.1` — 3 Targets: `AuthKit`, `AuthKitSupabase`, `AuthKitUI`)**
- **Purpose**: Complete multi-app authentication, profile sync, password lifecycle, and Cross-App SSO boundary.
- **Target Separation**:
  - `AuthKit`: Pure public protocols (`AuthBackend`, `AuthLocalizing`, `PendingPasswordRecoveryStoring`, `CrossAppSSOBroking`, `SessionTimestampStoring`), `AuthService`, `SessionManager`, `AuthState`, `AuthSessionError`, `AuthNotice`.
  - `AuthKitSupabase`: Internal adapter (`SupabaseManager`, `SupabaseBackendFactory`, `SupabaseAuthBackend`, `SupabaseAuthBackend+Password`). The **only** target permitted to `import Supabase`.
  - `AuthKitUI`: `AppAuthGate`, `AccountToolbarItem`, `AuthView`, `AccountSheetView`, `UserSettingsSheet`, `UserSettingsProfileSection`, `ChangePasswordSheet` (decomposed into `ChangePasswordVerifyStepView`, `ChangePasswordNewPasswordStepView`, `ChangePasswordResetSection`).
- **Verified Gate**: `77/79` `AuthKitTests` (2 env-gated live Supabase skips) + `22/22` `AuthKitUITests`, `95.58%` coverage (Gate `>= 95.0%`).

#### **`DeveloperProfileKit` (`v1.6.1`)**
- **Purpose**: Reusable "About Developer" screen, portfolio links, and attribution shared across all 3 host apps.
- **Verified Gate**: `9/9` tests passing (`swift test` + `xcodebuild` iOS Simulator).

### 3.4 Test & Fixture Tier (Never Linked in Release)

#### **`SnapshotTestKit` (`v1.1.0`)**
- **Purpose**: Self-contained RGBA pixel-comparison engine (`Snapshot.assert`, `SnapshotAssert.assertVariants`) rendering SwiftUI views inside a scene-hosted `UIWindow` (`414x896`, scale `1`) across Light, Dark, and Accessibility Dynamic Type modes.
- **Boundary**: Linked strictly to `*SnapshotTests` / `*Tests` targets; verified absent from Release binaries by `verify-snapshot-boundary.py`.

#### **`AppStubData` (`v1.1.0`)**
- **Purpose**: Deterministic offline JSON catalogs (`mytv-developer-catalog.json`, book & quote fixtures) powering `Showcase` schemes and Debug fixture presets.
- **Boundary**: Copied only in Debug/Test builds via `Scripts/copy-developer-fixtures.sh`; verified absent from Release bundles by `verify-release-fixtures.py`.

---

## 4. Deep Dive: Clean Architecture + MVVM & File Scopes

Every host application enforces a strict 4-layer directory layout where each file has a single, bounded responsibility:

```
HostApp/
├── App/            # Composition Root (AppDI / AppContainer), App Entry, Launch Wrappers, DeepLinkRouter
├── Domain/         # Pure Swift Entities (Sendable), Repository Protocols, Single-Action UseCases, Domain Errors
├── Data/           # Repository Impls, Network Clients/Endpoints, DTOs + Mappers, Disk/CoreData Caches
├── Presentation/   # Screens (*View.swift), Child Components, ViewModels (*ViewModel.swift), Shared Helpers
├── Developer/      # #if DEBUG DeveloperSettingsView, Presets, Stub Overrides (stripped in Release)
└── Configuration/  # Config.xcconfig, Secrets.xcconfig.template, gitignored Secrets.xcconfig
```

### Component Size Budgets (`Scripts/check_architecture_metrics.py --strict`)

| Layer | Component Role | Max Type Body | Max File Length | Decomposition Rule |
| :--- | :--- | :---: | :---: | :--- |
| **Presentation** | SwiftUI Screen (`*View.swift`) | **80 lines** | **100 lines** | Decompose sub-sections into child views (`Components/`) |
| **Presentation** | Atomic UI Component | **50 lines** | **70 lines** | Small stateless tiles, rows, bars, banners |
| **Presentation** | ViewModel (`*ViewModel.swift`) | **150 lines** | **200 lines** | State container calling Domain `UseCase`s; split actions/state into `+Actions`/`+State` |
| **Domain** | UseCase (`*UseCase.swift`) | **30 lines** | **50 lines** | Single business action (`execute()` / `callAsFunction()`) |
| **Domain** | Entity / Repository Protocol | **60 / 30 lines** | **80 / 40 lines** | Pure `Foundation` structs (`Sendable`, `Identifiable`) and `async throws` protocols |
| **Data** | Repository Impl / Network / Cache | **120 / 100 / 100** | **150 / 130 / 140** | Extract DTO mapping into `*+Mapper.swift` (`<= 80` lines) |
| **App** | Composition Root (`AppDI`) | **120 lines** | **150 lines** | Factory methods wiring `Data` -> `Domain` -> `Presentation` |

---

## 5. Deep Dive: Host Applications & Runtime Data Flows

### 5.1 MyTV — IPTV Catalog & Live Stream Playback

- **Core Files**:
  - `App/`: `myTVApp.swift`, `TVLaunchView.swift`, `AppDI.swift`, `AppDeepLinkRouter.swift`
  - `Domain/`: `Channel.swift`, `Stream.swift`, `Category.swift`, `ChannelRepository.swift`, `FetchChannelsUseCase.swift`, `FilterChannelsUseCase.swift`, `FetchStreamsForChannelUseCase.swift`, `ManageChannelCacheUseCase.swift`
  - `Data/`: `IPTVAPIService.swift`, `M3UParser.swift`, `ChannelRepositoryImpl.swift`, `ChannelDiskCache.swift`, `Channel+Mapper.swift`, `Stream+Mapper.swift`, `FavoriteChannelStore.swift`
  - `Presentation/`: `ChannelListView.swift`, `ChannelListViewModel.swift` (`+Actions`, `+State`), `StreamListView.swift`, `StreamListViewModel.swift` (`+Lifecycle`, `+Playback`), `StreamPlayerView.swift`, `HapticServiceImpl.swift`

```mermaid
flowchart TD
    UI["ChannelListView"] --> VM["ChannelListViewModel"]
    VM --> FetchUC["FetchChannelsUseCase"]
    VM --> FilterUC["FilterChannelsUseCase (Combine)"]
    FetchUC --> Repo["ChannelRepositoryImpl"]
    Repo -->|Live| API["IPTVAPIService + M3UParser"]
    Repo -->|Offline / 429| Disk["ChannelDiskCache (Atomic Stale Cache)"]
    UI -->|Select Channel| StreamVM["StreamListViewModel"]
    StreamVM --> Player["StreamPlayerView (AVPlayer Candidate Fallback)"]
    VM --> Haptics["HapticServiceImpl (Reduce Motion + AppRuntime Gated)"]
```

- **Key Engineering Patterns**:
  - **Atomic Stale-Cache Fallback (`ADR_001`)**: `ChannelDiskCache` writes atomically and serves stale data with an `OfflineBanner` when offline or rate-limited.
  - **Playback Race Protection**: `StreamListViewModel+Playback` cancels stale candidate probes on dismissal or channel switch (`PlaybackLifecycleRaceTests`).

### 5.2 ShowBook — Open Library Discovery & Core Data Persistence

- **Core Files**:
  - `App/`: `ShowBookApp.swift`, `BookRootViews.swift` (`CloudBookRoot`, `LocalBookRoot`), `AppDI.swift`, `AppDeepLinkRouter.swift`
  - `Domain/`: `DiscoverEntities.swift`, `BookDetailsEntities.swift`, `LibraryEdition.swift`, `SearchBooksUseCase.swift`, `FetchDiscoverCategoryUseCase.swift`, `FetchBookDetailsUseCase.swift`, `FetchBookmarksUseCase.swift`, `ToggleBookmarkUseCase.swift`
  - `Data/`: `DiscoverService.swift`, `BookDetailsService.swift`, `BookSearchRepositoryImpl.swift`, `BookmarkRepositoryImpl.swift`, `BookCatalogCache.swift`, `Persistence.swift` (`+Configuration`, `+Migration`, `+Books`, `+BookQueries`)
  - `Presentation/`: `DashboardView.swift`, `DiscoverView.swift`, `BookDetailsView.swift`, `EditionDetailsView.swift`, `BookmarkView.swift`, `UserViewModel.swift` (`+CloudAccount`), `ShowBookUserSettingsSheet.swift`

```mermaid
flowchart TD
    Root["CloudBookRoot / LocalBookRoot"] --> Dash["DashboardView + DiscoverView"]
    Dash --> SearchVM["DashBoardViewModel (TextField Debounce)"]
    SearchVM -->|Cancel Prior Task| SearchUC["SearchBooksUseCase"]
    SearchUC --> Repo["BookSearchRepositoryImpl"]
    Repo --> Net["DiscoverService / BookCatalogCache"]
    Dash -->|Tap Book| Details["BookDetailsView -> EditionDetailsView"]
    Details --> BookmarkUC["ToggleBookmarkUseCase"]
    BookmarkUC --> CoreData["Persistence (ShowBookV1..V7 + Owner UUID Migration)"]
```

- **Key Engineering Patterns**:
  - **Core Data Schema Versioning (`ADR_001`)**: `ShowBookV1`–`ShowBookV7` with `PersistenceRelationshipTests` verifying legacy store migration and per-user `ownerID` / `userUUID` isolation.
  - **Non-Destructive Profile Sync**: `CloudBookRoot` keys `.task(id:)` on `user.id|email` and observes `.onChange(of: user)` -> `userViewModel.syncCloudProfile(user:)`, updating profile metadata and `UserDefaults` without tearing down the navigation stack.

### 5.3 Motivation Daily — Multi-Provider Quotes & Wallpaper Studio

- **Core Files**:
  - `App/`: `MotivationDailyApp.swift`, `MotivationLaunchView.swift`, `AppContainer.swift` (`+Factories`), `AppDeepLinkRouter.swift`
  - `Domain/`: `Quote.swift`, `Wallpaper.swift`, `FavoriteQuote.swift`, `PrefetchFeedPageUseCase.swift`, `AddFavoriteQuoteUseCase.swift`, `RemoveFavoriteQuoteUseCase.swift`, `LoadFavoritesUseCase.swift`, `CacheFavoriteImageUseCase.swift`
  - `Data/`: `APIService.swift`, `QuotableClient.swift`, `ZenQuotesClient.swift`, `AdviceSlipClient.swift`, `PicsumURLFactory.swift`, `DefaultQuoteRepository.swift`, `DefaultWallpaperRepository.swift`, `DefaultFavoritesRepository.swift` (`+Accounts`, `+Images`), `QuoteDiskCache.swift`
  - `Presentation/`: `HomeView.swift` (`+Coordination`, `+Subviews`, `+Actions`), `FeedPageViewModel.swift` (`+Loading`, `+Sizing`), `QuoteViewModel.swift`, `WallpaperViewModel.swift`, `ImageLoader.swift`, `QuoteImageComposer.swift`, `ShareImageQuoteView.swift`

```mermaid
flowchart TD
    Home["HomeView"] --> FeedVM["FeedPageViewModel"]
    FeedVM --> PrefetchUC["PrefetchFeedPageUseCase"]
    PrefetchUC --> QuoteRepo["DefaultQuoteRepository"]
    QuoteRepo -->|Fallback Chain| Providers["Quotable -> ZenQuotes -> AdviceSlip -> QuoteDiskCache"]
    Home --> Loader["ImageLoader (Actor Request Coalescing)"]
    Home -->|Share| Composer["QuoteImageComposer (Fullscreen / 1:1 / 16:9 / 9:16)"]
    Home -->|Favorite| FavRepo["DefaultFavoritesRepository (Owner-Scoped)"]
```

- **Key Engineering Patterns**:
  - **Multi-Provider Fallback + Actor Image Coalescing**: Degrades gracefully across three quote APIs and `QuoteDiskCache`, while `ImageLoader` deduplicates concurrent wallpaper downloads.
  - **Account-Scoped Favorites**: `AppContainer.makeCurrent(favoritesOwnerID: user.id)` isolates saved quotes and cached wallpaper assets per authenticated user.

---

## 6. Deep Dive: Cross-App Identity, Security, SSO & Edge Cases

1. **Cross-App Profile Sync (`R1`)**:
   - `SupabaseAuthBackend.updateProfile` writes `first_name`, `last_name`, `full_name`, and `phone` / `phone_number` into `user_metadata` in a single round-trip (avoiding `UserAttributes(phone:)` which triggers `400 sms_disabled` when SMS auth is off).
   - `ConfiguredAuthGate` runs `refreshAndValidateSession()` concurrently with `observeAuthChanges()` on launch and on `scenePhase == .active`, and `UserSettingsSheet` refreshes on `.onAppear`.
2. **Universal Callback Parsing & Cold-Launch Replay (`R2`)**:
   - `SupabaseAuthBackend.handleCallback(_:)` supports all 3 Supabase link formats: `token_hash` (`verifyOTP`), PKCE `code` (`session(from:)`), and implicit `access_token` + `refresh_token` (`setSession`).
   - `SessionManager.handleCallback(_:)` serializes behind `activeValidationTask` and `waitUntilIdle()`, tracks a TTL-bounded `PendingPasswordRecoveryStoring` state, avoids the `revision` race when `observeAuthChanges()` emits `.signedIn`, and maps expired links to `.resetLinkExpired` instead of `.sessionExpired`.
   - In `#if DEBUG`, `TVLaunchView`, `AppLaunchView`, and `MotivationLaunchView` capture `.onOpenURL` even while `DeveloperSettingsView` is visible, auto-dismiss it when `AppRuntime.authenticationEnabled` is active, and replay `pendingCallbackURL` / `pendingSSORequestURL` into `AppAuthGate`.
3. **Staged Change Password & 3-Try Reset Link (`R3`)**:
   - `ChangePasswordSheet` starts in `.verifyCurrent` (hiding new-password fields). `verifyCurrentPassword(_:)` validates against an **ephemeral, in-memory `SupabaseClient`** so 1, 2, or 3 failed attempts never corrupt the active Keychain session. After 3 failures, **Send Reset Link** is revealed with explicit `redirectTo: configuration.callbackURL`.
4. **Scoped Logout & Multi-Account Deletion Isolation (`R4`)**:
   - In-app password change calls `signOut(scope: .others)` (keeping the verified current app logged in while revoking the other 2 apps).
   - Forgot-password reset links call `signOut(scope: .global)` (revoking all 3 apps).
   - Account deletion deletes the user on Supabase and clears only that `user.id`'s shared SSO watermark; sibling apps signed into that same account log out on foreground/launch, while sibling apps signed into a *different* account remain signed in.
5. **Hybrid Cross-App SSO (`CrossAppSSOBroking`)**:
   - Uses a Shared Keychain Access Group (`M4HZKMDG75.com.anurag.shared-auth` via `*.entitlements`) paired with URL-scheme handoff (`mytv-auth://`, `showbook-auth://`, `motivationdaily-auth://`) and `AppDeepLinkRouter` modal-collision guards, allowing one-tap **"Continue with \<App\>"** sign-in across apps.

---

## 7. Principal Engineering Reasoning (Trade-Offs & Decisions)

| Decision | Rejected Alternative | Why This Scales Better |
| :--- | :--- | :--- |
| **10 Focused SPMs** | Single monolith or 1 giant "CoreKit" | Enforces strict dependency direction, independent SemVer, and module-level coverage gates (`100%` on `LocalizationKit`, `95%` on `AuthKit`/`CommonNetworkingKit`). |
| **KeyPath UI Extensions** | String literals or verbose `DesignTokens.Spacing.s16` | Compile-time checked, concise at call sites, and trivially linted via regex rules in `.swiftlint.yml`. |
| **`AuthBackend` Protocol Boundary** | Importing `Supabase` directly in Host Apps | Zero vendor lock-in; host apps and `AuthKitUI` never touch `SupabaseClient`, enabling fast `MockSupabaseURLProtocol` tests. |
| **Ephemeral `SupabaseClient` for Password Verify** | Calling `client.auth.signIn` on active client | Prevents failed old-password attempts from clearing or overwriting the active Keychain session. |
| **Hybrid Keychain + URL Scheme SSO** | Silent auto-login across all 3 apps | Silent auto-login breaks multi-account usage (e.g. Account A in MyTV, Account B in ShowBook); explicit **"Continue with \<App\>"** preserves user intent and revocation watermarks. |
| **Component Sizing Budgets** | Unbounded View/ViewModel file sizes | Keeps Swift type-checker fast, enforces atomic decomposition, and keeps PR diffs reviewable. |

---

## 8. DevOps, Release Candidate, Rollback & Quality Gates

- **Centralized Pin Sync (`DevOps/sync-package-pins.py`)**: Single source of truth updating `Scripts/dependencies.json`, `Package.resolved`, and `project.pbxproj` across all 3 host apps, verified by `Scripts/verify_pins.py`.
- **Static & Architecture Gates**: `Scripts/lint.sh` (`swiftlint --strict` 0.65.1), `Scripts/check_architecture_metrics.py --strict`, `Scripts/check_design_tokens.py`, `Scripts/verify-submodules.py`.
- **Test & Coverage Lanes**: `test-fast.sh`, `test-smoke.sh`, `test-snapshots.sh`, `test-performance.sh` (`OSSignposter`), `test-integration.sh`.
- **Release & Rollback Readiness**: `Scripts/release-candidate.sh` produces unsigned Release simulator RC builds, verifies `AUTHKIT_ENABLED = false` in `Info.plist`, checks `verify-snapshot-boundary.py` and `verify-release-fixtures.py` (`nm` symbol audit), and `Scripts/rehearse-rollback.sh` validates detached-worktree rollback to `HEAD~1`.

---

## 9. Frequently Asked Questions (FAQs)

**Q1: Why maintain 10 separate SPM repositories instead of one monorepo?**
Separate SPMs model how multi-team enterprise iOS organizations ship platform SDKs with independent semantic versioning, strict concurrency compilation, and per-package coverage gates (`100%` on `LocalizationKit`, `95%` on `AuthKit` and `CommonNetworkingKit`).

**Q2: How do you prevent `SnapshotTestKit`, `AppStubData`, or `DeveloperSettingsView` from shipping in Release builds?**
`SnapshotTestKit` is linked only to test targets (`verify-snapshot-boundary.py`). `AppStubData` fixtures and `DeveloperSettingsView` are guarded behind `#if DEBUG` and audited against Release binaries via `verify-release-fixtures.py` and `nm` symbol checks in `Scripts/release-candidate.sh`.

**Q3: Why does Cross-App SSO use Hybrid Keychain + URL Scheme instead of silent auto-login?**
If a user signs into `ShowBook` with Account B while `MyTV` uses Account A, silent auto-login would overwrite Account B. Explicit **"Continue with \<App\>"** with a revocation watermark (`SessionTimestampStoring`) gives one-tap convenience without violating multi-account isolation.

**Q4: Why does in-app Change Password keep the current app logged in while Forgot Password logs out all 3 apps?**
In-app Change Password already verified the user's current password on-device, so `signOut(scope: .others)` revokes the other 2 apps without interrupting the active session. Forgot Password is an out-of-band recovery flow, so `signOut(scope: .global)` forces a clean re-authentication across all 3 apps.

**Q5: How do you ensure profile updates sync reliably across all 3 apps without a custom backend table?**
`SupabaseAuthBackend.updateProfile` writes `first_name`, `last_name`, and `phone` to `auth.users.user_metadata` in one round-trip, and `ConfiguredAuthGate` calls `refreshAndValidateSession()` (`GET /auth/v1/user`) on launch, foreground (`scenePhase == .active`), and Settings presentation—updating local state when valid and signing out only on auth revocation (`401`/`403`/missing session), never on offline `URLError`.

**Q6: How are tests kept deterministic with zero network flakiness?**
`CommonNetworkingKit` and `AuthKit` accept injected `URLSessionConfiguration` (`MockURLProtocol` / `MockSupabaseURLProtocol`), `FoundationKit` provides `AppClock` and `MainQueueDispatching`, and `Motivation Daily` runs local TLS fixture servers in `test-integration.sh`.

**Q7: How do you demo all 3 apps without Supabase credentials?**
Every host app ships a dedicated **`Showcase`** Xcode scheme (`myTV Showcase`, `ShowBook Showcase`, `MotivationDaily Showcase`) backed by `AppStubData` offline fixtures.

# Packet – Mobile Systems Design Micro‑Learning (iOS)

> **Five‑minute, diagram‑first lessons on mobile systems design.**
> Topics: networking (retries, backoff, idempotency), offline sync, background tasks, image pipelines, auth, observability.

---

## Why Packet exists

Mobile engineers don’t need another 45‑minute video. We need crisp, skimmable bites we can finish in a queue. Packet delivers **one daily bite** with a **diagram**, **one interactive trade‑off**, and a **micro‑quiz**, plus **spaced repetition** to lock it in.

## Feature highlights (v1)

* **Today**: start a 5‑minute bite; see streak + due reviews
* **Session**: 3–5 cards (concept → scenario → quiz), instant feedback
* **Review**: SM‑2‑style scheduling (Easy/Good/Hard)
* **Library**: curated tracks (Caching, Push, Background, Images, Auth, Observability)
* **Share Poster**: weekly progress poster (ImageRenderer)
* **Notifications**: single respectful daily nudge
* **Offline‑first**: bundled content; progress syncs when online

## Tech stack

* **iOS 17+**, **Swift 6**
* **SwiftUI** (`@Observable`, `@Bindable`, `Canvas`, `ImageRenderer`)
* **SwiftData** (progress), **CloudKit** (optional future sync)
* **ActivityKit** (optional Live Activity countdown)
* **App Intents / Widgets** (Today widget)
* **Clean architecture**: Views ↔ ViewModels ↔ Use Cases ↔ Repositories

## Architecture (SOLID, testable)

* **Views (SwiftUI)**: no logic; render state; fire intents
* **ViewModels (@MainActor, @Observable)**: presentation state + ephemeral effects (events)
* **Use Cases (pure Swift)**: domain rules (e.g., `LoadDailyBite`, `SubmitAnswer`, `ScheduleNextReview`, `GeneratePoster`)
* **Repositories (protocols)**: `ContentRepo`, `ProgressRepo`, `Notifications`, `PosterRenderer`, `Clock`, `UUIDGen`
* **Seams**: time/UUID, debouncer/scheduler, storage, image rendering, notifications (DI via initializers)

## Folder layout

```
Packet/
├─ Packages/
│  └─ PacketCore/                  # Swift Package (domain + protocols + scheduler)
│     ├─ Sources/PacketCore/
│     │  ├─ Domain/               # Use cases, models (no Apple frameworks)
│     │  ├─ Repos/                # Protocols only
│     │  └─ Utils/                # Clock, UUID, Scheduler
│     └─ Tests/PacketCoreTests/
├─ App/
│  ├─ Screens/                     # SwiftUI views (Today, Session, Review, Library, Summary, Onboarding)
│  ├─ ViewModels/
│  ├─ UseCases/                    # Thin adapters to PacketCore
│  ├─ ReposImpl/                   # SwiftDataProgressRepo, JSONContentRepo, NotificationsImpl
│  ├─ Services/                    # PosterRenderer (ImageRenderer)
│  ├─ Assets/
│  │  └─ Content/                  # JSON/Markdown bites + vector diagrams
│  └─ Resources/
├─ Docs/
└─ .github/workflows/ci.yml        # build + tests + DocC
```

## Content format (authoring schema)

All bites are markdown with front‑matter. Linted at build time.

```yaml
---
id: caching-etags-01
track: Caching
title: ETags for Conditional Requests
time: 4min
alt: "Diagram of client ↔ server with ETag token bucket"
tags: [http, caching, etag, mobile]
diagram: etags-v1            # vector asset key
quiz:
  prompt: Client has ETag "abc123"; server returns 304. What now?
  choices:
    - text: Re-download full resource
      correct: false
    - text: Serve cached body; refresh freshness
      correct: true
tradeoff:
  prompt: ETag vs Last-Modified
  a: Strong validation; cost compute/headers
  b: Weaker; cheap; clock skew risk
references:
  - title: URLSession Caching
    url: https://developer.apple.com/…
---
**Core idea:** Use ETags to avoid re-downloading unchanged resources…
```

## Getting started

1. **Requirements**: Xcode 16+, iOS 17+ target, Swift 6.
2. Clone repo, open `Packet.xcodeproj`.
3. Run the **App** target on iPhone 15/16 simulators.
4. Content lives in `App/Assets/Content/*.md` → compiled into a JSON bundle at build.
5. Tests live in `Packages/PacketCore/Tests` (domain) and `App/**/Tests` (presentation).

## Contributing (content)

* Keep to **one idea per bite**; ≤250 words; exactly **one correct** quiz choice.
* Provide **alt text**; diagrams must be your own.
* Attribute inspiration via `references`.
* Submit as PR; CI lints schema and runs link checks.

## Roadmap

* v1: Today, Session (concept/quiz/scenario), Review, Library, Share Poster (1 theme)
* v1.1: Interactive trade‑off slider card; more poster themes
* v2: Squads (private groups), Live Activity countdown, remote content updates
* v3: Audio/TTS toggle, deep dives, author portal

## License

* **App code:** MIT
* **Content:** CC BY‑SA 4.0 (unless otherwise noted)

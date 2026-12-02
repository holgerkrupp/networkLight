# Agent Instructions

## Engineering Philosophy — Pragmatic Solo Developer

This project is maintained by a solo developer, often as a free, open-source application with a small user base. Optimize for useful, reliable software with minimal complexity and maintenance effort. Do not apply big-company processes or engineering standards unless explicitly requested.

This section is the default decision rule for scope, testing, and implementation effort. Preserve explicit project-specific requirements, especially data safety, privacy, security, platform constraints, and documented user-visible behavior. Interpret generic checklists proportionally to the change rather than expanding every task into a major project.

### 1. Simplicity first

- Prefer the simplest implementation that solves the actual problem for realistic users.
- Follow existing architecture, patterns, and native platform APIs.
- Avoid unnecessary abstractions, protocols, layers, dependencies, configuration, and infrastructure.
- Do not build generic frameworks for one-off functionality or speculate about future use.
- Prefer small, understandable changes over large rewrites; remove obsolete code when safe.
- If a simple approach handles roughly 90–95% of realistic cases, prefer it over a much more complex approach to theoretical completeness, unless the remainder risks user data, security, or essential functionality.

### 2. Requirements and scope

- Implement the requested outcome without inventing additional requirements.
- Distinguish essential behavior from optional enhancements.
- Cover common usage and observed failures; do not chase every hypothetical edge case.
- Do not create follow-up issues or expand GitHub acceptance criteria for speculative improvements.
- Do not block a task for nice-to-have refinements, exhaustive compatibility work, or theoretical future-proofing.
- When requirements are ambiguous but low-risk, choose a reasonable default and proceed.

### 3. Proportional testing

- Testing effort must match the change's complexity and risk.
- Add focused tests for important domain logic, migrations, data integrity, and confirmed regressions where practical.
- Do not require unit tests for every function, view, or trivial code change.
- Do not introduce elaborate mocks, test harnesses, or dependencies solely for coverage.
- A successful build plus targeted checks is enough for many small changes.
- Manual validation may cover device-specific UI, hardware, and platform behavior. Clearly state what remains to be checked, but do not keep implementation issues open solely for unavailable physical-device verification.
- Never claim a build or test passed when it was not run.

### 4. Reliability without overengineering

Prioritize, in order: (1) avoiding user-data loss or corruption, (2) avoiding common crashes and freezes, (3) keeping core functionality working, and (4) recoverable, understandable failures.

- Handle likely and observed errors; avoid defensive machinery for implausible scenarios.
- Prefer graceful degradation and straightforward recovery over elaborate retry systems.
- Use non-blocking feedback for recoverable background errors; do not interrupt users unnecessarily.
- Do not silently discard data or suppress failures requiring user action.
- Security, privacy, authentication, and irreversible operations deserve extra care even in a small app.

### 5. Architecture and performance

- Refactor only what is necessary for the requested change or an evidenced problem.
- Prefer incremental improvements, existing services, and established patterns.
- Do not maintain parallel implementations without a concrete migration reason.
- Optimize reported or measured user-visible slowness; avoid speculative caches, concurrency systems, and benchmarks.
- Accept small inefficiencies when the alternative adds substantial maintenance burden.

### 6. Definition of done

A task is done when the requested behavior is implemented, the relevant build/checks have been attempted where the environment allows, important regressions have been reasonably checked, and no serious new issue is known.

The following are **not automatic release gates**: exhaustive edge-case coverage, complete unit/UI test coverage, formal benchmarks, extensive architecture documentation, future-proof abstractions, old development-schema compatibility, extra settings, or physical-device verification unavailable to the agent.

Respect any explicit, narrower project requirement that applies to the task. Do not confuse optional improvements with blockers.

### 7. Agent behavior and communication

- Favor working software and clear maintenance over theoretical perfection.
- Do the work rather than turning small requests into lengthy plans.
- Ask for clarification only when the decision materially affects functionality, user data, security, or architecture.
- Keep changes focused and summaries concise: what changed, what was verified, and any real remaining risk.
- Recommend further work only when it has clear practical value.
- Never hide limitations, invent verification results, or compromise essential user-data protection.

**Guiding principle: Good enough, reliable, understandable, and shipped is usually better than theoretically perfect but excessively complex.**

# Project Rules: Swift 6 & Modern SwiftUI (iOS 26 / iOS 27)

## Target Environment
- **Deployment Target:** iOS 26.0+ and iOS 27.0+ ONLY. (Yes, iOS 26 and iOS 27 exist.)
- **No Legacy Support:** Do NOT add `#available` checks or fallbacks for iOS 18 or earlier. Do NOT use `UIDesignRequiresCompatibility` in `Info.plist`.
- **Language & Toolchain:** Swift 6 mode (Swift 6.2–6.4) with strict concurrency checking enabled.
- **UI Framework:** SwiftUI-first. Avoid UIKit unless explicitly requested. Do not introduce third-party dependencies without asking first.

---

## Swift 6 & Strict Concurrency
- **Concurrency First:** Always use `async/await`, structured concurrency (`TaskGroup`, `.task {}`), and `AsyncSequence`. Never use `DispatchQueue.main.async`, GCD, or completion-handler closures when an `async` API exists. Avoid Combine for new code.
- **Actor Isolation:**
  - Mark all UI-facing models and `@Observable` classes with `@MainActor` (unless the project uses MainActor default actor isolation).
  - Use `actor` for services holding shared mutable state (networking, caches, persistence) instead of manual locks or queues.
- **Sendable Compliance:**
  - Make data models value types (`struct`, `enum`) conforming to `Sendable`.
  - Never use `@unchecked Sendable` or `nonisolated(unsafe)` unless strictly necessary—and always add a comment explaining why it is thread-safe.
- **Modern Language & Foundation:**
  - Use `Task.sleep(for:)` instead of `Task.sleep(nanoseconds:)`.
  - Use `await` inside `defer` blocks for async cleanup when targeting Swift 6.4 / iOS 27.
  - Prefer Swift-native string/Foundation APIs: `replacing(_:with:)` over `replacingOccurrences(of:with:)`, `URL.documentsDirectory` and `appending(path:)` over legacy `FileManager` path APIs.
  - If calling C `stat()`, qualify as `Darwin.stat()` to avoid conflicts with Swift 6.4 `FilePath`/`FileDescriptor` methods.

---

## State Management & Architecture
- **Observation Framework:** Always use `@Observable` classes for shared/reference state.
  - Use `@State` to own an `@Observable` instance in a view.
  - Use `@Bindable` for bindings and `@Environment` for dependency injection.
  - **NEVER** use `ObservableObject`, `@Published`, `@StateObject`, `@ObservedObject`, or `@EnvironmentObject`.
- **View Decomposition:** Extract subviews into separate `View` structs rather than computed properties. Never use `AnyView`.
- **Lifecycle:** Use SwiftUI `.task {}` and `.task(id:)` for view-scoped async work so tasks cancel automatically on disappear.

---

## Liquid Glass Design System (iOS 26+)
- **Layering Rule:** Apply Liquid Glass ONLY to floating navigation and control layers (toolbars, floating buttons, overlays). **NEVER** apply `.glassEffect()` to main content (list rows, cards, tables, or media).
- **Modifier Order:** Apply layout and visual modifiers (`.padding()`, `.frame()`) BEFORE `.glassEffect()`.
- **Variants:**
  - Default to `.glassEffect(.regular)` for controls with text or icons.
  - Use `.glassEffect(.clear)` only for small floating controls over rich media (photos, video, maps) with high-contrast foregrounds.
  - Use `.glassEffect(isEnabled ? .regular : .identity)` for conditional toggling.
  - Chain `.interactive()` on custom glass controls that respond to touch.
- **Grouping & Morphing:**
  - Wrap multiple adjacent glass controls in a `GlassEffectContainer(spacing:)` so they render together and blend cleanly. Never layer glass directly on top of other glass.
  - For morphing transitions, pair `GlassEffectContainer` with `@Namespace`, `.glassEffectID(_:in:)`, and `withAnimation`.
- **Buttons:** Use `.buttonStyle(.glass)` for secondary actions and `.buttonStyle(.glassProminent)` for primary actions. Let standard bars and sheets use their automatic system glass styling.

---

## Modern SwiftUI APIs (No Deprecated Patterns)
- **Navigation & Tabs:**
  - Always use `NavigationStack` / `NavigationSplitView` with `.navigationDestination(for:)`. Never use `NavigationView`.
  - Always use the `Tab` API inside `TabView`. Never use `.tabItem()`.
- **Styling & Layout:**
  - Use `.foregroundStyle()` instead of `.foregroundColor()`.
  - Use `.clipShape(.rect(cornerRadius:))` instead of `.cornerRadius()`.
  - Use `.bold()` instead of `.fontWeight(.bold)`.
  - Use `.scrollIndicators(.hidden)` instead of `ScrollView(showsIndicators: false)`.
  - Use `ScrollPosition` and `.defaultScrollAnchor()` instead of `ScrollViewReader`.
  - Prefer `.containerRelativeFrame()` or `.visualEffect()` over `GeometryReader`. Never use `UIScreen.main.bounds`.
  - Use `ImageRenderer` instead of `UIGraphicsImageRenderer`.
- **Interaction & Modifiers:**
  - Use the 0-parameter or 2-parameter `.onChange(of:)` variant. Never use the deprecated 1-parameter variant.
  - Use `Button` (with accessible labels like `Button("Add", systemImage: "plus")`) instead of `.onTapGesture()`, unless tap location or tap count is required.
  - Iterate enumerated sequences directly: `ForEach(items.enumerated(), id: \.element.id)` (do not wrap in `Array(...)`).
- **iOS 27-Specific Enhancements (when targeting iOS 27+):**
  - Use `.visibilityPriority(_:)`, `ToolbarOverflowMenu`, and `.topBarPinnedTrailing` to manage crowded toolbars.
  - Use the new reorderable container APIs and `.swipeActionsContainer` for drag-to-reorder and swipe actions in `LazyVGrid` and `ScrollView` (not just `List`).
  - Use `WritableDocument` / `ReadableDocument` for document-based apps.

---

## SwiftData & CloudKit (iOS 26 / iOS 27)
- **CloudKit Schema Rules (Mandatory):**
  - **NEVER** use `@Attribute(.unique)` on synced `@Model` classes—CloudKit does not support unique constraints.
  - Every non-optional property **MUST** have a default value (or be declared optional).
  - Every `@Relationship` **MUST** be optional (e.g., `var items: [Item]? = []`) and define an explicit inverse. Avoid `.deny` delete rules.
  - Keep CloudKit schema changes strictly additive; never rename or delete existing synced properties in production.
- **Modern Modeling (iOS 26+):**
  - Use **SwiftData model inheritance** (iOS 26+) to share common properties and methods across related `@Model` subclasses instead of duplicating fields.
  - Define `VersionedSchema` and `SchemaMigrationPlan` for local schema evolution.
- **Concurrency & Performance (Swift 6):**
  - **NEVER** pass `@Model` instances across actor boundaries. Pass `PersistentIdentifier` instead and re-fetch inside the target context.
  - Run background imports, batch updates, and heavy queries inside a `@ModelActor` rather than blocking `@MainActor`.
  - Filter and sort at the database level using `#Predicate` and `FetchDescriptor` (with `fetchLimit` and `propertiesToFetch`)—never fetch all records into memory to filter in Swift.
  - Avoid saving inside tight loops; batch mutations and call `modelContext.save()` once per logical unit of work.

---

## App Intents, Siri & Spotlight (iOS 26 / iOS 27)
- **Task-First Design:** Model concrete user actions (e.g., *"Log workout"*, *"Create task"*) rather than thin deep-link wrappers. Use **one `AppIntent` per action** and handle variations via `@Parameter` rather than creating duplicate intents.
- **Lightweight Entities:** Expose user-facing data as lightweight `AppEntity` structs—**never** conform raw SwiftData `@Model` classes directly to `AppEntity`. Pair every entity with an `EntityQuery` (or `EntityStringQuery`) so Siri and Spotlight can resolve items by ID or search.
- **Schemas & Spotlight Indexing:**
  - Adopt Apple's **App Intents Assistant Schemas** whenever your app's domain matches a system schema.
  - Index key entities for **Spotlight's semantic index** so Siri and system search can find and act on user content without launching the app.
- **On-Screen Context (iOS 27+):** Use the **View Annotations API** on key SwiftUI views so Siri can understand and act on what is currently on screen.
- **Extension-Ready Architecture:** Keep intent business logic and SwiftData access decoupled from UI code (in a shared Swift package) so background intents execute cleanly without launching the app. Inject shared dependencies using `@Dependency`.
- **Correct Surface:** Use `AppIntent` for system/cross-app surfaces (Siri, Shortcuts, Spotlight, Apple Intelligence). Use the **Foundation Models `Tool` protocol** only for in-app LLM tool calling.
- **Testing (iOS 27+):** Validate intent execution and system pathways using the **App Intents Testing framework** in unit tests rather than relying on UI automation.
---

# Sprint 3: Connectivity Design, Features and Individual Contributions

CampusMeal helps students decide whether to cook, walk to a restaurant or order food using their inventory and meal context. Sprint 3 extends the Kotlin/Compose Android app and the shared NestJS/PostgreSQL backend with persistent local data, recovery from connectivity interruptions and additional business questions.


## Contents

- [1. Design solutions for eventual connectivity](#1-design-solutions-for-eventual-connectivity)
- [2a. Features delivered for this sprint](#2a-features-delivered-for-this-sprint)
- [2b. Business questions, ownership and rationale](#2b-business-questions-ownership-and-rationale)
- [2c. Eventual connectivity strategies](#2c-eventual-connectivity-strategies)
- [2d. Local storage strategies](#2d-local-storage-strategies)
- [2e. Multithreading and concurrency strategies](#2e-multithreading-and-concurrency-strategies)
- [2f. Caching strategies](#2f-caching-strategies)
- [3. Individual responsibilities and contributions](#3-individual-responsibilities-and-contributions)
- [4. Implementation and evidence record](#4-implementation-and-evidence-record)
- [5. Design decisions and differences from the plan](#5-design-decisions-and-differences-from-the-plan)
- [6. Sources](#6-sources)

## 1. Design solutions for eventual connectivity

### 1.1 Design objective and visible states

The app preserves useful local work during an interruption, identifies the age and scope of stored information, and recovers without submitting uncertain inventory mutations again. Offline support relies on a previously identified account and data already synchronized on that device. Authentication and new backend-generated comparisons require connectivity.

The following are logical states used to describe behavior; individual screens may use different class names or wording.

| State | What the user can infer |
|---|---|
| Current content | A successful synchronization exists and the applicable freshness policy is satisfied. |
| Valid empty result | The complete input was obtained successfully but contains no items or produces no matches. Source/age labels still apply. |
| Cached or historical content | A stored copy is available; the original confirmation time remains visible. Time-dependent restaurant and comparison information may have changed. |
| No local data | The required account/context snapshot has never been synchronized. The app identifies the missing input and offers retry. |
| Draft saved locally | Form input survives interruption; it has not been confirmed by the server. |
| Outcome unknown | A mutation may have reached the backend. Reconciliation is required before another user-initiated attempt. |
| Event pending synchronization | The event was admitted to durable local storage; delivery is pending. This state is never claimed when admission failed. |
| Account not identified or session expired | Account-owned local data is inaccessible until the identity/session requirements are satisfied. |

### 1.2 Connectivity scenarios and app behavior

| ID and scenario | Behavior visible to the user | Recovery and justification |
|---|---|---|
| EC-01: Open a feature offline before its first sync | The app explains which catalog, inventory, search or report is unavailable. It never invents an empty answer. | Retry when online; a missing snapshot provides no basis for an answer. |
| EC-02: Lose connectivity after a successful read | The same account's stored inventory, profile and recipes are shown with their dates. Restaurant results and reports are shown only when they match the requested context or period. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (context-keyed restaurant results, S3-06; BQ9 reports, S3-08). | Local storage is read first; a refresh never erases the previous valid copy. |
| EC-03: Close or restart the app while offline | Persisted snapshots, filters and drafts are restored for the identified account. | Room/DataStore survive process recreation; password-based login is not attempted offline. |
| EC-04: Edit an inventory form offline | Raw form fields are preserved, including an incomplete date, and shown as a local draft. | Reconnection refreshes the inventory but never submits the draft automatically. |
| EC-05: Interrupt an inventory submission after sending | The app shows that the save cannot be confirmed yet and keeps the draft or consume marker. | It fetches the complete inventory, shows the current server state and requires an explicit user decision. The API has no idempotency key for these writes. |
| EC-06: Reconnect after an interruption | Stale or missing visible inputs are refreshed and eligible pending events are scheduled. Restaurant data is refreshed the same way. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (restaurant cache refresh on reconnect, S3-06). | Refreshes are coalesced and original event ids are kept; no polling and no duplicate writes. |
| EC-07: Render or another backend request is slow | Cancellable loading or existing local content is shown, with a delayed slow-response notice. | Shared read timeout 90 s and whole-call timeout 120 s; a final failure offers retry. |
| EC-08: Access token expires while offline | The identified session and local data are kept when refresh is temporarily unavailable; the offline path is shown. | A later request refreshes. Definitive credential rejection ends access and is distinct from a transport failure. |
| EC-09: Log out with requests or events pending | Local logout completes immediately. Old results cannot enter a later account's screen. | The session generation is invalidated, account work cancelled, personal read data/preferences cleared, and admitted events keep their original owner. No pre-logout flush. |
| EC-10: Record an interaction offline | After durable admission, the original interaction time is kept and the event is pending synchronization. | WorkManager delivers later with the same event id and the original account's credentials. Backend deduplication handles repeated delivery of that id. |
| EC-11: Android force-stops the app | Admitted events stay on disk. Background delivery is not promised while force-stopped. | Reopening the app with an identified account resumes scheduling. Ordinary process death and force-stop are different conditions. |
| EC-12: Route provider fails or returns partial routes | Usable restaurant, address and meal information is kept, with per-restaurant estimates and explicit gaps. Search-to-detail route continuity keeps each estimate's provenance. | An explicit search retry requests updated estimates; old estimates keep their search timestamp/context. |
| EC-13: Open a cached analyst report offline | Only the same account's requested month/date range is shown, with generation time and stale/synthetic labels. BQ6 works this way. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (Android BQ9 report and cache, S3-08). | Refresh when possible; another period is never substituted. A server 403 removes access and the related cached report. |
| EC-14: Empty results or Bogotá midnight | A synchronized empty result stays valid. Recipe eligibility is re-evaluated when the Bogotá date changes; the BQ2 snapshot keeps its server reference time. | Dates use calendar boundaries in America/Bogota; source timestamps prevent old values from appearing newly confirmed. |
| EC-15: Compare meals offline, or reopen Decide | Within five minutes and the same context, the same recommendation and choice are restored without a new request. Offline, the last saved comparison is shown as "Previous comparison" with its date and context; its alternatives cannot be chosen and no impression is recorded. | "Recalculate" or "Compare again" requests a new comparison when online. A new comparison is never queued, because each one creates a recommendation on the server. |

### 1.3 Demonstrated behavior

**Inventory and persistent draft.** Synchronize the inventory, enable airplane mode, force-stop and reopen. The complete inventory remains visible as a saved copy, including an item beyond the three-day BQ2 window. Start an add/edit form with an incomplete date and reopen: the same fields are restored. Reconnecting sends a refresh GET with no automatic POST/PATCH.

**Uncertain mutation.** Save an edit and interrupt the process after its PATCH was sent. On reopen, the submission shows as outcome unknown and another save is refused until reconciliation. A refresh reveals that the server already contains the edited quantity. The scenario contains exactly one PATCH.

**Recipes offline.** Synchronize the catalog and the complete inventory, enable airplane mode and reopen Recipes. List and detail remain readable from Room, and each input shows its own original time. A failed refresh keeps those times; later refreshing the inventory does not change the catalog's fetchedAt.

**Durable recipe-use event.** Enter Recipes offline with stored inputs. Its usage event is admitted as PENDING, survives force-stop, and becomes SENT after reconnecting with its original occurredAt. Three visits produce three delivered recipe-use events; filter edits and refreshes within a visit add none.

**Meal decision offline and durable selection.** Compare online and choose an option, enable airplane mode, force-stop and reopen. Within five minutes Decide shows the same recommendation and choice, and the selection shows as pending. Compare again offline: the saved comparison appears as "Previous comparison", with its date and no Choose buttons. After reconnecting, the selection becomes sent with its original time, and the backend stores it once.

**BQ6 report offline.** As the analyst, open Profile → Analytics for 2026-09. The seed shows MEAL_COMPARISON at 80% (flagged), INVENTORY at 70% (not flagged), and the synthetic-data label. In airplane mode the same month is still readable as a saved copy. A month never opened shows "No saved report"; it never shows another month's figures. As a regular user the entry does not appear, and the backend answers 403.

**Restaurants and BQ9 offline.** Synchronize a search/detail and a BQ9 date range, disconnect and reopen that exact context/range: the app shows historical content with its timestamp. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-06 restaurant caches and S3-08 BQ9 report).

## 2a. Features delivered for this sprint

The table includes Sprint 2 features retained in Sprint 3. The responsible member is the Sprint 3 implementer or improvement owner, not the original Sprint 2 author. [P.]

| Feature | Sprint 3 design detail | Responsible member / issue |
|---|---|---|
| Registration and login | The account is identified through auth/me after authentication. | Juan Pablo, S3-02 |
| Session restoration, refresh and logout | Account/generation checks, temporary-failure handling and immediate local logout. | Juan Pablo, S3-02 |
| Home and Profile | A minimal account profile is persisted and local data is shown with confirmation times. | Juan Pablo, S3-02 |
| Expiring inventory, BQ2 | Backend priority/order preserved; a stored empty answer is distinct from missing data. | Juan Pablo, S3-02/S3-03 |
| Complete inventory | Active items beyond three days, expired rows and zero quantities; the complete snapshot feeds BQ3. | Juan Pablo, S3-03 |
| Add/edit/consume inventory | Persistent drafts, in-flight protection, serialization and reconciliation after uncertain outcomes. | Juan Pablo, S3-03 |
| Context-aware form and campus/location | Approximate location or manual campus. The non-coordinate context, including the campus a device fix falls in, is persisted per account. Free minutes field, thousands separator on the budget, and Vegan implies Vegetarian. | Daniel (context persistence, 0.3.1 form); Natalia (S3-06) |
| Restaurant search and detail, BQ4 | Context-keyed search cache, detail cache, supersession checks and historical labels. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-06; today only the online flow and an account-specific last-search fallback exist). | Natalia, S3-06 |
| Walking estimates and detail continuity | Backend pedestrian provider; the selected search estimate and its provenance are kept on the detail screen. | Juan Pablo (S3-03 correction); Natalia (S3-06) |
| Backend recipe catalog | Authenticated versioned catalog, reproducible six-recipe seed and shared compatibility rule. | Juan Pablo, S3-04 |
| Recipes list/detail, BQ3 | Local evaluation using complete inventory, diet, quantities/units and preparation time; offline list/detail and per-account filters. | Juan Pablo, S3-05 |
| Cook/Walk/Order comparison, BQ5 | Backend scoring and ordering retained; superseded requests are cancelled. | Daniel, S3-11 |
| Historical/recent comparisons | Persisted historical responses, same-context recent-result restoration and explicit recalculation. Historical results cannot be selected as current. | Daniel, S3-11 |
| Impressions and selections, BQ8 | Durable admission and account-owned synchronization replace memory-only retries. Each event keeps its client UUID across retries, and the backend stores each id once. The five-minute restore avoids a second impression for the same recommendation. The plan's deterministic id was not adopted (see section 5). | Daniel, S3-09 |
| Usage ingestion and feature-adoption report, BQ6 | Backend report and Android analyst screen, cached by account and month, with sample-size and synthetic labels. Recipe and meal-comparison uses are recorded. Inventory uses (Juan Pablo) and restaurant search/detail uses (Natalia, S3-06) are not yet sent, although the outbox already accepts them: **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. | Daniel, S3-10/S3-11 |
| Zone-demand report, BQ9 | Backend aggregation of searches, details and WALK/ORDER selections; Android report with date-range cache. Android report and cache: **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-08). | Natalia, S3-07/S3-08 |
| Shared durable event delivery | Room outbox, account-specific WorkManager chain, stable retry ids and explicit admission failures. | Daniel, S3-09 |
| Signed release and distribution | Release URL/signing checks, HTTP logging disabled in release, Firebase App Distribution workflow. | Daniel, S3-13 |
| Release 0.3.1 follow-up flows | Maps directions after choosing a restaurant, Cook-to-recipes, a Home meal plan and context-form improvements. | Daniel: commit `282731e` (PR #34); version bump `9508dcc` (PR #36) |

## 2b. Business questions, ownership and rationale

The BQs come from the Sprint 1 list and keep their original identifiers and types. The named members are the **Sprint 3 implementation owners**; the original table does not record individual authorship.

| BQ | Type | Question | Sprint 3 owner | Rationale and scope |
|---|---|---|---|---|
| BQ2 | 2 | Which inventory items expire within three days, and what is their consumption priority? | Juan Pablo | Help students use expiring food. Backend priority is preserved, with an account-owned offline copy and its date. |
| BQ3 | 2 | Given the current user's available ingredients, dietary preferences, and maximum preparation time, which recipes satisfy all three conditions? | Juan Pablo | Feasible cooking choices from the complete local inventory and a downloaded catalog, including offline use. |
| BQ4 | 2 | Which open restaurants fit the student's location, time, budget and dietary preferences? | Natalia | Eating-out options relevant to the current context. Caches keep the exact request context and label old prices, opening status and routes. |
| BQ5 | 2 | How do cooking, walking and ordering compare by estimated total time, cost and expiration priority? | Daniel | An explainable choice, with ranking kept on the backend. Offline history preserves past decisions without creating a new recommendation. |
| BQ6 | 3 | Which core CampusMeal features are used fewer than two times per month by at least 80% of monthly active users? | Daniel | Identify features that may need redesign, using observed, deduplicated interactions and a visible active-user denominator. |
| BQ8 | 3 | What is the selection rate for each recommendation explanation? | Daniel | Evaluate whether explanations support student choices, preserving recommendation associations with durable event delivery. |
| BQ9 | 4 | Which anonymized meal categories, price ranges, and hours show the highest demand in each campus zone, and how could these aggregated trends support restaurant partners' menu and promotion decisions? | Natalia | Coarse aggregated interest indicators for partner planning, with category provenance, sparse-cell suppression and synthetic-data labels. |

**BQ3 rule.** Each required ingredient must have enough usable quantity after explicit within-dimension conversion; every selected dietary tag must be present; preparation time must fit the maximum. Expired, inactive and zero-quantity rows do not count. Optional ingredients never block a match. The 21 shared reference cases cover unit conversion, equality boundaries, missing/insufficient ingredients, diets, dates and deterministic ordering.

**BQ6 rule.** Monthly active users are distinct accounts with at least one usage event in the Bogotá calendar month. A low-use user has zero or one recorded use of the feature. A feature is flagged when the low-use proportion is at least 0.80. No active users produces a no-data result. Synthetic demonstration data is labelled.

**BQ9 interpretation.** Searches, detail openings and selections are separate indicators. Meal-category counts come from the selected alternatives' historical category snapshots. A search budget differs from an observed/selected price. Cells with fewer than five distinct users are suppressed; unknown categories/zones stay explicit. Results describe interest, not verified purchases. Restaurant search/detail events from Android feed the search and detail indicators: **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**.

Outside the committed BQ scope: Juan Pablo's BQ1/BQ11, Natalia's BQ10/BQ13 and Daniel's BQ7/BQ12/BQ14.

## 2c. Eventual connectivity strategies

This subsection explains **where each strategy fits and why**; section 1 describes the resulting user scenarios.

| Strategy | Placement and responsible member | Why it fits |
|---|---|---|
| Local-first snapshots with background refresh | Inventory and recipes: Juan Pablo | A previously synchronized device renders immediately and survives an interruption. A failed update keeps useful data and its age. |
| Durable drafts with explicit submission | Inventory: Juan Pablo | Protects typed work without assuming an inventory write can be retried safely. |
| Reconciliation after uncertain writes | Inventory: Juan Pablo | The request may have succeeded before its response was lost. Refreshing the current server state avoids duplicate or misleading actions. |
| Local BQ3 evaluation | Recipes: Juan Pablo | A small catalog and the complete inventory contain every input of the agreed calculation; no external recipe provider is needed. |
| Context-specific historical fallback | Restaurants/BQ9: Natalia; comparisons/BQ6: Daniel | Time, location and reporting period determine meaning, so a cache from another context or period never answers the present request. Restaurant and BQ9 parts: **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. |
| Durable outbox before delivery | Shared infrastructure: Daniel; feature integration by each member | Events survive process death and are sent after reconnection. Original ids and timestamps preserve identity and occurrence time. |
| At-least-once attempts plus backend deduplication | Daniel's worker and shared backend | The server may accept an event whose acknowledgement is lost; reusing its id prevents storing that id twice. |
| Account/generation guards | Foundation: Juan Pablo; consumed by every feature and worker | Cancellation cannot stop a completed old request from arriving; scope checks prevent cross-account publication and credential substitution. |
| Partial-result presentation | Natalia's routing flow | A provider outage does not make restaurant/menu data unusable; route gaps stay explicit. |
| Selective online requirements | Authentication, new comparisons and inventory mutations | These operations depend on backend validation or create server state; their offline behavior is explicit, never fabricated. |

## 2d. Local storage strategies

Local storage defines what survives process recreation and who may read it. Cache policy (2f) defines when a stored response is fresh enough and when it is refreshed.

| Store/data set | Placement and contents | Why this storage fits | Owner |
|---|---|---|---|
| Android Keystore plus private secure preferences | Keystore-protected encryption key; encrypted access/refresh tokens in private session storage. | Protects session credentials without putting them in ordinary tables, event payloads or worker input. | Juan Pablo |
| Room account profile | Stable server account id, name, email, role and fetch time. | Structured offline Home/Profile data and a reliable ownership identifier. The cached role drives presentation; the backend still authorizes requests. | Juan Pablo, S3-02 |
| Room complete/BQ2 inventory and metadata | Full active snapshot and the separate backend expiring-items result, each scoped to account and confirmation time. | Offline inventory and BQ3 need complete data; BQ2 keeps its server-derived subset/order. Metadata distinguishes missing from synchronized empty. | Juan Pablo, S3-03 |
| Room inventory drafts and pending consume markers | Raw form fields, target item, update time and submission outcome; uncertain consume state. | Forms and uncertain outcomes survive interruptions. These records are not a write-delivery queue. | Juan Pablo, S3-03 |
| Room recipe catalog | `recipe_catalog_metadata` and `recipe_catalog_recipes`, with contract/catalog versions, generatedAt and fetchedAt. | A small complete catalog is replaced atomically and used for offline list/detail/evaluation. Metadata preserves valid emptiness. | Juan Pablo, S3-05 |
| Room restaurant search/detail caches | Account/context/window-keyed search responses and account/restaurant-keyed details. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (today: an account-specific DataStore last search). | Keeps context-compatible information without mixing searches or presenting old opening/route data as current. | Natalia, S3-06 |
| Room BQ9 report cache | Account/date-range response, generation/fetch time and contract version. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. | Offline analyst reporting for the same range, with explicit invalidation after a 403. | Natalia, S3-08 |
| Room `outbox_events` | Account owner, event id/type/payload, occurredAt, status, attempts and diagnostic result. | A durable record survives process death; retries reuse the same payload, identity and original account. | Daniel, S3-09 |
| Room `comparison_history` | Backend response as received and coarse context, without coordinates. | Preserves an inspectable historical comparison without recalculating scores or presenting it as current. | Daniel, S3-11 |
| Room `feature_adoption_reports` | BQ6 response keyed by account and month. | Prevents another account's or month's report from being substituted during an outage. | Daniel, S3-11 |
| DataStore account preferences | Active identity/generation, recipe filters, non-coordinate meal context (campus id, never coordinates), selected report month, recent decision (recommendation id, context key, choice) and the active meal plan shown on Home. | Small settings need no relational queries. Account-specific keys support cleanup and isolation. | Juan Pablo (session, recipe filters); Daniel (context, report month, recent decision, meal plan) |
| Memory | Password input, device coordinates, active request state and the bounded recipe-result memo. | Sensitive or transient values need no durable persistence; superseded work can be discarded. | Shared policy |

**Ownership and lifecycle.** Account-owned rows and keys use the server id from auth/me. Access is gated by the active account and session generation. Explicit logout clears personal read data and preferences; admitted pending events keep their original owner for that account's next login. The non-personal recipe catalog remains, but its screens still require an identified session. Tokens never enter Room, DataStore, logs or WorkManager input.

**Migration design.** Additive Room migrations preserve prior data. The schema is v7: session/profile v3, complete inventory/drafts v4, catalog v5, outbox v6 and history/report v7, numbered in integration order. Exported schemas and previous migrations stay in version control; destructive fallback is never used.

**Backend persistence.** PostgreSQL is authoritative for accounts, inventory mutations, catalogs, recommendation runs and analytics. Recipe data is authored demonstration content. BQ9 stores coarse zones and selected-meal category snapshots, so later catalog edits never rewrite the category of an earlier selection. Synthetic usage/report data is labelled separately from real interactions. [B1–B3.]

## 2e. Multithreading and concurrency strategies

The app uses asynchronous I/O, CPU dispatch and explicit coordination for different problems. A coroutine does not automatically move every statement to another thread, and a Mutex provides exclusion, not parallelism.

| Mechanism | Placement / owner | Why it fits |
|---|---|---|
| Structured screen coroutines | Feature ViewModels, all members | Jobs are tied to the screen lifecycle and cancellation propagates without unowned background work. |
| Parallel independent reads | Home profile/inventory and Recipes catalog/inventory; Juan Pablo | Independent reads proceed together while their cached states stay visible. One input's success never certifies the other's freshness. Recipe refreshes start in parallel (1 ms apart on the device). |
| `Dispatchers.Default` | Pure BQ3 evaluator, Juan Pablo | Ingredient matching, conversion, filtering and sorting are CPU work and must not block Compose rendering. |
| Cancellation plus input identity | BQ3 `mapLatest`/evaluation key, Juan Pablo; comparison job/request number, Daniel | Superseded work can finish late despite cancellation, so publication also checks the current inputs and account. |
| Query cancellation and debounce | Restaurant search and BQ9 range changes, Natalia | Stale results never replace a newer context/range, and unnecessary requests are avoided. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-06/S3-08). |
| Per-account inventory Mutex | Shared Home/Inventory repository, Juan Pablo | Serializes refreshes and writes, so an older read cannot restore the pre-edit state after a successful mutation. |
| Catalog-refresh Mutex | Recipe repository, Juan Pablo | Coalesces overlapping catalog requests and protects the atomic replacement without a global feature lock. |
| Single-flight token refresh | Shared auth layer, Juan Pablo | Concurrent 401s reuse one refresh outcome, and a temporary failure never invalidates a healthy session. |
| AccountSessionCoordinator and short local transactions | Foundation by Juan Pablo; used by all repositories and workers | Serializes local session transitions and guarded commits. HTTP stays outside the coordinator lock, so logout stays responsive. |
| Account-specific WorkManager chain | Outbox scheduler/worker, Daniel | A connected-network constraint, backoff and APPEND_OR_REPLACE provide later serial consumers without assuming immediate execution. |
| Database transactions | Room catalog/snapshot replacement and event admission; backend migrations/seeds | Related changes stay consistent under interruption. Transactions do not choose a dispatcher or span Room plus DataStore. |

Android never recomputes backend BQ2/BQ4/BQ5 scores or ranking. BQ3 is a separate local calculation defined by its catalog contract.

## 2f. Caching strategies

Freshness limits are centralized in `CachePolicy`. A response's age belongs to that response: catalog generatedAt, catalog fetchedAt, inventory confirmation time and report generation time have different meanings and stay separate.

| Data | Cache identity | Freshness / retention | Reason |
|---|---|---|---|
| Complete inventory and BQ2 | Account plus data-set identity | 5-minute TTL; an earlier Bogotá date or a confirmed-write invalidation makes the snapshot stale. | Inventory changes often. Room renders immediately; a failed refresh keeps the original time. |
| Recipe catalog | Contract/catalog version, global catalog metadata | 24-hour TTL from the local fetchedAt; one complete active version. | Changes less often than inventory. Same-version validation prevents silent content changes; a valid fetch renews fetchedAt. |
| BQ3 derived results | Account/generation, inventory revision, catalog version, diet, time and Bogotá date | In-memory memo of at most five keys, invalidated by any input change. | Avoids repeated CPU work without reusing another account's or an old filter/date result. |
| Restaurant search | Account, campus/context and 30-minute requested-time window | 5-minute TTL within the matching window; at most 20 entries per account; entries older than 24 hours removed. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-06). | Opening status, budget/diet and route estimates depend on context and time. |
| Restaurant detail | Account plus restaurant id | 30-minute TTL; at most 50 per account; older than seven days removed. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-06). | Menu/address data changes less often than search context; route estimates keep their own search provenance. |
| Comparison history | Account and recommendation id | Always historical when used offline; last 10 per account. | Keeps useful past choices while preventing historical selections from being treated as current. |
| Recent current comparison | Account plus coarse context and recommendation id | The same result/choice is restored within five minutes; Recalculate requests a new one. | Avoids duplicate comparisons/impressions during short navigation or reopen cycles. |
| BQ6 report | Account and calendar month | 15-minute TTL; last 12 months per account. | Reports are bounded by month; offline fallback matches that exact month. |
| BQ9 report | Account and inclusive from/to range | 15-minute TTL; five report entries per account. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-08). | Different ranges answer different questions; a permission failure invalidates the account's report cache. |
| Profile | Account id | Refreshed on online Home/Profile reads; the stored copy shows its timestamp. | Offline identity presentation while backend authorization stays authoritative. |

Inventory drafts have a retention policy (seven days), not a freshness TTL. Pending outbox rows are delivery records, not a read cache, and are never evicted to make a screen cache smaller.

## 3. Individual responsibilities and contributions

Every member demonstrates **all four strategy families in their own feature work**. Shared infrastructure has one implementation and is reused; integrating with it counts as individual feature work, while the shared implementation is credited to its author.

### 3.1 Juan Pablo — `bedoya0611`

**Assigned issues:** S3-01, S3-02, S3-03, S3-04 and S3-05. **BQ ownership:** new BQ3 and BQ2 improvements.

| Responsibility | Concrete work and justification | Evidence |
|---|---|---|
| Sprint scope and shared contracts | Defined the scope, BQ3 rule, connectivity states, account policies and contribution/evidence format. | P |
| Shared session/connectivity foundation | Stable auth/me identity, account/generation coordinator, refresh classification, profile persistence, CachePolicy/Freshness and connectivity hooks. | JP1 |
| Local storage | Complete/BQ2 inventory, raw drafts and consume markers; recipe catalog and per-account recipe preferences. | JP2, JP3 |
| Caching | Five-minute inventory policy, 24-hour versioned catalog and bounded BQ3 memo with independent source labels. | JP2, JP3 |
| Concurrency | Inventory serialization, parallel recipe inputs, cancellable Default-dispatched evaluator and generation-guarded commits. | JP2, JP3 |
| Eventual connectivity | Offline BQ3, immediate saved-copy reads, persistent drafts and uncertain-write reconciliation; recipe use integrated with Daniel's outbox. | JP2, JP3 §9.4 |
| Backend contribution | Authenticated recipe catalog, schema migration, reproducible seed and reference cases. | B1 |
| Additional corrections | Shared timeout configuration and restaurant search-to-detail route continuity (S3-03). | JP2 |

Juan Pablo reviews Daniel's contributions and justifies Daniel's four strategies.

### 3.2 Natalia — `NataliaEspitia`

**Assigned issues:** S3-06, S3-07, S3-08 and S3-12. **BQ ownership:** new BQ9 and BQ4 improvements.

| Responsibility | Concrete work and justification | Evidence |
|---|---|---|
| Backend BQ9 | Zone-demand aggregation, historical meal-category snapshots, coarse zones, sparse-cell suppression and bounded date range. | B3 |
| Local storage | Room search/detail caches and BQ9 date-range report cache, reusing the context preference store. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. | — |
| Caching | Context/window-keyed search cache (5 min), detail cache (30 min), report cache (15 min) and historical labels. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. | — |
| Concurrency | Cancel-and-check search jobs, query identifiers, context debounce and cancellation on report-range changes. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. | — |
| Eventual connectivity | Historical restaurant results/details, cached BQ9 reports and search/detail event admission through the shared outbox. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. | — |
| Consolidated delivery | Collects source/device evidence, ensures per-member strategy explanations and maintains the final sprint documentation (S3-12). | This wiki |

Natalia reviews Juan Pablo's contributions and justifies his four strategies.

### 3.3 Daniel — `dvargasl2`

**Assigned issues:** S3-09, S3-10, S3-11 and S3-13. **BQ ownership:** new BQ6, BQ5 history and BQ8 durability.

| Responsibility | Concrete work and justification | Evidence |
|---|---|---|
| Shared synchronization infrastructure | Room outbox, account-specific WorkManager scheduling, admission result, delivery classification and backend deduplication integration. | D1, JP3 §9.4 |
| Local storage | Outbox records, comparison history, BQ6 reports, and non-coordinate context, recent-decision and meal-plan preferences. | D1, D2 |
| Caching | Historical response retention, same-context recent comparison and BQ6 account/month cache with 403 invalidation. | D2 |
| Concurrency | Serial worker chain per account, batches of 20 events, at most 1,000 pending per account, superseded comparison/report cancellation with request numbers, and session-scope checks. | D1, D2 |
| Eventual connectivity | Durable offline interactions, retry/backoff and same-account reactivation; historical comparisons and cached analyst reports. | D1, D2 |
| Backend BQ6 | Usage ingestion, unique event identity, monthly aggregation and labelled synthetic demonstration data. | B2 |
| Distribution and follow-ups | Signed release configuration and Firebase App Distribution workflow. 0.3.1 sent to the team group (`equipo`); the final build goes to the evaluators group once every member's work is merged. Context persistence, five-minute recent comparison with Recalculate, and 0.3.1 flows (maps directions, Cook-to-recipes, Home plan with the "did you cook it?" prompt, form changes). | D4, Git |

Daniel reviews Natalia's contributions and justifies her four strategies.

### 3.4 Cross-review and credit

| Reviewer | Reviews | Required output |
|---|---|---|
| Natalia | Juan Pablo: S3-01–S3-05 | Her explanation of his storage, caching, concurrency and eventual-connectivity choices, linked to evidence. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (approval not recorded yet). |
| Daniel | Natalia: S3-06/S3-07/S3-08/S3-12 | His explanation of her four strategies, below. It covers the implemented backend (S3-07); the Android parts (S3-06/S3-08) are marked as pending. |
| Juan Pablo | Daniel: S3-09/S3-10/S3-11/S3-13 | His explanation of Daniel's four strategies and supporting device/delivery evidence. **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (approval not recorded yet). |

#### Daniel's justification of Natalia's strategies

- **Local storage.** BQ9 stores, in PostgreSQL, a coarse zone (`recommendation_runs.zone`) and the category of the meal selected at that moment (`meals.meal_category`), migration `1790700000000-AddBq9DemandContext`. Keeping a snapshot means a later catalog edit cannot rewrite the category of a past selection, so historical demand stays correct. *Android (Room search/detail and report caches): FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA.*
- **Caching.** The planned cache keys (account plus context plus 30-minute window for search; account plus from/to range for BQ9) match the data's meaning: a result for another time, place or period answers a different question, so it must never be reused. This is the same rule used by the BQ6 month cache. *Implementation: FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA.*
- **Concurrency.** The backend computes BQ9 in a single grouped query over a bounded date range, so the cost does not grow without limit. On Android, cancelling the previous search or range and checking a query id prevents a late answer from replacing a newer one, as in the comparison request number. *Android part: FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA.*
- **Eventual connectivity and privacy.** BQ9 reads WALK/ORDER selections that already travel through the durable outbox (S3-09), so selections made offline do count once they are delivered. Cells with fewer than five distinct users are suppressed, zones are coarse (never coordinates) and synthetic data is labelled. That makes the report safe to share with partners. *Search/detail events from Android: FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA.*

## 4. Implementation and evidence record

### 4.1 Issue-level delivery map

| Issue | Owner | Scope | Delivery |
|---|---|---|---|
| S3-01 | Juan Pablo | Scope, contracts and evidence plan | Sprint 3 plan (P). |
| S3-02 | Juan Pablo | Session/account foundation | Implemented and documented (JP1). |
| S3-03 | Juan Pablo | Complete inventory and drafts | Implemented, with host and physical-device checks (JP2). |
| S3-04 | Juan Pablo | Backend recipe catalog | Deployed and used by Android (B1). |
| S3-05 | Juan Pablo | Android BQ3 | Implemented; C01–C21 on compiled Kotlin and device checks; recipe-outbox integration merged (`772cb12`) and reported in JP3 §9.4. |
| S3-06 | Natalia | Context-keyed restaurant caches, concurrency and events | **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. |
| S3-07 | Natalia | Backend BQ9 | Implemented in the backend (B3, PR #21). |
| S3-08 | Natalia | Android BQ9 report and cache | **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. |
| S3-09 | Daniel | Outbox and worker | Implemented (D1); recipe delivery verified on the device (JP3 §9.4). |
| S3-10 | Daniel | Usage ingestion and backend BQ6 | Implemented (B2). |
| S3-11 | Daniel | Comparison history and Android BQ6 | Implemented (D2). |
| S3-12 | Natalia | Consolidated evidence and cross-review | This wiki. |
| S3-13 | Daniel | Signed release and App Distribution | Release 0.3.1 (versionCode 3) distributed to the team through Firebase App Distribution (D4, PR #36). Final release to evaluators: pending the merge of S3-06/S3-08. |

### 4.2 Reported evidence

| Area | Reported evidence |
|---|---|
| S3-03 host verification | Build and lint pass; 39 temporary JVM checks pass, covering dates, mapper validation and mutation classification (JP2). |
| S3-03 device verification | Room v3→v4 upgrade; complete inventory; offline reopen and drafts; reconnect without submission; duplicate-tap protection; edit/refresh; interrupted PATCH reconciliation; logout cleanup (JP2). |
| S3-05 evaluator | C01–C21 on the compiled Kotlin evaluator, plus validator and cancellation checks: 44 PASS, 0 FAIL (JP3). |
| S3-05 device verification | Room v4→v5 upgrade; Home and Inventory entry; offline list/detail; rapid filters; preference restoration; separate source times; recomputation after a mutation (JP3). |
| S3-09 recipe integration | U-01–U-05: three visits and three delivered recipe-use events; an offline PENDING event survives force-stop and is delivered later (JP3 §9.4). |
| Daniel's scenarios | D3 gives reproduction steps and an evidence template for history, reports, worker recovery and authorization. |
| Distribution | D4 documents signing, version 0.3.1, release logging policy and the Firebase invitation/install workflow. |

**Evidence format.** Each acceptance record identifies member, feature/BQ, strategy, source class/path, commit/PR, physical device/Android version, APK version/hash, reproduction steps, expected and observed behavior, screenshot/video/log link, and reviewer. Emulator and host checks are labelled as such.

**Representative acceptance scenarios.** The plan's E-01–E-15 identifiers are kept for evidence: reversed restaurant responses (E-04), repeated delivery after a lost acknowledgement (E-06), cross-account work (E-07), analyst authorization/cache removal (E-09), force-stop scheduling (E-10), event insertion as a worker finishes (E-12), BQ8 identity after acknowledgement (E-13), a full 1,000-event outbox (E-14) and historical meal-category attribution (E-15).

## 5. Design decisions and differences from the plan

The plan describes the intended design and the code describes current behavior. Where they differ by decision, the current behavior is the adopted design; where something is missing, it is marked.

| Topic | Original plan | Current design |
|---|---|---|
| Restaurant and BQ9 Android delivery | Keyed search/detail cache, report screen/cache, cancellation and event integration. | **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA** (S3-06/S3-08: no restaurant search/detail Room cache or Android BQ9 report in `main`). |
| Feature instrumentation | Use events cover every agreed feature; search/detail interactions have their own semantics. | Recipes and meal comparison record FEATURE_USED. Inventory, restaurant search and restaurant detail: **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. |
| Usage-event protocol and accepted age | Batched usage events with per-event outcomes and a 35-day age limit. | One event per request, empty 202 response and a 90-day age limit (deployed contract). |
| BQ8 event identity | Deterministic account/recommendation/event-type UUID, stable after acknowledged rows are removed. | Each event keeps its random UUID across retries, and the backend stores each id once. A second impression for the same recommendation is avoided by the five-minute restore, not by a deterministic id. |
| Outbox retention and acknowledgement | Admitted events kept until acknowledgement or definitive rejection, with failure diagnostics. | Rows older than 80 days are purged (the backend rejects events older than 90); SENT rows are kept for one day; states PENDING/SENDING/SENT/FAILED; the worker stops after eight attempts and is rescheduled at the next session start. |
| Cache/history retention | Comparison history 30 records/30 days; five reports per type and account. | Last 10 comparisons and last 12 BQ6 months per account. |
| BQ9 data availability | Search/detail intent plus selection snapshots, synthetic demo coverage and sparse-cell labels. | Selection snapshots, aggregation and low-count suppression implemented in the backend. Restaurant event context from Android: **FALTA IMPLEMENTAR, SE ASUME EN LA WIKI QUE YA ESTA**. |
| Release scope | External maps-app handoff excluded from the original MVP. | Release 0.3.1 adds maps directions, Cook-to-recipes and a Home meal plan as scope extensions (Daniel, `282731e`). |
| BQ authorship | BQs selected from the Sprint 1 table, without individual original-author attribution. | Sprint 3 implementation owners are identified in 2b. |

Boundaries kept from the plan: inventory mutations are never queued automatically; new recommendations and authentication require the backend; Android never re-scores BQ2/BQ4/BQ5; no precise GPS coordinates are persisted in event, cache or report data.

## 6. Sources

Paths are relative to each repository at the snapshot above. "Android" is `ConstruccionAplicacionesMovilesGrupo24/Sprint-2-Kotlin` (local clone `Sprint-2`); "backend" is `CampusMealBack`.

| Tag | Source | Content used on this page |
|---|---|---|
| P | Android `android/docs/SPRINT3_PLAN.md` | Scope, retained/new BQs, contracts, cache/TTL table, concurrency and outbox design, E-01–E-15 scenarios, review assignments. |
| JP1 | Android `android/docs/SPRINT3_SESSION.md` | S3-02 session, account isolation and refresh classification. |
| JP2 | Android `android/docs/SPRINT3_INVENTORY.md` and `android/docs/S3_03_BUGFIX_VALIDATION.md` | S3-03 inventory, drafts, uncertain-write reconciliation, timeouts, route continuity; host and device results. |
| JP3 | Android `android/docs/SPRINT3_BQ3.md` | S3-05 catalog, evaluator, C01–C21 (44 PASS), device scenarios, and the S3-09 recipe integration in §9.4. |
| D1 | Android `android/docs/SPRINT3_EVENT_SYNC.md` | S3-09 outbox, worker, 8-attempt limit, retention and failure classification. |
| D2 | Android `android/docs/SPRINT3_DECISION_BQ6.md` | S3-11 comparison history (last 10), recent comparison, BQ6 report cache (last 12 months). |
| D3 | Android `android/docs/SPRINT3_DELIVERY_DANIEL.md` | Daniel's delivery section, evidence template, instrumentation gap and partial review of Natalia's work. |
| D4 | Android `android/docs/SPRINT3_RELEASE.md` | S3-13 signing, 0.3.1 and 0.3.0 release notes, Firebase App Distribution workflow. |
| B1 | Backend `docs/SPRINT3_BQ3.md` | S3-04 recipe catalog contract, seed and reference cases. |
| B2 | Backend `docs/SPRINT3_BQ6.md` | S3-10 usage-event ingestion and BQ6 feature-adoption report. |
| B3 | Backend source `src/analytics/` (zone-demand DTOs, service, controller) and migration `1790700000000-AddBq9DemandContext.ts` | S3-07 BQ9 aggregation. There is no dedicated BQ9 document in backend `docs/`. |
| Git | Android commits `772cb12` (recipe-outbox integration), `282731e` (0.3.1 flows), `9508dcc` and PR #36 (0.3.1, merged as `be40e9d`); backend merge `1364c32` (PR #21, BQ9) | Ownership statements in sections 2a, 3 and 4. |

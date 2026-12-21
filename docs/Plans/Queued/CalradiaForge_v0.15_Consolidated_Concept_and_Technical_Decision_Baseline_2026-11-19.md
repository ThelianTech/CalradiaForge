# CalradiaForge v0.15.0-beta — Consolidated Concept and Technical Decision Baseline

**Document state:** Consolidated review / conversation-rebase baseline; **not** an implementation authorization or an as-built specification.  
**Regenerated:** 2026-11-20  
**Baseline decision cutoff:** Through the final v0.15 design-review exchange of 2026-11-19  
**Project:** CalradiaForge — ThelianTech  
**Repository:** <https://github.com/ThelianTech/CalradiaForge>  
**Inspected branch:** `dev-release` (prior read-only source audit; this regeneration is not a new verification of branch HEAD)  
**Primary design area:** `CF-015-D001-S01` — Safe Metadata-Save Transaction and Core Mod Inventory Workspace  
**Underlying product baseline:** *CalradiaForge v0.15 Quality-of-Life & Modpack Management Overhaul — Working Draft 0.5*, approved 2026-11-15.

> **Authority rule:** This document consolidates earlier approvals; it does **not** approve any new architectural choice. When a requirement is verified as approved but its detailed mechanism remains unspecified, the requirement is locked and its implementation detail is open. Where an earlier proposal was contradicted by a later explicit user decision, the later decision prevails. Treat the current repository as evidence of existing behavior, **not** as approval of that behavior.

> **Regeneration note (2026-11-20):** This is a newly generated, independently downloadable Markdown copy of the consolidated baseline previously prepared on 2026-11-19, checked against the approvals and corrections appearing in this chat. It is a **conversation-rebase artifact**; the 2026-11-19 source observations are retained as an audit snapshot, not presented as fresh verification of the repository on 2026-11-20. No new design decisions are claimed or approved by regenerating the file.

## 0. Reading guide, source fidelity, and limits

### Status vocabulary

| Status | Meaning |
|---|---|
| **LOCKED—PRODUCT** | Explicit requirement in the approved November 15 product concept. |
| **LOCKED—TECHNICAL** | Explicitly approved architectural or behavioral decision in subsequent technical discussions. |
| **ACCEPTED CORRECTION** | Explicit v0.15 change requested/accepted, but a larger surrounding decision may remain open. |
| **PENDING** | Product choice, detailed technical rule, or implementation conflict not yet resolved. |
| **WITHDRAWN / EXCLUDED** | Previously suggested but rejected, superseded, or outside scope. |
| **AS-IS** | Verified current code behavior, which may conflict with the target. |

### Evidence hierarchy

1. The user-supplied *Working Draft 0.5* product baseline, subsequently confirmed as the starting point for v0.15.
2. The user's explicit approvals in the current detailed technical conversation, including `T01-01`, `T01-02`, and `T01-03`, and subsequent corrections.
3. Prior technical discussion summaries for S01-C through S01-F. These capture approved behavior, but the original, complete minute-by-minute decision transcripts were not available as a single exported source. **Do not treat wording reconstructed here as a verbatim signed-off specification.**
4. Read-only inspection of current `dev-release` source, tests, and relevant repository documentation.

### Important qualifications

- The **v0.15 product baseline** is broader than the `S01` technical discussion. All twelve approved `CF-015-001`–`CF-015-012` product requirements remain in scope unless explicitly superseded; the absence of a recent discussion about a feature does not remove it.
- The exact letter labels `S01-A` and `S01-B` were not recovered in an authoritative standalone decision export. Related product behaviors are documented below under their product IDs rather than falsely assigning them detailed technical locks.
- Some early S01-C discussion referred to minute-precision timestamps; the later, more specific S01-C refinement establishes **UTC timestamps with seconds precision**, and is used below. An exact storage schema is still pending.
- The class names used in diagrams are conceptual. `ModpackWorkingStateService` was accepted when choosing a **dedicated Core authority** (`T01-01 Option B`); subsequent scope refinement called it a mod-inventory/workspace service and **deferred the final concrete type name**.
- Current review did not run Windows/WPF builds or runtime tests. Findings are static source/test inspection; actual behavior in the target Windows runtime still needs verification.

---

# 1. Executive architecture baseline

**The product direction:** Make modpack configuration safe, predictable, portable, and editable without losing missing-module entries, user metadata, or unsaved working changes. Introduce appropriate startup, save-mode, onboarding, and schema behavior while retaining existing v0.14 architectural boundaries.

**The locked Core design:**

- Existing `ModPipelineManager` owns scanning, installation, accepted in-memory installed inventory, and the inventory cache.
- Existing `ModpackService` retains named modpack CRUD, templates, import/export, and persistence orchestration.
- A **new, dedicated Core workspace** owns **one authoritative active working configuration**, represented by lightweight ordered entries instead of another full mutable installed-module list.
- The workspace uses accepted **in-memory** pipeline snapshots, saved modpack definitions, and a separate global supplementary metadata catalog. It does not duplicate or routinely reread the pipeline's inventory files.
- ViewModels own UI projections, local editor drafts, commands, and feedback—not authoritative module state.
- For pipeline operations, a ViewModel requests and awaits the existing Core domain operation, inspects its result, then **explicitly requests** the latest workspace snapshot. The workspace checks freshness and reconciles accepted Core changes on demand. The ViewModel then updates its WPF collections on the UI dispatcher.
- No universal Core coordinator, general event bus, automatic cross-ViewModel state push, competing installed-inventory cache, or gratuitous service replacement.
- **Domain-operation completion is not workspace-synchronization completion.** These are different outcomes. Installation-progress reporting remains intact and separate from accepted inventory publication.
- `ModuleId` is the stable identity; user-facing metadata editing **must not change Module ID**.

```mermaid
sequenceDiagram
    participant User as User/View
    participant VM as ViewModel
    participant Domain as Existing Core Domain Service
    participant Workspace as Core Inventory Workspace
    User->>VM: Request action
    VM->>Domain: await operation
    Domain-->>VM: Structured domain result
    VM->>VM: Evaluate accepted state / outcome
    VM->>Workspace: Request latest workspace snapshot
    Workspace->>Domain: Read current accepted in-memory data/revision
    Workspace->>Workspace: Reconcile if stale, preserving working entries
    Workspace-->>VM: Consistent detached snapshot
    VM->>User: Update UI projection + report outcome
```

This chart represents the **locked nominal flow**, not a commitment to a particular class signature or to asynchronous execution of trivial in-memory moves.

---

# 2. Approved v0.15 product concept (all twelve requirements)

The following originates in the approved November 15 product concept. These are not newly proposed features.

## CF-015-001 — Launcher and Modpacks responsibilities — LOCKED—PRODUCT

- **Launcher/Home:** Everyday modpack selection, active load-order manipulation, and game launching.
- **Modpacks page:** Advanced editor of saved JSON-backed modpacks; inspect individual entries; edit supported fields; compare saved and active configurations; explicit save.
- Both pages use authoritative Core functionality without duplicating persistence logic.

## CF-015-002 — Preserve startup modes — LOCKED—PRODUCT

- Retain `AlwaysAsk`, `LastUsed`, `AlwaysDefault`.
- The generated **Select a Modpack** placeholder is non-playable and is not a real named modpack.
- Startup-selection policy is **independent** of save/persistence policy.
- Preserve automatic creation of the built-in Vanilla modpack.

## CF-015-003 — User-defined startup — LOCKED—PRODUCT

- Add `ModpackStartupMode.UserDefined` selecting an existing named modpack.
- Persist the preferred named selection **independently** of Last Used.
- Reuse existing named-modpack discovery; no mandatory master manifest was approved.
- Missing or renamed preferred modpacks require an explicit fallback/correction rule. Exact config key, identity policy, and fallback remain **PENDING**.

## CF-015-004 — Restricted drag-and-drop — LOCKED—PRODUCT

When the **Select a Modpack** placeholder is active:

- Drag gestures may begin, but dropping into the active load order shows the Windows prohibited-drop cursor and makes **no change** to either list.
- The ViewModel/Core command boundary must enforce the restriction independently of XAML/drop effects.
- Play remains disabled; explain that the user must first select a valid modpack.
- Normal behavior resumes with a valid selection.

## CF-015-005 — Configurable modpack saving — LOCKED—PRODUCT

- Add a **separate** `ModpackSaveMode` setting.
- `Manual`: Launching must not silently overwrite the selected named modpack.
- `Save on Launch`: Attempt named-modpack save on valid launch, subject to integrity checks and destructive-save authorization.
- `Save After Changes`: **Optional future policy**, not approved for immediate implementation.
- `Save on Launch` is the **preferred default candidate**, **not a locked final default**. Existing-user migration/default policy is **PENDING**.

## CF-015-006 — Advanced editing and distinct state layers — LOCKED—PRODUCT

The application must distinguish:

1. Persisted named modpack JSON.
2. The advanced editor's local **working/draft copy**.
3. The **active** Launcher working load order (Core-authoritative under T01).

Capabilities include inspecting supported metadata, reordering saved entries, comparing saved vs active, importing the active load order into the editor draft, explicit persistence, and identifying unsaved changes. **Saving an editor draft must not silently save an unrelated Launcher configuration.** The exact multi-command save/merge contract is still **PENDING**, not a reason to revisit the already locked principle.

## CF-015-007 — Organizational entries — LOCKED—PRODUCT

- Support heading, divider, and/or label entries as typed organizational content in a saved modpack.
- Preserve them durably, separate from real Bannerlord modules.
- Never include them in game launch arguments or missing-installed-module validation.
- Concrete entry schema and ViewModel representation remain **PENDING**.

## CF-015-008 — Data-integrity preservation — LOCKED—PRODUCT

Named saving must not silently remove unavailable-module references, supported metadata, organizational entries, or unrelated persisted data. Missing installed modules are not equivalent to **user-authorized removal**. Potentially destructive changes require appropriate user authorization.

## CF-015-009 — Modpack creation — LOCKED—PRODUCT

- The Modpacks page remains the primary place for creating named modpacks.
- Preserve the existing templates: Vanilla, ButterLib, Vanilla + War Sails, ButterLib + War Sails.
- A lightweight **Launcher Save As** workflow is only **under consideration** and must not be described as already approved.

## CF-015-010 — First-run onboarding — LOCKED—PRODUCT

- Persist enum `ModpackOnboardingState { Incomplete = 0, Complete = 1 }` using the existing config infrastructure.
- Missing setting, including in legacy configurations upgraded to v0.15, means `Incomplete`.
- Show onboarding only after **successful initial Launcher/Home ViewModel initialization**.
- **Create New:** name, author, template, create; reuse Core creation; success selects new pack in Launcher and marks onboarding complete.
- **Import Existing:** Windows picker, CalradiaForge JSON and Novus XML; reuse import; success selects imported pack and marks complete.
- **Maybe Later:** marks complete, closes, does not automatically prompt again.
- Closing via **X** intentionally marks complete. Unexpected termination does not.
- Failed create/import must not mark complete. Do not falsely claim config persistence success. Do not alter `ModpackStartupMode` merely because onboarding selected a pack. Preserve Vanilla auto-creation; no installer dependency.

## CF-015-011 — Explicit modpack JSON schema versioning — LOCKED—PRODUCT

- Introduce modpack schema version handling, compatibility with unversioned files, supported legacy migration, and typed organizational entries.
- Preserve supported metadata; safely reject **unsupported newer schema versions**.
- Retain atomic persistence and suitable backup/recovery safeguards.
- **Exact schema, migration steps, and storage rules are not yet approved.**

## CF-015-012 — Safe automatic Save on Launch — LOCKED—PRODUCT

When a proposed automatic named-modpack overwrite would remove unavailable-module references:

- Prompt with **Launch and Overwrite** (explicitly authorize identified destructive replacement while preserving unrelated data), or **Launch Without Saving** (launch active configuration without changing named JSON).
- Cancel/closing the warning cancels the **pending launch**.
- Distinguish missing installed module, missing dependency, and intentionally removed module.
- Evaluate a structured validation result or equivalent Core-owned validation state.
- No extra persistence file merely for convenience without an actual requirement.

---

# 3. Locked S01 conceptual save, metadata, JSON, and recovery rules

The following is consolidated from the later S01 discussions. It applies **in addition to** the product baseline, with later technical refinements taking precedence where they narrow behavior.

## S01-C — Crash recovery and Last Used — LOCKED—TECHNICAL

**Eligibility and policy:**

- Automatic recovery comparison applies on application startup **only in `LastUsed` mode**, and only when the preceding shutdown was **unclean**. Other startup modes retain their own selection behavior.
- A clean-shutdown startup must follow normal named/Last Used policy without applying an unclean-session recovery overlay.
- Reset the clean-shutdown persisted marker to **false early in startup**; mark **true on a normal clean shutdown**, independent of selected startup mode. Failure to persist marker status must not be treated as proof of a clean shutdown.

**Recovery candidates and selection:**

- Use a saved named-modpack baseline and valid recovery snapshot associated with the **same source identity**; do not recover arbitrary snapshots from other modpacks.
- Compare available baseline revision/evidence and ordered entries. Select the **newest valid applicable** candidate on eligible startup; if timestamps tie, **prefer the named saved baseline**.
- Recovery selection is **automatic**, not dialog-driven, and **must not silently overwrite the named modpack JSON**.
- Invalid named JSON may permit restoration from an eligible matching valid snapshot. Unsafe/ambiguous/legacy records must not be silently substituted.
- Recovery timestamps use UTC ISO-8601 **seconds precision**, e.g. `2026-11-15T17:53:21Z` (later refinement supersedes earlier minute-precision suggestions).

**Checkpoint boundaries:**

- Create recovery checkpoints before **named Save**, **game launch**, and **normal application shutdown**, under the approved lifecycle policy.
- The **pre-named-Save recovery checkpoint is best effort**: checkpoint failure is logged/warned about but does not itself block the named Save.
- No file watcher or automatic external-edit reconciliation is part of the recovery mechanism.

**Not yet nailed down:** exact file naming/layout, record schema, age/retention cutoff, write-order details beyond the approved rules, legacy-record recognition, and integration with schema versioning.

## S01-D — Global metadata and Core working-state ownership — LOCKED—TECHNICAL

- One Core-authoritative **active in-memory working state** owns active membership/order and authoritative associations. ViewModels hold **projections** and **unsaved text/editor drafts** only.
- **Option B independent persistence accepted:** **Save Entry** persists globally applicable supplementary user metadata independently of **Save Modpack**. A committed global edit must not be undone merely by switching modpacks.
- The global metadata catalog is separate durable Core data; named modpack files remain human-readable and portable, including the entry-level URLs and relevant saved fallback data.
- `RequiredVersion` is **per modpack**, representing the saved-entry version baseline, **not** a dynamically updated installed version or future dependency minimum.
- Changes to installed versions, routine refresh/reconciliation, and routine Save must not silently advance an already established per-modpack version baseline. Initial version assignment and explicit changes need exact technical rules.
- Only supported supplementary metadata is global. **Which editable fields become global versus saved-entry-only is pending technical resolution**; the user explicitly confirms the **module name is editable** and the **module ID fixed**.
- Preserve user edits/drafts through the relevant navigation and save workflows; determine exact navigation guard/commit behavior later.
- No ViewModel-to-ViewModel authority, no Core-to-UI event bus, no second competing inventory authority.

## S01-E — Human-readable JSON and external edits — LOCKED—TECHNICAL

- Retain human-readable `.json` named modpack files; do not replace them with binary or proprietary persistence.
- No automatic file-watch monitoring, fingerprint-based collision UI, external-edit conflict dialogs, background merge, or silent repair of user-edited modpack JSON.
- Manual external edits are the user's responsibility; protect against invalid JSON through ordinary safe parsing and operation failure behavior.
- Preserve approved atomic-write, validation, backup/recovery, and compatibility requirements.

## S01-F — Safe named Save transaction, F01–F04 — LOCKED—TECHNICAL

**F01 — Prepare detached candidate:** Build the exact target saved modpack candidate **without mutating** the Core authoritative working state or confirmed saved baseline. Apply metadata, preservation, and validation constraints to that candidate.

**F02 — Best-effort pre-save checkpoint:** Attempt pre-save recovery checkpoint; failure produces a warning/log but **does not cancel** an otherwise valid named Save.

**F03 — Persist and publish confirmed baseline:** Atomically persist the candidate; **only after confirmed persistence** advance the confirmed saved baseline. If the disk commit succeeded but subsequent Core baseline publication or ViewModel refresh fails, classify named Save as **successful with synchronization warning**, not as a failed disk save; reconcile before dependent operations.

**F04 — Indeterminate write outcome:** If an atomic writer throws and it is unknown whether the target file was replaced, **do not claim successful persistence**, do not advance/rebase confirmed in-memory baseline, and do not automatically roll back or retry/repair. Report **“Save Could Not Be Verified”**, log diagnostics, retain the user's working edits, and allow manual inspection of the named file.

**Universal failure protection:** Failure must not discard/rollback Core working edits, silently replace the confirmed baseline, or mislabel accepted disk success. Preserve the distinction between disk outcome, Core publication, and UI presentation outcome.

---

# 4. Locked and accepted T01 technical decisions

| ID | Status | Exact current architectural decision |
|---|---|---|
| **T01-01 — Option B** | **LOCKED—TECHNICAL** | Introduce **one dedicated Core state-owning workspace service** (initially `ModpackWorkingStateService`), preserve `ModpackService` named-modpack responsibilities, and add only a minimal separate global metadata persistence helper. Final type name deferred after later scope refinement. |
| **T01-02 — Final revised workspace contract** | **LOCKED—TECHNICAL** | Core retains accepted installed inventory and saved definitions in their existing owners; workspace maintains one **ordered lightweight identity-based active working collection**, retains missing references and saved baselines, resolves accepted inventory and global metadata, returns detached read-only snapshots. ViewModels initiate operations and maintain only WPF projections/drafts. |
| **T01-02 — Completion-boundary refinement** | **LOCKED—TECHNICAL** | Domain-operation **completion** is distinct from workspace **synchronization**. The domain service may return first; after evaluating the result, the ViewModel explicitly requests the latest workspace snapshot. Synchronization is verified only when workspace refresh/snapshot retrieval succeeds. This replaces earlier preliminary wording requiring a universal coordinator to reconcile **before** domain-operation return. |
| **T01-03 — Option C** | **LOCKED—TECHNICAL** | **Pull-based on-demand workspace:** existing domain services run their own operations; when asked for latest state, the workspace obtains accepted **in-memory** data/revisions, reconciles if stale, and returns detached current snapshot. No universal Core operation coordinator, redundant disk rereads, event bus, or unsolicited cross-VM update. Progress notifications are separate. |
| **T01-04-01 — Parser boundary correction** | **ACCEPTED CORRECTION** | `ModParser` trims `ModuleId` immediately after reading `SubModule.xml` before assigning the `ModuleModel`; remove redundant scanner-level trimming; scanner still validates/deduplicates IDs. Maintain ordinal case-insensitive matching. Full imported/cached legacy identity-validation rules are **not** locked. |
| **T01-04-02 — Module identity editing** | **ACCEPTED CORRECTION** | **Module ID is fixed/protected and not user-editable. Module Name remains editable.** Remove Module ID reassignment from the proposed feature set; make displayed ID read-only or otherwise non-editable. Exact UI presentation and the global-vs-local scope of name override are implementation details pending review. |

### Consequences of T01-02 + T01-03

- A Core workspace refresh is **not** a game installation scan. It re-evaluates accepted Core source state, and only the pipeline initiates module discovery.
- `AcceptedModSnapshot.Version` is available to detect pipeline inventory changes. **Named-modpack and metadata source invalidation/versioning still require design**; their current implementations lack equivalent controlled revision publication.
- `IReadOnlyList<ModuleModel>` is not object immutability; workspace snapshots must detach mutable data before giving it to ViewModels.
- The workspace's ordered working entries are **not a second copy of full `ModuleModel` objects**. They retain identity, order, per-saved-entry version and portable fallback metadata.
- Direct synchronous Core operations remain appropriate for trivial reorders; long-running pipeline work remains Task-based with the existing admission/cancellation mechanics.
- The exact public DTOs, method names, lock strategy, source-ID structure, and class names have **not** been approved and should not be represented as established APIs.

---

# 5. Current `dev-release` implementation — verified audit

**These are observed current behaviors, not approved final design.** Paths are relative to the repository root. Current docs may describe aspirations or existing behavior, not necessarily v0.15 target behavior.

| Evidence | Current behavior | Target implication |
|---|---|---|
| `source/CalradiaForge.Core/Infra/Mods/ModParser.cs` | Reads `Id` from `<Id Value="…"/>`; attribute branch of `GetValueAttribute` is not trimmed; inner-text fallback is trimmed. | Apply accepted parser-boundary normalization and parser tests. |
| `source/CalradiaForge.Core/Infra/Mods/ModScanner.cs` | Uses trimmed temporary lookup ID with `StringComparer.OrdinalIgnoreCase`; accepted module object may still carry untrimmed property. Deduplicates installed module identities; local wins when duplicate lookup encountered. | Remove redundant scanner trim after parser correction; keep duplicate validation and deterministic source-selection semantics. |
| `source/CalradiaForge.Core/Infra/Mods/ModPipelineManager.cs` | `AcceptedSnapshot` published in memory using `Volatile.Write`; `AcceptedModSnapshot` has monotonic session `Version`; pipeline writes/rotates `ModsData` during accepted scan; failed or incomplete scans preserve previously accepted inventory; installation has its own progress and final reconciliation. | Consume accepted in-memory inventory; do not add another scan or inventory persistence path. |
| `source/CalradiaForge.Core/Infra/Mods/ModsData.cs` | Provides current/backup installed module cache JSON. | Existing cache stays owned by pipeline; separate global metadata storage does not replace it. |
| `source/CalradiaForge.Core/Models/ModulesModel.cs` | `ModuleModel` contains mutable ID, name, installed version, URL, path, singleplayer flag, dependencies. | Do not expose authoritative mutable objects as workspace snapshots. |
| `source/CalradiaForge.Core/Models/ModpackEntryModel.cs` | Serializable `module_id`, `module_name`, `required_version`, `module_url`; has deep clone. | Preserve portable JSON compatibility; distinguish saved version from live version. |
| `source/CalradiaForge.Core/Models/ModpackModel.cs` | `modpack_name`, creator, `last_updated`, `load_order`; mutable list; filename from sanitized name. | Stable source identity, typed organizational entries, and versioned JSON still need schema design. |
| `source/CalradiaForge.Core/Infra/Modpacks/ModpackService.cs` | Holds mutable `CurrentLoadOrderEntries` set by UI; `Save` mutates `modpack.LoadOrder` and `LastUpdated` **before** persistence; `BuildEntryListFromModules` copies live `ModuleVersion` to `RequiredVersion`; loads/refreshes named packs from disk. | Move active state to workspace; detached Save candidate; prevent version-baseline loss; preserve service's named CRUD. |
| `source/CalradiaForge.Core/Infra/Modpacks/ModpackData.cs` | JSON round-trip and `AtomicFileWriter`; `SaveModpack` mutates passed `FileName` and reports simple `bool`; invalid JSON is skipped in LoadAll. | Richer persistence outcome contract; schema migration/validation; avoid pre-confirmation mutations. |
| `source/CalradiaForge.Core/Infra/Persistence/AtomicFileWriter.cs` | Temporary sibling file, flush, `File.Replace`/`File.Move`, selected retries, temp cleanup. An exception does **not** prove no replacement occurred. | Distinguish confirmed success vs unverified/indeterminate outcome per S01-F. |
| `source/CalradiaForge.UI/ViewModels/LauncherViewModel.cs` | UI `ObservableCollection<ModuleModel>` determines load-order moves; `SyncLoadOrderToService` regenerates saved entries from installed objects; `ApplySelectedModpack` can reset state after install/refresh; launch passes UI list to `GameLauncher`. | Core workspace must own order; no UI-to-Core model rebuild; explicit snapshot requests; launch resolution from authoritative working entries. |
| `source/CalradiaForge.UI/ViewModels/ModpacksViewModel.cs` | Four editable fields include **Module ID**, Name, Version, URL; `SaveEntry` mutates only local `EditableLoadOrder`; `SaveModpack` writes active `CurrentLoadOrderEntries` to selected pack; activation refreshes pipeline and reloads local collections. | ID read-only; independent global Save Entry; separately defined explicit modpack editing/save target; preserve drafts and avoid scans on navigation. |
| `source/CalradiaForge.UI/Pages/ModpacksPage.xaml` | Four text boxes bind to edit fields; separate active preview, saved editable list; Save button tooltip indicates overwriting selected named pack from active Launcher order. | UI command/labels must align with new semantics; cannot leave misleading Save commands. |
| `source/CalradiaForge.UI/Pages/LauncherPage.xaml.cs` | GongSolutions drag/drop uses UI list effects and `MoveModule`. | Apply lock for placeholder; Core/VM command guard and prohibited cursor. |
| `source/CalradiaForge.UI/Lifecycle/ApplicationStartupCoordinator.cs` | Loads accepted cache, runs startup scan, loads modpacks, then validates startup selected pack, populating `CurrentLoadOrderEntries` with installed-only entries. | Initialize Core workspace and recovery before VM presentation; preserve missing entries; integrate UserDefined/onboarding. |
| `source/CalradiaForge.UI/Lifecycle/IApplicationStatePersistence.cs` | Shutdown Last Used persistence pulls from `ModpackService.CurrentLoadOrderEntries` (nonempty only). | Use authoritative workspace and approved checkpoint/clean-marker logic. |
| `source/CalradiaForge.UI/Lifecycle/ApplicationShutdownCoordinator.cs` | Existing work cancellation/quiescence and authorized persistence stages. | Reuse lifecycle, do not invent alternate shutdown framework. |
| `source/CalradiaForge.Core/Infra/Config/AppSettings.cs` + `ConfigDefaults.cs` | Current startup mode and last selected are config-backed; default `ModpackStartupMode` is `AlwaysAsk`; no approved new policy settings present in inspected paths. | Add UserDefined, separate SaveMode, onboarding, and clean-marker config behavior with legacy compatibility. |
| `source/CalradiaForge.Core/Infra/DependencyInjection/CalradiaForgeCoreOptions.cs` | Existing portable paths are injectable; no separate global supplemental metadata catalog path. | New persistence path should follow existing injectable Core options; exact filename is not locked. |
| `source/CalradiaForge.Core/Models/MetadataModel.cs` | Present but empty placeholder class. | Do **not** assume a working global metadata model already exists. |

### Current tests establishing the mismatch

- `ModpacksViewModelTests.EntryCommands_EditAndRemoveOnlyTheWorkingCopy`: current Save Entry edits draft, not durable/global metadata.
- `ModpacksViewModelTests.SaveCommand_PreservesActiveLoadOrderSourceSemantics`: explicitly asserts Save Modpack persists Launcher-derived active entries instead of edited saved draft. **Existing test does not override approved v0.15 requirements.**
- `ModpacksViewModelTests.ActivateAsync_RefreshesPipelineAndResynchronizesActivePreview`: tests refresh-on-page-activation behavior that v0.15 changes.
- `LauncherViewModelTests.MoveModule_PreservesCollectionsAndSynchronizesWorkingLoadOrder`: tests UI-collection-to-service synchronization that v0.15 changes.
- `LauncherViewModelTests.InstallCommand_AdmittedSuccessOnWpfDispatcher_ReappliesSelectedModpackAndCompletesOnce`: tests load-order reapplication after install, which must be reconciled with authoritative unsaved working entries.
- `ModpackServiceTests.ValidateLoadOrder_ReturnsMissingEntriesWithoutMutatingSavedOrder`: demonstrates saved entries are retained while validation filters missing installed IDs.
- `ModpackDataTests.SaveModpack_WhenFileExists_AtomicallyReplacesItsContents`: verifies normal atomic replacement, not the full S01-F confirmed/indeterminate transaction contract.

---

# 6. Reconciliation / pending conflicts: facts, impact, and required decisions

**A conflict is a specification gap, not permission to change an approved requirement.** The first action should be to reconcile with the locked baseline, not invent a new product feature.

| ID | Priority | Source-backed conflict or gap | Locked constraint | Needed technical resolution |
|---|---|---|---|---|
| **CR-01** | **Critical** | `ModpacksViewModel.SaveEntry()` edits local copy; Save Modpack ignores that draft and persists active Launcher entries. | Product CF-015-006, S01-D independent global Save Entry, S01-F, no accidental unrelated overwrite. | Separate commands and exact data ownership for global Name/URL edits, per-pack version changes, saved-entry ordering/removal, and explicit active-to-draft import. **Do not reopen whether the UI may silently save unrelated Launcher state—it may not.** |
| **CR-02** | **Critical** | T01's lightweight ordered **module-identity** collection does not yet model approved non-module headings/dividers/labels. | CF-015-007, CF-015-008. | Define typed ordered working/saved entry abstraction that preserves organizational entries while only module entries resolve installed `ModuleId`. Do not silently drop them from save or include them in launch args. |
| **CR-03** | **Critical** | `ModpackService.Save()` and `ModpackData.SaveModpack()` mutate passed objects before durable confirmation; boolean result obscures indeterminate commits. | S01-F F01–F04. | Detached candidate and richer persistence result, confirmed-baseline publication, post-commit sync warning, indeterminate outcome handling. |
| **CR-04** | **High** | Active load order is reconstructed from UI installed `ModuleModel` list; missing saved entries and required versions can be lost. | S01-D, T01-02/03, CF-015-008. | Core working entry representation, explicit activation and move, missing-entry retention, version provenance, launch projection. Principle already decided; only concrete rules pending. |
| **CR-05** | **High** | Pull-workspace freshness can use pipeline `AcceptedSnapshot.Version`, but `ModpackService` exposes mutable lists without an accepted revision contract. | T01-03 on-demand freshness; S01-E no watcher. | Controlled catalog mutation + revision/invalidation for named packs and global metadata; atomic workspace snapshot publication and concurrency. |
| **CR-06** | **High** | `ModuleId` and `ModuleName` are both currently editable; saved fields mix global supplemental and pack-specific data. | `ModuleId` fixed/read-only; Module Name editable; S01-D. | Remove ID edit, specify global Name/URL precedence and saved-entry fallbacks; prevent edits leaking between identities. **No reassignment feature.** |
| **CR-07** | **High** | Startup works from installed-only validated entries; no accepted unclean-session recovery policy exists in inspected startup code. | S01-C; CF-015-002/003/010. | Startup ordering, source identity, clean marker, checkpoint metadata/schema, valid snapshot selection, fallback to normal mode, onboarding timing. |
| **CR-08** | **High** | Active source, selected saved pack for inspection, and actual named Save target are currently conflated in UI. | CF-015-006/008/012, T01-02, S01-F. | Precisely authorize each Save target/action; named-pack draft vs active workspace; destructive overwrite analysis; Save on Launch flow. Principle previously approved. |
| **CR-09** | **High** | `LastUpdated` uses date-only local time, unsuitable as sole recovery ordering proof. | S01-C UTC seconds, source-matched baseline evidence. | Separate recovery-specific timestamp/revision metadata without silently changing legacy human-readable JSON. |
| **CR-10** | **High** | Current `ModpackEntryModel` list is module-only and unversioned JSON. | CF-015-007/011; S01-E. | Typed/schema-versioned migration and backward-compatible readers/writers, unsupported newer version rejection, support for legacy Novus import. |
| **CR-11** | **Medium** | `ModParser` does not trim attribute ID before assignment; scanner does temporary trim; legacy accepted caches can contain pre-fix values. | Accepted parser-boundary correction; T01-04-01 module ID. | Parser fix + scanner simplification + legacy cached/incoming JSON validation behavior; retain `OrdinalIgnoreCase`. |
| **CR-12** | **Medium** | Both Launcher and Modpacks page may rescan on navigation, then reapply/reload state, potentially losing unsaved drafts. | T01-02/03 explicit pulls; CF-015-006. | Normal navigation should request Core snapshot without routine rescan; editor draft dirty guard and stable list identities. |
| **CR-13** | **Medium** | Current shutdown/launch use UI or `CurrentLoadOrderEntries` for Last Used and executable launch list. | S01-C, T01, CF-015-005/012. | Core-resolved launch payload, recovery checkpoint timing, named save-mode semantics, shutdown quiescence/clean marker. |
| **CR-14** | **Medium** | Only legacy startup modes and UI controls are presently visible; no versioned onboarding/save-mode settings. | CF-015-003/005/010. | Config defaults/migration, `UserDefined` preference, `ModpackSaveMode`, onboarding lifecycle and error handling. |
| **CR-15** | **Medium** | Current installed duplicate handling chooses accepted local/workshop module deterministically; imported saved-modpack duplicates and invalid IDs lack a fully approved policy. | Primary `ModuleId`, no identity reassignment; preserve data. | Separate **validation of imported records**, without introducing user-visible identity editing or a new rename mechanism. |

### Specific non-conflict clarification on modpack saving

**The intended Save-source correction has already been discussed and approved at the product/architectural level.** The remaining work is to specify the exact implementation for **which command persists which state**. Do not create another decision asking whether it is desirable for Save Modpack to ignore editor changes or overwrite unrelated Launcher state; the approved answer is **no**.

### Specific status of the Module ID editor

- **Accepted correction:** `ModuleId` is a fixed identity and must be displayed read-only (or otherwise not editable) in standard metadata editing. Keep `ModuleName` editable.
- **Withdrawn proposal:** user-initiated Module ID reassignment/renaming, cross-modpack identity migration, and metadata key migration.
- **Separate and still real:** accepting a module ID provided by an installed XML parser or imported JSON file, validating that input, and preserving a missing module reference. None of those require making Module ID editable.

---

# 7. Actually outstanding technical decisions, grouped without re-litigating locks

The order below is for **review prioritization**, **not** an approved implementation-phase plan. Each item should begin with the relevant live code and tests.

| Review group | Outstanding details **only** | Already decided; do not ask again |
|---|---|---|
| **P-01 — Metadata scope** | Exact user-editable fields; global name/URL override vs portable named-pack fallback precedence; treatment of `RequiredVersion` editor and explicit override. | `ModuleId` fixed; name editable; global Save Entry independent; saved version baseline per pack. |
| **P-02 — Working entry representation** | Typed module vs organizational entries; missing/duplicate/invalid entry projection; storage of non-module order positions; detached DTO contract. | One Core workspace, one authoritative active configuration; no full second installed-inventory list. |
| **P-03 — Freshness and concurrency** | Named-pack catalog and metadata revision/invalidation; race handling; snapshot assembly consistency; outdated inventory revisions. | Pull-based accepted in-memory sources; no watcher, universal coordinator, or event bus. |
| **P-04 — Advanced editor operations** | Separate Save Entry, saved-entry draft change, remove/reorder, active-to-draft import, named Save command and warnings. | Do not save unrelated Launcher state; honor explicit saved-editor behavior. No Module ID reassignment. |
| **P-05 — Save candidate / transaction APIs** | Precise candidate model, metadata resolution and preservation algorithm, confirmed/indeterminate result types, Core/UI synchronization policy. | S01-F F01–F04 already locked; no rollback/automatic retry on indeterminate write. |
| **P-06 — Global metadata persistence** | JSON file/schema, injectable path, load/missing/corrupt handling, independent atomic write outcomes, legacy metadata migration. | Separate globally committed supplemental metadata; no extra full service or duplicate inventory. |
| **P-07 — Modpack schema and migration** | Version field, typed organizational entries, unversioned/native JSON and Novus XML handling, unsupported newer-version behavior. | Human-readable `.json`, compatible legacy support, preserve metadata/entries. |
| **P-08 — Source identity** | Persisted source-ID policy for named files/renames, Last Used, UserDefined startup and recovery association. | Active source distinct from inspected selected saved pack; startup selection independent of save mode. |
| **P-09 — Startup / recovery** | Precise checkpoint record schema and retention, marker persistence errors, startup ordering, compatible/invalid candidates, normal fallback. | LastUsed-only unclean recovery, matching source, newest valid, UTC seconds, tie named, automatic/no overwrite. |
| **P-10 — Save on Launch + execution** | Exact save validation result, destructive-dialog flow, save failure continuation choices where not already specified, checkpoint ordering and launcher input projection. | Manual vs Save on Launch, two approved destructive-warning actions, canceled warning cancels launch. |
| **P-11 — Settings / onboarding** | UserDefined missing-preference behavior, save-mode defaults and legacy migration, onboarding UI lifecycle/verified config writes. | Approved CF-015-003/005/010, including enum and three onboarding actions. |
| **P-12 — UI / lifecycle** | Stable ObservableCollection updates, navigation dirty-draft guard, progress vs commit status, prohibited-drop enforcement. | WPF presentation stays in VM, async explicit pull, existing pipeline progress preserved. |
| **P-13 — Tests / verification** | Detailed unit integration and Windows manual verification matrix, migration/failure/race fixtures; benchmark only where materially warranted. | Test against accepted contracts; do not preserve old tests that deliberately assert obsolete behavior. |

### Deferred / optional product candidates, **not approved for this release**

- `Save After Changes` automatic persistence policy.
- Lightweight Launcher **Save As** workflow (only under consideration).
- Stable new modpack GUID or another global rename/identity system (discuss only if required by approved startup/recovery behavior, with compatibility evidence).
- Nexus account/API/download integration, MSI/bootstrapper/runtime installation/self-updater, unrelated UI redesign and Core refactors.

---

# 8. Withdrawn, superseded, or invalid proposals register

| Earlier suggestion / interpretation | Current disposition |
|---|---|
| Explicit user **Reassign Module ID** command | **WITHDRAWN**; user did not request it and specifically rejected identity reassignment. |
| Editable `EditModuleId` as routine metadata | **CORRECTION ACCEPTED**: fixed ID; name editable. Current code is inconsistent with the intended behavior. |
| One universal `ModWorkspaceOperationCoordinator` required for every operation | **SUPERSEDED** by locked T01-03 Option C pull-based workspace. Focused transaction workflow coordination may still be needed for named Save. |
| Workspace invokes pipeline scans every time a ViewModel asks for a snapshot | **REJECTED**; use accepted in-memory snapshot/revision. |
| New inventory cache copied into workspace | **REJECTED**; the pipeline remains installed-inventory authority. |
| Core auto-pushes all state to other ViewModels | **REJECTED**; explicit VM-triggered snapshot retrieval. |
| Reconstruct `RequiredVersion` from current installed version on every routine Save | **REJECTED**; preserve per-modpack baseline. |
| Treat `RequiredVersion` as a dependency **minimum** with new enforcement | **NOT APPROVED**; existing model describes version at time saved; version enforcement is separate scope. |
| Remove missing modules from working/saved state whenever inventory scan cannot find them | **REJECTED**; missing is not intentional removal. |
| Automatically fingerprint/watch/merge external edits to `.json` | **REJECTED** by S01-E. |
| All attempted atomic writes are safely known to fail if exception thrown | **INCORRECT**; S01-F treats unknown replacement as indeterminate. |
| Treat `S01-A/B` technical signatures as reconstructed from memory | **UNSUPPORTED**; use verified CF-015 product requirements until exact original decision records are available. |
| Automatically implement the example Markdown directory hierarchy or Codex phases | **NOT APPROVED**; separate planning after technical design. |

---

# 9. Decision coverage matrix and review status

| Record | Status | Requires further product approval? |
|---|---|---|
| Product concept CF-015-001–012 | **LOCKED—PRODUCT** | **No** for listed requirements; only unresolved detailed choices. |
| S01-C crash recovery/LastUsed behavior | **LOCKED—TECHNICAL** | No for stated behavior; yes for outstanding schema/integration specifics. |
| S01-D Core state + independent global Save Entry | **LOCKED—TECHNICAL** | No for separation; yes for exact field precedence and editor-command routing. |
| S01-E JSON/no external monitoring | **LOCKED—TECHNICAL** | No. |
| S01-F F01–F04 | **LOCKED—TECHNICAL** | No for semantic safeguards; yes for API/schema/concurrency details. |
| T01-01 Option B | **LOCKED—TECHNICAL** | No. |
| T01-02 final + completion-boundary refinement | **LOCKED—TECHNICAL** | No. |
| T01-03 Option C | **LOCKED—TECHNICAL** | No. |
| T01-04-01 parser trimming requirement | **ACCEPTED CORRECTION** | No for parser change; imported/cache validation policy open. |
| T01-04-02 ID read-only / Name editable | **ACCEPTED CORRECTION** | No for protected identity; exact global name scope open. |
| Named modpack schema/version/typed entries | **PRODUCT LOCKED; DETAILS PENDING** | Yes only for implementation design. |
| `ModpackSaveMode` default and legacy migration | **PRODUCT LOCKED; DEFAULT PENDING** | Yes. |
| UserDefined source identity/missing policy | **PRODUCT LOCKED; DETAILS PENDING** | Yes. |
| Launcher Save As and Save After Changes | **OPTIONAL / DEFERRED** | Yes before any implementation. |

---

# 10. Proposed rebase order for the next conversation

1. **Use this file as the authoritative working summary** of what was actually approved, subject to checking any original decision transcript where the reconstructed S01-C/F wording is challenged.
2. Do not repeat already locked questions (e.g. whether Save Modpack should overwrite an unrelated state or whether users should reassign `ModuleId`).
3. First resolve **CR-01 + CR-06**: precise field ownership and two Save paths, using `ModpacksViewModel`, `ModpackEntryModel`, and already approved global metadata behavior. Preserve the user's express intent: Name editable, ID fixed.
4. Next resolve **CR-02 + CR-04 + CR-10** together: ordered working entries **including non-module organizational records**, unresolved mods, and schema compatibility.
5. Then resolve **CR-05**: revision/freshness and consistent snapshot publication for named modpack and global metadata sources.
6. Complete Save transaction data contracts, recovery integration, startup/modes/onboarding, launch/shutdown, and verification using the locked behavior. Organize into implementation phases **only after technical decisions are approved**.
7. Maintain an append-only decision register: approved ID, timestamp, scope, source-code evidence, exact superseded wording, required tests, and new unresolved conflicts.

## Final caution

This file is a **concept-and-decision consolidation**, not a claim that v0.15 has been implemented or fully designed. It intentionally separates fixed user-approved outcomes from unanswered interface and data-contract questions. Nothing in this document authorizes source edits, commits, code generation into the repository, or Codex execution.

---

# Appendix A. Source index (read-only)

The following paths were directly inspected or their existing tests reviewed on `dev-release`:

- `source/CalradiaForge.Core/Infra/Mods/ModParser.cs`
- `source/CalradiaForge.Core/Infra/Mods/ModScanner.cs`
- `source/CalradiaForge.Core/Infra/Mods/ModPipelineManager.cs`
- `source/CalradiaForge.Core/Infra/Mods/ModsData.cs`
- `source/CalradiaForge.Core/Models/ModulesModel.cs`
- `source/CalradiaForge.Core/Models/ModpackEntryModel.cs`
- `source/CalradiaForge.Core/Models/ModpackModel.cs`
- `source/CalradiaForge.Core/Models/MetadataModel.cs`
- `source/CalradiaForge.Core/Infra/Modpacks/ModpackService.cs`
- `source/CalradiaForge.Core/Infra/Modpacks/ModpackData.cs`
- `source/CalradiaForge.Core/Infra/Modpacks/VanillaModules.cs`
- `source/CalradiaForge.Core/Infra/Modpacks/NovusPresetConverter.cs`
- `source/CalradiaForge.Core/Infra/Persistence/AtomicFileWriter.cs`
- `source/CalradiaForge.Core/Infra/Config/AppSettings.cs`
- `source/CalradiaForge.Core/Infra/Config/ConfigDefaults.cs`
- `source/CalradiaForge.Core/Infra/Paths/AppPaths.cs`
- `source/CalradiaForge.Core/Infra/DependencyInjection/CalradiaForgeCoreOptions.cs`
- `source/CalradiaForge.UI/ViewModels/LauncherViewModel.cs`
- `source/CalradiaForge.UI/ViewModels/ModpacksViewModel.cs`
- `source/CalradiaForge.UI/ViewModels/ViewModelBase.cs`
- `source/CalradiaForge.UI/Pages/ModpacksPage.xaml`
- `source/CalradiaForge.UI/Pages/LauncherPage.xaml.cs`
- `source/CalradiaForge.UI/Lifecycle/ApplicationStartupCoordinator.cs`
- `source/CalradiaForge.UI/Lifecycle/ApplicationShutdownCoordinator.cs`
- `source/CalradiaForge.UI/Lifecycle/IApplicationStatePersistence.cs`
- `source/CalradiaForge.Tests/Core.Tests/Modpacks/ModpackServiceTests.cs`
- `source/CalradiaForge.Tests/Core.Tests/Modpacks/ModpackDataTests.cs`
- `source/CalradiaForge.Tests/Core.Tests/Mods/ModParserTests.cs`
- `source/CalradiaForge.Tests/Core.Tests/Mods/ModScannerTests.cs`
- `source/CalradiaForge.Tests/Core.Tests/Persistence/AtomicFileWriterTests.cs`
- `source/CalradiaForge.Tests/UI.Tests/ViewModels/LauncherViewModelTests.cs`
- `source/CalradiaForge.Tests/UI.Tests/ViewModels/ModpacksViewModelTests.cs`
- `source/CalradiaForge.Tests/UI.Tests/Lifecycle/ApplicationStartupCoordinatorTests.cs`
- `source/CalradiaForge.Tests/UI.Tests/Lifecycle/ApplicationShutdownCoordinatorTests.cs`
- Relevant `docs/02_Systems`, `docs/03_Data`, `docs/04_Application`, `docs/05_UI`, and `docs/Plans/Queued/TODO_v1.md` documentation.

Repository file browser: <https://github.com/ThelianTech/CalradiaForge/tree/dev-release>.

# Appendix B. Change discipline

At the end of each future technical review, update only the appropriate categories:

1. **Locked:** User explicitly approved exact change and superseded earlier proposal, if any.
2. **Pending:** A real unresolved behavior or API decision; why it matters; exact owning code path.
3. **Conflict:** Demonstrable existing-code mismatch with locked design, not itself permission to change locked design.
4. **Withdrawn:** A proposal that added undesired scope or contradicted a subsequent explicit user decision.
5. **Implemented:** Only after source change, tests, and appropriate runtime verification; do not conflate approval with implementation.

# Twisted Ever After — Development Progress

_Last updated: 2026-12-21_

## Current Prototype
**Prototype #002 — Journal System V0.1** (builds on Prototype #001: Evidence Interaction)

Goal: collect multiple pieces of evidence, open the journal, see collected evidence, close the journal and keep playing, with no duplicate entries.

## Section Status

| # | Section | Implemented | Tested |
|---|---|---|---|
| 1 | Evidence identity (ID + display name) | ✅ | ✅ |
| 2 | Journal storage, duplicate check, connected to collection | ✅ | ✅ (counts 1, 2, 3 + "Already in Journal") |
| 3 | Journal widget (lists evidence names) | ✅ | ✅ Named entries and duplicate prevention |
| 4 | Open/close journal with an input action | ✅ | ✅ Initially hidden, opens and closes with J |
| 5 | Journal refresh and final multi-evidence test | ✅ Usable refresh; dispatcher not verified | ✅ Local functional checks; dispatcher architecture unverified |

## Blueprints and Assets

| Asset | Path | Status |
|---|---|---|
| BP_Evidence | /Game/TwistedEverAfter/Blueprints/BP_Evidence | Modified |
| S_EvidenceEntry | /Game/TwistedEverAfter/Blueprints/Structs/S_EvidenceEntry | New |
| AC_Journal | /Game/TwistedEverAfter/Blueprints/AC/AC_Journal | New |
| WBP_Journal | /Game/TwistedEverAfter/UI/WBP_Journal | New |
| WBP_JournalEntry | /Game/TwistedEverAfter/UI/WBP_JournalEntry | New |
| BP_FirstPersonCharacter | /Game/UE5Assets/FirstPerson/Blueprints/BP_FirstPersonCharacter | Modified |
| IA_Interact | /Game/TwistedEverAfter/Core/Inputs/IA_Interact | From Prototype #001 |
| IA_ToggleJournal | Path not verified | New; digital journal toggle action |
| IMC_Default | Path not verified | Modified; J mapping |
| NewBlueprint | /Game/TwistedEverAfter/Core/NewBlueprint | Unused empty Actor (safe to delete) |

## Implementation Details

### BP_Evidence
- `bIsCollected` (Boolean): per-actor collected state
- `EvidenceID` (Name, Instance Editable): unique identifier, used for duplicate checks
- `EvidenceName` (Text, Instance Editable): player-facing name
- **Collect** event: if already collected, prints "Already Collected". Otherwise it sets `bIsCollected` and prints `EvidenceName`.
- Level instances: each needs a **unique** `EvidenceID` set in Details → Evidence

### S_EvidenceEntry (Struct)
- `EvidenceID` (Name), `EvidenceName` (Text)

### AC_Journal (Actor Component, attached to BP_FirstPersonCharacter)
- `CollectedEvidence` (Array of S_EvidenceEntry): the single source of truth for journal data
- **HasEvidence(EvidenceID) → bFound** (Pure): For Each Loop. It returns true on the first matching ID, and returns false on Completed.
- **AddEvidence(EvidenceID, EvidecneName)**: if HasEvidence is true it prints "Already in Journal". Otherwise it runs Make S_EvidenceEntry → Add → prints the array Length (debug).

### WBP_JournalEntry
- `EntryText` (Text Block, Is Variable)
- `EntryName` (Text, Instance Editable, Expose on Spawn)
- Event Construct → EntryText.SetText(EntryName)

### WBP_Journal
- Layout: Canvas Panel → Border → Vertical Box → title "Journal" + `EvidenceList` (Vertical Box, Is Variable)
- `JournalComponent` (AC_Journal object reference, Expose on Spawn)
- **RefreshJournal**: Clear Children on EvidenceList → For Each over JournalComponent.CollectedEvidence → Break S_EvidenceEntry → Create Widget (WBP_JournalEntry, Entry Name = Evidence Name) → Add Child
- Event Construct → RefreshJournal

### BP_FirstPersonCharacter
- Journal starts hidden. **IA_ToggleJournal (Started)**: Branch on `bIsOpen`. Open path creates/stores `JournalWidgetRef`, adds to viewport and sets the open state; close path removes it from its parent and clears the open state.
- **IA_Interact (Started)**: Line trace (300 units from FirstPersonCamera) → Cast to BP_Evidence → Collect → AC_Journal.AddEvidence(EvidenceID, EvidenceName) → Is Valid (`JournalWidgetRef`) → RefreshJournal on the valid branch; skip refresh on the invalid branch. Dispatcher implementation not verified.

## Bugs Fixed / Remaining Work

- **Fixed 2026-12-21 (Section 3): blank journal entry lines.** Enabled Instance Editable and Expose on Spawn for EntryName and supplied Evidence Name from each evidence struct to the row widget. Named rows tested successfully.
- **Fixed 2026-12-21:** collecting evidence before the journal was first created produced Accessed None on JournalWidgetRef. Added an executable Is Valid guard before refreshing.
- Minor from previous log: AddEvidence input misspelled `EvidecneName`; current cleanup status not verified.
- Debug Print Strings were present in Collect and AddEvidence; cleanup status not verified.
- Event-dispatcher-based refresh and final input mode/cursor behavior are not verified.

## Test Results — 2026-12-21

Developer-reported local editor tests:
- Three distinct evidence pieces display three correctly named rows; duplicate collection adds no entry.
- Journal starts hidden and J toggles it open and closed.
- Collection before the first open works, with no runtime error after adding the validity guard.
- Closing, collecting additional evidence and reopening shows retained evidence.
- Final duplicate and runtime-error regression checks passed.

Packaged-build and other-device testing are not yet confirmed.

## Concepts Learned
- **Name vs Text vs String**: Name for IDs (fast, not localized), Text for player-facing words, String for text manipulation
- **Instance Editable**: one Blueprint class, different data per placed instance
- **Unique IDs** for duplicate detection (names can repeat or change, IDs shouldn't)
- **Structs**: bundle related data into one custom type
- **Arrays**: ordered lists, Add, Length, For Each Loop
- **Loop return logic**: return on a match inside the loop, and return "not found" only on **Completed**
- **Pure functions**: ask a question, no execution pins, no side effects
- **Actor Components**: reusable, self-contained logic attached to an actor
- **Storing data copies vs actor references**: data copies survive actor destruction
- **Data / UI separation**: the component stores the data, the widget only displays it
- **Widget Designer vs Graph**, **Is Variable**, **Expose on Spawn**
- **Rebuild pattern**: Clear Children, then recreate the list from the data
- **Debugging**: identical default IDs made every actor look like a duplicate, so check instance data, not just logic

## Next Steps
1. Confirm the final refresh architecture: if still using direct refresh, decide whether to implement the planned `OnJournalUpdated` dispatcher. Do not mark this architecture complete without verification.
2. Verify input-mode/cursor behavior if required and check the outstanding naming/debug-message cleanup.
3. Select the next prototype after reviewing the working journal milestone.

## Out of Scope for V0.1
Final artwork/styling, actual story evidence, save/load, dialogue history, relationship mechanics, Emma's interference, suspicion mechanics, animations and SFX.

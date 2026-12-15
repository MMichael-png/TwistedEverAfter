# Twisted Ever After — Development Progress

_Last updated: 2026-12-15_

## Current Prototype
**Prototype #002 — Journal System V0.1** (builds on Prototype #001: Evidence Interaction)

Goal: collect multiple pieces of evidence, open the journal, see collected evidence, close the journal and keep playing, with no duplicate entries.

## Section Status

| # | Section | Implemented | Tested |
|---|---|---|---|
| 1 | Evidence identity (ID + display name) | ✅ | ✅ |
| 2 | Journal storage, duplicate check, connected to collection | ✅ | ✅ (counts 1, 2, 3 + "Already in Journal") |
| 3 | Journal widget (lists evidence names) | ⚠️ Has a known bug (see below) | ❌ Not confirmed |
| 4 | Open/close journal with an input action | ⬜ Not started | ⬜ |
| 5 | Live updates via event dispatcher + final multi-evidence test | ⬜ Not started | ⬜ |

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
- `EntryName` (Text)
- Event Construct → EntryText.SetText(EntryName)

### WBP_Journal
- Layout: Canvas Panel → Border → Vertical Box → title "Journal" + `EvidenceList` (Vertical Box, Is Variable)
- `JournalComponent` (AC_Journal object reference, Expose on Spawn)
- **RefreshJournal**: Clear Children on EvidenceList → For Each over JournalComponent.CollectedEvidence → Create Widget (WBP_JournalEntry) → Add Child
- Event Construct → RefreshJournal

### BP_FirstPersonCharacter
- **Event BeginPlay**: Create Widget (WBP_Journal, Owning Player = Get Player Controller 0, Journal Component = AC_Journal) → set `JournalWidgetRef` → Add to Viewport (always visible for now)
- **IA_Interact (Started)**: Line trace (300 units from FirstPersonCamera) → Cast to BP_Evidence → Collect → AC_Journal.AddEvidence(EvidenceID, EvidenceName) → JournalWidgetRef.RefreshJournal (**TEMP**, to be replaced in Section 5)

## Known Bugs / Unfinished
- **Bug (Section 3): journal entry lines appear blank.** In WBP_JournalEntry, `EntryName` does not have **Expose on Spawn** enabled, so RefreshJournal's Create Widget node has no Entry Name pin and no data is passed in.
  - Fix: enable Instance Editable + Expose on Spawn on `EntryName` → in RefreshJournal, use Refresh Node on Create Widget → add Break S_EvidenceEntry from Array Element → connect Evidence Name → Entry Name.
- Minor: AddEvidence input is misspelled `EvidecneName` (works, but rename to `EvidenceName`).
- The journal widget is always on screen. Open/close is not implemented yet (Section 4).
- The widget refresh is a temporary direct call from the character (Section 5 replaces it with an event dispatcher).
- Debug Print Strings are still in Collect and AddEvidence.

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
1. Fix the Section 3 blank-entry bug (above) and test: 3 different evidence pieces should show 3 correctly named lines, and re-collecting should add no lines.
2. Answer the pending concept check: why does the widget read from AC_Journal instead of keeping its own list?
3. **Section 4**: create `IA_Journal`, add it to IMC_Default, hide the journal by default, toggle visibility on input, and switch input mode + mouse cursor when it's open/closed.
4. **Section 5**: add an `OnJournalUpdated` event dispatcher to AC_Journal, bind the widget to it, remove the TEMP refresh call, and run the final multi-evidence test.

## Out of Scope for V0.1
Final artwork/styling, actual story evidence, save/load, dialogue history, relationship mechanics, Emma's interference, suspicion mechanics, animations and SFX.

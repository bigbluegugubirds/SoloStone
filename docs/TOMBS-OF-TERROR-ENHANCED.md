# Tombs of Terror Enhanced

Status: implementation plan; no campaign content is shipped by this document.

## Player-facing goal

Add an offline, single-player enhanced campaign inspired by Hearthstone's Tombs of Terror (the Uldum solo adventure). The campaign must use the player's own Hearthstone client copy and its native board, card frames, portraits, effects, animations, and audio. Do not replace the game presentation with a browser UI or custom card renderer.

The campaign is a reimagined community implementation. Boss scripts, encounter details, and AI are reconstructed approximations, not a claim of exact retail-server parity.

## Scope and acceptance criteria

1. **Campaign flow**
   - Add a separately switchable run definition for the Tombs of Terror campaign.
   - Model chapters/wings, selectable explorers/classes, encounters, bosses, treasures, events, and campaign completion.
   - Persist run progress and pending choices through the existing run-save lifecycle.
   - A campaign toggle must pause, not delete, an in-progress run or an already-earned reward.

2. **Nine-card reward draft**
   - After each eligible victory, generate nine distinct, legal card candidates from a run-aware pool.
   - Let the player select zero to three cards; confirm the selection before advancing.
   - Preserve a deterministic seed/replay trail and validate duplicate/copy limits where applicable.
   - Do not implement this by merely changing the existing three-bundle count: the current client callback and save bridge are single-option selection paths. Add a dedicated multi-pick state and native-client presentation/input bridge, with a safe fallback if the client cannot display it reliably.

3. **Deck maintenance**
   - Add more frequent, explicit opportunities to remove, transform, or upgrade cards.
   - Represent these as run events/services with costs or limited uses, rather than silently changing the deck.
   - Keep deck edits transactional and persisted before the next encounter.

4. **Boss decision quality**
   - Reuse the shared NPC planner and its fair-information boundary; never inspect the human player's hidden hand or future draws.
   - Add encounter-specific strategy/evaluation only where the boss hero power, starting board, phase rules, or deck create a tactical requirement.
   - Add deterministic regression positions for lethal, survival, removal allocation, hero-power timing, and encounter-specific mechanics.

5. **Native presentation and legal asset boundary**
   - Reuse native client card IDs and client-owned presentation assets at runtime.
   - Do not commit extracted client DLLs, card art, audio, screenshots, or other Blizzard client files to this repository.
   - Keep campaign cards and mechanics out of normal ladder, Arena, Discover, and random pools unless explicitly admitted.

## Implementation sequence

- **T0 — compatibility and architecture:** verify the target Hearthstone client version, identify the campaign's client scenario/wing identifiers from public references and the user's own client at build/test time, and map the existing run menu, save, reward, and encounter seams.
- **T1 — campaign skeleton:** add a versioned run definition, admission checks, campaign toggle, save/resume tests, and one playable chapter/encounter.
- **T2 — native nine-card draft:** add a multi-pick offer model and save operation, then wire a native-client presentation/input path. Test 0, 1, 2, and 3 selections, reload during a pending offer, and invalid/duplicate selections.
- **T3 — deck services and events:** add removal, transformation, upgrade, shop/rest/event nodes and tests for costs, save integrity, and deterministic routing.
- **T4 — boss roster and AI:** implement bosses in small batches, with encounter scripts and tactical regression suites.
- **T5 — Windows packaging and playtest:** build using the repository's documented .NET SDK/toolchain, run public tests, then test against the user's own Hearthstone client copy on Windows 11.

## Initial engineering constraints

- The existing run engine stores one pending offer and resolves it through a single `Choose(index)` operation. The current native run screen hooks `AdventureDungeonCrawlDisplay.OnRewardOptionSelected`; the nine-card/three-pick feature therefore needs a separate, explicit selection state rather than overloading the old one-choice contract.
- The existing `RunAdmission` model is useful for preventing unsupported cards from being offered. New campaign content must pass admission before the mode is exposed in release builds.
- Existing `RunBossPilot` delegates to the shared planner. Difficulty should come from better encounter-aware decisions and robust rules, not hidden-information cheating or arbitrary stat inflation.
- Build and test instructions are in `AGENTS.md`, `docs/BUILDING.md`, and `docs/TESTING.md`. Do not build or distribute an installer containing Hearthstone client files; the user supplies their own legally obtained client.

## First milestone

A minimal, bootable Tombs of Terror campaign entry with one chapter, one boss encounter, persisted run state, and a native reward screen. The nine-card multi-pick should be implemented as a distinct tested vertical slice before expanding the full boss roster.

## Implementation progress

The first engine slice now supports a run-definition flag, `multiPickLoot`, that generates nine individual card candidates from three drafted buckets. A multi-pick offer stores a maximum of three selections and the selected option indices in `RunState`; selection can be toggled, confirmed with zero to three picks, cloned, and round-tripped through the local profile record. The legacy three-option single-pick path remains the default.

The run-engine test suite has coverage for nine-candidate generation, selection limits, deselection, partial/zero-pick confirmation, selected-bucket weighting, and cloned run state. These tests have been committed but have **not yet been executed** in this environment.

**Not yet implemented:** the native nine-card selection surface and its input/save bridge. The existing Hearthstone Dungeon Crawl display only projects three legacy reward slots, so a multi-pick definition must not be exposed to players until a native-client overlay or equivalent nine-card UI is in place. No Tombs of Terror campaign definition has been added yet.


## Native nine-card UI investigation

The native-client boundary has been traced far enough to rule out a safe slot-count-only patch:

- `RunSaveData.Project` owns the legacy `LootOptionA/B/C` subkeys (23/24/25) and currently projects at most three options. `Interpret` only understands the client's one-based `ChosenLoot` write as one zero-based index.
- `NativeRunModes.Install` patches `AdventureDungeonCrawlDisplay.OnRewardOptionSelected`; its current postfix only refreshes the native deck-tray count after the client's choice. This callback is not a multi-select event source.
- The repository already has proven native UI construction patterns: `NativeOptionsPanels` clones a client-owned prefab, reuses its native controls, and binds PegUI release events; `NativeWelcomeUI` hosts a native `RewardScroll` widget; `NativeUiTree` walks native PegUI controls and respects the game's hit-testing/input ownership.
- Those patterns prove that native controls can be added without replacing the game's visual system. They do **not** identify a supported card-actor prefab or the Adventure Dungeon Crawl display's reward-card layout API. A nine-card surface must use the player's own client card actors/art at runtime, not a hand-built web or bitmap renderer.

### Implementation gate

Do not enable `multiPickLoot` in a shipped run definition until all of the following exist:

1. A client-version-pinned adapter for creating and disposing native card actors, with a fail-closed check that all nine candidates are rendered and interactable.
2. A dedicated native input route for toggling candidates and confirming 0–3 picks; the legacy `ChosenLoot` single-index callback must not be allowed to consume a multi-pick offer.
3. A visible selected-count/confirm control, keyboard/controller navigation, focus and Escape behavior, and restoration of selection after reopening the screen.
4. Integration tests for the pure selection state plus a Windows client smoke test against the user's own local reference assemblies. CI without those private client references cannot validate the Unity/Hearthstone bindings.

The current cloud-side repository inspection does not contain the user's private `references/game` and `references/bepinex` assemblies. Consequently, the exact card actor type, prefab key, and display member signatures cannot be verified here. Guessing those bindings would create a patch that may compile only against an imagined client API. The next implementation step must obtain a verified member/prefab inventory from the pinned local client (or a diagnostic report produced by it), then add the adapter and native overlay against those exact bindings.

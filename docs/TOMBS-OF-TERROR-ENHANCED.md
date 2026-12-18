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

2. **Arena-style nine-card reward draft**
   - After each eligible victory, generate nine distinct, legal card candidates from a run-aware pool.
   - Reuse the native three-card reward picker for three consecutive picks: show candidates 1–3, then 4–6, then 7–9; each round requires exactly one pick.
   - Add each selected card immediately and persist the current draft round, so closing/reopening the game resumes the same three-card offer.
   - Preserve a deterministic seed/replay trail and validate duplicate/copy limits where applicable.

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

The reward engine now supports an arena-style flow behind the run-definition flag `multiPickLoot`: it generates nine individual card candidates, then uses the existing native three-slot reward picker for three consecutive picks. The selected card is added immediately; the offer records `DraftRound` (0, 1, or 2) and retains all nine candidates so a save/reload resumes on the same group of three. The legacy three-option single-pick path remains the default.

The run tests now cover candidate uniqueness, each of the three picks, draft progress across cloned/saved state, invalid indices/rounds, and projection of only the current three candidates into the native A/B/C reward slots. These tests have been committed but have **not yet been executed** in this environment.

**Not yet implemented:** Windows client smoke testing of the three-round flow and the Tombs of Terror campaign definition/content. The approach intentionally reuses the native three-card reward surface rather than introducing a custom nine-card overlay.


## Native nine-card UI investigation

The native-client boundary has been traced far enough to rule out a safe slot-count-only patch:

- `RunSaveData.Project` owns the legacy `LootOptionA/B/C` subkeys (23/24/25). It now projects the current three-candidate slice of a nine-card draft; `Interpret` continues to understand the client's one-based `ChosenLoot` write as a zero-based slot index.
- `NativeRunModes.Install` already receives the native `AdventureDungeonCrawlDisplay.OnRewardOptionSelected` flow. That native callback can remain unchanged: each chosen slot maps to one local index (0–2), while the run engine translates it into the current global candidate index and advances the draft round.
- The repository already has proven native UI construction patterns: `NativeOptionsPanels` clones a client-owned prefab, reuses its native controls, and binds PegUI release events; `NativeWelcomeUI` hosts a native `RewardScroll` widget; `NativeUiTree` walks native PegUI controls and respects the game's hit-testing/input ownership.
- Those patterns prove that native controls can be added without replacing the game's visual system. They do **not** identify a supported card-actor prefab or the Adventure Dungeon Crawl display's reward-card layout API. A nine-card surface must use the player's own client card actors/art at runtime, not a hand-built web or bitmap renderer.

### Validation gate

The custom nine-card overlay investigation is no longer a blocker for the reward draft: the design uses the existing three native reward slots and existing click callback in three successive rounds. The remaining gate is a Windows 11 smoke test against the user's local client to verify that the screen refreshes correctly after each pick, the same nine candidates persist across reload, and the third pick advances to the next reward or encounter. The cloud environment still lacks the user's private `references/game` and `references/bepinex` assemblies, so it cannot claim a native-client compile or runtime validation.

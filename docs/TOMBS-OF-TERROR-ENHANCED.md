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
- **T2 — arena-style reward draft:** generate nine candidates, project three at a time through the native A/B/C slots, persist the current draft round, and test each choice plus reload/resume.
- **T3 — deck services and events:** add removal, transformation, upgrade, shop/rest/event nodes and tests for costs, save integrity, and deterministic routing.
- **T4 — boss roster and AI:** implement bosses in small batches, with encounter scripts and tactical regression suites.
- **T5 — Windows packaging and playtest:** build using the repository's documented .NET SDK/toolchain, run public tests, then test against the user's own Hearthstone client copy on Windows 11.

## Initial engineering constraints

- The existing run engine stores one pending offer and resolves it through `Choose(index)`. The arena-style draft keeps that native contract: each choice is a local slot index (0–2), while the engine maps it to one of nine persisted candidates and advances `DraftRound`.
- The existing `RunAdmission` model is useful for preventing unsupported cards from being offered. New campaign content must pass admission before the mode is exposed in release builds.
- Existing `RunBossPilot` delegates to the shared planner. Difficulty should come from better encounter-aware decisions and robust rules, not hidden-information cheating or arbitrary stat inflation.
- Build and test instructions are in `AGENTS.md`, `docs/BUILDING.md`, and `docs/TESTING.md`. Do not build or distribute an installer containing Hearthstone client files; the user supplies their own legally obtained client.

## First milestone

A minimal, bootable Tombs of Terror campaign entry with one chapter, one boss encounter, persisted run state, and the arena-style three-round reward draft as a tested vertical slice before expanding the full boss roster.

## Implementation progress

The reward engine now supports an arena-style flow behind the run-definition flag `multiPickLoot`: it generates nine individual card candidates, then uses the existing native three-slot reward picker for three consecutive picks. The selected card is added immediately; the offer records `DraftRound` (0, 1, or 2) and retains all nine candidates so a save/reload resumes on the same group of three. The legacy three-option single-pick path remains the default.

The run tests now cover candidate uniqueness, each of the three picks, draft progress across cloned state, invalid indices/rounds, and projection of only the current three candidates into the native A/B/C reward slots. The XML profile mapping also copies and restores `DraftRound`, but that full profile round-trip and the tests have **not yet been executed** in this environment.

**Not yet implemented:** Windows client smoke testing of the three-round flow and the Tombs of Terror campaign definition/content. The approach intentionally reuses the native three-card reward surface rather than introducing a custom nine-card overlay.


## Native reward screen integration

The current design does not require a custom nine-card overlay:

- `RunSaveData.Project` projects exactly three candidates at a time into the existing `LootOptionA/B/C` save slots.
- `AdventureDungeonCrawlDisplay.OnRewardOptionSelected` remains the native click entry point. The existing save write is interpreted as a slot index 0–2; `RunEngine.Choose` maps it to the corresponding candidate in the current `DraftRound`.
- The chosen card is committed to the deck immediately. The next save projection exposes the next group of three, and `DraftRound` is stored with the offer so the pending draft can resume after a reload.
- No client art, card assets, or custom renderer are added. The game remains responsible for rendering its own native reward controls.

### Validation gate

The source-level bridge is in place, but the client must still be smoke-tested on Windows 11. Specifically verify that the native reward screen refreshes after the first and second picks, the same nine candidates survive a restart mid-draft, and the third pick returns to the normal run screen with the selected cards in the deck. The cloud environment lacks the user's private `references/game` and `references/bepinex` assemblies, so no client build or runtime validation is claimed.

# Fix AAT Incinerator's "then" condition throwing when a Shield prevented the damage

## What changed

`AATIncinerator`'s `thenCondition` read `event.lastKnownInformation.controller` for every event in `thenContext.events`. Last known information is only set in an event's pre-resolution step, so a damage event that a Shield cancels or replaces (`ReplacementEffectSystem`) leaves the window without it and `lastKnownInformation` is `undefined`. When AAT Incinerator's damage hit a unit with a Shield, the condition threw `Cannot read properties of undefined (reading 'controller')`.

The condition now only looks at events with `event.isResolved`, so only damage that was actually dealt counts. A shielded unit was not damaged, so it no longer stops the 2 damage to your base. The same idiom is used in `Shatterpoint` and `ChaoticDiversion`.

## Tests

`test/server/cards/06_SEC/units/AATIncinerator.spec.ts`:
- New: AAT Incinerator is played with a friendly Battlefield Marine with a Shield as the only chosen unit. The Shield is used up, the Marine has no damage and the player's base takes 2 damage.
- Before the change: the new spec fails with `TypeError: Cannot read properties of undefined (reading 'controller')` at `AATIncinerator.ts:28:108`; the file's other 5 specs pass (6 specs, 1 failure).
- After the change: 6 specs, 0 failures, also under `ENABLE_UNDO_ALL_TESTS=true`.
- `test/server` (full suite, `build/test/server/**/*.spec.js`): 10,428 specs, 0 failures, 60 pending.
- eslint clean on the two touched files.

Run on Node 26.12.1. The tests ran on a copy of the card data (2,560 cards, fetched 2026-11-30) because `npm run get-cards` was not possible offline; `test/json` is git-ignored and not part of this PR.

Found in self-play on a build of this engine: the throw was reported from the top stack frame at `AATIncinerator.ts:28`.

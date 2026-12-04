Title: Fix Sith Holocron's "+2/+0 for this attack" throwing when the attacker defeats itself

## What changed

- `CardAttackLastingEffectSystem.canAffectInternal` now returns false for a unit that is no longer in play or has no active attack, so `forThisAttackCardEffect` is simply not applied to it (the same `isInPlay()` guard `DefeatCardSystem` uses before it reads attack state). Before, `updateEvent` read `target.activeAttack` on a card in the discard pile and threw `Contract assertion failure` (`Contract.ts:24`).
- Found with Sith Holocron: its gained On Attack ("Deal 2 damage to a friendly unit. If you do, this unit gets +2/+0 for this attack") can choose the attacker itself. If that damage defeats it, the `ifYouDo` still tried to give the defeated unit the attack effect. Any other card whose attack-lasting effect targets a unit that left play mid-ability gets the same guard.

## Tests

`test/server/cards/05_LOF/upgrades/SithHolocron.spec.ts`, one new case: Karis (3 damage, Sith Holocron) attacks and deals the 2 damage to herself; she is defeated, nothing throws, the base takes no damage and the opponent becomes active.

- Before the change (main at 5ddb1ed92) the new spec fails: `Error: Contract assertion failure: Attempting to read property 'activeAttack' on 'karis#we-dont-like-strangers' but it is in zone 'discard' where the property does not apply` (at `CardAttackLastingEffectSystem.updateEvent`). The two existing specs in the file pass.
- After the change: the file passes, 3 specs, 0 failures; also under `ENABLE_UNDO_ALL_TESTS=true` (3 specs, 0 failures).
- eslint on the two touched files: 0 errors (one existing `no-explicit-any` warning on `updateEvent`, not from this change).
- Full suite (`npm run jasmine-parallel`, everything under `build/test`) on Node 26.12.1: 10,910 specs, 0 failures, 68 pending (existing `xit`s).
- The tests ran on a copy of the card data (2,560 cards, fetched 2026-11-30) because the sandbox had no network for `npm run get-cards`.

Found in our self-play games, five of which threw this from the top frame only (`Contract.ts:24`); all five had Sith Holocron.

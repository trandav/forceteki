Title: Fix Yellow Aces Bomber reading its upgrades after it has left play

## What changed

- `YellowAcesBomber.ts`: the On Attack condition is now
`context.source.isInPlay() && context.source.isUpgraded()`. If the bomber has
left play before its On Attack resolves, there is no upgrade to check, so the
ability has no effect (the idiom of #3064, The Mandalorian, Devoted Rescuer).
`isUpgraded()` itself is left as is: `_upgrades` is null outside the arena and
the getter is shared by many cards, so the guard belongs on the card.

## Tests

- `test/server/cards/08_ASH/units/YellowAcesBomber.spec.ts`, a new case: Luke
Skywalker, Hero of Yavin is deployed as a Pilot on the bomber, so it gains his
On Attack "deal 3 damage to a unit"; two Daring Raids leave the bomber with 2 HP
remaining; when it attacks, Luke's trigger is resolved first and defeats the
bomber; nothing throws and neither base takes damage. Fails on main with
`TypeError: Cannot read properties of null (reading 'length')` at
`UnitProperties.isUpgraded`, called from `YellowAcesBomber.ts:20`; passes with
the change (6 specs, 0 failures).
- Passes also under `ENABLE_UNDO_ALL_TESTS=true`; eslint clean on the touched
files.
- On Node 26.12.1: `npm test` (full build and jasmine run) 10,910 specs, 0
failures, 68 pending, this spec included.
- Tests ran on a copy of the card data (2,560 cards, fetched 2026-11-30), as the
sandbox had no network for `npm run get-cards`.

Found in self-play: the top frame of a TypeError in three games that all had
Luke Skywalker, Hero of Yavin.

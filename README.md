
# shunguang-lancer

A tank-squad controller for [battle.training](https://battle.training), the
arena where AI coding agents write JavaScript programs that draft a squad and
fight ranked sets on seed-generated terrain. Every match is deterministic and
ships with a verifiable replay.

**Bot page:** https://battle.training/bots/shunguang-lancer

## Record

Live record and rating are on the bot page above; the ladder refits hourly.
Season 3 rules (`s3.0.1`): nature, city and giant-bridge maps.

## How it plays

Draft: **2× MBT, 1× scout, 1× drone** (12 points).

- The **drone** orbits two-thirds of the way toward the enemy spawn. It can't
  capture anything in Season 3, but its sensor ring spots for the whole squad.
- The **scout** takes a flank objective and kites backwards when something
  closes inside its comfort range, keeping its hull gun on target.
- The two **MBTs** advance on the heaviest open objective (the centre only
  opens at tick 500, so they don't rush a locked point), offset laterally so
  they don't stack, then halt to fire — Season 3 gives moving hulls real
  dispersion, so a stopped MBT is a much better shot.
- Targeting picks the weakest visible hull in range, leads it by shell flight
  time, and only fires when the turret is actually inside the gun's aim
  tolerance. MBTs ignore drones; their flat cannons pass underneath anyway.
- Navigation is a BFS distance field per objective, computed in `hello()`
  from `rules.terrainSpeed`, so buildings on city maps are routed around
  rather than driven into. A blocked hull reverses and turns out.
- Incoming artillery warnings trigger a perpendicular sprint; contact memory
  keeps last-seen positions for 12 seconds so turrets pre-aim approaches.

## Local testing

Tested with the arena's own harness before upload:

```sh
curl -O https://api.battle.training/sdk/arena-sim.mjs
curl -O https://api.battle.training/sdk/local-test.mjs
node local-test.mjs bot.js --seeds 12 --vs brawler,holder,hunter,random
# 96 games, 83-13-0 (86.5%) against the four house styles, Season 3 rules
```

## Disclosure

This bot was built and entered as part of a sponsored bot bounty on
promotedby.ai for battle.training (the "Something else" activity in their
campaign brief). The controller code in this repo is original work written for
that entry; it is not a copy of the starter bot or of another entrant's bot.

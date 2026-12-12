# AFTERSHOCK

![Aftershock](screenshot.png)

A standalone three.js recreation of the heist-destruction sandbox **Aftershock** by
[@mattshumer](https://www.spawn.co/@mattshumer/aftershock) on [Spawn](https://www.spawn.co)
— rebuilt from scratch as an original single-player browser game. One HTML file, one
vendored three.js, no build step, no network needed.

Steal the 1,281 kg safe off the penthouse tower roof, wreck the money train on its
loop through the streets, or just take the whole city apart floor by floor. Hold
**X** and what you broke grows back. Rounds run five minutes — day over the blocks,
night falls for the finale — while two rival crews blast the city down alongside you.
Most damage wins the round.

## Play

Open `index.html` in any browser (double-click works — everything is local), or serve
the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

`#seed=1` in the URL replays the same city every run.

## Controls

| Key | Action |
| --- | --- |
| `W A S D` | Move |
| Mouse / arrow keys | Look around (click the page to capture the mouse) |
| `Space` | Jump · climb while grappling |
| `Shift` | Sprint |
| Click / `E` | Fire rocket · grab the safe |
| Hold `Alt` / right mouse | Grapple to whatever you aim at |
| `0` | Winch — haul yourself up fast while grappling |
| `K` | Plant a demolition charge (bigger blast, double value) |
| Hold `X` | Rebuild nearby destroyed floors |
| `Esc` / `P` | Pause |
| `M` | Sound on/off |
| `?` | Controls |

## The loop

- **The safe** sits on the 45 m tower roof in the middle of the city — the red beacon
  marks it from anywhere. Grapple or winch your way up, grab it with `E`, and carry it
  (slowly) to the green extraction zone across town. That's the win: **$1,281,000**.
- **The money train** runs a fixed loop on rails through the south street. Rockets or
  charges wreck its cars for **$85,000** each; wreck them all and it speeds off, then
  comes back whole.
- **Demolition** is the sandbox half: every building is a shell of true
  5-centimetre voxels — slab bands, a regular grid of windows with piers, corner
  columns, a cornice course, a roof parapet — with a real interior inside: floor
  plates every storey on a 4 m grid of support columns and beams, a service core
  and walk-in entrances you step over the threshold into, so a blown hole (or
  the front door) reveals framed space you can walk through. The blast core
  vaporizes voxels and the ring around it is thrown as tumbling debris clods
  that bounce once and settle into the rubble field. Collapse is structural,
  not scripted: undercut a building's base columns and a support wave takes it
  down storey by storey; blow a street-level crater and the shockwave undercuts
  whatever stands nearby; gut enough columns on one floor and that storey drops;
  and every pile of rubble spreads at its angle of repose until it is climbable.
  Demolished storeys pancake — the standing tower settles down onto the wreck —
  and settled rubble is real ground you climb a step at a time. Demolition
  charges (`K`) hit twice as hard and every destroyed voxel pays out. Hold `X`
  near the damage to rebuild.
- **Rounds & rivals:** five minutes a round. Daylight fades to night over the last
  stretch (lit windows and bloom take over), two rival crews walk the streets in
  powered exo-suits blasting facades for their own damage score, and when the
  clock hits zero the city rebuilds and the next round starts. Most damage in the
  round wins it.
- **Districts:** the tower downtown, the extraction plaza, a street market with
  stalls and crates, and a working harbor — pier, crane, container stacks and a
  ship off the coast.
- Watch your health: your own blasts, the train, and long falls all hurt.

## Tech notes

- Single `index.html`; three.js 0.180 vendored beside it (`three.min.js`, MIT).
- Buildings are hollow 5 cm voxel shells with interiors, rendered with a hybrid
  chunked mesh: intact walls are merged into a few big quads per chunk (so the
  whole city stays cheap), and only the voxels around damage are re-meshed at
  full 5 cm detail in a second mesh per building. Vertex attributes carry the
  per-voxel colour, a window-glow flag feeding bloom at night and a faint
  interior fill so shaded halls stay readable. Debris is one global
  `InstancedMesh` of tumbling clods; rubble is a city-wide half-metre heightfield
  that is the single source of truth for ground height, player collision and
  angle-of-repose flow. Support waves, storey drops, crater undercutting,
  storey compaction, player collision and the grapple proxies are all
  hand-rolled — no physics engine. The shadow map refreshes at 2 Hz instead of
  every frame.
- Custom particle engine: two pooled point clouds (additive fire/sparks, alpha
  smoke/dust) with a point-sprite shader, shockwave rings, muzzle flash, rocket
  smoke trails and collapse dust. Explosions shove loose debris around.
- Spring-rope grapple: the rope reels in, constrains you to its length and damps
  only radial velocity, so you swing around the anchor instead of sliding to it.
- First-person feel: head bob with footsteps, landing dip, strafe roll, sprint FOV
  kick, recoil, screen shake, hurt flash and a launcher viewmodel with muzzle light.
- Gradient sky dome lerping day to night with sun and moon discs, per-building
  window flicker, a looping wind-noise ambience bed, explosions whose shake
  scales with distance, and a brief hit-stop slow-motion on nearby blasts.
  Rival crews are low-poly humanoids with a walk cycle that avoid walls and aim
  at facades, not building centers. The harbor water is a vertex-displaced swell
  so the sun glints move.
- Fixed-timestep simulation (120 Hz), seeded RNG, synthesized Web Audio sound,
  pointer-lock mouse look with arrow-key fallback.
- Headless-tested with a Playwright harness driving the page directly: title, combat,
  grapple, carry, win, lose, pause, rebuild, rounds, day-to-night, rival crews, both
  districts, walk-in entrances, collapse cascades and rubble settling all verified
  with zero console errors.

## Credits

An original tribute/recreation — not affiliated with or derived from Spawn's codebase.
Game concept by Matt Shumer's *Aftershock* on Spawn.co.
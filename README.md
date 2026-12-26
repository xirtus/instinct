![Four people caught mid-move: running, leaping, a head-high kick and a two-handed sword cut](docs/media/instinct.jpg)

# Instinct

Procedural animation for games: every move is made for the moment, by a body that knows what its joints can do.

> The code lives in [Foreplay](https://github.com/xirtus/Foreplay) today, as the crate [`foreplay-motion`](https://github.com/xirtus/Foreplay/tree/master/crates/foreplay-motion), and will move here. Its trainer is [`foreplay-rehearsal`](https://github.com/xirtus/Foreplay/tree/master/crates/foreplay-rehearsal).

Nothing on this page plays back a recorded clip. Every picture is one of our own people, moved by our own code.

## What it does

### Body Language

How a body moves and shows its state. Walking, running, turning and stopping are built from footsteps, so the feet stand still when they stand. A `Style` sets the gait: speed, stride, sway, bounce, arm swing, lean, how far the head hangs.

![A run, seen from the side](docs/media/run.gif)

Jumps push off the foot that stood last, carry the other knee, and reach for the ground just before it comes.

![A running jump and the landing](docs/media/jump.gif)

### A sense of strain

Each joint knows where it is comfortable, where it starts to hurt and where it stops. When a hand or a foot is pulled too far, the rest of the body helps. Left, the leg works on its own. Right, the hips and the back lean with it.

![A leg raised to the side, without and with the help of the body](docs/media/body-rule.gif)

The rules are data, so they fit any skeleton.

### Fighting

A blow is written for its target: how far, how high, which foot is in front. Punches, kicks, knees, sword and great sword cuts at any angle, thrusts, blocks, slips, dodges and being hit. All 8 `Arms` styles are now implemented (`#438`, `#461`): `Fists`, `Blade`, `Great`, `Dual` (paired 0.75 m blades), `Staff` (spaced two-hand shaft grip), `Spear` (wide two-hand grip and long lunging thrusts), `Dagger`, and `Hatchet`. Weapon blows chain directly from the end of the previous cut (`Move::after`) without returning to guard, with `Blow::Spin` and `Blow::Leap`. `Blow::Hurt` now scales recoil, spinal whip, arm flail and stagger catch-steps across low/mid/high impact bands and `power` (`0..=1`). When aiming a rifle upward, the front hand slides up to 2 cm further back to stay on the fore-end (`#441`).

![Kicks](docs/media/kicks.gif)

![Two-handed sword cuts](docs/media/great-sword.gif)

### Two people together

`duo.rs` and `foreplay_people::together` (`#432`) handle waving, shaking hands, hugging, holding hands, talking and arguing without clips. Palms target the other person's skin rather than fixed joint angles, so differing builds still meet. Either person can leave early (`Duo::leave`), and `join_hands` joins the hands of two walkers.

### Mired and buried poses

`mired.rs` (`#445`) adds procedural poses for resting, thrashing, wriggling and hauling out of quicksand across upright, back-floating and belly-lying angles, alongside updates to `buried.rs`.

### Animals

Rehearsal reads four-legged motion clips with `--animals` (`#416`) and learns how much of a leg's swing the bone inside the body takes from horse walk, trot, canter and gallop. `foreplay-fauna`'s `Walker` moves every animal by that rule, keeps standing knees locked and no longer snaps legs straight.

### Swimming

Crawl with breathing, breaststroke, swimming under water and treading water. The stroke follows the speed.

![The crawl](docs/media/crawl.gif)

### Physiology link

`foreplay-physiology` (`#417`, `#426`, `#429`, GPL-3.0-only, separate from games) supplies `Physiology::motion()` signals (`pulse`, `breath`, `tremor`, `tremor_hz`, `pump`, `pant`) and drives `Jiggle` tension through `MuscleRig` (`foreplay-people`) as muscles flex and tire.

### Muscle Memory

What the body has learned from many moves. Tell it where the hands, feet and head are, and a small network fills in the spine, the shoulders, the elbows and the knees the way real bodies do it. Rehearsal trains it from a folder of animations, with one command.

Tested on 44 moves it had never seen, average distance from the real move:

| | Without | With Muscle Memory |
|---|---|---|
| Elbows | 14.2 cm | 4.8 cm |
| Knees | 5.6 cm | 2.3 cm |
| Shoulders | 18.5 cm | 3.9 cm |

The trained file is not published, because the moves it learned from are not ours to give away. Everything else on this page works without it.

### Shareable `.fipack` packs, `instinct-studio`, and universal rig isolation

`foreplay-rehearsal` now includes a one-stop batch trainer and packager (`#457`, `#459`):

- **`.fipack` (`FPACK01` / `FPACK02`):** zero-dependency shareable packs holding metadata, FNV-1a64 checksum and trained weights only (no raw clips or third-party keyframes). Built via `rehearse pack` and checked via `rehearse inspect`, or through the desktop GUI (`instinct-studio`, `--features app`).
- **Universal & extra-rig support (`FPINST02`):** automatically discovers and trains animated non-core bones on humanoids (never discarding extra anatomy, finger, jaw or twist bones) and arbitrary non-humanoid skeletons (quadrupeds, 8-legged arachnids, winged/custom creatures) via `--rig auto|humanoid|universal`.
- **Strict OSC/MIDI-style bus isolation:** every `RigInstinct` bus carries a typed `RigClass`, canonical OSC namespace (`/rig/biped/core`, `/rig/biped/anatomy`, `/rig/biped/aux`, `/rig/quadruped`, `/rig/arachnid`, `/rig/avian`, `/rig/custom/<slug>`), per-channel addresses and deterministic `schema_hash`. Mixed batches never pool frames or weights across classes, and runtime `predict_checked`/`apply_checked` via `InstinctBus` reject mismatches with `Err(RigError::ClassMismatch)` and zero bone mutation.

## Try it

```sh
git clone https://github.com/xirtus/Foreplay && cd Foreplay

# the pictures on this page, drawn without a graphics card
cargo run --release -p foreplay-showcase --example instinct_shots -- out group
cargo run --release -p foreplay-showcase --example instinct_shots -- out/jump jump
cargo run --release -p foreplay-showcase --example swim_stills -- out/swim 2.6
cargo run --release -p foreplay-showcase --example comfort_pull -- out/strain kick

# train on your own folder of GLB, glTF or BVH animations
cargo run --release -p foreplay-rehearsal -- path/to/animations ../rehearsal --minutes 2

# inspect chained sword cuts and two-person poses
cargo run --release -p foreplay-showcase --example instinct_shots -- out/cuts cuts 2000 near
cargo run --release -p foreplay-showcase --example together_stills -- out/hug hug Dorian Alma 1.4

# build a shareable multi-bus .fipack or inspect one
cargo run --release -p foreplay-rehearsal -- pack --name "My Pack" --license open --out ../packs path/to/animations
cargo run --release -p foreplay-rehearsal -- inspect ../packs/my-pack.fipack

# learn four-legged leg swing from horse gaits, or compare weapon swings across all 7 kinds beside ours
cargo run --release -p foreplay-rehearsal -- path/to/horse_clips --animals
cargo run --release -p foreplay-rehearsal -- path/to/sword_clips --swings
```

In code:

```rust
use foreplay_motion::combat::{self, Arms, Blow, Move, Target};

// A round kick to the head of somebody a metre ahead.
let (skeleton, legs) = combat::body();
let kick = Move::new(Blow::RoundKick, Arms::Fists, Target::at(1.0, 1.5), true, None);
let mut frame = combat::Frame::default();
kick.at(kick.hit, 0.0, &skeleton, &legs, &mut frame); // the moment it lands
```

`frame` then holds every joint, which feet stand and where the blade is.

## What is not done yet

- **Body Language:** tiredness, fear and mood in every move. Breathing is in the resting stand only.
- **Muscle Memory:** it knows joints and bones, not yet how muscles flex with the work, and not when things happen.
- **Moves:** combos, hard falls, jump kicks, climbing, skiing, bow and arrow, loading weapons, dancing.
- **Two people together:** chests and clothes do not give way yet, and faces do not change during the pose.
- **Rehearsal:** does not read fingers, and the network knows poses rather than timing.
- Swimming has not been checked in the game on a graphics card yet.

## The whole stack

Each of these does one thing well. They were made to work together, and they meet in Foreplay.

| | What it makes | |
| --- | --- | --- |
| **[Foreplay](https://github.com/xirtus/Foreplay)** | The game engine where all of these meet | **Start here** for a whole game |
| **[Genny](https://github.com/xirtus/genny)** | People, from bones to skin | The people in your world |
| **[Fauna](https://github.com/xirtus/fauna)** | Animals, from bones to fur and feathers | The animals around them |
| **[Uvea](https://github.com/xirtus/uvea)** | Eyes for people and animals, grown and lit by real optics | Looks back at you |
| **[Flora](https://github.com/xirtus/flora)** | Trees, plants and forests | Where both can hide |
| **[Instinct](https://github.com/xirtus/instinct)** | How bodies move: walking, swimming, flying, faces | You are here |
| **[Eris](https://github.com/xirtus/eris)** | What people and animals want, and what they decide to do | Makes a lion hunt |
| **[MapSynth](https://github.com/xirtus/mapsynth)** | Materials grown from math, no photo textures | Bark, soil, rock |
| **[Tessera](https://github.com/xirtus/Tessera)** | A million small things, each at the detail you can see | Moss, leaves, stones |
| **[Iguazu](https://github.com/xirtus/iguazu)** | Particles that touch the world and stay where they land | Dust, spray, sparks |
| **[Neptune](https://github.com/xirtus/neptune)** | Water: oceans, rivers and waterfalls | Something to swim in |
| **[RockForge](https://github.com/xirtus/rockforge)** | Rocks that split, weather and crack | Something to climb |
| **[Miss Daisy](https://github.com/xirtus/missdaisy)** | Cars, suspension and driving | Something to drive |

If you want bodies that move by themselves, you are in the right place. If you want the people, the animals and the world they move in as well, start with [Foreplay](https://github.com/xirtus/Foreplay).

## Licence and names

Code: [MPL-2.0](LICENSE). No animation, model or texture from anybody else is in this repository, and no recorded move is in the pictures.

Instinct is the system, Body Language and Muscle Memory are its two halves, and Rehearsal is the tool that trains it.

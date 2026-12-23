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

A blow is written for its target: how far, how high, which foot is in front. Punches, kicks, knees, sword and great sword cuts at any angle, thrusts, blocks, slips, dodges and being hit.

![Kicks](docs/media/kicks.gif)

![Two-handed sword cuts](docs/media/great-sword.gif)

### Swimming

Crawl with breathing, breaststroke, swimming under water and treading water. The stroke follows the speed.

![The crawl](docs/media/crawl.gif)

### Muscle Memory

What the body has learned from many moves. Tell it where the hands, feet and head are, and a small network fills in the spine, the shoulders, the elbows and the knees the way real bodies do it. Rehearsal trains it from a folder of animations, with one command.

Tested on 44 moves it had never seen, average distance from the real move:

| | Without | With Muscle Memory |
|---|---|---|
| Elbows | 14.2 cm | 4.8 cm |
| Knees | 5.6 cm | 2.3 cm |
| Shoulders | 18.5 cm | 3.9 cm |

The trained file is not published, because the moves it learned from are not ours to give away. Everything else on this page works without it.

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
- **Moves:** combos, hard falls, jump kicks, climbing, skiing, bow and arrow, loading weapons, dancing, moves for two.
- **Bodies:** people only so far. The strain rules take any skeleton, but no animal has been set up.
- **Rehearsal:** does not read FBX, and does not learn fingers.
- Swimming has not been checked in the game on a graphics card yet.

## Licence and names

Code: [MPL-2.0](LICENSE). No animation, model or texture from anybody else is in this repository, and no recorded move is in the pictures.

Instinct is the system, Body Language and Muscle Memory are its two halves, and Rehearsal is the tool that trains it.

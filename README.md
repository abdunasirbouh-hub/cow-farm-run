# Cow Farm Run

A 3D endless runner in a single HTML file. A cow eats the farmer's grass, the farmer spots her, and she runs for it down a farm track. Jump, duck and dodge obstacles, collect corn, and survive as the seasons change and the challenges get harder.

## How to play

1. Press **Start** in the middle of the screen.
2. Watch the intro: the cow eats the grass, the farmer comes out of his house, sees her and chases her. Press **Skip** (or `Esc`) to jump straight into the run.
3. Run as far as you can without being caught. Hitting an obstacle lets the farmer catch the cow and ends the run.
4. Press **Run again** to restart. The intro only plays the first time.

## Controls

| Action | Keyboard | Touch button |
| --- | --- | --- |
| Move left | `Left arrow` or `A` | Left |
| Move right | `Right arrow` or `D` | Right |
| Jump | `Up arrow`, `W`, `Space` or `Enter` | Jump |
| Flatten (duck) | `Down arrow` or `S` | Flatten |

## Obstacles

| Obstacle | What to do |
| --- | --- |
| Hay bale | Jump over it |
| Rail | Flatten and slide under it |
| Tall haystack | Move to another lane |
| Rolling barrel | Jump it or time your lane change (appears from stage 4) |

## Corn

Corn is the reward. Each ear adds 1 to the corn counter at the top right and 50 to your score. Your corn is also added to a saved **Barn stash**, shown on the start and game-over screens.

## Stages and environments

You move up a stage after passing every 6 obstacles. The environment changes every 3 stages, with a smooth transition:

| Stages | Environment | Weather |
| --- | --- | --- |
| 1-3 | Sunny Meadow | Clear |
| 4-6 | Harvest Autumn | Falling leaves |
| 7-9 | Frosty Winter | Snow |
| 10-12 | Stormy Night | Rain and lightning |

After stage 12 the cycle repeats from Sunny Meadow, at higher difficulty.

## Difficulty ramp

| Stage | New challenge |
| --- | --- |
| 1 | Hay bales, rails and haystacks |
| 3 | More obstacles share a row |
| 4 | Barrels roll across the lanes |
| 5 | Obstacle combos in different lanes |
| 7 | Blocked gates: two haystacks and one hay bale, so you must find the gap and jump |
| 10+ | Top speed |

Speed rises with every stage up to a cap, and the gap between obstacles shrinks. A banner announces each new stage and challenge.

## Saved data

Two values are stored in your browser's `localStorage`:

- `cowBest`: your best score
- `cowCorn`: your Barn stash (total corn)

If storage is blocked, the game still works and simply doesn't remember them.

## Tech notes

- One self-contained HTML file: markup, styles and game code together.
- Rendering uses [three.js](https://threejs.org) r128, loaded from cdnjs. The "Fredoka" font loads from Google Fonts and falls back to Trebuchet MS.
- All models (cow, farmer, house, trees, windmill) are built from basic three.js shapes. There are no image or model files.
- The game needs WebGL and an internet connection on first load to fetch three.js.

## Code map

The script is organised in these sections:

- **Biomes:** the four environment definitions and the colour blending between them
- **Farm:** ground, fences, trees, barns, windmill, clouds, sun and moon
- **Weather:** snow, leaves and rain particles
- **Intro scene:** the farmer's house, lawn, sign and grass tufts
- **Cow and farmer:** model construction
- **Game state, objects and spawning:** obstacle and corn creation, and the stage-based spawn rules
- **Update functions:** play, intro and game-over logic
- **Animation:** cow gait, farmer poses, camera and particles
- **Controls and loop:** input handling and the main render loop

## Tuning

- Stage length: change `Math.floor(passed/6)` in `updatePlay`.
- Speed curve: change `Math.min(30,11+(stage-1)*1.9)` in `updatePlay`.
- Biome look: edit the `B` array (sky, ground, trees, lighting, fog and weather per biome).
- New challenges per stage: edit `spawn()` and the `NEWS` banner messages.

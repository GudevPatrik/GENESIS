![Attractor AI · GENESIS · The counterfactual atlas](plates/genesis.png)

<p align="center">
  <a href="plates/atlas.mp4"><b>Watch the 18-second film</b></a> &nbsp; / &nbsp;
  <a href="plates/survivors.stl"><b>Rotate the 3D model</b></a> &nbsp; / &nbsp;
  <a href="docs/ADA.md"><b>GPT ADA protocol</b></a> &nbsp; / &nbsp;
  <a href="docs/METHODS.md">Methods</a> &nbsp; / &nbsp;
  <a href="docs/THESIS.md">Research thesis</a>
</p>

# GENESIS × GPT ADA

**Can GPT ADA predict who inherits a world after a single speck of food disappears?**

GENESIS gives the new GPT ADA model 120 ticks to study two nearly identical ecosystems. Its task is to predict whether a different family will lead at tick 5,000. The remaining 4,880 ticks stay hidden until the forecast is in.

[How GPT ADA makes a forecast](docs/ADA.md) · [Explore the paired worlds](evidence/pairs.json)

### The first turn

Two pools begin with the same 64 founders. One holds 320 food particles. In the other, we remove a single particle before the first cell moves.

For 74 ticks, every cell follows the same path. On tick 75, cell 10 turns differently.

**At tick 5,000, the two pools have no surviving family in common.**

[![Two projections of the same starting population. Each thread traces a cell through space and time.](plates/orbit.gif)](plates/atlas.mp4)

*Seed 734, particle 06. Time runs left to right. Each thread traces a sampled cell. The camera rotates around the time axis.* &nbsp; [Full film ↗](https://raw.githubusercontent.com/GudevPatrik/GENESIS/main/plates/atlas.mp4)

## 01 &nbsp; / &nbsp; How often does the winner change?

GENESIS is a computational experiment in artificial life. It runs a world, changes one starting condition, and measures the difference between the two histories. Anyone with Node.js can reproduce the archive.

We repeated the deletion across **32 starting worlds** and **32 particle positions per world**. A family wins when it has more living descendants than any other family at tick 5,000.

[![Every row represents one seed and every column one deletion. Orange marks a change of leader.](plates/matrix.png)](evidence/pairs.json)

| Observation | Result | Interpretation |
|:---|---:|:---|
| Different leading family | **553 / 1,004** | 55.1% of comparisons with a unique winner in both pools |
| Same leading family | 451 / 1,004 | The winner can survive large changes elsewhere in the pool. |
| Tied endpoint | 20 / 1,024 | Excluded from the leadership calculation |
| No shared surviving family | **12 / 1,024** | The opening sequence shows an unusually strong effect. |
| Identical final family counts | 11 / 1,024 | The endpoint can agree even if the paths differ. |

Each row shares one control. Resampling whole rows gives a **44.0%–66.5%** bootstrap interval for the leadership change rate. This measures a particular simulator under one set of rules. The interval spans 50%.

[Read the summary](evidence/summary.json) &nbsp; · &nbsp; [Inspect all 64-family count vectors](evidence/pairs.json) &nbsp; · &nbsp; [Check the bootstrap](atlas/statistics.mjs)

## 02 &nbsp; / &nbsp; Inside the fork

![Exploded view of founder positions, intact particle layer and edited particle layer](plates/anatomy.svg)

A careless simulation can manufacture a butterfly effect. If every cell draws from one random stream, the disappearance of a cell can change the next random number for every other cell.

GENESIS ties steering noise to the **cell's lineage and the current tick**. A separate address determines new food. A child inherits a key derived from its parent's identity and its birth order within that family. Unrelated births leave those addresses intact.

The cells still compete. They spend energy on movement and sensing, eat food or smaller prey, divide, mutate and die. The engine defines these rules. Which family ultimately occupies the pool depends on the run.

[Inspect the paired engine](atlas/engine.mjs) &nbsp; · &nbsp; [Read the ecological rules](public/world.mjs) &nbsp; · &nbsp; [Trace the first difference](test/atlas.test.mjs)

## 03 &nbsp; / &nbsp; Specimen 734–06

[![A paired replay at tick 5,000 showing 38 cells in the control and 58 in the edited pool](plates/terminal.png)](plates/atlas.mp4)

| Tick | Control | Particle 06 removed |
|---:|:---|:---|
| 0 | 64 founders | Same 64 founders |
| 75 | Cell 10 follows its original path | First observed position difference |
| 1,000 | 45 cells · 10 families · F62 leads | 40 cells · 6 families · F59 leads |
| 3,000 | 55 cells · 3 families · F38 leads | 80 cells · 1 family · F46 leads |
| 5,000 | **38 cells · all F38** | **58 cells · all F46** |

The film follows the first pair in seed and particle order with disjoint survivors and a unique winner change. The image above shows the final 330 ticks of movement. The [3D object](plates/survivors.stl) preserves the sampled paths of all 96 endpoint survivors. Drag to rotate it in GitHub's STL viewer.

### Replay it in your terminal

~~~bash
git clone https://github.com/GudevPatrik/GENESIS.git
cd GENESIS
node atlas/inspect.mjs 734 6
~~~

Use **← →** for ten ticks, **↑ ↓** for 500, **Home / End** for the endpoints and **Q** to leave. The inspector ranks the ten largest families across both pools. Redirecting output prints the final state.

## 04 &nbsp; / &nbsp; How GPT ADA runs the forecasting experiment

At tick 120, cell 10 has already taken a different path. How much should that turn change the odds?

Under the [experiment protocol](docs/ADA.md), GPT ADA studies 256 labeled examples, then examines early measurements from 128 new pairs. For each pair, GPT ADA assigns a probability that the leading family will change. It also proposes a testable explanation for the pattern it sees.

GENESIS replays each pair to tick 5,000 and scores the forecasts against the actual outcomes.

| Stage | What the program does | Source |
|---|---|---|
| Observe | Match cells by ancestry and measure early divergence | [Feature extractor](atlas/forecast.mjs) |
| Predict | GPT ADA returns 128 probabilities and a testable explanation | [Model protocol](docs/ADA.md) |
| Compare | Fit a five-feature logistic model using only calibration cases | [Learner](atlas/learner.mjs) |
| Audit | Validate every prediction and score it against the replayed endpoint | [Scoring code](atlas/forecast.mjs) |

The simplest forecast was the hardest to beat. On 125 resolved cases, always assigning 50% scored **0.25000**. Logistic regression scored **0.25662**. Predicting the calibration frequency scored **0.25679**. Lower Brier scores are better.

The [published scores](evidence/baselines.json) cover the three local baselines. The archive contains no GPT ADA forecast or score yet.

~~~bash
# Generate the full input packet without sending data anywhere.
node atlas/forecast.mjs brief > packet.local.json

# Run the three local comparators.
node atlas/forecast.mjs baseline
~~~

[Run GPT ADA with your access](docs/ADA.md) &nbsp; · &nbsp; [Submit a forecast offline](docs/ADA.md#offline-interface)

## 05 &nbsp; / &nbsp; Rebuild the atlas

The simulation, terminal inspector, tests and forecast scorer use Node.js built-ins. The rendering tools have their own dependencies. The reference environment uses Node.js 24.24.0.

~~~bash
node --test
node atlas/sweep.mjs 32 /tmp/genesis-check
diff evidence/pairs.json /tmp/genesis-check/pairs.json
~~~

<details>
<summary><b>Use the engine from JavaScript</b></summary>

~~~js
import { simulate, compare, endpoint } from './atlas/engine.mjs'

const intact = simulate(734)
const edited = simulate(734, 6)

console.log(endpoint(intact))         // { n: 38, leaders: [38], families: 1 }
console.log(endpoint(edited))         // { n: 58, leaders: [46], families: 1 }
console.log(compare(intact, edited))   // { flip: true, tv: 1 }
~~~

</details>

<details>
<summary><b>Explore the geometry and rebuild the film</b></summary>

![Full-resolution projection of cell positions over time](plates/space-time.png)

Every recorded point carries three coordinates — time, horizontal position and vertical position. The [recorder](atlas/record.mjs) samples both runs every ten ticks. The [renderer](atlas/studio.mjs) projects the resulting paths onto a moving camera. The [mesh exporter](atlas/mesh.mjs) builds 27,720 triangles from the surviving tracks.

~~~bash
npm ci --prefix atlas
node atlas/architecture.mjs
node atlas/mesh.mjs
bash atlas/film.sh
~~~

See [rendering requirements](docs/METHODS.md#rebuild-the-plates) for fonts, sampling details and FFmpeg options.

</details>

---

**Attractor AI** &nbsp; / &nbsp; [Research direction](docs/THESIS.md) &nbsp; · &nbsp; [Technical notes](docs/METHODS.md) &nbsp; · &nbsp; [@theattractorai](https://x.com/theattractorai)

<sub>Cover artwork is a generated interpretation of divergence. The matrix, replay, trajectories and model derive from the archived experiment.</sub>

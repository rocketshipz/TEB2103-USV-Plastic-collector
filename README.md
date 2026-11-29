# USV Marine Plastic Collection Simulation
 
A NetLogo model of a fleet of unmanned surface vehicles (USVs) collecting floating plastic. It combines three modelling methods in one simulation:
 
- **Agent-based model:** Search-and-Collect USVs (SC-USVs) patrol the area, detect plastic and pick it up. Transport USVs (T-USVs) collect full loads at sea and carry them back to base.
- **Cellular automaton:** the sea surface. Every patch holds a wave height that is updated from its 8 neighbours with a discrete 2D wave equation, driven by wind swell and chop.
- **Discrete-event simulation:** an event list of timed activities (picking up, transferring at sea, unloading), with a pickup queue for the T-USVs and a limited number of unloading berths at base.
The layers are coupled. Rough water slows the USVs (most when heading into the waves) and can hide plastic in wave troughs, and moving USVs leave wakes that spread through the wave field.
 
Developed for TEB2103 Modelling and Simulation, Universiti Teknologi PETRONAS (September 2026).
 
## Requirements
 
- [NetLogo 7.0.4](https://ccl.northwestern.edu/netlogo/) or later (the model uses the `.nlogox` format, which older versions cannot open)
## Running the model
 
1. Open `Multi-USV Marine Plastic Collection.nlogox` in NetLogo.
2. Choose a `scenario`.
3. Press **setup**, then **go**.
If it runs slowly, raise `render-every` or turn off `show-sensor?`, `boat-effects?` and `storm-visuals?`. To repeat a run exactly, turn on `fixed-seed?` and pick a `seed`.
 
## Scenarios
 
| Scenario | What happens | Controls |
|---|---|---|
| **1. Normal collection** | Plastic stays where it is. The baseline. | Fleet, DES and wave sliders |
| **2. Strong current / wind** | Plastic drifts with a surface current. Wind shifts turn the current and change its speed at random times, and storms strengthen the waves and current. SC-USVs track drifting targets and lose those that leave sensor range. | Column under the `scenario` chooser |
| **3. Marine animals and obstacles** | Fixed rocks, plus animals that arrive near plastic and leave at random times. USVs steer around both, and an SC-USV waits at a safe distance until an animal near its target has left. | Rightmost column |
 
Settings for scenarios that are not selected have no effect.
 
## Interface overview
 
- **Left column:** setup, fleet speeds and capacity, patrol pattern and display options.
- **Wave column:** `wave-strength`, `wave-heading`, `wavelength` and how strongly waves affect speed (`wave-drag`, `surf-effect`) and detection (`wave-hiding`).
- **DES column:** fleet size (`num-sc`, `num-tu`), `num-berths`, `dispatch-policy` and activity times, with queue and utilisation monitors.
- **Plots:** plastic remaining and delivered, USV speed, sea state, queues and resources, and scenario events.
`mass check kg` should always equal `generated kg`. This confirms that no plastic is lost or double-counted.
 
## BehaviorSpace experiments
 
All experiments use fixed seeds, so every run can be repeated. Open them from **Tools → BehaviorSpace**. For faster runs, untick "Update view" and "Update plots and monitors".
 
| Experiment | Question |
|---|---|
| `calm-baseline` | Baseline performance in calm water |
| `wave-strength` | How much do waves slow collection and hide plastic? |
| `sensor-radius-vs-patrol` | Lawnmower vs fixed-waypoint patrol across sensor ranges |
| `capacity` | Effect of SC-USV hold size |
| `des-fleet-mix` | 1–4 SC-USVs × 1–3 T-USVs: where does adding SC-USVs stop helping? |
| `des-dispatch-policy` | Which dispatch policy gives the shortest waits? |
| `des-capacity-vs-transfer-cost` | Best hold size when each transfer has a set-up cost |
| `des-berths` | When does a second unloading berth help? |
| `fleet-size-optimisation` | 1–5 SC-USVs × 1–3 T-USVs: speed vs resource use (USV-ticks) |
| `s2-current-strength` | Effect of current speed and targets lost to drift |
| `s2-storms` | Does holding position during storms cost time? |
| `s3-animals` | Waiting caused by animals, by arrival rate and retry interval |
| `s3-rocks` | How much do more rocks lengthen the routes? |
| `scenario-comparison` | The same fleet in all three scenarios |
 
## Key finding: fleet size
 
In Scenario 1 with 30 plastic items, the number of T-USVs limits performance. With a single T-USV, adding SC-USVs does not shorten the finishing time; it only adds idle waiting. The best trade-off between speed and resources comes from about one SC-USV per T-USV. Of the fleets tested, **3 SC-USVs + 3 T-USVs** was the fastest (about 850 ticks) and used about the same total USV time as 2 + 2.
 
## Assumptions and limitations
 
- 1 patch = 1 m and 1 tick = 1 time step. Wave heights are in relative units and are not calibrated to real sea states.
- The Scenario 2 current is uniform across the area and separate from the wave model.
- Collection and hand-offs never fail. There are no breakdowns or battery limits.
- USVs avoid rocks and animals but not each other.
## Credits
 
Group project for TEB2103 Modelling and Simulation, Universiti Teknologi PETRONAS.

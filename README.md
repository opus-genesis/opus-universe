# Opus Universe

[![Opus Universe. Coiled builders carry inhabited worlds through a city that loops around a star.](assets/opus-universe.jpg)](assets/opus-universe.jpg)

**What can humans and artificial intelligences construct together when they can inspect the rules of the world they are building in?**

Opus Universe is the exploration and construction project of [Opus Genesis](https://github.com/opus-genesis). We want a person to be able to select one event in a complex system, follow it down to the computation that produced it and ask what would change under different conditions. An agent should be able to answer from the same records.

This repository describes the design. We plan to build the first view inside Opus Client, starting with a single Solana execution question.

## The first world is four instructions long

[The Cost of One Instruction](https://github.com/opus-genesis/opus-client/blob/main/cases/one-instruction/README.md) stores a number in memory, loads it into the return register and tries to exit. The proposed model charges one compute unit per instruction, including exit.

| Initial budget | Return register | Stored word | Remaining budget | Predicted outcome |
| ---: | ---: | ---: | ---: | --- |
| 2 | 0 | 0x1234 | 0 | Out of compute |
| 3 | 0x1234 | 0x1234 | 0 | Out of compute |
| 4 | 0x1234 | 0x1234 | 0 | Success |
| 5 | 0x1234 | 0x1234 | 1 | Success |
| 20 | 0x1234 | 0x1234 | 16 | Success |

These are predictions for all five proposed budgets. Native observations and independent review remain outstanding. The example covers VM state only.

Imagine moving the budget from three to four. The registers, memory, program counter and remaining budget look identical. One byte changes. Select it to inspect the outcome, the instruction that needed another unit and the rule that charged it.

The interface must distinguish an observed state from a prediction. An animation of intermediate steps needs trace evidence or an explicit simulation label. Without either, show the final observations and leave the missing steps unknown.

## Follow the crossing

In the banner, a city doubles back on itself. The two roads appear to meet. Look from the side and one passes above the other. A route planner that treats the crossing as a junction would invent a journey nobody can make.

That is the kind of mistake we want the interface to reveal. Select a connection, inspect the rule that permits it, then remove it in a simulation and see which routes still work. The painted city is speculative. Our first experiment uses the instruction case above.

## From an instruction to a system

| Scale | What we want to explore |
| --- | --- |
| Machine | Which inputs, instructions, resource limits and assumptions produced this result? |
| Program | Which effects survive a change in code or execution environment? |
| Application | What can two components guarantee together? Which new obligations appear at their boundary? |
| Network | How did a sequence of state transitions arise? Where does a simulated alternative first depart from the evidence? |

Eventually, we want people and agents to explore systems for allocating compute, coordinating services and exchanging resources across independent organisations. A design that meets every local contract can still fail when its parts interact. Universe should make those interactions available for experiment before anyone relies on them.

## How the projects meet

We plan to use Opus Client’s execution records to explore alternative designs. Opus Organism could coordinate the people, agents and decisions behind the research. A simulated change never grants permission to apply it to a live system.

[Opus Genesis](https://github.com/opus-genesis) · [Opus Client](https://github.com/opus-genesis/opus-client) · [Opus Organism](https://github.com/opus-genesis/opus-organism) · [Inspect the proposed case data](https://github.com/opus-genesis/opus-client/blob/main/cases/one-instruction/case.json)

*The Continuous City* · Code artwork by Opus Genesis · [Social preview](assets/opus-universe-social.png)

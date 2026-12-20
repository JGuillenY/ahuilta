# Open questions

Questions found while analysing [`requirements.md`](requirements.md). Each one
needs an answer from the owner before the related feature is built. Some may be
answered by the Unity prototype during phase 2; those are marked **(Unity?)**.

Answer inline under each question, or tell Claude in the project thread.

Legend for priority: **P1** blocks core-loop development, **P2** needed before
the related feature, **P3** content or polish that can come later.

## 1. Game structure and story

1. **P1** What ends a run? HP reaching 0, energy reaching 0, or something else?
   Is death permanent (roguelike) or can the player reload a save?
2. **P1** What carries over between runs (logs, captured species, plot progress,
   upgrades, resources)? The spec says plots can be finished "in multiple runs".
3. **P1** Is there an overall win condition or ending, or is the game endless?
4. **P2** Who or what is "the entity" the player controls? How is it presented
   (cutscene, text, never)?
5. **P2** What is "The Great Earth"? Is it a place the player ever returns to
   (for example to deliver captured species)?
6. **P2** The description says the player "must make decisions to keep on
   surviving". What decisions exist besides resource management? Are there
   narrative events with choices?
7. **P2** How does each plot progress and end? Which items or events advance
   The Scientist, The Travelers and Vestiges from the past?
8. **P3** Who writes the log texts and plot content, and when will it be ready?
9. **P2** Zoologist: is the number of species fixed (a finite catalogue)? What
   happens when it is completed?

## 2. Ship, resources and economy

10. **P1** Starting values: HP, energy, minerals, gas, number and type of bots.
11. **P1** How fast does energy drain? Per second, per distance, or per action?
    Does it drain on planets too?
12. **P1** What is the base battery capacity and max HP that upgrade multipliers
    apply to?
13. **P1** What does "Distance" in the HUD mean: distance to the next planet,
    total distance travelled, or something else?
14. **P1** Bot prices conflict:
    - Miner tier 2 costs 5 minerals but tier 1 costs 10. Typo?
    - Is the tier price the cost of upgrading from the previous tier, or the
      total price of a bot at that tier?
    - The Equivalences table says a defender costs 12 minerals, but the Defender
      tier table says 10.
15. **P1** Energy prices conflict: Equivalences says 10 energy = 3 gas, but the
    Build Energy table says 5 cells = 10 gas. Which is right? Is one "energy
    cell" equal to one energy point?
16. **P1** Upgrade prices are empty in the Ship Upgrades table. What are they,
    and are they paid in minerals, gas or both?
17. **P2** TPU upgrades: price for each extra TPU (2 to 6)?
18. **P1** Task durations: only energy synthesis has a build time. How long do
    building a bot, upgrading a bot, installing an upgrade and repairing take?
19. **P1** While a task occupies a TPU, are other tasks queued, or are their
    buttons disabled until a TPU is free?
20. **P2** Selling bots: how much does the player get back?
21. **P2** Repairs: Equivalences lists "health x 1 = 5 gas" and "repair bot = 5
    minerals". Is the bot repair price per HP point or a flat full repair?
22. **P2** The "Repair Ship" section in the spec is empty. How does ship repair
    work (amount, cost, time, UI)?
23. **P2** Items Inventory is a ship component but has no upgrades in the table.
    What is its capacity, and is it upgradable? Do logs and music boxes count
    against it, or only organisms?
24. **P2** Does Bot Storage capacity count all bot types together?
25. **P2** Defense System multipliers (x1 to x3.5) multiply what: damage
    reduction, shield HP, chance to block?
26. **P2** Radar multipliers (x1 to x2) multiply what base chances, and what are
    those base chances for logs, music records, planets and asteroid avoidance?

## 3. Traveling phase

27. **P1** Is the ship fully on autopilot, or can the player steer it (arcade
    style) at any point?
28. **P1** How does the player get to a planet? Does the radar reveal planets
    that the player chooses to land on, or does the ship arrive automatically?
29. **P1** The spec mentions an "asteroid phase" and alien attacks in space.
    What is the gameplay of each? Does the player control the ship, or is it
    resolved automatically by the Defense System? **(Unity?)**
30. **P2** What external signals can appear, how often, and how are they shown?
31. **P2** Which actions pause the game? The spec says viewing a log pauses it;
    do other menus (upgrades, confirmation windows) pause too?
32. **P2** Is there an in-game calendar? "Discovered at: in-game date" suggests
    one. How does time pass?

## 4. Planet phase

The spec does not describe planet gameplay yet; these are the biggest gaps.

33. **P1** What does the planet view look like: side view, top-down, isometric?
    **(Unity?)**
34. **P1** What does the player do on a planet? Only deploy bots and watch, or
    give them direct orders? Does the player control anything directly?
35. **P1** How does the player choose which and how many bots to deploy?
36. **P1** How does the player leave a planet, and what happens to bots that are
    still out (lost, recalled automatically)?
37. **P1** Can hostile aliens attack the ship while landed? Does the Defense
    System work on planets?
38. **P2** How is "Explored Percentage" calculated (map area covered, number of
    discoveries found)?
39. **P2** How big is a planet map, and is it one screen or scrolling?
40. **P2** How are hostile fauna tiers chosen per planet class?
41. **P2** "% Misc" means the chance that a planet has a misc item, or the
    share of discoveries that are misc items?
42. **P2** How often does each planet class appear?
43. **P2** "Flora: The type of fauna found in the planet" looks like a typo.
    What is Flora: decoration only, or does it matter for gameplay?
44. **P2** Do hostile aliens respawn or come from nests?
45. **P2** Can the player revisit a planet later?
46. **P2** Procedural generation: which art layers exist (sky, terrain, props)?
    **(Unity?)**

## 5. Aliens

47. **P2** Friendly alien catalogue (to be defined in the spec): names, art,
    which planet classes they live on.
48. **P2** Hostile alien catalogue: names, base HP, damage, speed, behaviour.
49. **P2** How many organisms does a nest have? Is one capture per species
    enough, or can the player capture several of the same species?
50. **P2** Can friendly aliens be harmed or flee?
51. **P2** What does a hostile alien do: patrol, chase bots, attack the ship?
    How does it choose targets?

## 6. Bots

52. **P1** Miner: "5 of each resource each minute/efficiency". A deposit is
    either minerals or gas, so does a miner extract 5 units of that deposit's
    resource per cycle? Can several miners share one deposit?
53. **P1** How large is a single deposit, and how are a planet's total gas and
    minerals split between deposits?
54. **P2** What happens when a bot's HP reaches 0: destroyed for good, or
    disabled until repaired?
55. **P2** Defender base damage and base speed? Explorer and miner base speed?
56. **P2** Defender rule "1 defender per organism-tier": does a tier 3 hostile
    pull 3 defenders?
57. **P2** Capturing: does the captured organism go into the Items Inventory
    immediately when the defender reaches the ship?
58. **P2** Explorer efficiency: does it only affect speed, or also how long
    registering a discovery takes (fixed at 5 seconds in the spec)?

## 7. Presentation and platform

59. **P1** Target resolution and pixel-art scale (for example 320x180 scaled up)?
    **(Unity?)**
60. **P1** Input: mouse only, keyboard, gamepad? Should it work on Steam Deck?
61. **P2** Languages: English only, Spanish, or both?
62. **P2** Save system: save anywhere, autosave, save slots?
63. **P2** Main menu, settings and pause menu contents.
64. **P3** Music and sound effects list (who makes them, style).
65. **P3** Target platforms for release: Windows only, or also macOS, Linux,
    web, mobile?

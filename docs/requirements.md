# Ahuilta

## Description

Ahuilta is a retro (arcade style) space-ship sci-fi game about an entity whose mission is to capture different alien species to repoblate a place called "The Great Earth". The player faces different dangers throughout the game, and they must make decisions to keep on surviving and learning about the lore and story.

There are 4 main plots in the game, the player may finish all of them in one run or in multiple runs, or maybe none, they are not requirements for "finishing" the game per se.

Plots:

1. The Scientist: A scientist who writes about his findings on the genetic modification of human beings.
2. The Travelers: A ship traveling through the cosmos, escaping an imminent fate.
3. Vestiges from the past: A series of boxes containing music are drifting through the void.
4. Zoologist: Capture one specimen of every existing species, in order to repopulate "the great earth".

## Variables

- HP: Health points of the ship
- Energy: Stamina, basically. The ship needs constant energy to work, if energy runs out, the ship turns off and remains lost in space.
- Mineral: Currency used for upgrades and bots
- Gas: Currency used for upgrades and energy
- Items:
  - Logs
  - Organisms
  - Miscelaneous
- Bots:
  - Miner
  - Explorer
  - Defender
- Task Processing Unit: Every task related to the ship (building bots, installing upgrades, making energy, etc) takes 1 TPU (task processing unit).

## Ship Components

- Bot Storage: Capacity to store bots that can be used on planets.
- Items Inventory: Capacity to carry different items [organisms, logs, misc].
- Battery: Energy storage, capacity to travel.
- Defense System: Protection against asteroids and alien attacks.
- Radar System: Increases the chance to receive external signals in space (to gather logs, music records, find planets and avoid asteroid phases).

## Planets

A planet is a scenario proceduraly generated using the existing graphics to populate the layers (to generate random planet styles) of graphic components.

**Class Stats**:

| Type               | Friendly Nests | # Hostile Fauna | # Gas    | # Minerals | % Misc |
| ------------------ | -------------- | --------------- | -------- | ---------- | ------ |
| 1. Gaseous Planet  | 0 - 1          | 0 - 8           | 50 - 300 | 0 - 30     | 10%    |
| 2. Crystal Planet  | 0 - 1          | 1 - 8           | 20 - 80  | 30 - 200   | 15%    |
| 3. Green Planet    | 1 - 2          | 2 - 10          | 10 - 100 | 5 - 50     | 20%    |
| 4. Hostile Planet  | 0              | 10 - 20         | 50 - 500 | 30 - 200   | 30%    |
| 5. Peaceful Planet | 1 - 2          | 0 - 1           | 0 - 10   | 0 - 5      | 10%    |

**Instance Stats**:

- Explored Percentage
- Fauna: The list of zoo organisms both friendly and hostile
- Flora: The type of fauna found in the planet
- Gas mined: The total amount of gas mined in that planet
- Minerals mined: The total amount of minerals mined in that planet
- Discovered at: The in-game date the planet was discovery at

## Alien Organisms

An organism that lives in a planet, they can be hostile or friendly.

### Friendly:

Friendly aliens can be captured, they are ellegible to populate the great earth. They don't have stats. **Alien catalogue to be defined.**

### Hostile:

Hostile aliens cannot be captured.

**Stats**:

| Tier | HP  | Damage | Speed |
| ---- | --- | ------ | ----- |
| 1    | x1  | x1     | x1    |
| 2    | x2  | x1.5   | x1.2  |
| 3    | x3  | x2     | x1.6  |
| 4    | x4  | x2.5   | x1.8  |
| 5    | x5  | x3     | x2    |

Base stats are defined by specie. **Hostile alien catalogue is also to be defined.**

## Bots

Bots are a essential part of the game, they are the main way of interacting with different planets, there are 3 types of bots **Miners**, **Explorers** and **Defenders**.

### Miner

**Description**:

Miners are used to extract gas and minerals from planets. It is required that the player explores the planet first to find mineral deposits or geysers (gas deposits). Miners CANNOT attack aliens, they can only extract resources.

**Tiers**:

| Tier | HP  | Efficiency | Price       |
| ---- | --- | ---------- | ----------- |
| 1    | 10  | x1         | 10 minerals |
| 2    | 12  | x1.5       | 5 minerals  |
| 3    | 14  | x2         | 10 minerals |
| 4    | 16  | x2.5       | 15 minerals |
| 5    | 18  | x3         | 20 minerals |

**Behavior**:

- Idle: The miner is waiting close to the ship, there are no deposits discovered or the deposits are depleted.
- Walking: The miner is walking towards the closest active deposit. Speed is delta \* efficiency. (ie. a tier 5 miner walks 3 times faster than tier 1)
- Mining: The miner is extracting the resources, 5 of each resource each minute/efficiency (ie. a tier 3 miner will extract the resources twice as fast as tier 1)
- Escaping: When the miner is being attacked, it escapes to the ship. When the enemy that last attacked the miner is killed, it stops escaping (even if it hasn't reached the ship).

### Explorer

**Description**:

Explorers are used to find minerals, gas, species (hostile and not hostiles) and miscelaneous items on a new planet.

**Tiers**:

| Tier | HP  | Efficiency | Price       |
| ---- | --- | ---------- | ----------- |
| 1    | 15  | x1         | 10 minerals |
| 2    | 20  | x1.5       | 10 minerals |
| 3    | 30  | x2         | 14 minerals |
| 4    | 40  | x2.5       | 20 minerals |
| 5    | 50  | x3         | 24 minerals |

**Behavior**:

- Idle: When the planet is 100% discovered, the explorer just waits to be stored again close to the ship.
- Walking: The explorer is searching for new descoveries. The speed is delta \* efficiency.
- Escaping: When the explorer is being attacked, it escapes to the ship. When the enemy that last attacked the explorer is killed, it stops escaping (even if it hasn't reached the ship).
- Found something: The explorer stays roaming close to the new discovery for 5 seconds until it finishes registering the discovery, once it finishes recognizing the discovery, a message appears on screen with the following formula: "A <discovery> was found"

**Discoveries**:

- Mineral deposit
- Geyser (Gas deposit)
- Hostile organism (just new organisms)
- Friendly organism nest
- Miscelaneous item (music box, log, etc) <- In that case, the message will use the item type, ie. "A music box was found".

### Defender

**Description**:

Defenders search for aliens and capture them or kill them if they are hostile.

**Tiers**:

| Tier | HP  | Damage | Speed | Price       |
| ---- | --- | ------ | ----- | ----------- |
| 1    | 8   | x1     | x1    | 10 minerals |
| 2    | 12  | x1.5   | x1.2  | 10 minerals |
| 3    | 18  | x2     | x1.6  | 14 minerals |
| 4    | 24  | x2.5   | x1.8  | 20 minerals |
| 5    | 30  | x3     | x2    | 24 minerals |

**Behavior**:

- Idle: When all hostile alien species are erradicated, the defender remains still close to the ship.
- Walking: As long as new nest is active or a hostile organism is alive (and/or attacking a bot or the ship), the defender will be either:
  - Patrolling on the base
  - Moving towards a hostile alien attacking a bot or the ship (if the hostile alien is not attacking anything, then the defender just keeps patrolling)
  - Moving towards a new organism nest
- Capturing: The defender takes 5 seconds capturing a new organism and takes it back to the ship. If there is an attack on anything, and no other defender is available, it will release the creature and goes to attack the hostile organism.
- Attacking: The defender follows a hostile creature once it attacked a bot or the ship and pursues it until is destroyed.

**Rules**:

- 1 defender per organism-tier: if there is a hostile organism, the closest defender(s) will respond.

## Ship Upgrades

| Upgrade                 | Effect        | Price | Installed? | Depends on              |
| ----------------------- | ------------- | ----- | ---------- | ----------------------- |
| Regular Bot Storage     | Up to 4 bots  |       | [x]        |                         |
| Small Bot Storage       | Up to 6 bots  |       | []         | Regular Bot Storage     |
| Medium Bot Storage      | Up to 12 bots |       | []         | Small Bot Storage       |
| Large Bot Storage       | Up to 18 bots |       | []         | Medium Bot Storage      |
| Regular Battery         | x1            |       | [x]        |                         |
| Small Battery           | x1.2          |       | []         | Regular Battery         |
| Medium Battery          | x1.5          |       | []         | Small Battery           |
| Large Battery           | x2            |       | []         | Medium Battery          |
| Basic Defense System    | x1            |       | [x]        |                         |
| Standard Defense System | x1.4          |       | []         | Basic Defense System    |
| Advanced Defense System | x2.2          |       | []         | Standard Defense System |
| Elite Defense System    | x3.5          |       | []         | Advanced Defense System |
| Basic Radar System      | x1            |       | [x]        |                         |
| Standard Radar System   | x1.2          |       | []         | Basic Radar System      |
| Advanced Radar System   | x1.5          |       | []         | Standard Radar System   |
| Elite Radar System      | x2            |       | []         | Advanced Radar System   |
| TPU (Up to 6)           | Increase TPU  |       | [1]        |                         |

## Equivalences

| item        | mineral | gas |
| ----------- | ------- | --- |
| miner       | 10      |     |
| explorer    | 10      |     |
| defender    | 12      |     |
| energy x 10 |         | 3   |
| health x 1  |         | 5   |
| repair bot  | 5       |     |

## Gameplay

The game has different phases with a specific gameplay per each phase.

### Traveling Phase

```
View Layout
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃ [Minerals]            Distance            [Health Bar]  ┃
┃ [Gas]                 [Distance]          [Energy Bar]  ┃
┠─────────────────────────────────────────────────────────┨
┃                                                         ┃
┃                                                         ┃
┃                                                         ┃
┃                                                         ┃
┃                       Game Screen                       ┃
┃                                                         ┃
┃                                                         ┃
┃                                                         ┃
┃                                                         ┃
┃                                                         ┃
┠─────────────────────────────────────────────────────────┨
┃ [View M][Build M][M#]    [SU][SE]    [TPU 1]  [TPU 2]   ┃
┃ [View X][Build X][X#]                [TPU 3]  [TPU 4]   ┃
┃ [View D][Build D][D#]    [It][RS]    [TPU 5]  [TPU 6]   ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
M = Miner                M# = Number of miners available
X = Explorer             X# = Number of explorers available
D = Defender             D# = Number of defenders available
SU = Ship Upgrades
SE = Synthesize Energy
It = Items
RS = Repair Ship
```

During this phase the ship is in auto pilot, the player will be able to perform the following actions:

- **View Bots (Miners, Explorers or Defenders)**:

```
┃                                                         ┃
┠─────────────────────────────────────────────────────────┨
┃  ← Back                                                ⇑┃
┃  ┌───────────┐┌───────────┐┌───────────┐┌───────────┐  ║┃
┃  │ [Bot T] 1 ││ [Bot T] 2 ││ [Bot T] 3 ││ [Bot T] 4 │  ║┃
┃  │  [Level]  ││  [Level]  ││  [Level]  ││  [Level]  │  ║┃
┃  │   [HP %]  ││   [HP %]  ││   [HP %]  ││   [HP %]  │  ║┃
┃  │   Repair  ││   Repair  ││   Repair  ││   Repair  │  ║┃
┃  │  Upgrade  ││  Upgrade  ││  Upgrade  ││  Upgrade  │  ║┃
┃  │    Sell   ││    Sell   ││    Sell   ││    Sell   │  ║┃
┃  └───────────┘└───────────┘└───────────┘└───────────┘  ⇓┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

Bottom panel changes to a Bot Inventory filtered by the type selected by the user (miner, explorer or defender), each bot can be repaired (a confirmation window appears displaying the amount that this action would cost), upgraded (5 levels in total per each bot, also the confirmation window appears) or Sell (the confirmation window will say how much the player would get). The list of Bots can be longer, so this is a scrollable view (The bottom panel remains the same size).

- **Build Bot (Miners, Explorers or Defenders)**:

The player may build bots in advance, that way bots can be used on planets to mine or explore without wasting time. New bots will always be level 1, when the player clicks on the CTA, a confirmation window appears showing the price of the new bot.

- **Upgrades**:

```
┃                                                         ┃
┠─────────────────────────────────────────────────────────┨
┃  ← Back                                                ⇑┃
┃  ┌───────────┐┌───────────┐┌───────────┐┌───────────┐  ║┃
┃  │ [Upgrade] ││ [Upgrade] ││ [Upgrade] ││ [Upgrade] │  ║┃
┃  │  [Price]  ││  [Price]  ││  [Price]  ││  [Price]  │  ║┃
┃  │   [Info]  ││   [Info]  ││   [Info]  ││   [Info]  │  ║┃
┃  │  [Status] ││  [Status] ││  [Status] ││  [Status] │  ║┃
┃  │  Install  ││  Install  ││  Install  ││  Install  │  ║┃
┃  └───────────┘└───────────┘└───────────┘└───────────┘  ⇓┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
Upgrade = The name of the upgrade
Price = The price of the upgrade
Info = What the upgrade does
Status = If the upgrade is installed or not
```

Bottom panel changes to an Updates inventory, the player may view the upgrades that are already installed and the ones that are not, and they may decide to install it. A confirmation window appears when player clicks on the install cta.

- **Build Energy**:
  Energy can be synthesized using pure gas, so the player can, at all times while travelling, *buy* energy for the ship to keep on going.

|energy cells|price|building time|
|--|--|--|
|5|10g|10 sec|
|10|18g|15 sec|
|25|40g|20 sec|
|50|75g|30 sec|

- **Items**:

```
Logs selected:
┃                                                         ┃
┠─────────────────────────────────────────────────────────┨
┃  ← Back                         [Logs][Species][Misc]  ⇑┃
┃  ┌───────────┐┌───────────┐┌───────────┐┌───────────┐  ║┃
┃  │  [Log #]  ││  [Log #]  ││  [Log #]  ││  [Log #]  │  ║┃
┃  │    View   ││    View   ││    View   ││    View   │  ║┃
┃  └───────────┘└───────────┘└───────────┘└───────────┘  ⇓┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
- Selecting View will open up the log file and pause the game.

Species selected:
┃                                                         ┃
┠─────────────────────────────────────────────────────────┨
┃  ← Back                         [Logs][Species][Misc]  ⇑┃
┃  ┌───────────┐┌───────────┐┌───────────┐┌───────────┐  ║┃
┃  │[Specie ID]││[Specie ID]││[Specie ID]││[Specie ID]│  ║┃
┃  │           ││           ││           ││           │  ║┃
┃  │Specie View││Specie View││Specie View││Specie View│  ║┃
┃  │           ││           ││           ││           │  ║┃
┃  └───────────┘└───────────┘└───────────┘└───────────┘  ⇓┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
- The specie view is an idle animation of each captured specie.

Misc selected:
┃                                                         ┃
┠─────────────────────────────────────────────────────────┨
┃  ← Back                         [Logs][Species][Misc]  ⇑┃
┃  ┌───────────┐┌───────────┐┌───────────┐┌───────────┐  ║┃
┃  │  [Item #] ││  [Item #] ││  [Item #] ││  [Item #] │  ║┃
┃  │    Play   ││    Play   ││    Play   ││    Play   │  ║┃
┃  └───────────┘└───────────┘└───────────┘└───────────┘  ⇓┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
- Misc items are records that the player may play, a song will reproduce.
```

- **Repair Ship**:

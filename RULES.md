# Game Rules

---

## 🎯 Objective

Be the player with the most amount of credits.

---

## ✅ Game setup

### Ship setup

#### Quick setup

Each player gets a ship with specs:

**Hull** 5 
**Shield** 5 
**Distance** 5 
**Attack** 5 
**Communication** 5 
**Maneuver** 1 
**Load** 1


3 global missions, no cargo and 10 credits

If playing with modules, one random ship module

#### Advanced setup

Each player choses a ship module for its ship

Then distributes 10 tokens (3 ship points each) among variables in accordance to **Ship Specifications**

### Locate ships and setup map

Each player starts at a different space station or planet.

Planets and space statios have no resources to trade or other resources to offer and no missions to offer.

---

## 💰 Earning Credits

To achieve victory in Voidfarer, player must accumulate credits/points through various sector operations.

| Activity             | How To                                                                                                   |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| Trading Cargo        | Buy low-cost cargo from planets or space stations, and sell it at other locations for a premium.         |
| Cargo Missions       | Accept cargo transport contracts at planets/stations and safely deliver cargo to the destination planet. |
| Exploration Missions | Complete exploration tasks.                                                                              |
| Bounty Hunting       | Locate, capture, and tow designated target ships back to the issuing Space Station.                      |
| Thievery             | Steal cargo or missions from other ships via Planetary Theft or in space.                                |
| Combat Salvage       | Defeat rival ships in direct combat.                                                                     |

---

## ⚠️ Ship Specifications

When buying new ships, players distribute exactly **30 units** among the following specs. Each spec defines the fundamental capabilities of your vessel.

| Spec     | Range                       | Description                                                                             |
| -------- | --------------------------- | --------------------------------------------------------------------------------------- |
| Attack   | 1 – 10                      | Determines how far the ship can fire its main weapons.                                  |
| Shield   | 1 – 10                      | The maximum energy value that shields can absorb before taking hull damage.             |
| Distance | 1 – 10                      | The maximum number of units the ship can travel in a single turn.                       |
| Hull     | 1 – 10                      | The hull integrity of the ship, which absorbs damage after shields fail.                |
| Comms    | 1 – 10                      | The maximum range at which the ship can establish communications.                       |
| Maneuver | 1 (3), 2 (6), 3 (10)        | Allows in-place rotation movements on top of distance [level (points)].                 |
| Load     | 1 (2), 2 (4), 3 (7), 4 (10) | Determines how many units of cargo the ship is certified to transport [level (points)]. |

Distance, Shield, Attack cannot be higher than hull.

### Modules ### (WIP)

Engineering optimizer (overpower): + 3
Speciallized materials (strengh): + 3
Extra shield force (energy booster): + 3
Extra movement points (thrusters): + 3
Extra attack points (overcharger): + 3
Extra maneuverability point (gimbal): + 3
Extra communications points (high gain): + 3
Extra cargo bay: + 1
Tracktor beam: < 🚀
Cloaking device: 🚀 < 📟
Attack evading (flares): ⚔️ - 🎲
Comm scrambling (scrambler): 

---

## 🚀 Movements

**Variables** Distance and Maneuver.

Navigating the cold void requires precise distance calculations.

In the preparation phase of the turn, the player can allocate points to modify Distance .

Distance point are used to move the ship, no two points of distance can be used in the same tile, use manuever points for rotate more than once in the same tile.

- 🚀 **Fixed movement:** Ships must move the exact Distance value currently set (no more, no less).
- 🔄 **Mid-travel rotation:** At any point during movement, the player can spend Maneuver points allocated for the turn to rotate the ship in place, and then continue moving if movement points remain. Each point of Maneuver allow any number of rotations in a single hex.
- ⚔️ **Attack interrupt:** Movement can be paused at any hex along the path to fire an attack (provided Attack points are allocated and a valid target is in arc). After resolving the attack, the ship continues moving its remaining distance.
- 💾 **Conservation:** Space has no friction, so, distance points are reset for the next turn.

---

## ⚔️ Combat Mechanics

**Variables** Attack, Shield and Hull.

Engage target vessels using straight-line attacks from your forward-facing ship.

Attacking cannot overpass a occupied hex tile.

- **Range requirement:** Attacks can only be made in a straight line from the ship's forward-facing side.
- **Damage formula:**
  ```
  Damage = 1 + (Attack Points Allocated) - (Distance to Target)
  ```
- **Receiving damage:** Damage points are first used to reduce the target's **Shield**. Any remaining damage is directed to the target's **Hull**. A ship is destroyed when its hull resistance reaches **0**.

Once the ship shield is depleted, player receiving damage can direct the damage to any variable with points instead of the hull, in that case the variable receives all the damage and its value go to 0, in case of load bays, any cargo is lost.

**Capturing resolution:**
Capturer and victims roll **3d4s**. 
If the capturer total roll is equal or higher than the victim’s, the capture succeeds.

Cargo on the capturee can be moved to the capturing ship if space is available, and card mission if any is owned by capturer.
While captured, all cargo can be sold and missions claimed.
On each of his turns the captured player does a **3d4** roll, on any triplet he has the chance to escape.
To actually escape he must defeat the capturer by rolling like **Capturing Resolution**.
If wins the thief escape from capture with cargo that was left on his ship, he plays a normal turn.

---

## 🤝 Trading, Agreements & Theft

**Variables** Comms and Load.

Accumulate wealth and transport commodities across space stations and planets.
Trading and theft include both cargo and mission cards.

### Trading & Agreements

Trading and agreements between ships are possible when:
- Both ships land on the same **Planet**.
- Both ships land in the same **Space Station**.
- Both ships are within their active **Comms Range**.

If a ship is not in comms range of the other ship, the only response it can give is "No response", else hull damage is taken for each exceeding hex.

Any player can propse trading or an agreement with another player at any time.
If accepted, both players can not attack or thieve each other until the agreement is broken.
The agreement can be broken by any of the players.
If credits are involved the amount must be in multiples of 5 or 10 and cannot exced 20 credits.
For credits to be transfered, both ships must be on the same planet or space station.

There can only be one active agreement per player at a time.

If agreement is not fulfilled a bounty mission is immediately issued against the player who broke the agreement.

Any dispute is resolved by the ***Resolution*** rule.

### Bribery

Any player can bribe another player at any time.
For bribe to happen ships must be in each other comm range (if not the bribber receives one hit in the hull for each exceeding hex). If accepted, the bribber can not attack or thieve the other player until a bribber full turn passes or bribber is attacked or thieved by that other player.

### Thievery

- **Docked Theft:** When a ship is at a planet, it can steal cargo or missions from another ship docked at that same planet.

- **Tile-Share Theft:** Thievery can also be executed by occupying the exact same tile than another ship or within the comms range to the other ship.

---

## 🎲 Special Dice Events

Some dice combination on your **3d4** turn roll triggers special galaxy-wide anomalies or events.

| Dice Combination | Event                                                                            |
| ---------------- | -------------------------------------------------------------------------------- |
| Triple 4         | - If player has no ship, he recovers a ship with standard specs                  |
| Even Doubles     | The player can do, up to the value of the remaining die, any combination of:     |
|                  | - change resources on any combination of planets                                 |
|                  | - move any space station                                                         |
| Odd Doubles      | Another player can do, up to the value of the remaining die, any combination of: |
|                  | - move asteroid fields                                                           |
|                  | - move spatial storms                                                            |
|                  | - move any space station                                                         |

---

If changing resources, new resources are reandomly picked from the resource pool.
Planet can not sell resource of the same type it buys.

## 🪨/⚡ Asteroids & Spatial Storms

The sector is filled with hazardous anomalies that challenge even the most experienced voidfarers.

### 🪨 Asteroid Fields

- **Navigation Hazard:** Moving through or ending a turn in an asteroid field is dangerous. For each hex of an asteroid field entered, the player must roll a **1d4**. On a roll of **1**, the ship takes **1 Hull damage**.
- **Line of Sight Obstruction:** Asteroid fields block all weapon fire. Attacks cannot pass through asteroid hexes.
- **Mining Opportunity:** Ships can attempt to mine asteroids, gaining **up to 2 cargo of minerals** (player chooses how many) on a **1d4** roll of **4**.

### ⚡ Spatial Storm

- **Comms Blackout:** While inside the Spatial Storm, a ship's active Comms range is reduced to **0**, preventing any trading, comms, or thievery actions.
- **Shield Depletion:** Any ship that ends its turn inside the Spatial Storm loses **2 Shield points** immediately due to extreme electromagnetic interference.
- **Attack Interference:** Ships outside the storm cannot attack ships inside the storm. Inside attack is normal.

---

## 🌍 Planets & Space Stations

Plante names: Riter, Kaelis, Oilia
Space Station names: Nexus, Apex


Ships can land on planets or dock at a space station.
Docking ends movement and attacking is no longer possible.

#### Possible player actions ####

| Action        | Planet    | Station     |
| ------------- | --------- | ----------- |
| Docking ships | Unlimited | Max 2 ships |
| Trade cargo   | Yes       | No          |
| Special cargo | Anything  | Only tech   |
| Repair ship   | No        | Yes         |
| Refit ship    | Yes       | No          |
| Buy new ship  | Yes       | No          |
| Mission board | Yes       | Yes         |
| Bounty office | No        | Yes         |

If player cannot pay the passing fee, he must make a space movement turn.

---

## 🎫 Missions

When looking for a mission the player can chose to take mission card or if the planet allow can instead chose to do an exploration mission.

At any point in time a player can change ona of its global missions with the one in its cockpit.

### Exploration missions ### (WIP)

#### Free hostages ####

**<<<<< Mission can run for too long, needs revision >>>>>**

At the start of the mission, place the NPC in the cage at the center and two guards outside the door.

Guards are moved by players not running the mission, if all are, alternate players.

Guards make the first move. Then the player chooses the starting entry.

Other players can also enter the mission competing for the reward.

To move in the planet roll **3d4**, move the sum on the dice. Movement can be back and forth as wanted. 

For Guards on the planet, any player must roll **3d4** for every two guards. Distribute dice among guards with the only restriction that each guard must have at least one die.

If a guard collide with another, turn it 180 degrees and continue movement as normal.

If the player is captured, he loses the mission.

If multiple players are running the mission, colliding players can run a **Thiervey roll** for the hostage.

Player can abandon the mission without any penalty, exiting through any corner before releasing hostages. 

To open the cell, player must roll **3d4** with a sum of 8 or more.

***Reward*** 30 credits plus a ship that allow a second turn as long as it is not destroyed. The player choses the ship specs.

---

#### Maze ####

At the start of the mission, reshuffle the maze, then each other player can do up to two actions in the maze to set up the maze for the active player. Then the player choses the starting corner.

Other players can also enter the mission competing for the reward.

On the players turn, push one tile into the maze and move the players as much as a roll of **1d4** through the maze.
Player must get the treasure in the center and escape throuth the opposite corner he entered. Reaching the treasure stops movement.
Tile moved in one turn must not be the opposite of the previous turn.

If multiple players are running the mission, colliding players can run a **Thiervey roll** for the treassure.

He can abandon the mission without any penalty, exiting through any corner without the treassure. 

***Reward*** 15 credits.

---

### Cargo missions ###

* "Deliver 2 units of goods" = 2G => 2 units
* "Deliver 2 units of minerals" = 2M => 2 units
* "Deliver 2 units of tech" = 2T => 2 units

* "Deliver 1 units of good and 1 unit of mineral" = 1G + 1M => 2 units
* "Deliver 1 units of good and 1 unit of tech" = 1G + 1T => 2 units
* "Deliver 1 units of mineral and 1 unit of tech" = 1M + 1T => 2 units
  
* "Deliver 2 units of goods and 1 unit of mineral" = 2G + 1M => 3 units
* "Deliver 2 units of goods and 1 unit of tech" = 2G + 1T => 3 units
* "Deliver 2 units of minerals and 1 unit of good" = 2M + 1G => 3 units
* "Deliver 2 units of minerals and 1 unit of tech" = 2M + 1T => 3 units
* "Deliver 2 units of tech and 1 unit of good" = 2T + 1G => 3 units
* "Deliver 2 units of tech and 1 unit of mineral" = 2T + 1M => 3 units
* "Deliver 1 unit of tech and 1 unit of good and 1 unit of mineral" = 1T + 1G + 1M => 3 units

* "Deliver 3 units of goods" = 3G => 3 units
* "Deliver 3 units of minerals" = 3M => 3 units
* "Deliver 3 units of tech" = 3T => 3 units

* "Deliver 4 units of cargo" = 4* => 4 units

***Reward*** units * 10 credits. (5 extra credits if player is already a **Trader**)

### Piracy missions ###

* Destroy any one ship
* Destroy any one ship with Tech cargo
* Destroy any one ship with Good cargo
* Destroy any one ship with mineral cargo
* Capture any one ship and deliver to a space station
* Capture any one ship with 2 or more cargo and deliver to a space station

***Reward*** 10 destroying the ship + units * 5 (for cargo) + 15 for delivery (5 extra credits if player is already a **Pirate**)

### Any time missions ###

#### Attacking mission ####

At any time a ship can attack any other ship in open space.
If attacked player is **not a Pirate**, attacker becomes a **Pirate**.
If attacked player is a **Pirate**, attacker becomes **Police**.

Attacking in response to an pirate attack does not change the rol to **Police**

An attack finishes when given an attack, both ships passes both turns out of attacker communication range.

Destroying the ship completes the mission.

***Reward*** 5 credits. (10 extra credits if player is already a **Pirate** or **Police** destroying a **Pirate**)

#### Capture mission ####

A capture mission occurs when a player successfuly capture another ship in order deliver to a space station to claim the reward, at wich point the the mission is cleared.
Can become a Piracy mission or a Bounty mission.

Capturing is the only way to have more than one mission card at a time.

#### Pirary ####
Piracy is a capture and deliver to a station of a non pirate ship

The time the capture is attempted, a bounty mission is automatically issued against the capturer.

***Reward*** 10 credits. (10 extra credits if player is already a **Pirate**)

#### Bounty ####
Bounty mission is a capature and delivery to a station a pirate ship

A player when docked at a station can place a bounty mission against another player for a fee.
* if target player is not **Pirate** the objective is to destroy the ship.
* if target player is **Pirate** the objective is capture or destroy.
The player the bounty is against, can retire the mission at a planet for the same cost. 

***Reward*** 10 credits. (10 extra credits if player is already a **Police**)

---

### Player roles ###

There are three roles:
Trader:
  A player becomes a Trader when he completes a non stolen Cargo mission.
  This is an opt in role, player can decide not to change to this role.
Pirate:
  A player becomes a Pirate if he successfuly brives, attacks a non pirate player, thiefts or pirates a ship.
  Placing a bounty mission on a non **Pirate** player aslo turn the role to **Pirate**
Police:
  A player becomes a Police if the successfuly delivers a Pirate to a station or if he destroys a pirate ship.
  This is an opt in role, player can decide not to change to this role.
Neutral:
  A player becones Neutral role when being a Pirate is delivered to a station.

---

## 🎲 Turn Sequence

When in space player runs a turn in space.
When docked to a planet or space station, player can choose to run a normal turn in space to leave planet or station or can choose to stay docked and run a planet or station turn.

### 🎲 Turn Sequence in space

### Preparation Phase

The player rolls up to **3d4**

### Execute special events

If dice combinations are correct, execute special events.

### Engineering Phase

From the dice rolled choose up to two dice.
The accumulated valued must be completly used to increase or decrease ship variables.

 
| Variable | Rule                                                                                       |
| -------- | ------------------------------------------------------------------------------------------ |
| Distance | Adjust current distance. Each 1 point spent increases or decreases distance by 1.          |
| Attack   | Set the active attack range and damage potential for the current turn.                     |
| Shield   | Recover damaged shield points at a cost of 1 engineering point per 1 shield point.         |


Distance points are preserved from previous turn, all other turn variables points are cleared before assinging turn points. 

> **Constraint:** None of these variables can surpass their maximum values defined by Ship Specs.
> 

**Power off** Instead of the avobe player can choose to pass the turn indicating a power off. In this case ship don't move, attack or trade and instead two points of hull damage and full shields are recovered.

### Action Phase

Player executes actions in any order in any combination.

| Action           | Detail                                                                   |
| ---------------- | ------------------------------------------------------------------------ |
| 🚀 Move           | Fly the ship across the board using the distance set for this turn.      |
| ⚔️ Attack         | Fire weapons at a valid target within arc and attack range.              |
| 📟 Communications | Open a comms channel with another ship for trading, bribing or thievery. |

The ship must move the exact value of distance points set. 

#### Thievery attempt

If ships share the same tile or the other ship is within the comms range, the player can run a thievery mission against that ship.

#### Docking into a space station

Docking to a station requires an exact distance match.
The ship must share any tile not fully covered by the station.
Docking sets all turn variables to 0.

#### Docking into a planet

Docking to a planet not need exact distance match. player can discard any remaining move points.
Docking sets all turn variables to 0.

---

### 🎲 Turn Sequence in planet or station

In this case player can do any number of the following:

| Action                  | Detail                                                                                        |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| 🛠️ Repair Ship           | Restore Hull.                                                                                 |
| 📋 Accept Mission        | Accept an offered mission contract.                                                           |
| ❌ Resign Mission        | Resign from a mission contract.                                                               |
| 📦 Trade Cargo           | Exchange or sell cargo with another ship or at a location.                                    |
| 🏆 Claim Mission Success | Deliver cargo or a captured ship to the designated destination to collect the mission reward. |
| ⏹️ Pass                  | Pass the turn without doing any other action.                                                 |

#### Capturing attempt while at a planet or station

If docked to the same planet or station as another ship, the player can run a capturing attempt against that player.

---

## 🎯 Winning the game

Earn as much credit as possible through trading, piracy, missions, or bounty hunting.

The first player claiming his three global missions ends the game.
The player with more accumulated credits is the winner.

Once a player completes all its global missions the other players have an extra turn.

---

Fear not exploring, players will always have the chance to get back in play even after losing their ships.

---

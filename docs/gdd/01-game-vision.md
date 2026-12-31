# 01 — Game Vision and Design Pillars

**Project:** Der Tod in Flandern  
**Status:** Initial GDD draft — 2027-01-01  
**Classification:** [PROVISIONAL] unless otherwise stated

## 1. High concept

The player leads an independent mercenary company in the Low Countries during the turbulent decades around 1500–1540. The company survives by taking contracts from competing political, urban, noble, religious, and commercial powers. Every contract changes its finances, reputation, personnel, and position in the regional conflict.

The game is an isometric tactical RPG with a persistent campaign layer. Its central fantasy is not becoming a chosen hero or conquering a kingdom; it is keeping a dangerous, diverse company together while powerful factions use it for their own purposes.

## 2. Genre and reference points

- **Jagged Alliance 2:** persistent squad, individual mercenaries, tactical positioning, equipment, injuries, and consequences.
- **Warhammer: Shadow of the Horned Rat / Dark Omen:** military atmosphere, factional conflicts, battlefield scale, and the feeling of operating within a larger war.
- **Historical Low Countries, c. 1500–1540:** the political, economic, military, and material foundation.

These references define design goals, not a requirement to copy their exact mechanics.

## 3. Player role

The player is the captain and decision-maker of a mercenary company. The player:
- recruits, dismisses, equips, and develops members;
- negotiates and accepts contracts;
- chooses routes, destinations, and allegiances;
- manages wages, supplies, repairs, medical care, and debts;
- commands the company in tactical engagements;
- deals with faction reputation and the consequences of previous contracts.

The captain's exact representation (named protagonist, customizable commander, or mostly abstract player role) remains open.

## 4. Core gameplay loop

1. **Gather intelligence:** learn about available contracts, local threats, faction interests, and travel conditions.
2. **Choose a contract:** compare payment, risk, political consequences, time limits, and information reliability.
3. **Prepare the company:** select personnel, equipment, ammunition, provisions, and an approach.
4. **Travel:** move through a persistent regional map; encounter events, patrols, tolls, weather, and opportunities.
5. **Execute:** resolve the assignment through tactical combat, negotiation, stealth, scouting, or a combination.
6. **Recover:** treat injuries, replace equipment, pay wages, resolve disputes, and distribute loot.
7. **Live with the outcome:** factions react, prices and access may change, witnesses remember, and new contracts emerge.

The loop should create meaningful trade-offs. A lucrative contract may damage relations with a city whose market the company needs. A fast march may preserve a deadline but exhaust the squad. A victory may still be a strategic failure if the company loses experienced members.

## 5. Design pillars

### Pillar A — Tactical decisions with consequences
Combat should reward terrain reading, preparation, formation, line of sight, weapon choice, morale management, and disciplined withdrawal. A fight should not be reduced to comparing character levels.

### Pillar B — A company, not disposable units
Mercenaries are persistent people with skills, backgrounds, loyalties, fears, ambitions, injuries, and relationships. Losses should matter, but the game must avoid making one unlucky roll irrecoverably destroy a long campaign.

### Pillar C — A living political economy
Factions pursue interests. Towns have economic and political identities. Contracts are instruments of influence as well as sources of income. Reputation should be contextual: a company can be respected by one faction and hated by another.

### Pillar D — Historical texture
Clothing, weapons, architecture, logistics, social structures, and military practices should feel grounded in the early 16th century. Fictional events and characters may fill gaps, but must not erase the period's historical logic.

### Pillar E — Readable isometric presentation
The player must understand elevation, cover, facing, range, visibility, movement cost, and interactable objects at a glance. Visual clarity takes priority over decorative complexity during combat.

## 6. World and campaign structure

**Working model:** a persistent regional campaign map with towns, villages, roads, waterways, fortifications, and contested areas.

The world should not be a featureless open world. Travel is a strategic choice with time, cost, risk, and access implications. Individual missions take place on authored tactical maps assembled from reusable environment kits.

The campaign may combine authored historical events with simulated faction activity. Historical events provide structure; simulation creates local variation and consequences.

## 7. Combat direction — unresolved hybrid model

The current direction is a hybrid, but the exact boundary between turn-based and real-time play is not decided.

Candidate model:
- squad-level tactical encounters use a deliberate, turn-based or pause-and-command structure;
- larger engagements may include allied formations, command priorities, morale, and limited real-time resolution;
- the player should retain meaningful control without requiring direct micromanagement of dozens of individual soldiers.

This is a hypothesis to test, not a locked specification. The first combat prototype should compare:
1. fully turn-based squad combat;
2. real-time with pause and queued orders;
3. a hybrid in which the player commands a small controllable squad inside a larger battle.

## 8. Visual direction

**Current target:** 2D/2.5D isometric presentation.

Proposed elements:
- 2D character sprites or sprite-based animation;
- layered 2D environments and/or 3D terrain rendered from a controlled isometric camera;
- readable elevation and occlusion;
- multiple facings and contextual animations;
- modular environment kits for Flemish and Frisian settlements, roads, farms, churches, fortifications, and battlefields.

The final choice between 2D tile-based environments and 3D environments with 2D characters must be made after a rendering and content-production prototype.

## 9. Technology direction

**Preferred candidate:** Godot 4.x, subject to a short technical validation.

The game should avoid unnecessary engine coupling:
- gameplay rules and data definitions should be separated from scene presentation;
- combat simulation should be deterministic where practical and testable without rendering;
- content should be data-driven;
- editor tooling should validate assets and data before they enter the game;
- save data should be versioned and migratable.

Do not build a custom engine before proving that an existing engine cannot meet a demonstrated requirement.

## 10. Scope discipline

The first vertical slice should contain:
- one small settlement or borderland location;
- one hub or contract-giver;
- two factions with conflicting interests;
- a company roster of approximately 6–8 recruitable or selectable mercenaries;
- one contract with at least two meaningful approaches;
- one tactical map with elevation, cover, ranged and melee combat;
- persistent injuries, equipment, money, and reputation;
- a clear beginning, resolution, and consequence.

All quantities are [PROVISIONAL]. The vertical slice should validate the core loop, not represent the final content scale.

## 11. Non-goals for the first production milestone

- A continent-sized open world.
- Hundreds of individually simulated soldiers.
- Full historical simulation of every political actor.
- Multiplayer.
- A deep crafting system.
- A large supernatural bestiary.
- Procedurally generated everything.

These may be reconsidered only after the core campaign and combat are proven.

## 12. Open design questions

1. Is the combat primarily turn-based, real-time with pause, or a strict hybrid?
2. Does the player command only the company or also temporary allied formations?
3. Is the campaign centered on the Frisian conflict, or does that conflict form one chapter in a wider Low Countries campaign?
4. How much alternate history is allowed?
5. Are supernatural elements absent, ambiguous folklore, or an explicit gameplay system?
6. Is the company roster fully authored, procedurally generated, or mixed?
7. What is the intended campaign length and degree of replayability?

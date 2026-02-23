# Batalia - Game Rules

## Overview

Batalia is a turn-based tactical strategy game played on a hexagonal grid. Two armies (Red and Green) battle for supremacy. The goal is to eliminate the enemy General.

---

## Victory Condition

**The game ends immediately when a General is destroyed. The team that destroys the enemy General wins.**

---

## Units

Each unit has the following stats:

| Unit | HP | AP | Damage | Special |
|------|----|----|--------|---------|
| **General** | 10 | 3 | 2 | Leader - if destroyed, game ends |
| **Knight** | 8 | 3 | 2 | Heavy armor, high damage |
| **Shieldman** | 6 | 2 | 1 | Defensive unit |
| **Archer** | 5 | 2 | 1-2 | Ranged attack (3 hex range) |

### Stats Explained

- **HP (Hit Points)**: Unit's health. When HP reaches 0, the unit is destroyed.
- **AP (Action Points)**: Points spent to perform actions. Replenished at the start of each turn.
- **Damage**: Base damage dealt in melee combat.

---

## Turn Structure

1. **Start of Turn**: All units of the active team receive full AP and 1 free rotation.
2. **Action Phase**: The active player moves units, attacks, and performs other actions.
3. **End of Turn**:
   - Units that are engaged but didn't fight automatically defend (enemy attacks them).
   - Control switches to the other team.

---

## Actions

### Movement (Costs AP)

- Moving to an adjacent hex costs **1 AP**.
- Units face the direction they move.
- After moving, the unit receives **1 free rotation**.

### Zone of Control (ZoC)

- Every unit exerts a Zone of Control over all 6 adjacent hexes.
- Moving from one ZoC hex to another ZoC hex of the **same enemy** costs **2 AP** instead of 1.
- This makes it costly to maneuver around enemies.

### Rotation (Free or Costs AP)

- Each unit gets **1 free rotation** per turn (after moving or at turn start).
- Additional rotations cost **1 AP** each.
- Rotation changes which direction the unit faces (important for backstabs).

### Melee Attack

- To attack, move adjacent to an enemy and initiate combat.
- **Attacking uses all remaining AP** for that unit.
- See **Combat** section for details.

### Ranged Attack (Archer Only)

- Archers can shoot enemies up to **3 hexes** away.
- Costs **1 AP** per shot.
- Cannot shoot while engaged in melee.
- Archer turns to face the target when shooting.

---

## Combat

### Melee Combat Flow

When a unit attacks an enemy in melee:

1. **Attacker strikes first** - deals damage based on unit type.
2. **Defender retaliates** - deals 1 damage back (if still alive).
3. **Engagement**: Both units become "engaged" with each other.

### Damage Values

| Attacker | Base Damage |
|----------|-------------|
| General | 2 |
| Knight | 2 |
| Shieldman | 1 |
| Archer (melee) | 0 (cannot initiate melee) |

### Backstab Bonus

- If the attacker strikes from **behind** the defender (opposite to where they're facing):
  - **+1 damage** on the first strike.
  - Defender automatically turns to face the attacker after being hit.

### Engagement

When two units are in melee combat, they become **engaged**:

- **Engaged units cannot move** until the engagement is broken.
- At end of turn, if an engaged unit didn't act, the enemy automatically attacks them.

### Breaking Engagement

An engaged unit (defender) can choose to:

1. **Defend**: Take the enemy's attack, then counter-attack to break free.
2. **Counter-Attack**: Strike first (costs 1 AP), becoming the aggressor.

After defensive combat, both units are freed from engagement.

---

## Ranged Combat (Archers)

### Shooting

- Range: **3 hexes** maximum.
- Costs **1 AP**.
- Cannot shoot while engaged.

### Ranged Damage

| Hit Location | Damage |
|--------------|--------|
| Front/Side | 1 |
| Back (backstab) | 2 |

- Backstab from range also forces the target to turn toward the archer.

---

## Facing and Direction

Each unit has a **front** indicated by 3 highlighted edges on their hex base.

- **Front**: The 3 edges on the side the unit faces.
- **Back**: The opposite 3 edges.

### Why Facing Matters

1. **Backstab damage**: Attacks from behind deal +1 damage.
2. **Tactical positioning**: Units should face likely threats.
3. **After movement**: Units automatically face their movement direction.

---

## Game Modes

### PvP (Player vs Player)

Both Red and Green teams are controlled by human players, taking turns.

### vs AI (Player vs Computer)

- Player controls Red team.
- Computer controls Green team.
- AI makes decisions automatically during its turn.

---

## Strategy Tips

1. **Protect your General**: Losing the General means instant defeat.
2. **Use Knights aggressively**: Their high damage and HP make them excellent attackers.
3. **Position Shieldmen defensively**: Use them to block approaches to valuable units.
4. **Flank with Archers**: Their ranged attacks are most effective from behind enemies.
5. **Mind your facing**: Always face potential threats to avoid backstabs.
6. **Use Zone of Control**: Position units to make enemy movement costly.
7. **Engage wisely**: Remember that engaged units cannot move until freed.

---

## Controls (3D Version)

| Action | Control |
|--------|---------|
| Select unit | Left-click on unit |
| Move unit | Drag unit to destination |
| Attack | Drag unit onto enemy |
| Rotate camera | Right-click + drag |
| Zoom | Mouse scroll wheel |
| End turn | Click "End Turn" button |

---

## Quick Reference

### AP Costs
- Move to adjacent hex: 1 AP (2 AP if ZoC to ZoC)
- Rotate (after free rotation): 1 AP
- Shoot (Archer): 1 AP
- Melee attack: All remaining AP

### Combat Summary
- Attacker hits first, defender retaliates
- Backstab: +1 damage, target turns to face attacker
- Engaged units cannot move
- Defend action: Take hit, counter, break engagement

---

*Batalia - Tactical Hex Warfare*

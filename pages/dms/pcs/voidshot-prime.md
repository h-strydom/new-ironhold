---
id: 01M8E6BHCBPMZHH0FAW4C85AVR
title: Voidshot Prime
visibility: hidden
aliases:
  - Voidshot
  - Hennie van Schalkwyk
  - Hennie
---

**Fighter (Arcane Archer) 3** · Autognome · Astral Drifter · Faith: Unknown

Transcribed from D&D Beyond on 2026-12-06. The sheet there is the live one.

## Stats

- **AC** 16 · **HP** 25 · **Speed** 30 ft. · **Initiative** +3 · **Proficiency** +2 · **Passive Perception** 12
- **STR** 10 (+0) · **DEX** 17 (+3) · **CON** 12 (+1) · **INT** 14 (+2) · **WIS** 10 (+0) · **CHA** 13 (+1)
- **Saves:** STR +2, DEX +3, CON +3, INT +2, WIS +0, CHA +1
- **Skills:** Acrobatics +5, Insight +2, Perception +2, Religion +4, Survival +2
- **Armour:** Heavy, Medium and Light Armour, Shields · **Weapons:** Martial and Simple Weapons · **Tools:** Herbalism Kit, Smith's Tools
- **Languages:** Celestial, Common, Dwarvish, Elvish

## Abilities

- **Species:** Armored Casing, Built for Success, Healing Machine, Mechanical Nature, Sentry's Rest, Specialized Design
- **Class:** Fighting Style (Archery), Second Wind, Weapon Mastery, Action Surge, Tactical Mind, Arcane Archer Lore, Arcane Shot
- **Feats:** Magic Initiate (Cleric), Archery, Weapon Mastery
- **Cantrips:** Druidcraft (Arcane Archer Lore), Mending and Toll the Dead (Magic Initiate)
- **1st level:** Command (Magic Initiate)
- **Gear:** Longbow, hand crossbow, rapier, 20 arrows, 20 bolts, caltrops, Potion of Healing, a diary

## Appearance

101 cm, 90 lb. Brass casing, tarnishing. Slightly glowing red eyes.

## Personality

- **Traits:** Speaks calmly in almost every situation. Often pauses before answering, as if searching memory banks. Watches stars whenever possible. Collects small objects that feel strangely familiar.
- **Ideals:** Purpose. Until I remember mine, I will choose one worthy of remembering.
- **Bonds:** If I cannot remember those I once protected... then I shall protect those beside me now.
- **Flaws:** Obsession over finding his creator.

## Boot log

```
Power restored...
Chronometer Error: ++++++++ YEARS UNACCOUNTED FOR
Memory Archive: CORRUPTED
Recovering...
Memory Integrity: 8.5%
Emergency combat systems online.

Current_Memory = {
    "Name": "Voidshot Prime",
    "Unit": "Astral Sentinel",
    "Status": "Active",
    "Creator": "Unknown",
}

# ACTIVE PROTOCOLS
UNLOCKED_PROTOCOLS = {
    "ARCHERY",
    "SECOND_WIND",
    "BUILT_FOR_SUCCESS",
    "MENDING",
    "TOLL_THE_DEAD",
    "COMMAND"
}

# MEMORY ARCHIVE
LOCKED_PROTOCOLS = "Unknown"

# RESIDUAL MEMORY CACHE
# The following fragments continue to surface during idle cycles.
# Their origin cannot be verified.
MEMORY_CACHE = [
    "...creator identity... unavailable...",
    "...drifting... drifting... drifting...",
    "...the stars... why are they familiar...",
    "...navigation failure... no destination found...",
    "...someone is waiting...",
    "...return...",
    "...home..."
]

# ENGINEERING NOTE
# Sentinel memory architecture intentionally separates combat protocols from personality matrices.
# In the event of catastrophic corruption, combat functionality shall remain operational.
# If personality recovery exceeds 80%, notify Creator.

MINIMUM_SAFE_DISTANCE = 10

def combat_protocol(target):
    if target.distance > MINIMUM_SAFE_DISTANCE:
        return "ELIMINATE_AT_RANGE"  # Protocol 1: Use Long Range Weaponry
    return "HOLD_THE_LINE"  # Protocol 2: Use Close Quarters Combat

def idle():
    # Combat systems inactive.
    # Residual memory fragments continue to execute.
    for fragment in MEMORY_CACHE:
        print(fragment)

def recover_memory():
    if not LOCKED_PROTOCOLS:
        return
    restored = LOCKED_PROTOCOLS.pop()
    UNLOCKED_PROTOCOLS.add(restored)
    print(" MEMORY FRAGMENT RECOVERED")
    print(f"Recovered: {restored}")
    print("Integrity Increased.")
```

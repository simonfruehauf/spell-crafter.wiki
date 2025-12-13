# Game Mechanics

## Player Attributes
Your mage defines their power through seven core attributes.

| Attribute | Name | Description | Key Effect |
|:---:|:---|:---|:---|
| **WIS** | Wisdom | Mental acuity and focus. | **Mana Regen**: Increases passive mana regeneration.<br>**Research**: Unlocks deeper mysteries. |
| **ARC** | Arcane | Raw magical power. | **Spell Damage**: Increases damage multiplier for all spells.<br>**Crafting**: Improves results of magical crafting. |
| **VIT** | Vitality | Physical endurance. | **HP Regen**: Increases health regeneration out of combat.<br>**Health Pool**: Significantly boosts Max HP. |
| **BAR** | Barrier | Magical defense. | **Damage Reduction**: Reduces incoming damage.<br>**Shielding**: Increases effectiveness of shield spells. |
| **LCK** | Luck | Fate's favor. | **Crit Chance**: Increases chance for critical hits.<br>**Loot**: Improves drop rates and quality. |
| **SPD** | Speed | Reflexes and casting speed. | **Turn Speed**: Determines how frequently you act in combat.<br>**Evasion**: Slight chance to dodge attacks. |
| **HP** | Health Points | Your life essence. | If this reaches 0, you are defeated and must retreat to recover. |

## Combat System
Combat in Spell Crafter is **Turn-Based**.

- **Initiative**: Determined by SPD. Higher speed means acting more often.
- **Action**: On your turn, you cast your selected spell.
- **Mana Cost**: Spells consume mana. If you lack mana, you will perform a weak default attack or rest.
- **Victory**: Defeating an enemy grants **Gold**, **Experience**, and a chance for **Loot**.
- **Defeat**: If you die, you are locked out of combat for a short duration to recover.

### Elemental System
Damage types interact with enemy weaknesses and resistances.

- **Weakness**: Deals **1.5x** Damage.
- **Resistance**: Deals **0.5x** Damage.
- **Neutral**: Deals **1.0x** Damage.

## Status Effects
Runes can inflict various effects on targets.

| Effect | Description |
|:---|:---|
| **DOT** (Damage Over Time) | Deals damage at the start of each turn. (e.g., Burn, Poison) |
| **HOT** (Heal Over Time) | Restores HP at the start of each turn. |
| **Stun** | Target skips their next turn. |
| **Slow** | Reduces target's turn speed accumulation. |
| **Buff** | Temporarily increases a stat (e.g., +ARC). |
| **Debuff** | Temporarily decreases a stat (e.g., -BAR). |
| **Shield** | Absorbs incoming damage before HP is affected. |
| **Life Steal** | Heals the caster for a percentage of damage dealt. |

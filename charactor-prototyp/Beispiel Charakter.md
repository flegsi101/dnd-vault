---
type: charactor
name: Brom Ironfist
species: Dwarf
class: Cleric (Forge Domain)
background: Acolyte
level: 5
speed: 30
senses: Darkvision 120 ft.
hp: 37
hp_max: 32
hp_temp: 0
hit_die: d8
hit_dice_spent: 0
death_saves:
  successes: 0
  failures: 0
inspiration: true
exhaustion: 0
abilities:
  str: 14
  dex: 8
  con: 14
  int: 10
  wis: 18
  cha: 10
saving_throws:
  - wis
  - cha
skills:
  - religion
  - insight
  - medicine
  - persuasion
expertise: []
spellcasting:
  ability: wis
  slots:
    "1":
      max: 4
      spent: 0
    "2":
      max: 3
      spent: 0
    "3":
      max: 2
      spent: 0
attacks:
  - name: Smith's Hammer
    bonus: "+5"
    damage: 1d6+2 Bludgeoning
  - name: Sacred Flame
    bonus: DC 15
    damage: 2d8 Radiant
coins:
  cp: 5
  sp: 2
  ep: 0
  gp: 6
  pp: 0
armor: Light, Medium, Heavy, Shields
weapons: Simple Weapons
tools: Calligrapher's Supplies, Smith's Tools
languages: Common, Dwarvish
status_effects: []
features:
  - name: Darkvision
    source: species
    description: You can see in dim light within 120 feet as if it were bright light.
  - name: Dwarven Toughness
    source: species
    description: Your Hit Point maximum increases by 1, and it increases by 1 again whenever you gain a level.
    bonuses:
      - target: hp_max
        value: 5
  - name: Stonecunning
    source: species
    description: As a Bonus Action, gain Tremorsense with a range of 60 feet for 10 minutes.
    uses:
      max: 3
      spent: 0
      reset: long
  - name: Channel Divinity
    source: class
    description: Divine Spark or Turn Undead. Regain one use on a Short Rest, all on a Long Rest.
    uses:
      max: 2
      spent: 0
      reset: long
  - name: Blessing of the Forge
    source: class
    description: At the end of a Long Rest, touch one nonmagical weapon or armor; it becomes magical (+1).
  - name: Magic Initiate (Cleric)
    source: feat
    description: Two cantrips and one level 1 spell from the Cleric list; cast the spell once per Long Rest without a slot.
    uses:
      max: 1
      spent: 0
      reset: long
gear:
  - name: Chain Mail
    equipped: true
    armor:
      type: heavy
      base: 16
    bonuses:
      - target: ac
        value: 1
    effects: Blessing of the Forge (+1 AC). Disadvantage on Dexterity (Stealth) checks.
  - name: Shield
    equipped: true
    armor:
      type: shield
      base: 2
    bonuses: []
  - name: Smith's Hammer
    equipped: true
  - name: Amulet of Veridania
    equipped: true
items:
  - name: Rations
    quantity: 5
    description: One day of food each.
  - name: Torch
    quantity: 3
---

This file has `type: charactor` in its frontmatter, so it opens directly as a character sheet.
Use "Edit as Markdown" or the command "Toggle between character sheet and Markdown" to get to the text.

## Notes

Brom lost his brother in the mines of Karak.

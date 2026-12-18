---
type: charactor
species: Dwarf
name: Rholtur
class: Cleric (Forge Domain)
background: Acolyte
level: 5
saving_throws:
  - wis
  - cha
skills:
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
armor: Light, Medium, Heavy, Shield
weapons: Simple
abilities:
  str: 14
  dex: 8
  con: 14
  wis: 17
  cha: 11
tools: Calligrapher's, Simth's
languages: Common, Dwarvish
features:
  - name: Magic Initiate
    source: feat
    description: |-
      + 2 Cantrips
      + 1 Level Spell (cast once per long rest without spell slot)
    bonuses: []
    uses:
      max: 1
      spent: 0
      reset: long
  - name: Dwarven Resilience
    source: species
    description: |-
      Resistance against Poison
      Advantage on save to prevent or end poison
    bonuses: []
    uses:
      max: 0
      spent: 0
      reset: long
  - name: Dwarven Toughness
    source: species
    description: gain 1 HP per level
    bonuses:
      - target: hp_max
        value: 5
    uses:
      max: 0
      spent: 0
      reset: long
  - name: Stonecunning
    source: species
    description: |-
      As Bonus Action gain Termorsense with a range of 60 feet for 10 minutes.
      You must be on stone or touching stone.
      Use amout equals to Proficiency Bonus, regain all on Long Rest
    bonuses: []
    uses:
      max: 3
      spent: 0
      reset: long
  - name: Channel Divinity
    source: class
    description: |-
      Channel divine enegry.
      2 uses, +1 on short rest, +all on long rest

      Divine Spark: Point holdy symbol at a creature. Either heal 1d8 or CON save (for half dmg) radiant dmg.
      l. 7 2d8, l. 13 3d8, l. 18 4d8

      Tun Undead: Show holy symbol. Undead creatures (my choice) must make WIS save. On fail Frightend and Incapacitated for 1 Minute. Ends early when creature takes dmg, you get incapacitated, you die

      Artisans Blessing: Hour-long ritual to create simple Items, that must include metal. Must layout metal worth the items value (< 100 GP)
    bonuses: []
    uses:
      max: 2
      spent: 0
      reset: long
  - name: Blessing of the Forge
    source: class
    description: Ritual to imbune magic into armor or weapon +1 atk & dmg or +1 ac. Ends on next Long Rest or if you die.
    bonuses: []
    uses:
      max: 1
      spent: 0
      reset: long
  - name: "Inspiring Leader: Bolstering Performance"
    source: feat
    description: When finish log or short rest perform speach, song or dance up to 6 creatures within 30 feet range gain temp HP  = Lvl + Wis modifier
    bonuses:
      - target: ability.wis
        value: 1
    uses:
      max: 1
      spent: 0
      reset: long
  - name: Sear Undead
    source: class
    description: When use Turn Undead you can roll d8 = WIS mod. Each undead, that fails save takes Radiant dmg. This doesn't end Turn Undead effects
    bonuses: []
    uses:
      max: 0
      spent: 0
      reset: long
hp_max: 32
coins:
  cp: 5
  sp: 2
  gp: 6
gear:
  - name: Chain Mail
    equipped: true
    armor:
      type: heavy
      base: 16
    bonuses:
      - target: ac
        value: 1
    effects: |-
      Disadvantage on Stealth.
      With Blessing of the Forge.
  - name: Shield
    equipped: true
    armor:
      type: shield
      base: 2
    bonuses: []
    effects: ""
inspiration: true
items:
  - name: Anhänger von Veridania
    quantity: 1
    description: ""
attacks:
  - name: Smith Hammer (Holy Smybol)
    bonus: ""
    damage: 1d6 Bludgeoning
---
# Level 1

Abilities:
STR: 14
DEX: 8
CON: 14
INT: 10
WIS: 15
CHA: 10

HP:
base: 8
diced: 5, 3, 5, 2
con: 5 \* 2

Cleric

- Proficiency with WIS & CHA saving throws
- Skill Proficiencies: Medicine, Persuation
- Weapon Proficiencies: simple
- Armor Training: light, heavy, shield

Acolyte
- WIS +2, CHA +1
- Feat: Mafig Initiate
	- +2 Cantrips
	- Spell: Cure Wounds
- Tools: Calligrapher's

Dwarf
- Speed: 30
- Darkvision: 120 ft.
- Dwarven Resilience
- Dwarven Toughness
- Stone Cunning

# Level 2

Cleric
- Channel Divinity
	- channel divine energy
	- Divine Spark
		- action
		- point holy symbol at another creature you can see in 30 ft. range
		- Roll 1d8 + WIS Mod 
		- either restore Hit Points or force a CON save. On success half damage (radiant)
		- level 7 2d8, level 13 3d8, level 18 4d8
	- Turn Undead
		- show holy symbol and censure undead creatures
		- Each of my choice in 30 ft. range must make WIS save
		- On fail frightened and incapacitated for 1 Minute
		- End early if creature takes dmg, you incapacitated or you die
- 2 uses
	- regain 1 on short rest
	- regain all on long rest

# Level 3

Cleric: Forge Domain
- Domain Spells: identify, searing smite
- Proficiency: heavy armor, smith tools
- Blessing of the Forge
- Channel Divinity: Artisans Blessing

# Level 4

Feat: Inspiring Leader
- +1 WIS
- Bolstering Performance:

# Level 5

Cleric:
- Sear Undead
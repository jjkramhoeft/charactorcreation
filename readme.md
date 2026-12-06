# Character Creation and Stats model for RPGs: Players, NPCs

Dec 5, 2026 · @Jakob Kramhøft

An early draft document for the design of characters in a computer role-playing game.

Covers the player's character creation process and the game's non-player character generation.

Explains how the different character concepts interact and how they drive

* Gameplay
* Visuals (Portraits, Coat of arms, Images of Properties and Cities)
* Dialogue (tone and options/subjects)
* Economy

## Purpose and design principles

One stat model should describe the player and every NPC, and the same numbers should resolve combat, dialogue checks, quest availability and prices. This doc specifies a model for a deterministic C# core with an optional LLM voice layer and generative diffusion model for portraits.

Four principles carry the design:

1. **One model, both sides.** Player and NPCs share every stat, so player-vs-NPC and NPC-vs-NPC checks use the same function.
2. **Capability is not personality.** What a character *can* do (attributes, skills) is kept separate from how they act (facets), what they believe (values) and what they want right now (needs).
3. **The core owns the numbers.** Checks, prices and quest gates are computed deterministically; an LLM may only phrase outcomes the core already decided.
4. **No useless stats.** Every stat must surface somewhere the player can perceive: a dialogue line, a price, a quest, a behavior.

## Unified stats model

Every character, player or NPC, carries several layers:
attributes, professions, skills, facets, values, race, gender, age, family, faith and faction, needs and state, plus an opinion map and an economic role.

## Concepts

A short introduction to each concept in the order the player chooses at game creation. The player starts with 10 creation points (cp).

### Race

(the 2? humanoid races) (normal races 1cp, supernatural races 2cp)

| Concept | Surfaces as |
| --- | --- |
| Race | Base opinion |

### Gender

(male, female) 1cp (also none and hermaphrodite for beasts and monsters)

| Concept | Surfaces as |
| --- | --- |
| Gender | Base opinion, authority, Possessive Adjectives (his, her), Pronouns (he, she) |

### Age

Age at the start of the game. (teenager 1cp, young 1cp, adult 2cp, middle-aged 3cp). For NPCs (infant, toddler, child, teenager, young, adult, middle-aged, senior, very old)

### Weight

| Concept | Surfaces as |
| --- | --- |
| Weight | Portraits, Speed |

### Height

### Hometown

Region, City/Town/Village

### Family

* Family name
* Color
* Main Profession
* Secondary Profession
* Wealth
* Faction
* Coat of Arms

### Faction

### Reason to be adventuring

Only for player characters

### Attributes

Attributes are base character stats, they influence the success of skills and checks. Initially average values adjusted for race, gender, age, weight and height. 1cp for each positive increase

Attributes (1–20, average human 7)

| Attribute | Covers | Surfaces as |
| --- | --- | --- |
| Might | Strength, force, physical presence | Melee damage, carry weight, intimidation lines |
| Magic | Power, Mana regeneration | Magic damage, Number of available spells |
| Agility | Speed, precision, coordination | Initiative, Climbing, stealth |
| Dexterity | making precise, controlled movements—especially with your hands and fingers | Ranged accuracy, Tying a knot, playing a guitar, sketching, or using tweezers |
| Endurance | Stamina, health, toughness | HP, work hours per day, resisting poison and fear |
| Wits | Reasoning, memory, learning | Lore lines, puzzle and investigation options, skill gain rate |
| Insight | Perception, reading people, intuition | Spotting lies and hidden items; passive inner-voice lines |
| Presence | Charm, authority, force of personality | Base opinion, persuasion, prices |
| Beauty | Looks, build, Posture | Base opinion, persuasion, prices, flirting, seducing |
| Wisdom / Nature Bond | Animal handling, tracking | Results of interaction with beasts and animals, Adds to hunting, farming and fishing skills |

### Wealth

personal wealth

### Professions

A profession makes a set of skills available (later profession level ups can add more skills) and the ability to produce a ware or service. Can grant access to guilds and quests
Available professions can be chosen for 1cp

Guard, Fisherman, Farmer, Shepherd, Miner, Merchant, Servant, Scribe, Ruler, Carpenter, Smith, Stonemason ...

### Skills

Skills are the things a character can do (actions the player can choose). Skills have to be unlocked - via a profession or by being a certain race or when leveling up
Can be picked for 1cp

Skills (0–10, depend on one or more attributes)

| Skill | Main Attribute | Secondary Attributes |
| --- | --- | --- |
| Melee | Might | Agility, Dexterity |
| Shield Bash | Might | Agility |
| Break Door | Might | |
| Intimidate | Might | Presence |
| Bow | Dexterity | Might |
| Thrown | Dexterity | Agility, Might |
| Sleight | Dexterity | Agility |
| Stealing | Dexterity | Insight, Agility |
| Athletics | Agility | Might |
| Stealth | Agility | Dexterity |
| Riding | Agility | Wisdom |
| Survival | Endurance | --- |
| Labor | Endurance | Might |
| Fortitude | Endurance | --- |
| Lore | Wits | Wisdom |
| Investigate | Wits | Wisdom |
| Craft | Wits | Dexterity |
| Perception | Insight | Magic |
| Empathy | Insight | --- |
| Medicine | Insight | Wisdom |
| Persuade | Presence | Beauty |
| Begging | Presence | Insight |
| Deceive | Presence | Beauty |
| Trade | Presence | Beauty |
| Flirt | Beauty | Presence |
| Prostitution | Beauty | Presence |
| Cast Spell | Magic | Wits, Wisdom |

Labor and Craft are the production skills: they set an NPC's output per hour.

### Facets

Facets are how characters tend to act. Drives actions/skills and dialogue

The player chooses starting facets (to help drive dialogue), but the player's facets can change over time depending on gameplay and decisions.

Facets (0–100, 50 neutral)

| Facet | Low end ↔ high end | Drives |
| --- | --- | --- |
| Boldness | Timid ↔ reckless | Resists Intimidate; willingness to take risky quests or fight |
| Greed | Generous ↔ grasping | Price markup, bribe acceptance, reward size |
| Honesty | Deceitful ↔ candid | Lies told to the player; resistance to Deceive |
| Compassion | Cruel ↔ kind | Help offered unprompted; stress from harming others |
| Sociability | Reclusive ↔ gregarious | Rumors shared, talk frequency, Belonging need weight |
| Temper | Calm ↔ volatile | Opinion swing size, chance a failed check turns hostile |
| Discipline | Lazy ↔ diligent | Work hours, production rate, reliability as quest partner |
| Curiosity | Incurious ↔ inquisitive | Interest in Lore topics; Purpose need weight |
| Decency | Promiscuous ↔ Chaste | Upholds monogamy and morals |
| Seriousness | Prankster ↔ Stiff | Tone of speech, Stress |

### Values

Values are what characters believe. Drives actions/skills and dialogue

The player chooses starting values (to help drive dialogue), but the player's values can change over time depending on gameplay and decisions.

Values (−50 to +50)

| Value | Example belief at +50 | Used for |
| --- | --- | --- |
| Law | Rules must be obeyed | Reaction to crime, bonus to appeals to order |
| Tradition | The old ways are right | Reaction to change, outsiders, new ideas |
| Family | Kin come first | Quests about relatives; stress when kin are harmed |
| Wealth | Money is the measure of worth | Bribe susceptibility; appeals to profit |
| Faith | The gods are real and watching | Faith need; reaction to sacrilege |
| Knowledge | Learning is sacred | Appeals to reason; reward in books or secrets |
| Power | Strength earns the right to rule | Respect for high Might or rank |
| Freedom | No one should be ruled | Reaction to authority, slavery, taxes |
| Pleasures | Drunkenness and fornication from the heart's desire | Reaction to flirt, seduction and bribery |
| Nature | Preservation of animals and nature at all costs | |

An argument that aligns with a target's strong value gets a bonus; one that offends it gets a penalty and may cost opinion.

### Faith

A character's (religious) faith hinges upon one or more values


### Needs

Needs (satisfaction 0–1, weight derived from facets, values and race)

| Need | Satisfied by | Weight raised by |
| --- | --- | --- |
| Drink | Drinking | Low Endurance, Temperature/Biome (Deserts, volcanoes) |
| Food | Eating daily | Endurance (appetite), fixed baseline |
| Rest | Sleep, shelter | Low Endurance, Discipline |
| Income | Wage or trade profit vs. expenses | Greed, Wealth value |
| Safety | No threats nearby, guards, walls | Low Boldness |
| Belonging | Talk, family, friends | Sociability, Family value |
| Purpose | Work in profession, learning, worship | Discipline, Curiosity, Faith or Knowledge value |
| Procreation | Sex | Low Decency, Time, Young and middle age |

### Calculated properties

Calculated Attributes. Starting values are calculated and then the values are recalculated on demand

(1–20, average human 7)

| Attribute | Covers | Surfaces as |
| --- | --- | --- |
| Actual Wealth | All that can be sold or bought | Currency, real estate, servants, slaves, total possessions |
| Perceived Wealth | Clothes | Base opinion, persuasion, authority |
| Fame | Kills, Quest and Crimes | Base opinion, authority |
| Age | Age progress with game progression | Base opinion, authority |
| Health | Sickness, Curses, disabilities | Base opinion, If below average it temporarily reduces max HP |

#### State and relations

- **Stress (0–100):** rises from unmet weighted needs and from acting against facets or values; above 70 imposes −1 on checks, above 90 triggers a break event.
- **Mood (−1 to +1):** short-term, from recent events; shifts dialogue tone and small check modifiers.
- **Opinion (−100 to +100 per pair):** a base from Presence and value alignment, plus a list of decaying memory modifiers ("you paid my debt: +20, half-life 60 days"). Both a general for races, biomes and factions and a personal one.
- **Economic role:** profession, wealth, inventory, production and consumption per day.

### Guilds

Hinges upon one or more professions

## Economy lessons

A game economy stays healthy when every unit of value has a source (faucet) and a sink (drain), and NPC stats should be what drives both.

Rules for this design:

- **Faucets** are NPC production: profession skill × hours worked × available inputs.
- **Drains** are NPC consumption from needs (food, tools, rent, tithes) plus item wear.
- **Prices** come from local stock vs. local demand first.
- **Player gold** has dedicated drains (training, upkeep, bribes, property) so wealth keeps meaning something late in the game.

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

The 28 playable humanoid races (human races 1cp, classic races 2cp, new races 3cp)

| # | Race | Id | Group | Basis or origin | Home biomes |
| --- | --- | --- | --- | --- | --- |
| 1 | Northmen | `northmen` | Human | Scandinavian | Boreal forest, Temperate mixed forest |
| 2 | Midlanders | `midlanders` | Human | European | Temperate grassland, Temperate broadleaf forest |
| 3 | Saltroad folk | `saltroadFolk` | Human | African (brown) | Hot desert, Thorn scrub |
| 4 | Sunlanders | `sunlanders` | Human | African (black) | Savanna, Tropical dry forest |
| 5 | Grass riders | `grassRiders` | Human | Mongol | Cold steppe, Temperate grassland |
| 6 | Rainkeepers | `rainkeepers` | Human | Indian | Tropical dry forest |
| 7 | Canal folk | `canalFolk` | Human | Imperial Chinese | Temperate broadleaf forest, Temperate rain forest |
| 8 | Elves | `elf` | Classic | First people | Temperate forests |
| 9 | Dwarves | `dwarf` | Classic | First people | High land of the cold and temperate belts |
| 10 | Halflings | `halfling` | Classic | Divergent evolution | Temperate grassland, Woodland & shrubland |
| 11 | Gnomes | `gnome` | Classic | Divergent evolution | Temperate broadleaf forest |
| 12 | Orcs | `orc` | Classic | Divergent evolution | Cold steppe |
| 13 | Hoarkin | `hoarkin` | New | Divergent evolution | Ice & snow |
| 14 | Hearthbloods | `hearthbloods` | New | Magical shaping | Tundra |
| 15 | Widegaze | `widegaze` | New | Divergent evolution | Cold steppe, Temperate grassland |
| 16 | Amberbloods | `amberbloods` | New | Magical shaping | Boreal forest, Temperate mixed forest |
| 17 | Brinefolk | `brinefolk` | New | Convergent evolution | Cold desert |
| 18 | Duskreaders | `duskreaders` | New | Divergent evolution | Hot desert |
| 19 | Noonfolk | `noonfolk` | New | Artificial creation | Savanna, Thorn scrub |
| 20 | Boughwalkers | `boughwalkers` | New | Divergent evolution | Tropical rain forest |
| 21 | Shoalfolk | `shoalfolk` | New | Divergent evolution | Mangrove |
| 22 | Swiftborn | `swiftborn` | New | Artificial creation | Woodland & shrubland |
| 23 | Flinchless | `flinchless` | New | Artificial creation | Temperate grassland and farmland |
| 24 | Lanternkin | `lanternkin` | New | Magical shaping | Wet forests, and towns everywhere |
| 25 | Stillfaces | `stillfaces` | New | Convergent evolution | Temperate mixed forest |
| 26 | Twofold | `twofold` | New | Divine shaping | Tropical dry forest |
| 27 | Bitterbloods | `bitterbloods` | New | Artificial creation | Tropical rain forest, Mangrove |
| 28 | Catfolk | `catfolk` | New | Divine shaping | Savanna |

### Gender

male, female 1cp - if the player's real-life gender is known (from previous playthroughs) picking the opposite gender costs 2cp. (also none and hermaphrodite for beasts and monsters)

Surfaces as Base opinion, authority, Possessive Adjectives (his, her), Pronouns (he, she) 

### Age

Age at the start of the game. (teenager 1cp, young 1cp, adult 2cp, middle-aged 3cp). For NPCs (infant, toddler, child, teenager, young, adult, middle-aged, senior, very old)

For the Twofold race Age options are dependent on gender.

### Weight

Surfaces in relation to Portraits, Speed

### Height

Surfaces in relation to Portraits, Speed

### Reason to be adventuring

Only for player characters. Some of the reasons will unlock a side quest.

| # | Id | Family | Estate | Description | Constraints |
| - | -- | ------ | ------ | ----------- | ----------- |
| 1 | `amnesia` | Undefined | Undefined | You woke at a roadside with a half-healed head wound, a stranger's coat and nothing before that morning. Even your name is a guess. Somewhere there may be a family searching for you, or one relieved that you are gone. | |
| 2 | `orphan` | Undefined | Undefined | You never knew your parents. A temple, a guild house or the back streets of your hometown raised you, and when you came of age there was no longer a bed for you. Nobody is waiting for you and nothing holds you back, so the road is as good a home as any. | |
| 3 | `stolen` | Undefined | Undefined | You were taken as a small child, by raiders, slavers or someone who simply wanted a child, and raised far from where you were born, perhaps among another race. You remember being carried away but not from where. Now you are free to go looking for the people you were taken from. | |
| 4 | `famine` | Defined | Defined - No impact | The harvest failed for the third year running and the family could not feed every mouth through the winter. The ones strong enough to fend for themselves were sent away so the rest could live. Home is still there, and it expects you back with coin, or at least one mouth fewer until the fields recover. | |
| 5 | `tradition` | Defined | Defined - No impact | Every third generation the firstborn of your family is sent out to explore the world, and may not return without a deed worth adding to the family chronicle. Your grandparent's journey is still told at the table. Now it is your turn, and the family is watching how you measure up. | |
| 6 | `exile` | Defined | Defined - Barred | You were banished from your hometown for a crime, one you committed or one that was pinned on you. Your family still lives there and the estate still stands, but the guards have your description and you will be seized if you return. Only a pardon, or proof of who was really guilty, opens the gates again. | |
| 7 | `debt` | Defined | Defined - Mortgaged | Your family borrowed against the estate and cannot pay. The lender has set a final date, and after it the house and land are theirs. Wages at home will never cover it, so you left to find the kind of money that only danger pays. | |
| 8 | `landless` | Defined | Defined - No claim | By custom the estate goes whole to the eldest. As a younger child you were given a blessing, a small purse and the family name, and nothing else. You are welcome at the table as a guest, but whatever you are going to own in this life you will have to win yourself. | |
| 9 | `razed` | Defined | Defined - Destroyed | You came home to smoke. The estate was burned and your family killed or scattered in a single night, and you only lived because you were away. There is nothing left to go back to, but there is someone who gave the order, and you intend to learn who. | |
| 10 | `usurped` | Defined | Defined - Seized | A rival family took your estate, by forged deed, a bought judge or plain force, and yours now lives on the charity of relatives. The law has already ruled against you. You left to gather the coin, the allies or the evidence it will take to get it back. | |
| 11 | `pilgrimage` | Defined | Defined - No impact | You made a vow before your god: in thanks for a prayer answered, or in penance for something you did. The vow sends you to holy places far from home, and you may not settle until it is fulfilled. Your family respects the oath, even if they would rather have you at the plough. | |
| 12 | `journeyman` | Defined | Defined - No impact | Your apprenticeship is finished, and your guild does not make a master of anyone who has only worked in one town. You must travel for some years, work under foreign masters and bring back something you could not have learned at home. Until then the guild will not let you open a workshop of your own. | |
| 13 | `betrothal` | Defined | Defined - No impact | Your family arranged a marriage that would have joined two estates, and you slipped away before the wedding. Two families now consider themselves insulted, yours not least. You can go home whenever you like, provided you are ready to marry a stranger or to face what your refusal has cost them. | |
| 14 | `missingKin` | Defined | Defined - No impact | Someone close to you, a parent, sibling or spouse, left on an errand and never came back. The rest of the family has begun to speak of them as dead. You do not believe it, and you have their last letter, the name of a town and no intention of stopping until you know. | |
| 15 | `runaway` | Undefined | Undefined | You were born into bondage, or sold into it so young that it makes no difference. You know your owner's name far better than your parents'. One night you ran, and you have been running since. Somewhere behind you is a bill of sale with your description on it, and people paid to return you. | |
| 16 | `curse` | Defined | Defined - No impact | Something follows your bloodline: a sickness, bad luck or a thing that comes at night, and in your generation it has settled on you. The healers and priests at home have done what they can. Whoever can lift it lives somewhere else, and you would rather look for them than wait for it to take you. | |

### Looks

* favorite color (clothing). Pick from race - It costs 1cp to select a non race color
* favorite fabric (clothing). Pick from race - It costs 1cp to select a non race fabric
* skin color. Based on race
* hair and eye color. Pick from race - It costs 1cp to select a non race color and it raises presence by one

### Hometown

Region, City/Town/Village

### Family

* Family name
* Color
* Main Profession
* Secondary Profession
* Wealth (dependent on main profession)
* Faction
* Coat of Arms

### Faction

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
| Attunement | Bond with beasts, feel for land, weather and living things | Reactions of beasts and animals, following tracks, yields from hunting, farming, fishing and foraging |

### Wealth

Personal wealth at game start depends on family and the reason to be adventuring. Can be raised one level for 1cp.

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
| Riding | Agility | Attunement |
| Survival | Endurance | Attunement |
| Labor | Endurance | Might |
| Fortitude | Endurance | --- |
| Lore | Wits | Insight |
| Investigate | Wits | Insight |
| Craft | Wits | Dexterity |
| Perception | Insight | Magic |
| Empathy | Insight | --- |
| Medicine | Insight | Attunement |
| Persuade | Presence | Beauty |
| Begging | Presence | Insight |
| Deceive | Presence | Beauty |
| Trade | Presence | Beauty |
| Flirt | Beauty | Presence |
| Prostitution | Beauty | Presence |
| Animal Handling | Attunement | Presence |
| Tracking | Attunement | Insight |
| Hunting | Attunement | Dexterity, Agility |
| Fishing | Attunement | Dexterity |
| Farming | Attunement | Endurance |
| Foraging | Attunement | Insight |
| Cast Spell | Magic | Wits, Attunement |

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

### Portrait

Pick from 5 generated ones or upload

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

* **Stress (0–100):** rises from unmet weighted needs and from acting against facets or values; above 70 imposes −1 on checks, above 90 triggers a break event.
* **Mood (−1 to +1):** short-term, from recent events; shifts dialogue tone and small check modifiers.
* **Opinion (−100 to +100 per pair):** a base from Presence and value alignment, plus a list of decaying memory modifiers ("you paid my debt: +20, half-life 60 days"). Both a general for races, biomes and factions and a personal one.
* **Economic role:** profession, wealth, inventory, production and consumption per day.

### Guilds

Hinges upon one or more professions

## Economy lessons

A game economy stays healthy when every unit of value has a source (faucet) and a sink (drain), and NPC stats should be what drives both.

Rules for this design:

* **Faucets** are NPC production: profession skill × hours worked × available inputs.
* **Drains** are NPC consumption from needs (food, tools, rent, tithes) plus item wear.
* **Prices** come from local stock vs. local demand first.
* **Player gold** has dedicated drains (training, upkeep, bribes, property) so wealth keeps meaning something late in the game.

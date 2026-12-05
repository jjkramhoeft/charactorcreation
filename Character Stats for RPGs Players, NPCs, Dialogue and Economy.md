# Character Stats for RPGs: Players, NPCs, Dialogue and Economy

Nov 25, 2026 · @Jakob Kramhøft

## Purpose and design principles

One stat model should describe the player and every NPC, and the same numbers should resolve combat, dialogue checks, quest availability and prices. This doc surveys the systems worth borrowing from, then specifies a model for a deterministic C# core with an optional LLM voice layer.

Five principles carry the design:

1. **One model, both sides.** Player and NPCs share every stat, so player-vs-NPC and NPC-vs-NPC checks use the same function.
2. **Capability is not personality.** What a character *can* do (attributes, skills) is kept separate from how they act (facets), what they believe (values) and what they want right now (needs).
3. **No useless stats.** Every stat must surface somewhere the player can perceive: a dialogue line, a price, a quest, a behavior.
4. **Failure is content.** A failed check opens a different branch; the critical path never hangs on one roll.
5. **The core owns the numbers.** Checks, prices and quest gates are computed deterministically; an LLM may only phrase outcomes the core already decided.

## Survey of stat systems

Four lineages cover most of what an RPG stat model needs; each contributes one idea worth keeping and one flaw worth avoiding.

| System | Structure | Resolution | Keep | Avoid |
| --- | --- | --- | --- | --- |
| [D&D 5e / Baldur's Gate 3](https://bg3.wiki/wiki/Skill_check) | 6 abilities, 18 skills, proficiency | d20 + ability mod + proficiency vs DC; advantage = roll 2 keep best | Passive scores (advantage = +5 flat) allow diceless NPC checks; visible roll adds drama | All social skills hang off Charisma, regardless of topic |
| [GURPS → SPECIAL (Fallout)](https://www.enworld.org/threads/the-rpg-origins-of-fallout-part-2-gurps.663838) | 7 attributes, \~18 skills, traits, perks | Percentage skills derived from attributes | "No useless skills"; most quests solvable 2–3 ways | Skills too granular in GURPS; some dead stats remained |
| [Elder Scrolls (Morrowind)](https://en.m.uesp.net/wiki/Morrowind:Disposition) | 8 attributes, 27 use-based skills | Attribute + skill + fatigue, percentile | Personality → Disposition → prices: one chain from stat to relationship to economy | Low-skill merchants let players get rich fast; no price floors |
| [Disco Elysium](https://discoelysium.com/devblog/2016/09/19/on-skill-checks) | 4 attributes × 6 skills = 24 | 2d6 + attribute + skill vs target; double 1 fails, double 6 passes | Passive checks as inner voices; active checks with visible odds; failure branches | A progression gate with no fallback path |

The Disco Elysium split is the most important borrowing. Passive checks run silently and add lines or options when they pass; active checks are the player's explicit gamble. Both read the same stats, so a character built for Rhetoric hears and does different things than one built for Physical Instrument.

## NPC-driving models

NPCs need stats for wanting and believing, not just doing; Crusader Kings 3 and Dwarf Fortress show the two best patterns.

**Crusader Kings 3: traits, opinion, stress.** Every character holds an opinion score of every other character, and that score drives AI choices and interaction success. Personality traits list actions a character likes and loathes; acting against them adds stress, which can end in a mental break that rewrites traits ([dev diary](https://admin-forum.paradoxplaza.com/forum/developer-diary/ck3-dev-diary-31-a-stressful-situation.1399764/page-2)). The AI favors decisions matching its traits, but can still act out of character when the payoff is high, at a stress cost. One rule constrains player and NPC alike.

**Dwarf Fortress: facets, values, needs.** Characters are rated on roughly 50 personality facets and 30 values on a 100-point scale, with numbers hidden from the player ([Adams](https://wileywiggins.com//documents/dorf/Adams%20-%20Characterization%20and%20Emergent%20Narrative%20in%20Dwarf%20F.pdf)). Facets govern how a creature acts; values govern what it believes ([wiki](https://dwarffortresswiki.org/index.php/DF2014:Personality_facet)). Needs are derived from both, and unmet needs lower focus and add stress ([wiki](https://dwarffortresswiki.org/index.php/Need)). Large facet gaps between two dwarves breed grudges, so relationships fall out of personality.

**The invisibility warning.** A designer's AIIDE paper describes NPCs with a deep Maslow-based motivation system that no player ever noticed ([AAAI](https://ojs.aaai.org/index.php/AIIDE/article/download/12973/12821)). Hidden simulation is wasted work unless it surfaces. The test from the Dwarf Fortress community is a good one: follow an NPC for a few in-game days; if nothing they do matches their personality description, the system is too weak.

Taken together: keep CK3's opinion matrix and stress-for-acting-out-of-character, Dwarf Fortress's facet/value/need split, and a rule that every hidden number must produce visible behavior.

## Economy lessons

A game economy stays healthy when every unit of value has a source (faucet) and a sink (drain), and NPC stats should be what drives both.

**Ultima Online's closed loop.** UO's original ecology spawned everything from a fixed resource pool, so new items appeared only when old ones were destroyed ([Koster](https://www.raphkoster.com/?p=46439)). Players hoarded, stock stopped respawning, and the system collapsed. Zach Simpson's analysis of it ([paper](https://gwern.net/doc/economics/1999-04-07-simpson-theingameconomicsofultimaonline.html)) popularized the faucet-drain model. Koster's own summary: there were far too few drains, even with item decay ([Koster](https://www.raphkoster.com/?p=16263)).

**Morrowind's stat-shaded prices.** Vendor prices depend on the player's Disposition with the merchant and the player's Mercantile skill ([UESP](https://pt.uesp.net/wiki/Morrowind:Commerce)). The idea is right, but many merchants had weak stats, letting players buy low and sell high until money stopped mattering ([mod notes](https://www.nexusmods.com/morrowind/mods/54337)). Fix: give merchants real Mercantile values, oppose the player's skill with theirs, and never let a trade go below the merchant's cost.

Rules for this design:

- **Faucets** are NPC production: profession skill × hours worked × available inputs.
- **Drains** are NPC consumption from needs (food, tools, rent, tithes) plus item wear.
- **Prices** come from local stock vs. local demand first; Disposition and opposed Mercantile only shade the result inside a bounded band.
- **Player gold** has dedicated drains (training, upkeep, bribes, property) so wealth keeps meaning something late in the game.

## Unified stat model

Every character, player or NPC, carries six layers: attributes, skills, facets, values, needs and state, plus an opinion map and an economic role. Each stat below names where the player sees it, per the no-useless-stats rule.

### Attributes (1–10, average 5)

| Attribute | Covers | Surfaces as |
| --- | --- | --- |
| Might | Strength, force, physical presence | Melee damage, carry weight, intimidation lines |
| Agility | Speed, precision, coordination | Initiative, ranged accuracy, stealth |
| Endurance | Stamina, health, toughness | HP, work hours per day, resisting poison and fear |
| Wits | Reasoning, memory, learning | Lore lines, puzzle and investigation options, skill gain rate |
| Insight | Perception, reading people, intuition | Spotting lies and hidden items; passive inner-voice lines |
| Presence | Charm, authority, force of personality | Base opinion, persuasion, prices |

### Skills (0–10, three per attribute)

| Attribute | Skills |
| --- | --- |
| Might | Melee, Athletics, Intimidate |
| Agility | Ranged, Stealth, Sleight |
| Endurance | Survival, Labor, Fortitude |
| Wits | Lore, Investigate, Craft |
| Insight | Perception, Empathy, Medicine |
| Presence | Persuade, Deceive, Trade |

Labor and Craft are the production skills: they set an NPC's output per hour (section on economy). Trade is opposed in every barter, so merchants need real values.

### Facets (0–100, 50 neutral): how they act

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

### Values (−50 to +50): what they believe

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

An argument that aligns with a target's strong value gets a bonus; one that offends it gets a penalty and may cost opinion.

### Needs (satisfaction 0–1, weight derived from facets and values)

| Need | Satisfied by | Weight raised by |
| --- | --- | --- |
| Food | Eating daily | Endurance (appetite), fixed baseline |
| Rest | Sleep, shelter | Low Endurance, Discipline |
| Income | Wage or trade profit vs. expenses | Greed, Wealth value |
| Safety | No threats nearby, guards, walls | Low Boldness |
| Belonging | Talk, family, friends | Sociability, Family value |
| Purpose | Work in profession, learning, worship | Discipline, Curiosity, Faith or Knowledge value |

### State and relations

- **Stress (0–100):** rises from unmet weighted needs and from acting against facets or values; above 70 imposes −1 on checks, above 90 triggers a break event.
- **Mood (−1 to +1):** short-term, from recent events; shifts dialogue tone and small check modifiers.
- **Opinion (−100 to +100 per pair):** a base from Presence and value alignment, plus a list of decaying memory modifiers ("you paid my debt: +20, half-life 60 days").
- **Economic role:** profession, wealth, inventory, production and consumption per day.

## Check resolution

All checks use 2d6 plus a rating against a target; 2d6 gives a bell curve, so ratings matter more than luck, and the same rating doubles as a diceless passive score for NPC-vs-NPC resolution.

**Rating.** A character's rating for a skill is the skill plus half the governing attribute, rounded down (range 0–15).

```latex
R = \text{Skill} + \left\lfloor \text{Attr} / 2 \right\rfloor
```

**Active check** (player chooses to try; visible odds). Success when the roll plus rating plus modifiers meets the target. Double 1 always fails; double 6 always succeeds. Advantage: roll 3d6, keep the best two.

```latex
2d6 + R + M \geq T
```

**Passive check** (silent; adds an inner-voice line or unlocks an option). No roll: the character takes an average 7.

```latex
7 + R + M \geq T
```

**Opposed check** (persuade, deceive, intimidate, haggle). The target is the defender's passive resist score, so only the actor rolls.

```latex
T = 7 + R_{\text{resist}} + M_{\text{defender}}
```

**NPC vs NPC.** Both sides use passive scores; ties go to the defender. When an off-screen outcome should vary, roll with a seeded RNG (below) so saves stay reproducible.

### Targets

| Difficulty | T | Needed on 2d6 at R = 5 | Chance |
| --- | --- | --- | --- |
| Trivial | 6 | 1 (auto) | 97% |
| Easy | 8 | 3 | 97% |
| Medium | 10 | 5 | 83% |
| Challenging | 12 | 7 | 58% |
| Hard | 14 | 9 | 28% |
| Heroic | 16 | 11 | 8% |
| Legendary | 18 | 13 (double 6 only) | 3% |

### Modifiers (M)

| Source | Value | Applies to |
| --- | --- | --- |
| Opinion of actor | Opinion ÷ 20, rounded (−5 to +5) | Social checks; defender side when negative |
| Value alignment | +2 per strong value (≥ 30) the argument appeals to; −2 per one it offends; cap ±4 | Persuade, Deceive |
| Facet resist | (Facet − 50) ÷ 10 (−5 to +5) | Boldness vs Intimidate; Honesty vs bribes; Greed vs haggling |
| Stress | −1 above 70, −2 above 90 | All checks |
| Mood | −1, 0 or +1 | Social checks |
| Knowledge | +2 if the actor holds a relevant fact or item | Any check where evidence helps |

**Retry rule.** A failed active check locks that option until a relevant rating rises or new knowledge is gained, as in Disco Elysium. A quest-critical check always has a second route through another skill, an item or a cost.

**Determinism.** Seed every roll from `hash(worldSeed, actorId, checkId, attempt)`. Reloading does not reroll, which removes save-scumming and keeps NPC simulation replayable.

## Dialogue and quests from stats

Dialogue options and quests are generated from the NPC's stats and state, then filtered by the player's stats, so the same village plays differently for a brute, a scholar and a merchant.

### Dialogue options

Each conversation node is a set of candidate options with conditions. The core evaluates them in this order:

1. **Gate by opinion.** Below −50 the NPC refuses to talk beyond threats; below 0 they share no rumors; above 50 they volunteer help and secrets.
2. **Passive checks first.** Run the player's passive Insight, Lore and Empathy checks against the node. Each pass adds an inner-voice line ("She's lying about the ledger") and may unlock a new option.
3. **Active options.** Offer every approach whose skill exists: Persuade, Deceive, Intimidate, Trade, plus any skill tagged on the node (Medicine to treat a wound, Lore to cite a law). Show the odds.
4. **Value hooks.** For each of the NPC's values at ±30 or more, add a framing that appeals to it ("Think of your family"); the alignment modifier applies.
5. **Facet flavor.** The NPC's facets pick the reply variant: a high-Temper NPC answers a failed Intimidate with violence, a low-Boldness one with surrender.

Outcomes write back: success or failure adds an opinion memory, may shift mood, and acting against the *player's own* facets adds player stress if you adopt CK3's rule.

### Quest generation

Quests come from unmet needs, conflicts and opportunities in the simulation, so each one has a reason the player can trace.

| Trigger in NPC state | Example quest | Approaches offered |
| --- | --- | --- |
| Food need low, village stock low | Bring grain before winter | Buy (Trade), hunt (Survival), negotiate supplier (Persuade) |
| Income need low, debt to another NPC | Settle a debt dispute | Pay, persuade creditor, find proof the debt is false (Investigate) |
| Opinion ≤ −60 toward a rival | Ruin or reconcile a rival | Sabotage (Stealth), expose (Investigate), broker peace (Empathy) |
| Safety need low, threat nearby | Deal with bandits | Fight (Melee), scare off (Intimidate), hire them (Trade) |
| Purpose need low, high Curiosity | Find a lost text | Explore, research (Lore), buy from collector (Trade) |
| Stress above 70 | Help a breaking NPC | Medicine, Empathy, solve the root need |

Two rules from Fallout keep quests fair: every quest offers at least two approaches using different attributes, and every resolution has consequences in the world (stock, prices, opinions), not only a reward.

Quest rewards draw from the giver's actual wealth and inventory. A poor farmer pays in food or favors; a reward the NPC cannot afford never appears.

## Economy: production, consumption, prices

Each settlement runs a daily tick: NPCs produce from their skills, consume from their needs, and local prices follow days-of-stock; the player's deals are shaded by opposed Trade and opinion inside a fixed band.

### Production (faucet)

Work hours come from Discipline, output from the production skill's rating, capped by available inputs (ore for a smith, seed and land for a farmer).

```latex
h = \operatorname{clamp}\left(6 + \frac{\text{Discipline} - 50}{25},\ 4,\ 8\right)
```

```latex
Q = \text{baseRate} \cdot \left(1 + 0.1\,(R - 5)\right) \cdot \frac{h}{8}
```

A rating-10 smith makes 1.5× a rating-5 smith's output; a lazy rating-5 smith working 4 hours makes half.

### Consumption (drain)

Each need consumes goods daily: Food eats food units; Rest costs rent or upkeep; Purpose consumes tools or materials for professionals; Faith consumes tithes. Items lose condition with use and break at zero. An NPC who cannot buy what a need requires loses satisfaction, which raises stress and spawns quests.

### Local price

Price follows how many days the local stock would last at current consumption, against a target buffer (for example 14 days for food).

```latex
P = P_{\text{base}} \cdot \operatorname{clamp}\left(\sqrt{\frac{d_{\text{target}}}{d_{\text{stock}}}},\ 0.5,\ 3\right)
```

Half the target stock raises price by about 41%; double the target lowers it by about 29%. Shortages are visible and profitable for traders to fix, which pulls goods between settlements.

### Player trades

The merchant takes a margin m on top of (or off) the local price:

```latex
m = \operatorname{clamp}\left(0.20 + \frac{\text{Greed} - 50}{250} - \frac{\text{Opinion}}{500} - 0.02\,(R_{\text{player}} - R_{\text{merchant}}),\ 0.05,\ 0.60\right)
```

- Player buys at P × (1 + m); merchant buys from player at P × (1 − m).
- A haggle is an opposed Trade check; each point of success reduces m by 0.02, failure adds 0.02 and costs 5 opinion. The clamp still holds.
- A merchant buys only if they have cash and local demand; selling ten swords floods the stock and drops P for the next one.
- Faction membership, quests done and bribes act through Opinion, so there is one lever, not five.

This keeps Morrowind's idea (personality and skill shape prices) while fixing its leak: the 5% floor and the merchant's own Trade rating mean no skill level turns barter into a money printer.

## C# reference implementation

The sketch below is dependency-free and deterministic, so it compiles into a WASM game core unchanged; rendering and the LLM gateway only read its outputs.

```csharp
namespace Rpg.Core;

public enum Attr { Might, Agility, Endurance, Wits, Insight, Presence }
public enum Skill {
    Melee, Athletics, Intimidate,      // Might
    Ranged, Stealth, Sleight,          // Agility
    Survival, Labor, Fortitude,        // Endurance
    Lore, Investigate, Craft,          // Wits
    Perception, Empathy, Medicine,     // Insight
    Persuade, Deceive, Trade }         // Presence
public enum Facet { Boldness, Greed, Honesty, Compassion, Sociability, Temper, Discipline, Curiosity }
public enum Value { Law, Tradition, Family, Wealth, Faith, Knowledge, Power, Freedom }
public enum Need  { Food, Rest, Income, Safety, Belonging, Purpose }

public static class Rules
{
    public static Attr Governs(Skill s) => (Attr)((int)s / 3);
}

public sealed record Memory(string Reason, int Delta, int Day, int HalfLifeDays)
{
    public double At(int today) =>
        Delta * Math.Pow(0.5, (today - Day) / (double)HalfLifeDays);
}

public sealed class Character
{
    public required string Id { get; init; }
    public int[] Attributes { get; } = new int[6];   // 1..10
    public int[] Skills     { get; } = new int[18];  // 0..10
    public int[] Facets     { get; } = new int[8];   // 0..100
    public int[] Values     { get; } = new int[8];   // -50..50
    public float[] NeedSat  { get; } = new float[6]; // 0..1
    public float Stress { get; set; }                // 0..100
    public int Mood { get; set; }                    // -1..1
    public Dictionary<string, List<Memory>> Opinions { get; } = new();
    public int Wealth { get; set; }

    public int Rating(Skill s) => Skills[(int)s] + Attributes[(int)Rules.Governs(s)] / 2;
    public int Facet(Facet f) => Facets[(int)f];
    public int Val(Value v) => Values[(int)v];

    public int OpinionOf(string otherId, int today) =>
        Opinions.TryGetValue(otherId, out var m)
            ? Math.Clamp((int)Math.Round(m.Sum(x => x.At(today))), -100, 100)
            : 0;

    public int StressMod => Stress > 90 ? -2 : Stress > 70 ? -1 : 0;
}

/// Deterministic roll: same seed + ids = same result, so reloads don't reroll.
public static class Dice
{
    public static (int a, int b) Roll2d6(ulong worldSeed, string actor, string check, int attempt)
    {
        ulong h = Fnv(worldSeed, $"{actor}|{check}|{attempt}");
        return ((int)(h % 6) + 1, (int)((h / 6) % 6) + 1);
    }
    static ulong Fnv(ulong seed, string s)
    {
        ulong h = 1469598103934665603UL ^ seed;
        foreach (char c in s) { h ^= c; h *= 1099511628211UL; }
        return h;
    }
}

public sealed record CheckResult(bool Success, int Total, int Target, bool Critical);

public static class Checks
{
    public static bool Passive(Character c, Skill s, int target, int mods = 0) =>
        7 + c.Rating(s) + mods + c.StressMod >= target;

    public static CheckResult Active(Character c, Skill s, int target, int mods,
                                     ulong seed, string checkId, int attempt)
    {
        var (a, b) = Dice.Roll2d6(seed, c.Id, checkId, attempt);
        int total = a + b + c.Rating(s) + mods + c.StressMod;
        if (a == 1 && b == 1) return new(false, total, target, true);
        if (a == 6 && b == 6) return new(true, total, target, true);
        return new(total >= target, total, target, false);
    }

    /// Social check against an NPC: target = defender's passive resist.
    public static CheckResult Social(Character actor, Character target, Skill skill,
                                     Value[] appealsTo, Value[] offends,
                                     int today, ulong seed, string checkId, int attempt)
    {
        var (resist, facet) = skill switch
        {
            Skill.Intimidate => (Skill.Fortitude, Facet.Boldness),
            Skill.Deceive    => (Skill.Perception, Facet.Honesty),
            Skill.Trade      => (Skill.Trade, Facet.Greed),
            _                => (Skill.Empathy, Facet.Temper),
        };
        int defMods = (target.Facet(facet) - 50) / 10 + target.StressMod;
        int tgt = 7 + target.Rating(resist) + defMods;

        int align = appealsTo.Count(v => target.Val(v) >= 30) * 2
                  - offends.Count(v => target.Val(v) >= 30) * 2;
        int mods = target.OpinionOf(actor.Id, today) / 20
                 + Math.Clamp(align, -4, 4) + actor.Mood;

        return Active(actor, skill, tgt, mods, seed, checkId, attempt);
    }
}

public static class Pricing
{
    public static double Local(double basePrice, double stock, double dailyUse, double targetDays)
    {
        double days = dailyUse <= 0 ? targetDays * 3 : Math.Max(stock / dailyUse, 0.1);
        return basePrice * Math.Clamp(Math.Sqrt(targetDays / days), 0.5, 3.0);
    }

    public static double Margin(Character merchant, Character player, int today, int haggleShift = 0)
    {
        double m = 0.20
                 + (merchant.Facet(Facet.Greed) - 50) / 250.0
                 - merchant.OpinionOf(player.Id, today) / 500.0
                 - 0.02 * (player.Rating(Skill.Trade) - merchant.Rating(Skill.Trade))
                 - 0.02 * haggleShift;
        return Math.Clamp(m, 0.05, 0.60);
    }

    public static int BuyPrice(double local, double m)  => (int)Math.Ceiling(local * (1 + m));
    public static int SellPrice(double local, double m) => (int)Math.Floor(local * (1 - m));
}

public static class Production
{
    public static double Hours(Character c) =>
        Math.Clamp(6 + (c.Facet(Facet.Discipline) - 50) / 25.0, 4, 8);

    public static double Output(Character c, Skill s, double baseRate, double inputCap) =>
        Math.Min(baseRate * (1 + 0.1 * (c.Rating(s) - 5)) * Hours(c) / 8, inputCap);
}
```

Two extension points matter most. First, add a `QuestGenerator` that scans each NPC's `NeedSat`, opinions under −60 and `Stress` once per day and emits quest records with two or more approach skills. Second, put a `DialogueNode` evaluator in front of `Checks` that runs passives, filters options by opinion gates, and returns a structured result the LLM layer can voice.

## LLM layer

The local LLM behind the ASP.NET gateway voices NPCs and summarizes their memories; it never decides a check, a price, a reward or a quest's existence.

**Borrowed from Generative Agents.** Park et al. give each agent a memory stream of observations, retrieve memories by recency, importance and relevance, and periodically write higher-level reflections back into the stream ([paper](https://arxiv.org/abs/2304.03442/)). Ablations showed each part (observation, planning, reflection) adds to believability. In this design the C# core keeps the memory stream as structured opinion memories and events; the LLM only turns a batch of them into a one-line reflection ("The stranger keeps helping the poor") that is stored as text for future prompts.

**Request flow per line of dialogue:**

1. The core resolves the node: passives, chosen option, check result, opinion change, any quest or price outcome.
2. The core builds a compact prompt: NPC name, profession, facets and values rendered as words ("bold, greedy, values Family strongly"), current mood and stress band, top three relevant memories, the outcome to express, and a length limit.
3. The gateway calls the model and returns text only.
4. The core validates: no numbers, item names or promises that differ from the outcome; on failure it falls back to a templated line.

**Why the split matters.** Saves stay reproducible, a chatty model cannot grant quests or gold, small local models are enough because the task is phrasing rather than reasoning, and the game still runs with the gateway offline using templates. Inner-voice lines from passive checks are a good first target: short, high-flavor, and low-risk if a line is weak.

## Sources

- [ZA/UM devblog: On skill checks](https://discoelysium.com/devblog/2016/09/19/on-skill-checks)
- [Disco Elysium (Wikipedia)](https://en.wikipedia.org/wiki/Disco_Elysium)
- [bg3.wiki: Dice rolls and skill checks](https://bg3.wiki/wiki/Skill_check)
- [EN World: The RPG origins of Fallout, part 2 (GURPS)](https://www.enworld.org/threads/the-rpg-origins-of-fallout-part-2-gurps.663838)
- [Engadget: Fallout, the first modern role-playing game](https://www.engadget.com/2012-03-16-fallout-the-first-modern-role-playing-game.html)
- [UESP: Morrowind Disposition](https://en.m.uesp.net/wiki/Morrowind:Disposition)
- [UESP: Morrowind Commerce](https://pt.uesp.net/wiki/Morrowind:Commerce)
- [Paradox: CK3 Dev Diary 31, stress](https://admin-forum.paradoxplaza.com/forum/developer-diary/ck3-dev-diary-31-a-stressful-situation.1399764/page-2)
- [Adams & Adams: Characterization and Emergent Narrative in Dwarf Fortress](https://wileywiggins.com//documents/dorf/Adams%20-%20Characterization%20and%20Emergent%20Narrative%20in%20Dwarf%20F.pdf)
- [Dwarf Fortress Wiki: Personality facets](https://dwarffortresswiki.org/index.php/DF2014:Personality_facet) and [Needs](https://dwarffortresswiki.org/index.php/Need)
- [AIIDE paper on character personality design](https://ojs.aaai.org/index.php/AIIDE/article/download/12973/12821)
- [Raph Koster: Did players destroy the UO ecology?](https://www.raphkoster.com/?p=46439)
- [Raph Koster: The evolution of UO's economy](https://www.raphkoster.com/?p=16263)
- [Zachary Booth Simpson: The In-game Economics of Ultima Online](https://gwern.net/doc/economics/1999-04-07-simpson-theingameconomicsofultimaonline.html)
- [Park et al.: Generative Agents](https://arxiv.org/abs/2304.03442/)

The proposed model, formulas and code are original design for this doc, not taken from any one source.

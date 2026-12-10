## How to play (slop_apl)

SimC's default Frost priority with a few changes.

**Both:**

1. Frozen Orb
2. Flurry with Brain Freeze
3. Ice Lance at 2 Fingers of Frost
4. Glacial Spike proc, **only below 12 Freezing** (at 12+ Ice Lance first, so the Spike's Freezing isn't wasted at the 20 cap)
5. Ice Lance with Fingers, or at 6+ Freezing (**10+ during Thermal Void**, since that Lance shatters double)
6. Ray of Frost, Flurry, Frostbolt

**AoE (3+ targets), on top:**
- Flurry whenever Freezing is 8 or less, before the Freezing Ice Lance. Flurry spreads Freezing, so Lance cleave shatters more targets.
- Ray of Frost only when Frozen Orb is more than 11s away.

## Policy observations
- ST: Freezing is the whole game. The policy wastes half as much Freezing at the cap (24 vs 51 stacks per fight) and turns it into ~6 more Ice Lances.
- ST: it casts ~7 fewer Flurries per fight and Frostbolts at low Freezing instead. As an APL rule (save Flurry charges) this lost 0.1–0.5% every way it was tried.
- ST: Ice Lance from about 6 Freezing (5 during Splinterstorm, 8 without Permafrost Lances). Same DPS as a flat 6.
- ST: Ray of Frost at low Freezing (~3) and lined up with Bloodlust. Noise as a rule.
- Fingers of Frost Ice Lances always shatter at full stacks and consume no Freezing.
- AoE: the gain is Ice Lance cleave. The policy's cleave hits a target with no Freezing half as often (7 vs 15 per fight), because it Flurries at low Freezing instead of Lancing.
- AoE: Ray of Frost goes out between Orbs, not right before one.
- AoE: hard-cast Glacial Spike (5 Icicles) before Ice Lance below ~13 Freezing. Noise as a rule.

## Still missing
- ST (~1.3%): the policy fits in more Ice Lances by casting fewer Flurries, but no simple Flurry rule copies it.
- AoE (~1.8%): the policy accepts more Freezing overflow (71 vs 44) for more Lance shatters. Brain Freeze timing, Thermal Void and hard-cast Spike rules were noise or worse.

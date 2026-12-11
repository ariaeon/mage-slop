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
Policies retrained on SimC with the 12.2 Frost tier set (Frozen Orb → Void Bolt → Void Comet, which shatters Freezing on every target hit).

- ST: holds a single Fingers of Frost and casts Frostbolt until Thermal Void is up or Freezing is 12+. A Fingers Lance during Thermal Void shatters 12 stacks for free. As an APL rule: noise.
- ST: still ~5 fewer Flurries per fight than our APL (26 vs 30.5), Frostbolt instead. Saving Flurry charges as a rule loses 0.1–0.3%.
- AoE: keeps Freezing near the cap for Void Comet. Ice Lance without Fingers mostly from ~14 Freezing (12 when Orb is close), otherwise Frostbolt or Flurry. Freezing overflow 108 vs our 22, but +6,300 DPS from Comet shatters and bigger Lance cleave shatters.
- AoE: Ray of Frost goes out between Orbs, not right before one.
- Fingers of Frost Lances always shatter at full stacks and spend no Freezing.

## Still missing
- ST (~1.9%): spread over many small things, none of which works as a rule. Over 40 logged fights each, the policy:
  - casts ~5 fewer plain Flurries (8 vs 13), mostly in the few seconds before Frozen Orb;
  - Frostbolts at higher Freezing (8 vs 5) while holding a Fingers of Frost;
  - spends Thermal Void with a Fingers Lance more often (only 2 Thermal Void Lances without Fingers vs 5);
  - wastes ~3 fewer Fingers procs (gained at 2 stacks, mostly from Orb, Glacial Spike and Orb bolts).

  Tried as rules: Flurry only near Orb or at 2 charges, waiting with Thermal Void for 14 Freezing, Lancing 2 Fingers before Orb, Orb only below 2 Fingers, Ray only without Fingers. All within noise (±0.15%).
- AoE (~2.4%): "keep Freezing high for Void Comet". Raising our AoE Lance threshold to 10–18, with or without matching Flurry/Frostbolt rules, lost 0.1–1.9% every time.

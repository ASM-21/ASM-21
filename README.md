# Andrew Morrissey

Engineer in utility interconnection and tariffs. Purdue BSME and MSME, EIT.

**Rules of thumb, tested.** I take numbers people quote and check them against
public data, then try to break my own result before publishing it. Every quoted
number is recomputed in CI, and retractions stay in the record.

Each repo gets one verdict: **Holds**, **Fails**, or **Narrower** than claimed.

### Sites
| Site | What it is |
|---|---|
| [Portfolio](https://asm-21.github.io/ASM/) | Projects, engineering calculators and my MS thesis case study |
| [Blog](https://asm-21.github.io/ASM/blog/) | One tested rule of thumb per post |
| [Research index](https://asm-21.github.io/ASM/research/) | Every research repo below, with its verdict and DOI |
| [Energy systems doctoral program](https://asm-21.github.io/energy-systems-doctoral-program/) | A self-study, doctoral-level curriculum in power systems, electricity markets and policy |
| [Setpoint Athletics](https://setpoint-athletics-website.vercel.app/) | Smart insoles that flag volleyball injury risk |
| [bc-changes](https://asm-21.github.io/bc-changes/) | What changed between Battle Cats game data versions |
| [bc-checklist](https://asm-21.github.io/bc-checklist/) | An offline checklist for a Battle Cats collection |
| [bc-counters](https://asm-21.github.io/bc-counters/) | Battle Cats lineup suggestions with every reason shown |
| [ViewRate privacy](https://viewrate-privacy.vercel.app/) | What the ViewRate YouTube rating extension collects, and what it never does |

### Grid and energy
| Repo | The rule | Verdict |
|---|---|---|
| [queuetax](https://github.com/ASM-21/queuetax) | Order 2023's withdrawal penalty makes queue exits pay their way | Narrower: it covers about 47% of the cost it shifts |
| [blinkrate](https://github.com/ASM-21/blinkrate) | SAIDI ranks utility reliability | Narrower: 40-57% of large utilities change quartile on EIA's other series |
| [screenblind](https://github.com/ASM-21/screenblind) | The 15% screen, average carbon signals and annual net metering are safe shortcuts | Narrower: each misses a population it was never tested on |
| [phantomload](https://github.com/ASM-21/phantomload) | Undelivered demand response is waste | Fails: the 61% gap is real, but it is not waste |
| [saturationpoint](https://github.com/ASM-21/saturationpoint) | A TOU timer eases EV load on feeders | Fails: a single timer makes EV saturation worse |
| [ratinggap](https://github.com/ASM-21/ratinggap) | Static thermal ratings are a safe number for lines and transformers | Narrower: safe mostly because the hot design day covers a calm-night wind assumption |
| [reopt-billcheck](https://github.com/ASM-21/reopt-billcheck) | REopt.jl bills real utility tariffs correctly | Checked by an independent calculator built from the URDB field definitions |

### Other questions
| Repo | The rule | Verdict |
|---|---|---|
| [luckycentury](https://github.com/ASM-21/luckycentury) | The 4% retirement rule is safe | Fails in most of 16 countries; the US margin is inside the noise |
| [vintagerisk](https://github.com/ASM-21/vintagerisk) | Pick the right metro | Fails: when you bought mattered, and no metro signal worked out of sample |
| [revlogid](https://github.com/ASM-21/revlogid) | Anki forgetting curves measure memory | Fails: they measure the scheduler |
| [deadlost](https://github.com/ASM-21/deadlost) | A lost position is lost | Narrower: online players save far more, because over-the-board players resign |
| [twistlab](https://github.com/ASM-21/twistlab) | Published cubing bounds are tight | Fails: the demigod bound overshoots by 35-59% |
| [seventypercent](https://github.com/ASM-21/seventypercent) | When a prediction market says 70%, it happens 70% of the time | Narrower: close on Polymarket, not on Manifold, and longshots are priced too high |

### Tools behind the checks
- [plumbcert](https://github.com/ASM-21/plumbcert): an untrusted solver finds the answer, the Lean 4 kernel re-derives the claim. N-1 screening, tolerance stacks, scheduling, units.
- [olca-contrib](https://github.com/ASM-21/olca-contrib): safer openLCA from Python, with Monte Carlo that cleans up and measured machine energy straight into LCIA.

This is independent personal work, done on my own time. It is not connected to
my employer and uses no employer data, information or resources. Built with
Claude Code; I direct the research and answer for every claim.

[ORCID](https://orcid.org/0009-0004-8758-2687) · [LinkedIn](https://www.linkedin.com/in/asmorrissey)

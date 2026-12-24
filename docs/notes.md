# S.T.I.M. notes

## Balance numbers (approved by Expand, 2026-12-24)

| Value | Easy | Normal | Hard | Type |
|---|---|---|---|---|
| `limit`: total rest boosters can give before they stop working | 70% | 50% | 30% | MCM (preset) |
| `sleep_rate`: tolerance removed per hour slept | 12% | 7.5% | 4% | MCM (preset) |
| Full-strength zone | 14% | 10% | 6% | fixed: 1/5 of `limit` |

Normal = the published defaults of 1.0.x. The `full_zone` slider was removed: at limit 50%, a zone of 0% or 20% changes
four energy drinks by about 1 hour awake, and it could be set above the limit.

What they do in play (calculated from the formula, not measured in game):

| | Easy | Normal | Hard |
|---|---|---|---|
| Effect of energy drinks 1 / 2 / 3 / 4 / 6 | 100 / 98 / 86 / 73 / 53% | 100 / 92 / 73 / 59 / 37% | 98 / 74 / 51 / 35 / 16% |
| Effect of adrenalin, 1st / 2nd | 87 / 45% | 78 / 30% | 60 / 12% |
| Most extra time awake without sleep | 19 h | 14 h | 8 h |
| Sleep that clears full tolerance | 5.8 h | 6.7 h | 7.5 h |

Scale (G.A.M.M.A. Sleep Balance, base GAMMA): sleepiness +360 points per hour awake (10000 = 100%); sleep allowed from
5000; stamina drain above 6250; worst stage from 9000. Energy drink 900 points, adrenalin 4000.
Rest per hour slept: 980 on a map bed, up to 1400 on the best one, so a better bed means shorter sleep and less tolerance
removed. Kept: recovery counts hours only. In profile `Claude Test` no script that changes the rate by bed was found (750).

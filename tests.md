# S.T.I.M. in-game tests (tools\autotest, suite `stim`)

Runner: `tools\autotest\mod\gamedata\scripts\zzz_claude_autotest_stim.script`. Each scenario starts from a fresh load of `claude_test`.
Proof = the mod's own state read through upvalues (tolerance, zone/limit/rate points, mul) plus the sleep script's `get_last_sleep()`,
compared with the runner's own copy of the formula (`x' = W - (W - x) * exp(-n / W)`).

| Scenario | Setup / action | Proof | UNCLEAR when |
|---|---|---|---|
| basics | none | wrapper source = stim_tolerance; stim_rest_0..13 values; defaults table = runner copy; deliver() on 7 inputs; MCM menu 15 entries; 37 eng strings; `[STIM] loaded ... scaling on` | - |
| dose_curve | tol 0, sleepiness 8000 before each, 10 energy drinks, then one at the limit, adrenalin at 0 and 2500 | rest received and tolerance growth = formula (+-1); first dose full; effect falls; 10 doses = one 10x dose; nothing at limit; mul stays 2000 | no booster section |
| floor | energy drink at sleepiness 200 / 0 and tolerance 0; mint at sleepiness 8000 and tolerance 4930 | Rest row, message and measured dose agree; tolerance grows only by rest received; multiplier is not learned from a capped dose | no matching booster |
| sleep | tolerance 3000, `actor_on_sleep` 2 h / 10 h; custom_balance on, MCM rate 20 / 1; 0 h | tolerance - h * rate, floor 0 | - |
| sleep_real (-Isolated) | tol 3000, sleepiness 8000, `ui_sleep_dialog.sleep_forced(3)` | tolerance = 3000 - hours actually slept * 750; next dose follows formula | no actor_on_sleep in 60 s |
| settings | presets easy / normal / hard / an unknown name (= normal); sliders moved with custom_balance off, then on (limit 100 / rate 20, limit 20 / rate 1) | limit / zone / rate points 7000/1400/1200, 5000/1000/750, 3000/600/400; sliders ignored while off, used while on; zone = limit / 5; doses follow formula | - |
| disabled | MCM off, tol 4900 | full dose, tolerance unchanged, no tooltip line; on again -> reduced | - |
| tooltip | cache a section description with tooltip_line 0, switch to 2 and request the same section again; also check modes 1 / 2 / 0 and stat_row on/off | line once before the closing property separator after Apply; no line for non-boosters; correct wording, numbers and Rest value | no matching booster or the footer uses an unsupported layout |
| message | use_message 0/1/2 at tol 0 / 3000, including low sleepiness with only-reduced mode | displayed percentage matches measured rest; only-reduced mode stays quiet when zero tolerance would give the same rest | no booster |
| saveload | 3 doses, save `claude_autotest`, load | same tolerance, loaded line, wrapper still in place, next dose reduced per formula | - |
| no_mcm | every MCM value missing | mod defaults in effect, dose follows formula | - |

For Expand (not automated): how the tooltip line looks under UI Rework / other tooltip mods, the Rest row bars (known: preview bars show the
full value), the center message on screen, Russian text on screen, a dose taken through the inventory with use animations.

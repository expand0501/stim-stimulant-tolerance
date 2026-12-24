# Changelog - S.T.I.M. Stimulant Tolerance Immersion Mod by Expand

- 1.1.2: the sliders appear and disappear as soon as "Custom balance" is clicked, without Apply and reopening the page.
  The Default button resets hidden sliders too. Offline test only (`tools\lua-test\mcm_balance_test.lua`).
- 1.1.1: fix: "Custom balance" turned on after picking Easy or Hard starts from that preset's values; the sliders came
  up with the Normal ones, so the balance changed without a word. Offline test only (`tools\lua-test\mcm_balance_test.lua`).
- 1.1.0: one balance preset, Easy / Normal / Hard (booster rest limit 70 / 50 / 30%, tolerance removed per hour of sleep
  12 / 7.5 / 4%). Normal = the old defaults. The two sliders are hidden until "Custom balance" is on; **sliders changed
  in an earlier version stop counting until it is on**. The full-strength zone slider is gone: the zone is always one
  fifth of the limit (10% on Normal, as before).
  The tooltip line shows only the tolerance, without the item's current effectiveness (the Rest row shows that).
- 1.0.3: show the rest a dose can actually give in the tooltip and Rest row, and report the rest received in the on-use message. Preserve the tooltip line's placement when re-enabling it in MCM. Correct the documentation for the default tolerance recovery rate.
  In-game run 20261205-023830 (2026-12-05, isolated `claude_test` in `Claude Test`, 1.0.3 live link): all six behavior scenarios passed. Startup failed only two stale test-runner version assertions. Zero Lua errors or engine FATALs.
- 1.0.2: tooltip wording: "Stimulant tolerance: 24%, current effectiveness: 60%" / "Толерантность к стимуляторам: 24%,
  текущая эффективность: 60%" (colons instead of dashes, no trailing period).
  Run automatically 2026-11-26 (in-game suite `stim`, profile `Claude Test`, installed zip, save `claude_test`;
  runs 20261126-133740, -134330, -134811): every scenario PASS, no Lua errors. Not yet seen by Expand in game.
- 1.0.1: tooltip line moved into the item's property list (last bullet, before the empty line and blocks of other
  mods such as Quest Item Tooltip). New wording: "Tolerance - 24%, effectiveness - 60%." /
  "Толерантность - 24%, эффективность - 60%." The line still shows the current value (inserted after ui_item's cache).
- 1.0.0: first release version (Expand). Same code as 0.1.1.
- 0.1.1: fix: [STIM] log lines printed raw format codes (`%.0f`, `%d`) instead of numbers, because Anomaly's
  `printf` only fills in `%s`; the mod now formats the text itself. Game files use CRLF line endings. Tested in
  0.1.0 (game log): dose scaling works and matches the formula (energy drink 100% -> 92%, adrenalin 52% -> 19%).
- 0.1.0: first test build. Tolerance from rest really received from boosters, linear effect drop between the
  full-strength zone (10%) and the booster rest limit (50%), sleep removes 7.5% per hour, tooltip line, value in the
  Rest stat row, optional on-screen message.

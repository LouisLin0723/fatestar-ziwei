# Changelog

## Hosted engine - 2026-12-02 (late Zi hour)

No client change; the Skill, MCP tools, and REST parameters are the same. The hosted engine changed:

- **A birth from 23:00 to 23:59 (late Zi hour, 晚子时) now counts as the next day's Zi hour.** The lunar day, the day pillar, and the hour pillar all come from the next day, matching 文墨天机 and most Ziwei software. Before this, the lunar day and day pillar stayed on the birth date while the hour pillar used the next day's Zi hour.
- Example: 1995-03-10 23:30 now gives lunar 二月十一, day pillar 辛丑, hour pillar 戊子, the same as 1995-03-11 00:30. Previously it gave lunar 二月初十 and day pillar 庚子.
- With `--longitude`, the corrected true solar time decides the hour. For example, 23:30 clock time in Chengdu (104.07°E) or Urumqi (87.62°E) is 亥时 of the same day, and 00:30 in Chengdu is the late Zi hour of the previous evening, which now also lands on the clock date.
- Lunar input follows the same rule: lunar 1995-02-10 23:30 gives the same chart as lunar 1995-02-11 00:30.
- Docs: `--hour` notes the late Zi hour rule.

## Hosted engine - 2026-12-01 (patterns)

No client change. The hosted engine's natal pattern list changed:

- **`禄逢两杀` no longer appears on every chart.** Its old condition ("禄存 flanked by 擎羊 and 陀罗") is always true by construction, because 擎羊 and 陀罗 are always placed one palace on either side of 禄存. It now follows the classical note "禄坐空亡又逢空劫杀星": 禄存 or 化禄 sits in a palace that also holds 截路/空亡 and 地空 or 地劫. On a 720-chart sample the hit rate went from 720/720 to 22/720.
- Only the `格局` list is affected; star placement is unchanged.

## Hosted engine - 2026-12-01

No client change; the Skill, MCP tools, and REST parameters are the same. The hosted engine changed:

- **The natal real pillars (`真实出生四柱`) now switch year and month at the exact solar-term moment**, not at the start of the day. The year pillar changes at 立春 and the month pillar at each 节, both compared in Beijing time (UTC+8). Before this, the whole 立春 or 节 day counted as the new year or month, so births earlier that day got the wrong year and month pillar. Example: 2024-02-04 10:00 (立春 was 16:27) is now 癸卯 乙丑, previously 甲辰 丙寅.
- With `--tz` / `timezoneOffset`, the birth clock time is first converted to Beijing time, because a solar term is an astronomical instant; true solar time is not used for this comparison.
- Ziwei placement is unchanged (it uses the lunar year). Only the four-pillar block of the natal output is affected.
- Docs: `--minute` now notes that it also decides the natal year and month pillar on a solar-term day.

## Hosted engine - 2026-11-24

No client change; the Skill, MCP tools, and REST parameters are the same. The hosted engine behind all three changed:

- **Monthly, daily, and hourly Four Transformations now use the real calendar month, day, and hour stem** (the stem of `真实干支`), matching iztro and 文墨天机. Before this, those three levels looked up the transformations from the palace-code stem (`宫位编号`), which agreed with iztro on only about one day in ten. Decade, minor-cycle, annual, and natal transformations are unchanged.
- Cross-checked day by day against iztro 2.5.8 on three charts from 2025-06 to 2028-12, including leap months and the weeks before Chinese New Year: palace positions and transformations all match. The one intended difference is the 庚 stem, where FateStar keeps the San He assignment (化科 天同, 化忌 太阴).
- When no target date is given, "today" is now taken in Beijing time (UTC+8) and resolved from the solar date, so the default daily and hourly levels are also correct in the second half of a leap month.
- The live contract check now asserts that each of the monthly, daily, and hourly levels reports the 化禄 star of its own real stem.
- The live contract check accepts the current hosted server (`fatestar` 3.x), which also exposes account tools next to the three charting tools.
- Docs: `宫位编号` is a palace code only; it is no longer described as the stem used for transformations.

## 2.3.0 - 2026-08-01

- Added native MCP `outputSchema`, behavior annotations, and `structuredContent` while preserving legacy JSON text.
- Added an automated live contract check for the hosted MCP endpoint.
- Added a focused, factual comparison with open-source alternatives.
- Corrected the documented default transit target to the current lunar date plus birth hour.

## 2.2.0 - 2026-08-01

- Consolidated Agent Skill, hosted MCP, and REST API access in one repository.
- Adopted the standard `skills/ziwei-paipan` layout used by GitHub Skill tooling.
- Added one-command installation for Codex, Claude Code, and Cursor.
- Added an official-format `server.json` for MCP Registry validation.
- Added Linux and Windows validation workflows.
- Documented migration from the earlier root-level Skill layout.
- Made paid readings opt-in and removed stale account-storage instructions from the Skill.

## 2.1.0 - 2026-07-30

- Added explicit Skill source attribution for FateStar integration telemetry.
- Shipped synchronized Python, Node.js, PowerShell, and Bash clients.

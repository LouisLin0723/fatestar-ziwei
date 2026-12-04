# Changelog

## Hosted engine - 2026-12-04 (school presets)

No change to the Skill or the REST endpoints `/api/ziwei` and `/api/ziwei/reading`: they still use the default San He rules. The hosted MCP tools changed:

- **`ziwei_chart` and `ziwei_transits` take an optional `school`.** It selects one of 7 presets: `sanhe` (San He, default), `quanshu` (Quan Shu), `zhongzhou_wang` (Zhong Zhou, Wang Ting Zhi), `qintian` (Lu Bin Zhao / Qin Tian Men), `beipai` (Bei Pai), `feixing` (Fei Xing), and `wenmo` (same as 文墨天机's default). An optional `starRules` overrides single items on top of a preset. Leaving both out gives the same chart as before.
- **Every MCP chart states its school** in two new optional output fields: `school` and `ruleCode` (`FS1-` for the default rules, `FS2-` when a school or star rule differs from the default).
- `ziwei_reading` does not take a school.
- The default (San He) Geng-stem Si Hua stays 太阳化禄 / 武曲化权 / 天同化科 / 太阴化忌. This is a modern common reading not found in the classical texts: the Wikisource text of 《紫微斗数全书》 gives 天同化忌 with 太阴化科, and the 葆和堂 edition gives 天相化忌. Other schools differ.

## Hosted engine - 2026-12-02 (rule code, equation of time, 旬空, brightness, patterns)

No client change; the Skill, MCP tools, and REST parameters are the same. The hosted engine changed:

- **New fields `基础.排盘规则码` and `基础.排盘规则`.** A short code such as `FS1-1010` and a plain-text line name the rules the chart was drawn with: the late Zi hour rule, the leap-month split, and whether true solar time was applied. The same birth data under the same code gives the same chart.
- **True solar time now includes the equation of time.** With `--longitude`, the birth time is corrected for longitude and for the equation of time, which moves it by up to about 16 minutes depending on the date. Example: 1990-11-03 08:50 at 120°E with `--tz 8` is now 09:06 true solar time, so the hour pillar is 乙巳 and the life palace is 巳; with the longitude correction alone it stayed in the 辰 hour (甲辰, life palace 午). Without `--longitude` nothing changes.
- **New minor star `旬空` in `杂曜`.** It marks the palace left over in the birth year's ten-day cycle (旬) that matches the year branch's yin or yang. `空亡` is unchanged: it is the 截空 (截路空亡) marker, not 旬空. Cross-checked against iztro on 300 random charts and against 文墨天机 2.5.9.
- **`亮度` is now given only for the 22 stars whose palace-by-palace brightness the 《紫微斗数全书》 records:** the 14 major stars, 文昌, 文曲, 禄存, 天马, 擎羊, 陀罗, 火星, and 铃星. 左辅, 右弼, 天魁, 天钺, 地空, 地劫, and the minor stars no longer carry a `亮度` value; their old values (for example 左辅 and 右弼 temple in all 12 palaces) had no classical source.
- **`格局` now comes from one rule set centered on the life palace.** Each pattern follows its classical definition (in the life palace, in the life and body palaces, or meeting the life palace). An auspicious pattern whose life palace also meets 煞 stars or 化忌 counts as broken and is left out. When two patterns overlap, only the higher one is listed (for example 百官朝拱 over 君臣庆会). Whole-chart structures such as 杀破狼 or 日月反背 are no longer listed as patterns. `星曜` lists the stars that trigger the pattern. On 5,000 sample charts the average went from 4.82 to 0.97 patterns per chart, and no pattern appears on more than 30% of charts (the most common, 机月同梁, on 13%).
- The live contract check now asserts that the canonical chart reports an `FS1-` rule code.
- Docs: `--longitude` notes the equation of time; the README example and the brightness description are updated.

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

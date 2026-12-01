LoL Companion is a personal desktop app (C#/.NET, Windows) used only by me
to prepare better in champion select and review my games afterwards. It
will not be distributed or shared.

Features:
- Champion select assistant: reads my own champion select through the
  League Client API and suggests champions from my champion pool for my
  assigned role, based on visible enemy picks and ally synergy. It only
  suggests; it never picks, bans or locks in automatically.
- Ban suggestions based on the champion I'm hovering or my role.
- Pre-game rune, summoner spell, skill order and build suggestions with
  explanations. These are static and never change during the match.
- Post-game review: tracks my own performance over time (CS/min, gold
  and XP differences, deaths, vision, damage share) and gives improvement
  tips.

Riot API usage:
- account-v1 and summoner-v4 to look up my own account.
- match-v5 for my own match history and timelines.
- champion-mastery-v4 for my own mastery.
- match-v5 for a small sample of public matches to compute aggregated
  matchup and build statistics (no individual player data displayed).

Game integrity:
- No live in-game advice, timers, cooldown tracking or notifications.
- No information that is hidden in game; player names in ranked
  champion select stay anonymized.
- No injection into or memory reading of the game process.
- Data is stored locally on my PC only. Requests respect rate limits.

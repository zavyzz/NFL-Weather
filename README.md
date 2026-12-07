# 🏈 NFL Game Day Weather

Weather doesn't take a day off. Neither should your fantasy lineup.

## What it does

Pulls the NFL schedule and slaps game-day weather on every matchup so you can
figure out which games are going to be miserable.

- 🌡️ Temp, wind, humidity, rain chance
- 📉 Weather at kickoff, halftime, and final whistle
- ⚠️ "Worst Weather" leaderboard (top 3 worst conditions)
- 🏟️ Knows about domes, retractable roofs, and canopies
- ❄️ Actual snowflakes fall when snow is forecast
- 📅 Auto-detects the current week (or pick one)

## Run it

Just open [zavyzz.github.io/NFL-Weather](https://zavyzz.github.io/NFL-Weather/). No install, no setup.

## How it works

| Data | Source |
|------|--------|
| Schedule | ESPN API |
| Weather | Open-Meteo |
| Hosting | GitHub Pages |

No backend. No API keys. No build step. One HTML file.

## Stadium logic

- **Dome** (Detroit, Vegas, Minnesota) → no weather impact
- **Retractable** (Arizona, Atlanta, Dallas, Houston, Indianapolis) → roof
  closes if temp < 40°, wind > 40 mph, or rain ≥ 50%
- **Canopy** (LA Rams, LA Chargers) → rain blocked, wind still counts
- **Open** → full weather impact

## Weather severity scoring

Each outdoor game gets a score (0–9) based on temp, wind, and rain chance.
Higher = worse. The top 3 worst games get the red "Worst Weather" callout.

## That's it

One file, zero dependencies, no server. Just weather and football.   

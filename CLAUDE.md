# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**swishet** is a Waybar custom module that displays live NBA scores on Linux desktop status bars. The project consists of a single bash script (`nba-waybar`) that:

1. Fetches live NBA game data from ESPN's personalized scoreboard API
2. Caches the raw JSON response locally to handle API unavailability
3. Parses the response with jq to extract team abbreviations and scores
4. Formats output as JSON for Waybar consumption (text label + tooltip)

## Architecture & Key Design

**Single-file design:**
- The `nba-waybar` bash script is the entire application
- No build process, configuration files, or dependencies beyond runtime requirements
- Script location: `/home/punkk/Projects/swishet/nba-waybar`

**Data flow:**
```
ESPN API → curl fetch (3s timeout) → jq parse → Waybar JSON output
                                 ↓
                           Cache fallback
```

**Key behaviors:**
- Fetches from: `https://site.web.api.espn.com/apis/personalized/v2/scoreboard/header?sport=basketball&league=nba&region=us&lang=en`
- Cache location: `$XDG_CACHE_HOME/waybar/nba_raw.json` (defaults to `~/.cache/waybar/nba_raw.json`)
- Timeout: 3 seconds (curl --max-time)
- Graceful degradation: Shows cached data if API fails; shows "No data yet" if no cache exists
- Output format: JSON with `text`, `tooltip`, and `class` fields for Waybar

**jq processing highlights:**
- Extracts all events from all sports/leagues in the response
- Iterates through competitors to find home and away teams
- Uses fallback chain for team identifiers: `abbreviation` → `team.abbreviation` → `shortDisplayName` → `team.shortDisplayName`
- Formats tooltip as: `AWAY_ABBR AWAY_SCORE @ HOME_ABBR HOME_SCORE` (one game per line)

## Installation & Setup

Install by copying the script to Waybar's binary directory and making it executable:

```bash
chmod +x ~/.config/waybar/bin/nba_waybar.sh
```

Configure Waybar to use the module in `~/.config/waybar/config` (add custom module with the script path).

## Development Commands

Since this is a bash script with no build/test infrastructure:

- **Run the script:** `./nba-waybar` (outputs Waybar-formatted JSON to stdout)
- **Test with live data:** `./nba-waybar | jq .` (pretty-print JSON output)
- **Test cache behavior:** Inspect `~/.cache/waybar/nba_raw.json` before/after runs
- **Lint the script:** `shellcheck nba-waybar` (if shellcheck is available)

## Runtime Requirements

- **waybar**: The status bar that consumes the module output
- **bash**: Script interpreter (Bourne-Again shell)
- **curl**: HTTP client (with -fsSL flags for silent, secure, show-error)
- **jq**: JSON query/transformation tool (used for both parsing and output generation)

## Common Scenarios & Notes

**Extending the module:**
- To add new leagues: Modify the jq filter to include additional `.sports[].leagues[]`
- To change tooltip format: Adjust the jq string interpolation in the `tooltip=` section
- To add more Waybar fields (e.g., class, alt): Extend the final jq `-cn` output object

**Debugging API responses:**
- Manually test the API: `curl -fsSL 'https://site.web.api.espn.com/apis/personalized/v2/scoreboard/header?sport=basketball&league=nba&region=us&lang=en' | jq .`
- Check if cache is stale: `stat ~/.cache/waybar/nba_raw.json`
- Verify jq filters in isolation: Test filter expressions against cached JSON with `jq '<filter>' < ~/.cache/waybar/nba_raw.json`

**API reliability:**
- The script does not hard-fail on ESPN API errors (see comment on line 9: "dont hard-fail if ESPN doesnt respond")
- Fallback chain ensures the module always produces output if any data exists

# nba-waybar

Waybar custom module that shows `NBA` on the bar and a hover tooltip with team abbreviations + scores (from ESPN’s NBA scoreboard JSON).

## Screenshot

![nba-waybar](./assets/screenshot.png)

## Requirements

- waybar
- bash
- curl
- jq

## Install

Put the script somewhere Waybar can run it, for example:

- `~/.config/waybar/bin/nba_waybar.sh`

Make it executable:

```bash
chmod +x ~/.config/waybar/bin/nba_waybar.sh
```

## 💬 Notes and niceties

- CIFS and other mounts are fine.  
  If MiSTer Remote can see your library and index it, Tater can search and launch it.  

---

## 🧰 Upgrade checklist

- Ensure MiSTer Remote is installed and reachable from your Tater box.  
  Default: `http://IP:8182`  
- In Tater plugin settings, set `MISTER_HOST` and `MISTER_PORT` if you changed defaults.  
- Make sure the Remote index exists for game searching. Trigger reindex via the Remote API if needed.  

---

## ⚡ Quick setup on your MiSTer

# 🕹️ MiSTer Remote Plugin for Tater

Control your **MiSTer FPGA** directly from **Tater** --- launch games,
check what's playing, return to the menu, or grab screenshots.

## 📦 Requirements

-   MiSTer FPGA on your local network\
-   mrext Remote + Search\
-   Tater with MiSTer Remote plugin

## 🛠️ Install MiSTer Remote + Search

1.  Make sure your MiSTer is connected.
2.  Download mrext tools:
    https://github.com/wizzomafizzo/mrext/releases/latest
3.  Copy both scripts into: /media/fat/Scripts/
4.  Run **Search** once to build the database.
5.  Run `remote.sh`.
6.  Open: http://`<your_mister_ip>`{=html}:8182

## ⚙️ Configure in Tater

Host: http://`<your_mister_ip>`{=html} Port: 8182

## 🎮 Example

"Tater, play Mario on MiSTer"

## 🧯 Troubleshooting

gamesdb does not exist → Run Search once.

That’s it!  
Tater can now talk directly to your MiSTer, browse systems, launch games, and grab screenshots like a pro. 

## 🎮 Supported commands (natural language encouraged)

- **play … on …**  
  Example: `play super mario on super nintendo`  
  The plugin chooses the system and game, launches, and confirms.  

- **now_playing**  
  Tells you the game and system currently running, with a breezy line.  

- **go_to_menu**  
  Exits to the MiSTer menu.  

- **screenshot_take**  
  Captures a screenshot and posts it properly for the current platform.  

---

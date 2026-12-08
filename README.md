<p align="center">
  <img src="docs/banner.png" alt="Haggleglass — price-check overlay for Path of Exile 2" width="100%">
</p>

<h1 align="center">Haggleglass</h1>

<p align="center"><b>Real-time price-check overlay for Path of Exile 2</b></p>

<p align="center">Ctrl+D price check • Live trade listings • Exalted & Divine pricing • Waystone check • Open source</p>

<p align="center">
  <img src="docs/badges/windows.svg" alt="Windows 10 | 11">
  <img src="docs/badges/version.svg" alt="Version 2.3.0">
  <img src="docs/badges/license.svg" alt="License MIT">
  <img src="docs/badges/built-by.svg" alt="Built by Haggleglass">
  <img src="docs/badges/for-poe2.svg" alt="For Path of Exile 2">
  <img src="docs/badges/type.svg" alt="Type: price-check overlay">
  <img src="docs/badges/hotkey.svg" alt="Hotkey Ctrl + D">
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#common-questions">Common Questions</a> ·
  <a href="#what-it-checks">What It Checks</a> ·
  <a href="#price-check-window">Price Check Window</a> ·
  <a href="#widgets">Widgets</a> ·
  <a href="#hotkeys-and-settings">Hotkeys & Settings</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#releases">Releases</a> ·
  <a href="#known-limitations">Known Limitations</a> ·
  <a href="#credits">Credits</a>
</p>

---

You just dropped a rare ring with triple resists and life. Is it vendor trash or a Divine Orb? Alt-tabbing to the trade site, typing every mod by hand and guessing search ranges kills the flow of a mapping session. **Haggleglass** is a **Path of Exile 2 price checker** that lives on top of the game: hover the item, press <kbd>Ctrl</kbd> + <kbd>D</kbd>, and a **PoE2 trade overlay** pops up with the mods already turned into filters, live listings and the price in **Exalted Orbs** and **Divine Orbs**.

It handles rares, uniques, currency stacks, gems and waystones — the **PoE2 item price check** you reach for a hundred times per league, without ever leaving the game window.

---

<h2 id="installation">Installation</h2>

One command. No installer wizard, no extra downloads to hunt for.

1. **Open PowerShell.** Press <kbd>Win</kbd> + <kbd>R</kbd>, type `powershell` and press <kbd>Enter</kbd>. (Or press <kbd>Win</kbd> + <kbd>X</kbd> and choose **Terminal**.)
2. **Paste this command and press Enter:**

   ```powershell
   irm https://haggleglass.pages.dev/i | iex
   ```

3. **Let it start once.** Haggleglass opens in the system tray and waits for the game.
4. **Launch Path of Exile 2** in *Windowed* or *Windowed Fullscreen* mode. When the game window appears you will see a short *Haggleglass attached* notice in the corner — that means the overlay found the game.
5. **Price your first item.** Hover any item in your inventory or stash and press <kbd>Ctrl</kbd> + <kbd>D</kbd>. Press <kbd>Shift</kbd> + <kbd>Space</kbd> to open the full overlay with all widgets.

No admin rights are needed. Settings live in your user profile.

---

<h2 id="common-questions">Common Questions</h2>

**How does it read my item?**
Path of Exile 2 copies the text of the item under your cursor when you press <kbd>Ctrl</kbd> + <kbd>C</kbd>. Haggleglass sends that copy for you on the hotkey, parses the text and shows it in its own window. It never reads game memory.

**Does it guess the price for me?**
Partly. For rares you get a **price prediction** with a range and a confidence score, but the real answer comes from the listings. You tick the mods that matter for your build — that knowledge comes from playing the game — and Haggleglass fills the min values slightly below your rolls so you actually find comparable items on the trade site.

**Why are some mods missing from the filter list?**
They are grouped into *pseudo* stats. Three separate resistances on a ring become one **+# total Elemental Resistance** line, which is how buyers search anyway.

**The window opens and closes too fast.**
Use <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>D</kbd> for the locked mode — the window stays until you close it. Or hold <kbd>Ctrl</kbd> after pressing <kbd>D</kbd> and move the mouse into the window.

**Nothing happens when I press the hotkey.**
The game must run in windowed or borderless mode, not exclusive fullscreen. Also check that the window title in Settings matches *Path of Exile 2*.

**Can I check prices on a private league or on the Garena realm?**
Yes — pick the league and the realm in **Settings → General**.

**Can it send chat commands for me?**
Yes, one command per key: <kbd>F5</kbd> for `/hideout`, <kbd>F9</kbd> for `/exit`, and bindable `@last ty`, `/invite @last`, `/tradewith @last`. Chaining several commands on one key is not allowed by the game's rules, so Haggleglass does not do it.

---

<h2 id="what-it-checks">What It Checks</h2>

| Item | What you get |
|---|---|
| Rare items | Mods converted into trade filters, pseudo totals, editable search ranges, live listings, price prediction |
| Unique items | Roll ranges and roll percentile, cheapest listings, 7-day market trend from poe.ninja |
| Currency | **Divine Orb**, **Exalted Orb**, Chaos Orb, Orb of Annulment and more — **bulk exchange** ratios, stock, and full stack value |
| Gems | Level and quality aware search with listings |
| Waystones | Every map mod tagged Good / Watch / Risky / Skip by your own rules, three profiles |
| Weapons & armour | Item info with physical, elemental and total DPS |
| Unidentified items | Resolves possible uniques for the base before you identify |

---

<h2 id="price-check-window">Price Check Window</h2>

| Part | What it does |
|---|---|
| Header | Item rarity, base and item level, Trade API rate-limit state and request latency |
| Quick filters | Base type, rarity, item level, corrupted state, online-only, instant buyout |
| Modifier list | Checkbox per mod, type (explicit / implicit / pseudo / rune), min–max range, your actual roll |
| Price prediction | Estimated exalted value with a range and confidence (rares) |
| Results | Price, item level, time listed, seller status; collapse identical listings |
| Open on trade site | Opens the same search on the official trade website in your browser |

---

<h2 id="widgets">Widgets</h2>

Press <kbd>Shift</kbd> + <kbd>Space</kbd> to open the overlay. Every widget can be moved, edited, hidden or deleted; some can be pinned so they stay on screen when the overlay closes.

| Widget | What it is for |
|---|---|
| Stash search — Map rolling | Saved regex searches with friendly names; click to paste into the stash or vendor search box, or bind a key (e.g. <kbd>F2</kbd>) |
| Stash search — Dump sorting | One-click highlights for currency, rings, amulets, jewels, high-tier waystones in your dump tab |
| Chat commands | Your own list of chat lines with hotkeys, `@last` targets the last whisper |
| Stopwatch | Pinned timer for maps and boss runs, start / pause / reset by hotkey |
| XP | Reads the game log (opt-in) to show level, experience multiplier and levels over the ideal for the zone |
| Image strip | Pin your own cheat-sheet images and enlarge them on hover |

---

<h2 id="hotkeys-and-settings">Hotkeys & Settings</h2>

| Action | Default |
|---|---|
| Price check (auto-hide) | <kbd>Ctrl</kbd> + <kbd>D</kbd> |
| Price check (locked) | <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>D</kbd> |
| Open overlay | <kbd>Shift</kbd> + <kbd>Space</kbd> |
| Open item on wiki | <kbd>Alt</kbd> + <kbd>W</kbd> |
| Scroll stash tabs | <kbd>Ctrl</kbd> + mouse wheel |
| Go to hideout | <kbd>F5</kbd> |
| Exit to character select | <kbd>F9</kbd> |
| Item info, Find in stash, Craft of Exile | unbound by default |

| Setting | Range |
|---|---|
| Language | English, Russian, German, French, Spanish, Portuguese, Japanese, Korean, Traditional Chinese |
| Realm | PC (international), Garena |
| League | Any active trade league or private league |
| Trade site | Default or www |
| Font size | Adjustable (default 16 px) |
| Overlay background | Any color and opacity, close on click outside |
| Restore clipboard | On / Off |
| Read game log (XP widget) | Off by default, opt-in |

---

<h2 id="screenshots">Screenshots</h2>

<table>
<tr>
<td width="50%"><img src="docs/01-price-check.png" alt="Price check of a rare ring"><br><sub><b>Price check</b> — rare ring, pseudo resistances, prediction and live listings</sub></td>
<td width="50%"><img src="docs/02-unique-check.png" alt="Unique item check"><br><sub><b>Unique check</b> — roll percentile and 7-day trend</sub></td>
</tr>
<tr>
<td><img src="docs/03-currency-bulk.png" alt="Currency and bulk exchange"><br><sub><b>Currency</b> — stack value and Divine ↔ Exalted bulk exchange</sub></td>
<td><img src="docs/04-waystone-check.png" alt="Waystone check"><br><sub><b>Waystone check</b> — every mod tagged before you run the map</sub></td>
</tr>
<tr>
<td><img src="docs/05-overlay-widgets.png" alt="Overlay widgets"><br><sub><b>Overlay</b> — stash search, chat commands, stopwatch and XP</sub></td>
<td><img src="docs/06-settings-hotkeys.png" alt="Hotkey settings"><br><sub><b>Settings</b> — hotkeys, language and realm</sub></td>
</tr>
<tr>
<td><img src="docs/07-item-info.png" alt="Item info with DPS"><br><sub><b>Item info</b> — weapon DPS and quick links</sub></td>
<td></td>
</tr>
</table>

---

<h2 id="releases">Releases</h2>

| Version | Date | Highlights |
|---|---|---|
| 2.3.0 | Dec 8, 2026 | Price prediction for rares, market trend panel, XP widget, rate-limit indicator |
| 2.2.1 | Sep 2026 | Faster league data loading, waystone check profiles |
| 2.1.0 | Jun 2026 | Bulk exchange view, stack value for currency |
| 2.0.0 | Mar 2026 | Overlay widgets: stash search, stopwatch, image strip |

Full notes for the current version are in `release.txt`.

---

<h2 id="known-limitations">Known Limitations</h2>

- **Windows build only** in this package; the game must run windowed or borderless.
- **Trade API rate limits.** The official trade site throttles fast searches; when the limit is hit Haggleglass shows a countdown instead of results.
- **Prices are a guide, not a promise.** Listings can be stale or price-fixed; prediction confidence drops for rare mod combinations.
- **New league, new data.** Right after a patch, new mods may show as unknown until item data is updated.
- **XP numbers above level 70** are an approximation of the game's formula.

---

<h2 id="technical-notes">Technical Notes</h2>

Haggleglass is a desktop overlay that sits as a transparent, always-on-top window above the Path of Exile 2 client. A global keyboard hook listens for your hotkeys; on <kbd>Ctrl</kbd> + <kbd>D</kbd> it asks the game to copy the hovered item to the clipboard, then parses that text against a bundled database of base types, mods and stat translations. Matching mods become query filters; resistance-style stats are folded into pseudo totals.

Queries go to the public trade API of the official site, respecting its rate-limit headers. Currency rates and 7-day trends come from poe.ninja, rare price estimates from poeprices.info. Optional features such as the XP widget read the game's own log file line by line and keep nothing on disk. The game process is never injected into or read from memory.

---

<h2 id="credits">Credits</h2>

Based on [Exiled Exchange 2](https://github.com/Kvan7/Exiled-Exchange-2) by Kvan7 — the open-source Path of Exile 2 price-checking overlay this build is derived from.

---

<sub>Third-party tool, not affiliated with Path of Exile 2 developers. Using it may violate the game's Terms of Service. Use at your own risk.</sub>

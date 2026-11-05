<p align="center">
  <a href="https://discord.gg/EV99bgAFqb"><img src="https://img.shields.io/badge/Discord-Join_Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Discord"></a>
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <a href="https://modrinth.com/mod/ig-stack-size-adjuster"><img src="https://img.shields.io/badge/Requires-Stack_Size_Adjuster-orange?style=for-the-badge" alt="Requires Stack Size Adjuster"></a>
  <img src="https://img.shields.io/badge/Environment-Server_&_Client-success?style=for-the-badge" alt="Server & Client">
  <img src="https://img.shields.io/badge/License-GPLv3-green?style=for-the-badge" alt="License GPLv3">
</p>

# 🍲 Stew Stacker Addon

> **"Hearty Meals Made Practical. Stack Mushroom Stews, Rabbit Soups, and Suspicious Stews."**

---

## 📖 Introduction

Minecraft features some of the most charming culinary recipes in gaming: hearty Mushroom Stews, protein-packed Rabbit Stews, Beetroot Soups, and enigmatic Suspicious Stews crafted with wild meadow flowers. Yet almost no survival player ever carries them past the first day. Why? Because bowls of stew cannot stack in vanilla Minecraft. Carrying 5 bowls of rabbit stew consumes 5 precious inventory slots, whereas carrying 64 Cooked Beef takes only one.

**Stew Stacker Addon** revitalizes Minecraft's cozy culinary dishes under the **Instant Gratification** design philosophy. As a dedicated companion addon for **Stack Size Adjuster**, it enables all stews and soups to stack up to **16** (or custom limits up to Integer.MAX_VALUE) in inventories, chests, and containers. With full Suspicious Stew effect preservation, automatic empty bowl recovery, and real-time network sync, stew becomes a premier survival food source.

> [!NOTE]
> **1 Jar 1 Version Policy:** I build **1 dedicated JAR for each Minecraft version** (e.g. 1.20.1, 1.21.1, 1.21.11, 26.1.2, 26.2, 26.3+). Please download the exact build that matches your Minecraft installation.
> 
> **Companion Addon Requirement:** This mod is designed as a companion addon for **Stack Size Adjuster** and requires **Dasik Library** and **Fabric API**. Both the server and connected clients should have the mod installed for seamless GUI and network synchronization.

Part of the **Instant Gratification Collection** — mods designed to streamline your gameplay and respect your time.

---

## ✨ Features

### 🥣 Full Culinary Stacking (Default: 16)
- **All Vanilla Stews Supported:** Mushroom Stew, Rabbit Stew, Beetroot Soup, and Suspicious Stew stack seamlessly up to **16** by default (configurable up to **2,147,483,647**).
- **Suspicious Stew Effect Preservation:** Suspicious stews only stack if they share the exact same underlying potion effect data components (e.g. Regeneration from Oxeye Daisy stacks with Oxeye Daisy, but not with Night Vision from Poppies). Zero loss or mixing of herbal effects!

### 🌲 Smart Empty Bowl Return Mechanics
- Eating a stew from a stack consumes 1 bowl, restores your hunger and saturation, and returns an empty wooden bowl directly to your inventory.
- Returned bowls automatically merge into any existing stack of wooden bowls in your bag. If your inventory is completely full, the empty bowl drops cleanly at your feet.

### 🐄 Mooshroom Milking Convenience
- Right-clicking a Mooshroom or Brown Mooshroom with a stack of empty bowls smoothly milks stew, creating stacked stew bowls directly in your hand.
- Feed small flowers to Brown Mooshrooms and harvest stacks of custom Suspicious Stews for early-game exploration!

### ⚡ Real-Time Network Sync & Container Refresh
- Active stew limits synchronize automatically via custom S2C network payloads (`StewLimitSyncPayload`) when a player joins or when GameRules change.
- Open container and inventory screens immediately refresh with the updated limits without requiring a server reboot.

---

## 📊 Food Efficiency & Nutrition Benchmark

| Dish / Food Item | Hunger Restored | Saturation Value | Vanilla Stack Limit | Modded Stack Limit | Total Hunger per Slot |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Rabbit Stew** | 10 (🍗🍗🍗🍗🍗) | 12.0 | 1 bowl | **16 bowls** | **160 hunger** |
| **Mushroom Stew** | 6 (🍗🍗🍗) | 7.2 | 1 bowl | **16 bowls** | **96 hunger** |
| **Beetroot Soup** | 6 (🍗🍗🍗) | 7.2 | 1 bowl | **16 bowls** | **96 hunger** |
| **Cooked Beef** | 8 (🍗🍗🍗🍗) | 12.8 | 64 steak | **64 steak** | 512 hunger |

---

## ⚙️ Native GameRules & Configuration

Configure stew stack limits dynamically in-game:

| GameRule Key | Type | Default | Valid Range | Description |
| :--- | :---: | :---: | :---: | :--- |
| `stew-stacker-addon:stew_limit` | `Integer` | `16` | `1 – 2,147,483,647` | Maximum stack size for bowls of stew and beetroot soup. |

### 🖥️ In-Game Configuration Screen (ModMenu & YACL)
If **ModMenu** and **YetAnotherConfigLib (YACL)** are installed, you can configure the stew limit directly from the client title screen or mods menu:
- Config file: `config/stew-stacker.json` (acts as baseline defaults for newly generated worlds).

---

## ☕ Support & Creator Community

I am an independent solo developer creating lightweight, vanilla-enhancing mods. If Stew Stacker Addon warms your campfires, consider supporting future development:

<p align="center">
  <a href="https://ko-fi.com/rifaditya"><img src="https://img.shields.io/badge/Ko--fi-Support_on_Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>
  <a href="https://sociabuzz.com/rifaditya"><img src="https://img.shields.io/badge/SocioBuzz-Support_Creator-00A651?style=for-the-badge" alt="Support on SocioBuzz"></a>
  <a href="https://saweria.co/rifaditya"><img src="https://img.shields.io/badge/Saweria-Support_Local-FFA500?style=for-the-badge" alt="Support on Saweria"></a>
</p>

> [!TIP]
> **🇮🇩 Indonesian Local Payment Note:** Indonesian supporters can support my work directly via **Saweria** or **SocioBuzz** using **GoPay, OVO, Dana, QRIS, LinkAja**!

Join my official Discord community for development updates, test builds, and feedback:
- 💬 **Discord Community:** [https://discord.gg/EV99bgAFqb](https://discord.gg/EV99bgAFqb)

---

## 📜 Metadata & Permissions

| Property | Value |
| :--- | :--- |
| **Mod Name** | Stew Stacker Addon |
| **Namespace / Mod ID** | `stew-stacker-addon` |
| **License** | GNU General Public License v3.0 (GPLv3) |
| **Side Safety** | Server & Client (Network Synchronized) |
| **Required Dependencies** | Fabric API, Dasik Library, Stack Size Adjuster |
| **Optional Dependencies** | ModMenu, YetAnotherConfigLib (YACL) |
| **Source Code** | [GitHub Repository](https://github.com/Rifaditya/Instant-Gratification-stew-stacker-addon) |
| **Issue Tracker** | [GitHub Issues](https://github.com/Rifaditya/Instant-Gratification-stew-stacker-addon/issues) |

> [!IMPORTANT]
> **📦 Modpack Permissions & Distribution:**<br>
> You are fully welcome to include this mod in any modpack! The mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading or mirroring the JAR to third-party scraper sites or unauthorized launchers is strictly prohibited.
> <br><br>
> **⚖️ License & Fork Guidelines (No Zero-Change Re-uploads):**<br>
> This project is open-source under the **GNU GPLv3**. You are free to inspect the code, learn from it, and fork it for genuine modifications or substantial feature additions under GPLv3 with proper attribution.<br>
> **Straight 1:1 re-uploads, clone forks without meaningful functional additions, or re-publishing identical builds under different project names are strictly forbidden.**

---

<div align="center">

**Made with ❤️ for the Minecraft community**

*Part of the Instant Gratification Collection*

</div>
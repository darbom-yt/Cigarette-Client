<p align="center">
  <img src="./logo.png" alt="Cigarette Client" width="420">
</p>

<p align="center">
  <b>A free Minecraft client with 44 modules, 6 categories and a fully customizable HUD.</b>
</p>

<p align="center">
  <a href="https://cigaretteclient.vercel.app/">Website</a> ·
  <a href="https://github.com/darbom-yt/Cigarette-Client/releases/latest/download/cigaretteclient.jar">Download</a> ·
  <a href="https://discord.gg/gszYudvVuY">Discord</a>
</p>

---

## About

**Cigarette Client** is a free Minecraft client for **Java Edition 1.21.11**. It brings together combat, inventory, movement, render and world modules in one package, alongside a fully customizable HUD.

With **44 modules**, two interface styles, configurable settings and customizable keybinds, Cigarette Client gives you control over how you play and what you see on screen.

It's completely free to download and use, with no paywalls. Donations are optional and help cover hosting and development.

## Features

### Combat (18 modules)

| Module | Description |
|--------|-------------|
| **AimAssist** | Gently nudges your aim toward nearby targets while attacking. |
| **Aimbot** | Automatically turns your view toward the best nearby target. |
| **AutoClicker** | Clicks at a randomized CPS while your crosshair is on an entity. |
| **Triggerbot** | Automatically attacks when your crosshair is on a valid target. |
| **KillAura** | Attacks the best nearby target. Includes Auto Weapon, Legit Cam and Priority While Moving. |
| **CrystalAura** | Targets enemies, breaks and places end crystals, and places obsidian. Includes self-damage limits and a max-crystals setting. |
| **AnchorAura** | Places, charges and detonates respawn anchors. Includes a max-anchors setting and skips the Nether. |
| **BedAura** | Places and detonates beds, including beds already placed. Includes a max-beds setting. |
| **BowAura** | Automatically shoots with bows and crossbows, predicting arrow drop and target movement. |
| **AutoPearl** | Throws an ender pearl toward the landing position of an enemy's pearl. |
| **AutoMove** | Walks or sprints toward the nearest target. |
| **FakeLag** | Holds your packets and releases them in bursts, so others see you lag and teleport while you move and hit normally. Includes Dynamic and Constant modes, adjustable lag time, flush on attack/hurt and a box showing where the server sees you. |
| **Reach** | Changes your client-side interaction range. |
| **HitSelect** | Cancels weak or wasted attacks. |
| **HitSwap** | Automatically switches to your best sword or axe when attacking. |
| **Velocity** | Reduces incoming knockback. |
| **WTap** | Briefly releases sprint after each hit. |
| **Sprint** | Automatically keeps you sprinting. |

### Inventory (6 modules)

| Module | Description |
|--------|-------------|
| **AutoTotem** | Automatically equips a totem in your offhand when your health is low. |
| **AutoArmor** | Equips the best armor available in your inventory. |
| **AutoHotbar** | Refills hotbar stacks when they run low. |
| **InventoryFill** | Fills empty hotbar slots using items from your inventory. |
| **InventoryManager** | Automatically discards items on your editable junk list. |
| **ChestSteal** | Shift-clicks all items out of chests you open. |

### Utility & Movement (10 modules)

| Module | Description |
|--------|-------------|
| **Fly** | Offers Velocity, Abilities and Glide modes. |
| **BoatFly** | Allows you to fly while riding a boat. |
| **NoFall** | Prevents fall damage. |
| **Parkour** | Automatically jumps at block edges. |
| **Scaffold** | Places blocks beneath you. Includes Normal and Legit styles, with Legit style walking forward while looking backward and crouching only when placing. Also fights nearby enemies. |
| **Clutch** | Places a water bucket just before a big landing and automatically picks it back up. |
| **NoJumpDelay** | Removes the delay between jumps. |
| **FastPlace** | Removes the block-placement delay. |
| **FastUse** | Removes the item-use delay. |
| **Freecam** | Detaches your camera, allowing you to fly around while your player body stays frozen. |

### Render (7 modules)

| Module | Description |
|--------|-------------|
| **ESP** | Highlights entities and storage blocks through walls. |
| **ProjectileESP** | Predicts projectile landing positions, including your own aimed shots. |
| **Xray** | Glass mode makes terrain see-through, while Boxes mode outlines ores. |
| **NameTags** | Displays names, health and distance above nearby entities. |
| **Radar** | Displays a 2D radar on your HUD. |
| **FreeLook** | Provides a free third-person camera without turning your character. |
| **Fullbright** | Provides permanent night vision. |

### World (3 modules)

| Module | Description |
|--------|-------------|
| **BaseFinder** | Scans loaded chunks for player-built structures. |
| **Search** | Highlights selected blocks through terrain. |
| **AutoFish** | Automatically reels in when a fish bites and can recast. |

### HUD

The HUD has a master **Hud** switch and individually toggleable elements.

| Element | Description |
|---------|-------------|
| **Hud** | Master switch, watermark and enabled-modules list. |
| **FPS** | Displays your current FPS. |
| **Coordinates** | Displays your current coordinates. |
| **CPS** | Displays clicks per second. |
| **Clock** | Displays the current time. |
| **Compass** | Displays your direction. |
| **Keystrokes** | Displays your pressed keys. |
| **ArmorStatus** | Displays your equipped armor status. |
| **PotionStatus** | Displays your active potion effects. |

## Interfaces

Cigarette Client includes two interface styles:

- **Vape (ClickGui):** A classic ClickGUI-style interface. Each category opens in its own draggable, collapsible window, and you can have as many open as you like.
- **Window:** A draggable, window-based interface inspired by Corz.

Choose your preferred style in the Settings screen.

## Settings & Customization

The Settings screen includes:

- **Export Config:** Export your current configuration.
- **Import Config:** Import a saved configuration (for example the included `cigaretteclient-legit-preset.json`).
- **Interface Style:** Switch between Vape and Window interfaces.
- **Move & Sprint While GUI Is Open:** Continue moving while using the interface.
- **Edit Thrown Items:** Customize the thrown-items list.

### Presets

`cigaretteclient-legit-preset.json` is a ready-made, conservative preset: tighter ranges, slower and more random delays, and lower aura limits. Import it from **Settings → Import Config**. It only changes module settings (it does not turn modules on or off or change your keybinds). It is a starting point, not a guarantee against any anticheat — test it on servers you own or have permission to use.

### Keybinds

Middle-click any module to assign or change its keybind.

## Installation

1. Download the latest version from the [official website](https://cigaretteclient.vercel.app/) or the [Releases](../../releases) page.
2. Install the client using the appropriate Minecraft/Fabric installation setup.
3. Launch **Minecraft Java Edition 1.21.11**.
4. Open the client menu using **RightShift**.

## Community

Questions, bug reports and suggestions are welcome!

- **Discord:** [Join the community](https://discord.gg/gszYudvVuY)
- **Issues:** [Report a bug or request a feature](../../issues)

## Disclaimer

**Cigarette Client is an independent project. It is not affiliated with, endorsed by, sponsored by, or associated with Mojang Studios, Microsoft, or Minecraft in any way.**

"Minecraft" is a trademark of Mojang Synergies AB. All Minecraft-related names, brands and assets belong to their respective owners.

Many servers do not allow modified clients, and using this software on them can get your account banned. You are responsible for checking and following the rules of every server you play on. Use this client only where it is permitted, such as singleplayer worlds or servers you own or have permission to use it on.

This software is provided **"as is"**, without warranty of any kind. The developers are not responsible for bans, lost accounts or any other damage resulting from its use. **Use at your own risk.**

<p align="center">
  <sub>© 2026 Cigarette Client. All rights reserved.</sub>
</p>

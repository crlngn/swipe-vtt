# Swipe VTT

[![Static Badge](https://img.shields.io/badge/Patreon-carolingian-white?style=for-the-badge&logo=patreon&labelColor=%23000000&color=%238000b3)](https://www.patreon.com/c/carolingiandev)
[![alt-text](https://img.shields.io/badge/-Discord-%235662f6?style=for-the-badge)](https://discord.gg/cAuTaTYda3) 
![GitHub Downloads (specific asset, all releases)](https://img.shields.io/github/downloads/crlngn/swipe-vtt/total?color=2b82fc&label=DOWNLOADS&style=for-the-badge)

A mobile-friendly interface for [Foundry VTT](https://foundryvtt.com/) with touch controls, optimized character sheets, and performance enhancements for phones and tablets. Use it as a second screen companion for easy access to character sheet, roll saves, skills, attacks, update of HP, etc. - but if your PC fails you can play from the phone!

**Note for iPhone users:** While the module works on iOS, iPhones and iPads limit memory used per tab. So if your world is heavy, iOS will reload the page constantly. There's not much I can do about it, but I've added a memory diagnostics for you to check your world. Try to keep everything in compendium whenever possible and optimize scene images. You want the calculation of world memory to not be more than ~400MB. If nothing works, on DnD5e and Pathfinder I've added Standalone mode which works independently of Foundry but doesn't have all Foundry features and requires GM to be online in Foundry for player to roll.

If you log in to Patreon as a GM, all of your players will get access to special features. The GM account needs to have previously logged in and connected to Patreon for the player to access special features.
**Consider supporting the module to keep the lights on.**

https://github.com/user-attachments/assets/7a10110e-a374-44f7-a0b4-386a25cb08b0

https://github.com/user-attachments/assets/0b579978-72c2-4019-af2c-bec1bbb04a22


## Features

### AVAILABLE FOR EVERYONE WITHOUT PATREON

- **Map Touch Controls** - Pan and pinch-zoom navigation on the canvas
- **Token Interaction** - Tap to select, tap again to target, double-tap to open sheets, drag to move, long-press for HUD
- **Quick controls** - quick access to most necessary controls: ruler, remove targets, template drawing, volume and logout
- **Chat Drawer** - Slide-out chat panel optimized for mobile
- **Touch/Mobile Detection** - Automatically enables on mobile devices
- **Portrait/Landscape Support** - Adapts UI to device orientation - on tablets, sheets load as a side drawer
- **Safari Compatibility** - Fixes for iOS Safari quirks (But JB2A videos don't have transparency on iOS, can't work around)
- **Performance adjustments** - Tweaks to improve frame rate and overheating on devices
- **Canvas Freeze** - Enable on low-end devices to help conserve battery and improve performance - canvas remains frozen when unused
- **Image Optimizer** - Compress scene backgrounds and tokens for faster loading
- **Application window resize** - resizes or rescales handouts, journals and other application windows to fit in view
- **Character carousel** - see all characters you have ownership to in the swipable carousel
- **Basic sheet** - tab for basic rolls as well as hp management is free (DnD5e / Daggerheart / PF2e)
- **Canvas Freeze** - Enable on mid to low-end devices to help conserve battery and improve performance - canvas remains frozen when unused
- **Image Optimizer** - Compress scene backgrounds and tokens for faster loading
- **Settings cleaner** - Clean old settings left over by modules you don't use anymore

### FOR MEMBERS OF AMETHYST CLUB

Amethyst Club is the community of supporters. Certain features require a [Patreon](https://www.patreon.com/carolingiandev) membership, but you can choose the amount you want to give.

- **Full Mobile Character Sheets** - Drawer UI with all tabs for supported systems - Inventory, Features, Spells (DnD5e, Daggerheart, PF2e, CoC7e)
- **Combat Section** - Quick access to actions by type and item descriptions (DnD5e)
- **Inventory and Spellbook** - Touch-friendly lists with activation and preparation buttons
- **Spell Template Placer** - Touch-friendly spell template positioning - combine with free module **Flash Token Bar** for auto-targeting

The module has been tested and works well with **Flash Token Bar** and **Carolingian UI**

### Supported Systems
- DnD5e 5.x
- Daggerheart
- PF2e
- Call of Cthulhu 7e
- Vampire / World of Darkness 5e

### Limitations

- JB2a videos have dark background on iPad / iPhone - you can disable them in settings
- Sheet editing is for combat-related things - not character management. Though some basic character management is enabled
- Some modules will not work on phones or not be optimized for them - this is on the module makers, not me.
- Not extensively tested on old or low-end phones - I recommend 4Gb memory minimum for manipulating maps, but if using sheet only or standalone mode, it is less demanding.

## Requirements

- Foundry VTT v13/v14
- [socketlib](https://foundryvtt.com/packages/socketlib) module
- For sheets: D&D 5e System 4.0+ / PF2e / Daggerheart / CoS7e
(you can still use other systems' regular sheets, they simply won't be redesigned for mobile)

## Installation

### From Foundry
1. Open Foundry VTT Setup
2. Go to Add-on Modules
3. Search for "Swipe VTT"
4. Click Install

### Manual Installation
Use this manifest URL:
```
https://github.com/crlngn/swipe-vtt/releases/latest/download/module.json
```

## Usage

- The module automatically activates on mobile devices
- The GM must have connected in the last 7 days for players to use the Amethyst Club features offline

### Touch Gestures
One or two finger pan to move map depends on setting
| Gesture | Action |
|---------|--------|
| Single tap | Select token <-> Target token |
| Double tap | Open character sheet |
| Drag | Move token |
| Long press | Show token HUD |
| One or two finger pan | Move canvas |
| Pinch | Zoom in/out |

## Patreon Activation

1. Join the community on [Patreon](https://www.patreon.com/carolingiandev)
2. In Foundry, open game settings >> Swipe VTT 
3. Connect to Patreon
  - if you are on a **desktop browser** as GM, you can connect to Patreon via Connect to Patreon button
    A popup should appear for you to connect to Patreon and validate your membership
  - if you login on **mobile device or Foundry Desktop App** as GM, the popup above won't work. 
    Instead, use the "Authenticate with Link Code" option to get a code and paste it on the input box
4. Authorize the connection
5. Special features unlock automatically for GM and players

## Support
- [Discord](https://discord.gg/cAuTaTYda3)
- [Patreon Community](https://www.patreon.com/carolingiandev)
- [Report Issues](https://github.com/crlngn/swipe-vtt/issues)

## License

[CC-BY-NC-4.0](https://creativecommons.org/licenses/by-nc/4.0/) - See [LICENSE](LICENSE) for details.

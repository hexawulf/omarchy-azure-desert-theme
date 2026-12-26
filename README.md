<div align="center">

# Azure Desert — 蒼漠澄空

A dark desert theme for [Omarchy Linux](https://omarchy.org/) 4.6, drawn from layered sandstone mesas under a wide cerulean sky. It includes an animated wallpaper and intro, a standalone [Ghostty](https://ghostty.org/) theme, and a pixel-art [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/azure-desert)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-7396BE?style=flat-square&labelColor=28201B)](https://omarchy.org/)
[![Dark theme](https://img.shields.io/badge/Mode-Desert%20Dark-DDA06B?style=flat-square&labelColor=28201B)](#color-palette)
[![WCAG 2.1 checked](https://img.shields.io/badge/WCAG%202.1-AAA%20text-8CA9CA?style=flat-square&labelColor=28201B)](#color-palette)
[![Ghostty theme](https://img.shields.io/badge/Ghostty-Theme-648EBD?style=flat-square&labelColor=28201B)](#ghostty-theme)
[![Fastfetch layout](https://img.shields.io/badge/Fastfetch-Pixel%20Art-C98452?style=flat-square&labelColor=28201B)](#fastfetch-layout)
[![Animated wallpaper](https://img.shields.io/badge/Wallpaper-Animated%20Loop-B67E59?style=flat-square&labelColor=28201B)](#animated-wallpaper-and-intro)
[![MIT License](https://img.shields.io/badge/License-MIT-8E8C8E?style=flat-square&labelColor=28201B)](LICENSE)

</div>

![Azure Desert on a live Omarchy desktop with Neovim, Fastfetch, and btop](screenshots/desktop-hero.png)

## The basin

Wind and dry seasons cut a wide valley into layered red stone. Two flat mesas rise on the east side of the basin. Late-day dusk light catches their upper ledges and turns the sandstone gold and terracotta. Below the cliffs, a dry wash winds past eroded mounds toward grey plateaus on the far horizon.

A deep twilight sky fills the upper view. It shifts from warm amber near the left horizon to deep dusk cerulean overhead. In the foreground, a low rock outcrop casts deep umber shade over the valley floor. That warm shadow sets the dark desktop surfaces, while the dusk sky, sandstone cliffs, and desert flora supply the semantic accents.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### Animated wallpaper and intro

A single small gust of sunlit desert dust rises along the lower-left valley floor, curls through the canyon shadow, and clears completely. The sky, clouds, and eastern mesas stay still. The clip is 8 seconds long, runs at 2560x1440 with no sound, and starts and ends on the exact wallpaper. You can [turn the animated wallpaper off or on](#turn-the-animated-wallpaper-on-or-off) with one command.

![Animated wallpaper and intro preview](screenshots/loop-preview.webp)

### Palette card

![Azure Desert palette card](screenshots/palette.png)

## Turn the animated wallpaper on or off

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a desktop with a GeForce RTX 2080 Ti, the graphics card used about 90 W with the animation and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

## Color palette

Each color comes from region samples of the wallpaper: zenith sky, horizon haze, sunlit caprock, terracotta cliffs, and deep foreground rock shadows. Two midtones (`blue` and `magenta`) receive small lightness adjustments along their sampled OKLCH hue angles so every normal terminal color meets WCAG 2.1 AA.

Primary text reaches 13.13:1 on the base canvas, which passes WCAG 2.1 AAA. Selected text reaches 8.13:1 on the selection background. Every normal ANSI color passes AA (4.5:1) on the canvas and on the bar. Every bright ANSI color passes 3:1.

### Surfaces, text, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main canvas | `#28201B` | `oklch(0.251 0.0154 53.8)` | 1.00:1 | 1.12:1 | Shaded foreground earth |
| `dark_background` | Top bar, recessed panels, and Chromium frame | `#1C1613` | `oklch(0.206 0.0114 48.1)` | 1.12:1 | 1.00:1 | Deepest foreground rock shadow |
| `darker_background` | Scrims and tracks | `#15100D` | `oklch(0.178 0.0104 52.8)` | 1.18:1 | 1.06:1 | Deep rock crevice |
| `lighter_background` | Popups, tooltips, and cards | `#382D26` | `oklch(0.307 0.0203 54.2)` | 1.20:1 | 1.34:1 | Roasted slate-umber ledge |
| `selection` | Selected text and active rows | `#4F4037` | `oklch(0.385 0.0257 52.7)` | 1.62:1 | 1.81:1 | Shadowed sandstone |
| `selection_foreground` | Text on a selection | `#F0E8D8` | `oklch(0.933 0.0230 84.6)` | 13.13:1 | 14.69:1 | Left horizon glow |
| `foreground` | Primary text | `#F0E8D8` | `oklch(0.933 0.0230 84.6)` | 13.13:1 | 14.69:1 | Left horizon glow |
| `bright_foreground` | High-emphasis text | `#E8ECF0` | `oklch(0.941 0.0069 247.9)` | 13.47:1 | 15.07:1 | High sunlit cloud wisp |
| `light_foreground` | Secondary text | `#B4C5D6` | `oklch(0.816 0.0304 248.2)` | 9.06:1 | 10.14:1 | Lower sky gradient |
| `muted` | Comments and dim labels | `#8E8C8E` | `oklch(0.642 0.0037 325.6)` | 4.79:1 | 5.36:1 | Far-left mesa haze |
| `accent` | Focus, active workspace, and icons | `#7396BE` | `oklch(0.662 0.0715 252.2)` | 5.21:1 | 5.82:1 | Upper-mid cerulean sky |
| active border, start | Focused window | `#7396BE` | `oklch(0.662 0.0715 252.2)` | 5.21:1 | 5.82:1 | Luminous sky blue |
| active border, end | Focused window | `#DDA06B` | `oklch(0.753 0.1003 61.4)` | 7.10:1 | 7.94:1 | Sunlit mesa caprock |
| inactive border | Unfocused windows and dividers | `#5A493E` | `oklch(0.420 0.0292 54.6)` | 1.87:1 | 2.09:1 | Weathered sandstone |

### Terminal colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `1` | Red | `#E06C65` | `oklch(0.667 0.1462 25.3)` | 4.95:1 | 5.54:1 | Canyon crimson clay |
| `2` | Green | `#7EB885` | `oklch(0.729 0.0949 147.6)` | 6.92:1 | 7.74:1 | Desert sage |
| `3` | Yellow | `#DDA06B` | `oklch(0.753 0.1003 61.4)` | 7.10:1 | 7.94:1 | Sunlit right mesa ridge |
| `4` | Blue | `#6F9ED4` | `oklch(0.687 0.0950 252.6)` | 5.73:1 | 6.41:1 | Twilight cerulean sky |
| `5` | Magenta | `#C284B8` | `oklch(0.693 0.1026 332.5)` | 5.55:1 | 6.21:1 | Dusk desert violet |
| `6` | Cyan | `#5CB5B2` | `oklch(0.717 0.0857 192.5)` | 6.63:1 | 7.42:1 | Mineral turquoise |
| `8` | Bright black | `#8E8C8E` | `oklch(0.642 0.0037 325.6)` | 4.79:1 | 5.36:1 | Far-left mesa haze |
| `9` | Bright red | `#F08A84` | `oklch(0.741 0.1253 24.1)` | 6.61:1 | 7.39:1 | Bright canyon clay |
| `10` | Bright green | `#9CD1A2` | `oklch(0.811 0.0856 147.7)` | 9.18:1 | 10.27:1 | Pale desert sage |
| `11` | Bright yellow | `#ECC08E` | `oklch(0.835 0.0824 69.9)` | 9.52:1 | 10.65:1 | Sunlit sandstone rim |
| `12` | Bright blue | `#94BCE8` | `oklch(0.782 0.0764 251.2)` | 8.09:1 | 9.05:1 | Bright twilight sky |
| `13` | Bright magenta | `#D8A3CF` | `oklch(0.778 0.0852 332.3)` | 7.66:1 | 8.57:1 | Soft dusk violet |
| `14` | Bright cyan | `#82CFC9` | `oklch(0.803 0.0769 189.4)` | 8.93:1 | 9.98:1 | Pale turquoise mist |
| `orange` | Orange | `#D88C55` | `oklch(0.707 0.1168 55.4)` | 5.94:1 | 6.65:1 | Warm cliff strata |
| `brown` | Brown | `#B08062` | `oklch(0.640 0.0733 53.0)` | 4.65:1 | 5.21:1 | Valley floor sandstone |

In the Ghostty theme, slot `0` is `#382D26` (roasted umber). Slots `7` and `15` are `#F0E8D8` (horizon ivory) and `#E8ECF0` (cloud wisp).

## Install

### Omarchy Marketplace

Copy the install command from the theme page on the [Omarchy Theme Marketplace](https://themes.omarchy.org/). You can also open **Install > Style > Theme** in the Omarchy menu and paste the repository address.

```bash
omarchy theme install https://github.com/hexawulf/omarchy-azure-desert-theme
```

### Direct Git URL

```bash
omarchy-theme-install https://github.com/hexawulf/omarchy-azure-desert-theme
```

Both commands also apply the theme. To select it again later, run `omarchy theme set azure-desert`.

### Marketplace installs and the extras

A Marketplace install checks out the core theme files only. These are `colors.toml`, `backgrounds/`, `preview.png`, `README.md`, and `LICENSE`. The theme is complete with these files, because Omarchy builds all application configs from `colors.toml` and blocks executable files at the repository root.

The Ghostty theme and the Fastfetch layout stay in `extras/` on GitHub. The installer scripts live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras). They also work after a Marketplace install, because they download any files that are missing.

## Extras

Clone the helper scripts first:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

Each script supports `--dry-run` to preview changes without writing files.

### Ghostty theme

The script copies the Ghostty theme and adds an Omarchy hook. The hook selects the matching Ghostty theme whenever you switch themes. The script backs up any existing file before it edits the file.

```bash
./ghostty-theme.sh install azure-desert --dry-run
./ghostty-theme.sh install azure-desert
```

You can also use the theme without Omarchy. Clone this repository and copy the theme file:

```bash
git clone https://github.com/hexawulf/omarchy-azure-desert-theme
mkdir -p ~/.config/ghostty/themes
cp "omarchy-azure-desert-theme/extras/ghostty/Azure Desert" ~/.config/ghostty/themes/
```

Then add this line to `~/.config/ghostty/config`:

```ini
theme = Azure Desert
```

### Fastfetch layout

The layout renders a desert rover robot on sunlit sand under a cerulean sky as 36x32 true-color half-block pixel art. It needs a Nerd Font and a terminal with true color.

```bash
./fastfetch-theme.sh install azure-desert --dry-run
./fastfetch-theme.sh install azure-desert
```

The script saves your existing config as `default.jsonc`. The hook restores that file when you switch to another theme.

#### Compact layout for small screens

The compact layout uses 61 columns and 18 rows. It fits half of a 1366x768 laptop screen.

![Azure Desert compact Fastfetch layout](screenshots/fastfetch-compact.png)

```bash
./fastfetch-theme.sh install azure-desert --compact
```

To return to the full layout, run the same command without `--compact`.

### Intro and animated wallpaper

You do not need to install the intro or the animated wallpaper. Omarchy plays `backgrounds/intros/01-azure-desert.mp4` once at login and on theme switches, then loops `backgrounds/loops/01-azure-desert.mp4`.

To disable all Omarchy intros, run `omarchy theme bg intro disable`. To render an optional zoom intro with `ffmpeg` instead, run `./render-intro.sh azure-desert --res 3840x2160`.

### Remove the extras

```bash
./ghostty-theme.sh uninstall azure-desert
./fastfetch-theme.sh uninstall azure-desert
```

## Files

| Path | Content |
|---|---|
| `colors.toml` | Master Omarchy 4.6 palette |
| `shell.toml` | Colors for the top bar, launcher, menus, notifications, and lock screen |
| `btop.theme` | Colors and sky-to-sandstone gradients for btop |
| `chromium.theme` | Window frame color for Chromium |
| `backgrounds/01-azure-desert.jpeg` | Wallpaper, 2720x1530 |
| `backgrounds/intros/01-azure-desert.mp4` | Dust-gust intro, 2560x1440, 24 fps, 8 seconds |
| `backgrounds/loops/01-azure-desert.mp4` | Animated wallpaper, 2560x1440, 24 fps, 8 seconds |
| `extras/ghostty/Azure Desert` | Standalone Ghostty 16-color theme |
| `extras/fastfetch/` | Full and compact pixel-art Fastfetch layouts |
| `preview.png` | Desktop preview image for the Omarchy Marketplace |
| `screenshots/` | Desktop, coding, workflow, compact Fastfetch, palette card, and loop previews |

## Credits and license

Artwork: `蒼漠澄空 / Azure Desert` (`backgrounds/01-azure-desert.jpeg`).

Google Veo 3.1 generated the 1080p dust-gust motion from this wallpaper. Local Lanczos upscaling and wallpaper-locked compositing produced the final 2560x1440 clip.

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org/), [Ghostty](https://ghostty.org/), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch). Licensed under the [MIT License](LICENSE).

# Supernal

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/supernal)

Supernal is a dark [Omarchy](https://omarchy.org/) theme built around **20 wallpapers**
by [@supernalmystic](https://x.com/supernalmystic), including a set with
[@eternalucis](https://x.com/eternalucis). The palette takes its colours from the
artwork: warm ivory text on black, forest-green surfaces and a window border
that fades from ember to mauve. All 20 backgrounds share one palette, so your
terminal colours stay the same when you switch wallpapers.

[![Supernal on Omarchy: a system monitor and four dark terminal panes with ivory text, crimson meters and a gradient focus border](preview.png)](preview.png)

The [full-size preview](preview.png) is a 2560 × 1440 desktop screenshot with
private terminal details masked. The apps, bar layout and transparency shown
are part of the example desktop, not settings installed by Supernal.

## Install

**Already using Omarchy?** Run this in a terminal. It installs Supernal and
switches to it immediately. **Back up any custom work in
`~/.config/omarchy/themes/supernal/` first:** the installer removes an existing
directory of that name **before** cloning the repository.

```sh
omarchy theme install https://github.com/TyphooN-/omarchy-supernal-theme.git
```

**Here for the artwork?** Browse the [wallpapers and artist credits](#wallpapers-and-artist-credits)
or [explore Omarchy](https://omarchy.org/) to see how themes work across the
Linux desktop. Once you have Omarchy installed, the command above is all you
need. Python and the audit tools are only for checking the palette.

## Choose a wallpaper

Press **Super + Ctrl + W** to open the background picker. Choose any image to
keep the theme and change just the wallpaper. **Super + Ctrl + T** opens the
theme picker, where the theme appears as **Supernal**.

| Task | Command |
| --- | --- |
| Show the active theme | `omarchy theme current` |
| Switch back to Supernal | `omarchy theme set Supernal` |
| Open the background picker | `omarchy background` |
| Cycle to the next background | `omarchy theme bg next` |
| Show the current background name | `omarchy theme bg current` |
| Inspect the active palette and ANSI aliases | `omarchy theme color --all` |

To add personal backgrounds, put them in `~/.config/omarchy/backgrounds/supernal/`.
Omarchy includes them alongside the bundled images without changing the Git clone.
Reapplying the active theme can also advance the background.

## Update an existing Git installation

The installer strips `omarchy-` and `-theme` from the repository name. For a
clean clone of [this repository](https://github.com/TyphooN-/omarchy-supernal-theme),
update just Supernal and reapply it with:

```sh
git -C "$HOME/.config/omarchy/themes/supernal" pull --ff-only &&
  omarchy theme set Supernal
```

`omarchy theme update` pulls updates for **all** eligible Git themes, not
just Supernal. If you have local edits, save them before updating. Edit your
source copy, not `~/.local/state/omarchy/current/theme/`: Omarchy rebuilds
that directory when you apply a theme.

## What the theme changes

Supernal provides [colors.toml](colors.toml), the [backgrounds](backgrounds/)
and the picker preview. Omarchy generates its own configuration files from
the palette. Supernal doesn't install extensions, run hooks, select a font,
or change your window layout, gaps or opacity.

| Component | Behaviour |
| --- | --- |
| Terminals | Omarchy generates colours for Foot, Alacritty, Ghostty and Kitty. The base is pure black, with ivory text and a dark mauve selection. |
| Hyprland | The active border runs from `#d84a3a` to `#c5a4c0` at 45°. The inactive border is `#354036`. |
| Shell and apps | Omarchy uses the palette for the bar, menus, notifications and supported apps such as btop and Neovim. Crimson `red` supplies the shell's urgent colour, distinct from the ember `accent`. |
| Launcher and dock | Choose a set under **Appearance > Icons** or run `omarchy icons list` and `omarchy icons set Papercraft`. Papercraft and Arcade use theme colours. Original keeps the apps' own icons. |
| GTK and Qt | Omarchy 4.6.3 and the tested upstream build use Adwaita icons. The legacy [icons.theme](icons.theme) requests `Yaru-red` for GTK on 4.5.0. It does not install Yaru. |
| Boot and login | Builds with Omarchy's themed splash use `background`, `foreground`, `accent` and `red` for the splash and login colours. Supernal supplies no custom boot artwork. |

The theme uses a single dark palette in `colors.toml`. It doesn't need a
`theme.toml`, custom terminal configuration or Hyprland script. The exact
files Omarchy generates depend on its version.

## Palette

The artwork's blue-violet highlights are split between periwinkle `blue` and
lavender `magenta`. The bright green and cyan are more saturated than their
regular counterparts to pick up the highlights in the ultrawide set.

| ANSI slots | Colour | Regular | Bright |
| --- | --- | --- | --- |
| 0 / 8 | Black / muted | `#000000` | `#829080` |
| 1 / 9 | Red | `#DC143C` | `#ff8a76` |
| 2 / 10 | Green | `#bcd58b` | `#9df9ab` |
| 3 / 11 | Yellow | `#f0cf8a` | `#ffe2a4` |
| 4 / 12 | Blue | `#98a8e8` | `#b6c4f0` |
| 5 / 13 | Magenta | `#cba0e5` | `#e2c6ef` |
| 6 / 14 | Cyan | `#b7dbda` | `#a5edff` |
| 7 / 15 | Foreground | `#fffdf4` | `#fffef6` |

| Other roles | Values, in order |
| --- | --- |
| `accent`, `selection` | `#d84a3a`, `#4a3339` |
| `darker_background`, `dark_background`, `lighter_background` | `#090e0a`, `#0f150f`, `#263829` |
| `dark_foreground`, `light_foreground` | `#a3b1a3`, `#f2eedd` |
| `orange`, `brown` | `#f2a878`, `#c39a7a` |

**Contrast:** On opaque black, ivory text measures **20.61:1** and the ember
accent **4.96:1**. Crimson measures **4.21:1**, below the WCAG AA threshold
of 4.5:1 for normal text. These are colour-pair measurements, not a guarantee
of contrast over a translucent terminal or on every surface.

## Wallpapers and artist credits

**Artwork:** [@supernalmystic](https://x.com/supernalmystic), with
[@eternalucis](https://x.com/eternalucis) on *Surreal Cyborg Virtual Dimensions*.
**Theme and palette:** [TyphooN- (@MarketW1zardry)](https://x.com/MarketW1zardry).

The [20 JPEGs](backgrounds/) retain their source filenames. Sixteen are
2944 × 1648 and four are 3376 × 1440. The links below open the original
posts on X and the individual images in this repository, in post order.

| Source post | Wallpapers |
| --- | --- |
| [Heavy Metal Mecha Babes](https://x.com/supernalmystic/status/2125355583541047391) · ultrawide | [1](backgrounds/HX7HW5-XkAEEvSb.jpg) · [2](backgrounds/HX7HXSwWAAEDFQj.jpg) · [3](backgrounds/HX7HX4IXMAAT3Ac.jpg) · [4](backgrounds/HX7HYbXXAAAaJCd.jpg) |
| [Mecha Musume](https://x.com/supernalmystic/status/2120998040312135964) | [1](backgrounds/HW9MVnVXYAEek3i.jpg) · [2](backgrounds/HW9MWNiXsAA1xNi.jpg) |
| [Surreal Cyborg Virtual Dimensions](https://x.com/supernalmystic/status/2117272712410198362) · with @eternalucis | [1](backgrounds/HWIPz94WkAE_I9k.jpg) · [2](backgrounds/HWIP6pMWIAEu-p7.jpg) · [3](backgrounds/HWIQORIXoAEYvya.jpg) · [4](backgrounds/HWIQQAXXgAAmRf3.jpg) |
| [Acid Mecha Knights](https://x.com/supernalmystic/status/2116335721170554992) | [1](backgrounds/HV66ckTWIAASzON.jpg) · [2](backgrounds/HV66g0BXQAALFyG.jpg) · [3](backgrounds/HV66xhnWYAAmC-Y.jpg) · [4](backgrounds/HV68EhvWgAApYIQ.jpg) |
| [Local AI is the future](https://x.com/supernalmystic/status/2115906238118555695) | [Tree](backgrounds/HV01fe3WMAAb6XX.jpg) |
| [Bio Acid Mecha](https://x.com/supernalmystic/status/2115549467394912416) | [1](backgrounds/HVvwaekW4AEoQdL.jpg) · [2](backgrounds/HVvwyN5XAAEH5xr.jpg) · [3](backgrounds/HVvwzwgXIAAd8_E.jpg) · [4](backgrounds/HVvw0XqWIAAaGVr.jpg) |
| [Shout out to @neet5tar](https://x.com/supernalmystic/status/2112532046216134680) | [Portrait](backgrounds/HVE4oTOX0AAtg9d.jpg) |

## Compatibility and verification

Headless install and reapply checks passed on Omarchy
[4.6.3](https://github.com/omacom/omarchy/releases/tag/v4.6.3) and
[quattro at 254cd5931](https://github.com/omacom/omarchy/commit/254cd5931c0eb2f4b3c36e55180b3d3370114e3d).
They covered template rendering, the 16 ANSI slots, Foot configuration,
Hyprland borders, the picker preview, all 20 backgrounds and wallpaper
rotation. These checks did not change a live desktop or test a boot cycle.

The [palette assessment](docs/palette-assessment.md) compares the palette
against every wallpaper. With the revised bright green and cyan, the mean
share of pixels classified as chromatic but unmatched fell from **2.59% to
2.09%** across all 20 images, and from **3.40% to 1.46%** on the four
ultrawides. Each image has equal weight. The audit compares hue and chroma
in the OKLab *a–b* plane; it allows lightness to differ for readability.

To reproduce the measurements and run the tests, use a full checkout with
Python 3.11+, NumPy and Pillow. From the repository root:

```sh
python3 -B tools/palette_audit.py \
  --new HX7HW5-XkAEEvSb.jpg --new HX7HX4IXMAAT3Ac.jpg \
  --new HX7HXSwWAAEDFQj.jpg --new HX7HYbXXAAAaJCd.jpg \
  --check docs/palette-assessment.md
python3 -B -m unittest discover -s tests -v
```

`--new` identifies the four ultrawides for the comparison. `--check` compares
the results with the generated section of the assessment without rewriting it.

## License

The theme configuration and audit code are licensed under
[GPL-3.0-or-later](LICENSE). The wallpapers are included with permission
from the credited artists. The software licence does not extend to their
artwork. Contact the artists about other uses.

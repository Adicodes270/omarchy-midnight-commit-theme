# Midnight Commit

A dark, late-night coding theme for [Omarchy](https://omarchy.org): deep indigo, periwinkle highlights and small amber lights. It comes with its own intro animation and screensaver.

![Preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/Adicodes270/omarchy-midnight-commit-theme.git
```

## Intro animation

Switching to the theme types `git checkout midnight-commit`, then the camera dives into the blinking cursor, which opens up onto the wallpaper. It takes about 3.4 seconds, and each wallpaper has its own clip.

![Intro](extras/intro.gif)

Turn intros off, for every theme, with `omarchy theme bg intro disable`.

## Screensaver (optional)

Omarchy doesn't switch screensavers with themes, so this part needs a small hook. Read [the script](extras/20-theme-screensaver) first, then install it and apply the theme again:

```bash
omarchy hook install theme-set ~/.config/omarchy/themes/midnight-commit/extras/20-theme-screensaver
omarchy theme set "Midnight Commit"
```

While the theme is active, the hook uses `screensaver.txt` as the screensaver art. If your idle screensaver is off, it also turns it on after 2.5 minutes. Your own art and setting come back when you switch to another theme.

To remove it, switch to another theme first, then:

```bash
rm ~/.config/omarchy/hooks/theme-set.d/20-theme-screensaver
```

## Colors

| Role | Color |
|------|-------|
| Background | `#0b0a1a` |
| Foreground | `#dcd6f7` |
| Accent | `#9a8cff` |
| Red | `#f2708b` |
| Yellow | `#f0bd6a` |
| Green (teal) | `#6fc0c4` |
| Cyan | `#7cc7ee` |
| Blue | `#7f95f7` |
| Magenta | `#cf8ff0` |

## Wallpaper credits

The wallpapers belong to their artists, and the intro clips are made from them. If one is yours and you want it credited differently or removed, please open an issue.

- `1-night-shift`: from [Robot Dave on Behance](https://www.behance.net/gallery/234186439/Robot-Dave), tagged Alostraz, via [Wallhaven](https://wallhaven.cc/w/jel1jq)
- `2-last-monitor`: tagged Cornelius Dämmrich, via [Wallhaven](https://wallhaven.cc/w/1kxowv)
- `3-space-debugger`: artist unknown, via [Wallhaven](https://wallhaven.cc/w/neljwr)

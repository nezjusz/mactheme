<div align="center">

# mactheme

**macOS-style window borders and buttons for GNOME. Nothing else.**

Based on [**WhiteSur**](https://github.com/vinceliuice/WhiteSur-gtk-theme) by [vinceliuice](https://github.com/vinceliuice)

![GTK 3](https://img.shields.io/badge/GTK-3-4a86cf?style=flat-square)
![GTK 4](https://img.shields.io/badge/GTK-4-4a86cf?style=flat-square)
![Plain CSS](https://img.shields.io/badge/plain-CSS-28d33f?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-fdc92d?style=flat-square)

<img src="docs/preview.png" alt="Light and dark windows with red, yellow and green buttons on the left" width="900">

</div>

## What it is

A tiny cut-down version of [WhiteSur](https://github.com/vinceliuice/WhiteSur-gtk-theme). It keeps the window borders, shadows and red, yellow and green buttons, and leaves the rest of each app in GNOME's default style.

- **Small:** under 400 lines of CSS, plus the button images
- **No build step:** no Sass, no packages, no `sudo`
- **Light and dark** versions
- **Chrome** spacing included, when its theme is set to GTK

## Install

**1. Get the theme**

```bash
git clone https://github.com/nezjusz/mactheme.git ~/.local/share/themes/mactheme
```

**2. Apply it to GTK 3 apps**

```bash
gsettings set org.gnome.desktop.interface gtk-theme mactheme
```

**3. Apply it to newer GNOME apps (GTK 4 / libadwaita)**

These apps ignore the theme setting, so they need a line in `~/.config/gtk-4.0/gtk.css`. If you already have that file, add the line at the very top instead of running this:

```bash
mkdir -p ~/.config/gtk-4.0
echo '@import url("../../.local/share/themes/mactheme/gtk-4.0/window-dark.css");' > ~/.config/gtk-4.0/gtk.css
```

For the light version, use `window.css` instead of `window-dark.css`.

**4. Move the buttons to the left** (optional)

```bash
gsettings set org.gnome.desktop.wm.preferences button-layout 'close,minimize,maximize:appmenu'
```

Then reopen your apps, or log out and back in.

## Customize

Edit `window.css` (light) or `window-dark.css` (dark), then reopen the app.

| To change | Where |
|---|---|
| Gap beside the buttons, newer apps | `padding: 0 13px` in `gtk-4.0/` |
| Gap beside the buttons, GTK 3 apps | `padding: 0 7px` in `gtk-3.0/` |
| Gap beside the buttons, Chrome | `padding: 0 14px` near the end of the file |
| Gap before the app icon, Chrome web apps | `margin-right: 8px` on the last line |
| Corner rounding | `border-radius: 12px` |
| Button images | `windows-assets/` |

## Good to know

- Made on GNOME 48 (Debian 13). Other versions are untested.
- Newer apps don't switch between light and dark on their own; they use whichever file you import.
- GTK 3 windows are only rounded at the top.
- Flatpak apps are sandboxed and probably won't pick it up.
- Apps that draw their own title bars, such as Discord, may ignore it.

## Uninstall

```bash
gsettings reset org.gnome.desktop.interface gtk-theme
gsettings reset org.gnome.desktop.wm.preferences button-layout
rm -rf ~/.local/share/themes/mactheme
```

Then remove the `@import` line from `~/.config/gtk-4.0/gtk.css`.

## Credits

All of the design work comes from **[WhiteSur](https://github.com/vinceliuice/WhiteSur-gtk-theme)** by **[vinceliuice](https://github.com/vinceliuice)** and its contributors. The button images are theirs, unchanged, and the colors, shadows and corner rounding come from their source. mactheme only cuts it down to the window borders and buttons.

If you want the complete macOS look, use WhiteSur itself, and consider giving it a star.

## License

[MIT](COPYING), the same as WhiteSur, with the original copyright notice kept.

Not affiliated with Apple.

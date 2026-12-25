# Roundmoled Classic

A black AMOLED theme for Discord with rounded panels and macOS-style window buttons.

![Roundmoled Classic on a sample layout](assets/preview.png)

*The picture is a sample layout rendered with the theme's CSS. It is not a Discord screenshot.*

The original [Roundmoled](https://github.com/tiredmala/Roundmoled) by tiredmala was last updated in March 2022, and Discord has renamed its interface classes since then, so it no longer works. This theme brings the look back. It runs on top of [midnight](https://github.com/refact0r/midnight-discord) by refact0r, which is still updated.

## What it changes

- Panels are pure black (`#000000`) with 18px corners. The space between them is `#0b0b0b`.
- Selected channels and server folders are dark gray instead of blue.
- The window buttons are three dots in the top right corner: green maximizes, yellow minimizes, red closes. Icons show up on hover.
- The back and forward arrows in the top left corner are hidden.
- The Discord window can have rounded corners too (see below, this one needs a setting).

## Install

You need a Discord client that loads CSS themes, such as [Equicord](https://github.com/Equicord/Equicord), [Vencord](https://github.com/Vendicated/Vencord) or BetterDiscord. The theme was made for Equicord on Windows 11. I haven't tried the others.

1. Download `roundmoled-classic.theme.css`.
2. In Discord, open Settings > Themes and open the themes folder.
3. Put the file there and turn the theme on.
4. Turn off your other themes, then press Ctrl+R.

The theme loads midnight from `refact0r.github.io`, so it needs an internet connection.

## Rounded window corners

Windows 11 already rounds windows a little. To get the 18px corners from this theme:

1. Turn on **Enable Window Transparency** in the Equicord or Vencord settings.
2. Set **Background Material** to None if you have that option.
3. Quit Discord from the tray and start it again.

With this setting on, Windows won't let you resize the Discord window or snap it to the screen edges. If you'd rather keep that, leave the setting off and delete the last part of the file, starting from the comment `rounded corners of the Discord window itself`.

Corners turn square when the window is maximized. The theme works this out from the monitor width, and the common widths are listed at the end of the file. If yours stay round, add your width to that list. With Windows scaling, divide first: 2560 at 150% is 1707.

## Settings

Open the file in any text editor and change these values:

| Variable | Default | What it does |
| --- | --- | --- |
| `--gap` | `12px` | space between panels |
| `--radius-lg` | `18px` | panel corners |
| `--window-control-size` | `10px` | size of the window dots |
| `--active` | `rgba(255, 255, 255, 0.075)` | selected channel |
| `--hover` | `rgba(255, 255, 255, 0.04)` | hovered items and server folders |
| `--bg-4` | `#000000` | panel color |
| `--app-frame-background` and `--bg-3` | `#0b0b0b` | color between panels |
| `--window-radius` | `18px` | window corners |

The rest of the options come from midnight and are explained in the comments inside the file.

## If something breaks

Discord renames its classes from time to time. The panels and colors come from midnight and get fixed there. The window dots, the hidden arrows and the window corners are in this file, so please open an issue with a screenshot if one of them stops working.

## Credits

- [midnight](https://github.com/refact0r/midnight-discord) by refact0r (MIT), the base of this theme
- [Roundmoled](https://github.com/tiredmala/Roundmoled) by tiredmala, the original look. No code from it is used here.

This is an unofficial theme. It is not affiliated with Discord, and Discord's terms of service don't allow modified clients, so use it at your own risk.

## License

[MIT](LICENSE)

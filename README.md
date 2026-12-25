# Azimuth

A calm, modern theme for the [Playnite](https://playnite.link) desktop client, in dark, light or following Windows, with a matching dark theme for Fullscreen mode.

Azimuth brings the look of [Meridian for Steam](https://github.com/Sampong-Starluck/Meridian) to Playnite: neutral surfaces, hairline borders, one accent color and the page as a rounded card inside the window.

![The library with covers in a grid, the sidebar on the left and the game panel on the right](screenshots/library.png)

## Features

- **Dark, light or follow Windows.** The desktop theme uses your Windows app mode when Playnite starts.
- **Saved filters in the sidebar.** Your filter presets sit in a folder under Library, one click away.
- **Clear game pages.** Large artwork, one filled Play button, your play time and score beside it, and the details in a simple list.
- **Matching windows.** Menus, dialogs, Settings, Add-ons, search and statistics use the same colors and corners.
- **Made for the couch too.** Azimuth Fullscreen has large covers, clear focus rings and controller button hints.
- **Six accent colors.** Blue by default, or purple, green, orange, pink or red with the Theme Options extension.

## Screenshots

| | |
| --- | --- |
| ![A game page in light mode](screenshots/game-page-light.png)<br>Game page, light mode | ![A game page with the orange accent](screenshots/accent-orange.png)<br>Game page, orange accent |
| ![The library in Fullscreen mode](screenshots/fullscreen-library.png)<br>Fullscreen library | ![A game page in Fullscreen mode](screenshots/fullscreen-game-page.png)<br>Fullscreen game page |

The games in the screenshots are made up.

## Requirements

- Playnite 10
- Optional: the [Theme Options](https://github.com/ashpynov/ThemeOptions) extension, to change the colors
- Optional: the [Geist](https://vercel.com/font) font. Without it, the theme uses Segoe UI

## Install

There are two themes: `Azimuth` for the desktop window and `Azimuth_Fullscreen` for Fullscreen mode. Install one or both.

### 1. Download

On the GitHub page, choose **Code > Download ZIP**, then extract the ZIP file. You can also clone the repository with Git.

### 2. Copy the theme folders

Close Playnite first. Then copy the folders in one of these ways.

**In File Explorer:** press <kbd>Win</kbd> + <kbd>R</kbd>, enter `%AppData%\Playnite`, and open the `Themes` folder. Copy each theme to its place, and create any folder that's missing:

| Copy this folder | Into |
| --- | --- |
| `Azimuth` | `%AppData%\Playnite\Themes\Desktop` |
| `Azimuth_Fullscreen` | `%AppData%\Playnite\Themes\Fullscreen` |

**In PowerShell:** open a terminal in the extracted folder, the one that holds `Azimuth` and `Azimuth_Fullscreen`, and run:

```ps1
$themes = "$env:APPDATA\Playnite\Themes"
New-Item -ItemType Directory -Force "$themes\Desktop", "$themes\Fullscreen" | Out-Null
Copy-Item Azimuth "$themes\Desktop" -Recurse -Force
Copy-Item Azimuth_Fullscreen "$themes\Fullscreen" -Recurse -Force
```

If you use portable Playnite, use the `Themes` folder inside Playnite's own folder instead.

The files should end up like this, with `theme.yaml` directly inside each theme folder:

```text
Themes
├── Desktop
│   └── Azimuth
│       └── theme.yaml
└── Fullscreen
    └── Azimuth_Fullscreen
        └── theme.yaml
```

### 3. Choose the theme

1. Start Playnite.
2. **Desktop:** open Settings > Appearance > General and set Theme to **Azimuth**.
3. **Fullscreen:** switch to Fullscreen mode, open the main menu, then Settings > Visuals, and set Theme to **Azimuth Fullscreen**.
4. Restart Playnite when asked.

### 4. Add the color options (optional)

1. In desktop mode, open the Playnite menu and choose **Add-ons…**
2. Go to **Browse > Generic**, find **Theme Options** and choose **Install**.
3. Save and restart Playnite.

See [Options](#options) for what you can change.

### Update

Close Playnite, delete the old theme folders, copy the new ones in the same way, and start Playnite again.

### Uninstall

Choose another theme in Playnite's settings, close Playnite, and delete the `Azimuth` and `Azimuth_Fullscreen` folders.

## Options

These need the [Theme Options](https://github.com/ashpynov/ThemeOptions) extension. Without it, the theme uses the defaults.

- **Desktop:** Add-ons… > Extensions settings, click the arrow next to **Generic**, then choose **Theme Options**. The page can open on **Azimuth Fullscreen**; pick **Azimuth** in the list at the top to see both desktop options.
- **Fullscreen:** main menu > Settings > Theme Options

| Option | Choices | Default | Works in |
| --- | --- | --- | --- |
| **Accent colour** | Blue, purple, green, orange, pink, red. Light mode uses a darker shade of the same color, so text stays readable. | Blue | Desktop and Fullscreen |
| **Dark or light** | Follow Windows, always dark, always light | Follow Windows | Desktop |

## Good to know

- **Changing the Windows mode:** the desktop theme reads it at startup. Restart Playnite after you switch Windows between dark and light.
- **Fullscreen is always dark**, since it's made for a TV across the room.
- **Fullscreen covers:** Playnite's Layout settings (columns, rows and spacing) decide how large the covers are.
- **Language:** the themes use Playnite's own translations. Only the Fullscreen hints "Select", "Previous game" and "Next game" are always in English.
- **If Playnite doesn't start properly with the theme:** close Playnite, remove the theme folder and start it again. It goes back to the default theme.

This is an early version (0.1.0). If something looks wrong, please open an issue with a screenshot.

## Files

Both themes follow the folder layout of Playnite's default theme.

| Path | What it holds |
| --- | --- |
| `Constants.xaml` | Every color, corner radius, font and text size. Start here to change the look |
| `Media.xaml` | Icons |
| `DefaultControls/` | Buttons, text boxes, check boxes, lists and other basic controls |
| `CustomControls/`, `DerivedStyles/` | Playnite's own controls, covers and list items |
| `Views/` | The screens: library, game page, sidebar, filters, menus and more |
| `Options/`, `options.yaml` | The choices for the Theme Options extension |

## Credits

- Design based on [Meridian for Steam](https://github.com/Sampong-Starluck/Meridian).
- Built on the default themes of [Playnite](https://github.com/JosefNemec/Playnite) by Josef Nemec.

## License

[MIT](LICENSE). Azimuth includes code from Playnite's default themes, which are also under the MIT license.

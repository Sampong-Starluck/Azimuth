# Azimuth

A calm, modern theme for the [Playnite](https://playnite.link) desktop client, in dark, light or following Windows, with a matching dark theme for Fullscreen mode.

Azimuth brings the look of [Meridian for Steam](https://github.com/Sampong-Starluck/Meridian) to Playnite: neutral surfaces, hairline borders, one accent color, and the artwork of the selected game behind it all.

![The library with covers in a grid, the sidebar on the left and the game panel on the right](screenshots/library.png)

## Features

- **Dark, light or follow Windows.** The desktop theme uses your Windows app mode when Playnite starts.
- **Saved filters in the sidebar.** Your filter presets sit in a Library folder that you can open and close.
- **Artwork that fills the window.** In dark mode, the selected game's artwork lies behind the whole window, with the whole cover, never cropped, in front of it. Prefer cards? One option puts the artwork back in a frame, which is also how light mode looks.
- **Clear game pages.** One filled Play button with your play time and score beside it, then the description and details on their own cards.
- **A game panel that slides in.** In the grid, select a game to see its artwork and details beside the covers. Close it to give the covers the full width.
- **Matching windows.** Menus, dialogs, Settings, Add-ons, search and statistics use the same colors and corners.
- **Made for the couch too.** In Azimuth Fullscreen, the selected game's artwork fills the screen, with its name and facts beside large covers, with clear focus rings and controller button hints.
- **Yours to change.** Accent color, background, font, corners, sizes and what the sidebar shows, all with the Theme Options extension. See [Options](#options).

## Screenshots

| | |
| --- | --- |
| ![A game page in light mode](screenshots/game-page-light.png)<br>Game page, light mode | ![A game page with the orange accent](screenshots/accent-orange.png)<br>Game page, orange accent |
| ![The library in Fullscreen mode](screenshots/fullscreen-library.png)<br>Fullscreen library | ![A game page in Fullscreen mode](screenshots/fullscreen-game-page.png)<br>Fullscreen game page |
| ![The library as a list](screenshots/list-view.png)<br>List view | |

The games in the screenshots are made up.

## Requirements

- Playnite 10
- Optional: the [Theme Options](https://github.com/ashpynov/ThemeOptions) extension, to change the colors, font, corners, sizes and more
- Optional: the [Geist](https://vercel.com/font) font, installed in Windows. Without it, the themes use Segoe UI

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

### 4. Add the theme options (optional)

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

- **Desktop:** Add-ons… > Extensions settings, click the arrow next to **Generic**, then choose **Theme Options**. The page can open on **Azimuth Fullscreen**; pick **Azimuth** in the list at the top to see the desktop options.
- **Fullscreen:** main menu > Settings > Theme Options

Most changes show as soon as you save them. Restart Playnite after you change **Corners** on the desktop, or if something still has the old look.

### Colors, font and corners

| Option | Choices | Default | Works in |
| --- | --- | --- | --- |
| **Accent colour** | Blue, purple, green, orange, pink, red. Light mode uses a darker shade of the same color, so text stays readable. | Blue | Desktop and Fullscreen |
| **Dark or light** | Follow Windows, always dark, always light | Follow Windows | Desktop |
| **Background in dark mode** (desktop)<br>**Background** (Fullscreen) | Near black, or black for OLED screens | Near black | Desktop and Fullscreen |
| **Font** | Geist, Segoe UI. The desktop can also use the font in Playnite's settings. | Geist | Desktop and Fullscreen |
| **Corners** | Round, slightly round, square | Round | Desktop and Fullscreen |

### Desktop layout

| Option | Choices | Default |
| --- | --- | --- |
| **Artwork fills the window (dark mode)** | On, off. When it's off, the artwork is a framed picture and every part of the page is a card, as in light mode. | On |
| **Sidebar width** | 200 to 340 | 236 |
| **Artwork height on the game page (%)** | 40 to 75% of the visible page | 54 |
| **Cover height on the game page** | 200 to 400 | 300 |
| **Artwork height in the game panel** | 140 to 320 | 208 |
| **Slide the game panel in and out** | On, off | On |
| **Open the Library folder when Playnite starts** | On, off | On |
| **Show Add Game in the sidebar** | On, off | On |
| **Show Switch to Fullscreen Mode in the sidebar** | On, off | On |
| **Show Statistics and extension buttons in the sidebar** | On, off | On |

Settings always stays in the sidebar.

### Fullscreen layout

| Option | Choices | Default |
| --- | --- | --- |
| **Artwork fills the screen** | On, off. When it's off, the artwork is a framed picture. | On |
| **Show the selected game beside the covers** | On, off. When it's off, the covers use the full width. | On |
| **Show the button hints at the bottom** | On, off | On |
| **Slide panels in** | On, off | On |

## Good to know

- **Changing the Windows mode:** the desktop theme reads it at startup. Restart Playnite after you switch Windows between dark and light.
- **Font:** the desktop theme uses its own font, so the font in Playnite's settings changes nothing until you set the **Font** option to **The font in Playnite's settings**.
- **Fullscreen is always dark**, since it's made for a TV across the room.
- **Fullscreen covers:** Playnite's Layout settings (columns, rows and spacing) decide how large the covers are.
- **Desktop artwork:** it fills the window in dark mode only, because dark text on a picture is hard to read. The theme does its own darkening, so Playnite's background image settings for blur and darkening don't change it.
- **Fullscreen artwork:** the library shows it when Show Background Image on Main Screen is on, under Settings > Visuals. The darkening and blur settings there apply too.
- **Language:** the themes use Playnite's own translations. Only the Fullscreen hints "Select", "Previous game" and "Next game" are always in English.
- **If Playnite doesn't start properly with the theme:** close Playnite, remove the theme folder and start it again. It goes back to the default theme.

This is an early version (0.2.0). The [changelog](CHANGELOG.md) lists what changed in each version. If something looks wrong, please open an issue with a screenshot.

## Files

Both themes follow the folder layout of Playnite's default theme.

| Path | What it holds |
| --- | --- |
| `Constants.xaml` | Every color, corner radius, font, text size and option default. Start here to change something the options don't cover |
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

# NeuDark: Dark Neumorphic Theme for Spicetify

## 1. Description

NeuDark is a theme for the Spotify desktop client. It is a "soft UI" theme.

All surfaces have the same dark grey color. Shadows show the depth of each surface.
A raised surface has a shadow below it. A recessed surface has a shadow inside it.

The theme uses one color gradient (magenta to violet to blue).
The gradient shows only on these items:

- The play and pause buttons
- The fill of the progress bar and the volume bar
- The selected filter chip
- The title of the track that plays now

![Home page with the NeuDark theme](screenshot-home.png)

![Playlist page with the NeuDark theme](screenshot-playlist.png)

## 2. Theme Changes

| Item | Change |
|------|--------|
| Panels | The library, the main view, the right sidebar and the player bar are raised panels. The corner radius is 26 px. The gap between panels is 14 px. |
| Page headers | The theme removes the album color from the page headers. All pages have the same dark grey color. |
| Play and pause buttons | These buttons have the gradient and a violet glow. |
| Progress bar and volume bar | The track is recessed. The fill has the gradient. The knob is a silver disc. |
| Cards and shortcut tiles | These items are raised. They move up when the pointer is on them. They move in when you click them. |
| Track rows | A row is raised when the pointer is on it. A selected row is recessed. The title of the track that plays now has the gradient. |
| Filter chips | The chips are raised. The selected chip has the gradient. |
| Menus and tooltips | These items are raised. They have no borders. |
| Font | The theme uses the Montserrat font. Labels have uppercase letters and more letter spacing. |
| Spotify colors | The theme changes the green Spotify colors to violet. |

## 3. Requirements

- Spotify desktop client
- Spicetify (tested with version 2.46.7)

## 4. Installation Procedure

NOTE: Do the commands from the root folder of this repository.

1. Make a link from the Spicetify themes folder to the theme folder:

   ```bash
   ln -sfn "$PWD/NeuDark" ~/.config/spicetify/Themes/NeuDark
   ```

2. Set the theme and the color scheme:

   ```bash
   spicetify config current_theme NeuDark color_scheme Base
   ```

3. Apply the theme:

   ```bash
   spicetify apply
   ```

4. Make sure that Spotify starts with the NeuDark theme.

NOTE: The link connects the Spicetify themes folder to this folder.
When you change a file in this folder, do the `spicetify apply` command again.

NOTE: To see your changes immediately, use the `spicetify watch -s` command.

## 5. Color Schemes

| Scheme | Base color | Use |
|--------|------------|-----|
| `Base` | `#292c31` | Standard dark grey |
| `Midnight` | `#1f2125` | Darker grey for dark rooms and OLED screens |

To change the color scheme to `Midnight`, do this command:

```bash
spicetify config color_scheme Midnight && spicetify apply
```

## 6. Font

The theme gets the Montserrat font from Google Fonts.
If the computer has no internet connection, the theme uses a different font.
The sequence of fonts is Poppins, Segoe UI, and then the system sans-serif font.

## 7. Compatibility

The theme was tested with Spotify version 1.3.12 and Spicetify version 2.46.7.

Spotify can change the names of some of its classes in an update.
Thus, the theme uses only these stable selectors:

- `Root__*` classes
- `main-*` classes
- `data-testid` attributes
- `data-encore-id` attributes

If a Spotify update causes a part of the theme to stop, find the new class names.
To find the new class names, use DevTools. To start DevTools, do this command:

```bash
spicetify enable-devtools
```

## 8. Removal Procedure

1. Remove the theme and the color scheme from the Spicetify configuration:

   ```bash
   spicetify config current_theme "" color_scheme ""
   ```

2. Apply the change:

   ```bash
   spicetify apply
   ```

3. Remove the link to the theme folder:

   ```bash
   rm ~/.config/spicetify/Themes/NeuDark
   ```

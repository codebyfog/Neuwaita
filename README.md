<h1 align="center"> Neuwaita </h1>
<h4 align="center"> A different take on the Adwaita theme. </h4>

![New and redesigned Neuwaita icons, including Loupe, Papers, Helix, BleachBit, Boxes and LACT](img/Showcase.svg)

<p align="center"><em>New and redesigned icons for 20 apps and 9 file types</em></p>

<details>
<summary><strong>Explore more icons</strong></summary>

### Applications

![160 more Neuwaita app icons grouped by use, with alternate and dark variants in the last row](img/Applications.svg)

### File types

![Neuwaita icons for packages, documents, design projects and source files](img/Mimes.png)

</details>

Neuwaita is a scalable SVG icon theme for GNOME. It covers applications, file types, folders and system tray icons.

- **Neuwaita** includes the full icon set.
- **Neuwaita-Dark** replaces selected icons with dark variants and inherits the rest from Neuwaita. Keep both themes installed to use it.

**RusticBard** created Neuwaita with contributions from the community. This fork builds on [RusticBard’s work](https://github.com/codebyfog/Neuwaita/commit/31e918f) and the updates by **xydani**.

## Installation

Choose **one** method. Git lets you update the installed theme in place. The installer copies the theme files and can also set up automatic folder colors.

### Install with Git

For a **per-user installation**, clone the theme into your local icon directory. The second line adds the optional dark variant.

```sh
git clone https://github.com/codebyfog/Neuwaita.git ~/.local/share/icons/Neuwaita
ln -sT ~/.local/share/icons/Neuwaita/dark ~/.local/share/icons/Neuwaita-Dark
```

For a **system-wide installation**, use these commands instead. The second line is optional.

```sh
sudo git clone https://github.com/codebyfog/Neuwaita.git /usr/share/icons/Neuwaita
sudo ln -sT /usr/share/icons/Neuwaita/dark /usr/share/icons/Neuwaita-Dark
```

If the destination already exists, see [Updating](#updating). The dark variant follows updates through the symbolic link.

### Install with the script

[Download the main branch (.tar.gz)](https://github.com/codebyfog/Neuwaita/archive/refs/heads/main.tar.gz). Extract it from your downloads directory and enter the source folder.

```sh
tar -xzf Neuwaita-main.tar.gz
cd Neuwaita-main
```

You can also use a Git checkout outside the icon directories. Keep this source directory for updates and removal.

Choose one command from the table. The installer replaces the previous copy at the same location, preserves the folder color and updates the dark variant if present. It refuses to overwrite a Git clone.

| Installation | Command |
| --- | --- |
| Current user | `./install.sh` |
| Current user, both variants | `./install.sh --dark` |
| Current user, both variants and automatic folder colors | `./install.sh --dark --watch-accent` |
| All users | `sudo ./install.sh --system` |
| All users, both variants | `sudo ./install.sh --system --dark` |

To remove a script installation, run `./install.sh --uninstall` from the source directory. For a system-wide installation, use `sudo ./install.sh --system --uninstall`. This removes both variants at the selected location.

### Activate the theme

Select the installed variant in GNOME Tweaks, or run one of these commands as your desktop user.

```sh
gsettings set org.gnome.desktop.interface icon-theme 'Neuwaita'
```

For the dark variant, select `Neuwaita-Dark`.

```sh
gsettings set org.gnome.desktop.interface icon-theme 'Neuwaita-Dark'
```

If some apps or the shell still show the old icons after installation or an update, log out and back in.

## Updating

### Git installations

**Switching from an older fork?** Check the remote with `git remote get-url origin` inside the clone. If you want to follow this fork, run the following command there before updating. For a system-wide clone owned by root, prefix both commands with `sudo`.

```sh
git remote set-url origin https://github.com/codebyfog/Neuwaita.git
```

Use the command for your installation. These examples assume your local `main` branch tracks `origin/main`.

| Installation | Update command |
| --- | --- |
| Current user | `git -C ~/.local/share/icons/Neuwaita pull --ff-only` |
| All users | `sudo git -C /usr/share/icons/Neuwaita pull --ff-only` |

If Git reports local changes to `scalable/places/folder.svg`, check them with `git diff -- scalable/places/folder.svg` inside the clone. If the only change is your chosen color, note the color, run `git restore -- scalable/places/folder.svg`, update and reapply the color. Keep any custom artwork backed up.

### Script installations

Download and extract a fresh archive or update your source checkout. Rerun the installer from that directory with the same options. The installed copy has no `install.sh` or Git history.

## Customize folder colors

Run the copy of `change-color.sh` in the installed theme. Choose a base color from [Palette.txt](Palette.txt), such as `green`, or use `reset` to restore grey.

```sh
~/.local/share/icons/Neuwaita/change-color.sh green
```

For a system-wide installation, run `sudo /usr/share/icons/Neuwaita/change-color.sh green --no-reload` and log out and back in to refresh the icons.

### Follow the GNOME accent color automatically

This option requires a per-user installation, a systemd user session and the GNOME `accent-color` setting. The watcher applies subsequent changes made in GNOME Settings. To match the current color immediately, run `change-color.sh` once with that color.

For a script installation, run `./install.sh --watch-accent` from the source directory. For a per-user Git installation, create `~/.config/systemd/user/` if needed and save the following unit as `~/.config/systemd/user/watchAccent.service`.

```desktop
[Unit]
Description=Neuwaita Accent Color Watcher
After=graphical-session.target

[Service]
ExecStart=%h/.local/share/icons/Neuwaita/watch-accent.sh
Restart=always
RestartSec=3

[Install]
WantedBy=graphical-session.target
```

Reload the user service configuration and start the watcher.

```sh
systemctl --user daemon-reload
systemctl --user enable --now watchAccent.service
```

## Using a fallback theme

Neuwaita looks for missing icons in Adwaita, hicolor and Breeze, in that order. To change the order, edit only the `Inherits=` line in the installed Neuwaita `index.theme`. For example, `Inherits=Adwaita,breeze,hicolor` puts Breeze before hicolor. Keep a copy of your changes because the installer replaces this file and Git updates may conflict with local edits.

## Requesting new icons

Check [application icons](scalable/apps), [tray icons](scalable/status) and [file types](scalable/mimetypes) for existing artwork and aliases. If the [repository](https://github.com/codebyfog/Neuwaita) has an **Issues** tab, choose **New issue** and select **Icon request**. When Issues are disabled, you can still submit new artwork and fixes through [pull requests](https://github.com/codebyfog/Neuwaita/pulls).

When contributing an icon, include its [actual name](#how-to-find-the-actual-name-of-the-icon), the app's installation method and a screenshot of the original icon.

### How to find the actual name of the icon
The theme replaces icons **by name**, so the file must be called exactly as the name the app asks for.

**App icons** use the `Icon=` value in the main `[Desktop Entry]` section of the app's `.desktop` file. This command lists the file and icon name together, skipping icons for individual launcher actions.

```sh
for entry in /usr/share/applications/*.desktop \
  ~/.local/share/applications/*.desktop \
  /var/lib/flatpak/exports/share/applications/*.desktop \
  ~/.local/share/flatpak/exports/share/applications/*.desktop
do
  [ -f "$entry" ] || continue
  awk '/^\[/ { main = ($0 == "[Desktop Entry]") }
       main && /^Icon=/ { print FILENAME, $0; exit }' "$entry"
done
```

For Flatpak apps the icon name is usually the app ID shown by `flatpak list --app`. An absolute path can bypass the icon theme.

**Tray icons** can vary with the app's state. For example, the theme includes `com.protonvpn.www.state-connected`, `com.protonvpn.www.state-disconnected` and `com.protonvpn.www.state-error`. Replace the example app ID or search term below with the one you need.

```sh
# Flatpak
location=$(flatpak info --show-location com.protonvpn.www) &&
  find "$location/files/share/icons" -iname '*proton*'

# Distribution packages
find /usr/share/icons/hicolor -iname '*proton*'
```

## Contributing
Pull requests with new icons are welcome. See [GUIDELINES.md](GUIDELINES.md) for how to draw icons in the Neuwaita style (shapes, colors, dark variants), and follow these conventions:
- **Format:** SVG, 128×128 canvas (`viewBox="0 0 128 128"`) for app icons, in the same style as the rest of the theme (flat shapes with a darker offset "depth" layer). Inkscape works well.
- **Where:** app icons go in `scalable/apps/`, file type icons in `scalable/mimetypes/`, folders in `scalable/places/`, tray and status icons in `scalable/status/`. Alternative versions that are not enabled by default go in `Extras/`.
- **Naming** follows the icon name requested by the app, often a reverse domain name such as `com.usebruno.Bruno.svg`. Use **relative symlinks** for other names the same app requests.
  ```sh
  ln -s com.usebruno.Bruno.svg scalable/apps/bruno.svg
  ```
- **Dark variants:** put the dark version in `dark/scalable/<same folder>/` with **the same file name** as the normal icon, and recreate there the same symlinks the normal icon has (otherwise those names would still show the normal icon in Neuwaita-Dark). Every icon must exist in the main theme too; `dark/` only contains the icons that change.
- **Check** that there are no broken symlinks before committing: `find scalable dark -xtype l` should print nothing.
- **Test** both theme variants. For a Git installation, select each installed variant directly. For a script installation, run `./install.sh --dark` from your working copy before testing.

## License
Licensed under the GNU GPL v3 (see [LICENSE](LICENSE)). The original repository also included a CC0 1.0 dedication ([LICENSE.md](LICENSE.md)), kept here for reference.

### Third-party logos and trademarks
Many icons in this theme are reinterpretations of the logos of third-party apps and services. Those logos, names and trademarks belong to their respective owners. They are used only to identify the corresponding apps on your desktop, and their use does not imply any affiliation with or endorsement by their owners. The GPL v3 license covers the work done on this theme, not the third-party trademarks.

## Sway
A Wayland Compositor that manages keybindings, I/O devices, the placement of windows, and look of the desktop.
* Customized using the .config/sway/config file. <br>
* It's generally recommended to copy the default etc/sway/config file to .config/sway and make incremental changes to it.
* swaybg and sway-screenshot are required to set up wallpapers and screenshots respectively.
* When it comes to audio, Sway default maximum is 200%. This can be changed though by executing a bash script that limits it to 100%.
* To configure I/O devices, Sway requires their IDs, which can be acquired with the ```sudo libinput list-devices``` command.
<br>

## Waybar
Used for taskbar functionality.
* Customized using the config and style.css files in .config/waybar/.
* When adding icons to the taskbar, use [Wakami Fondue](https://wakamaifondue.com) to view all of a font's icons, then paste them into the configuration file.
<br>

## Kitty
Terminal emulator.
* Customized with the kitty.conf and theme.conf files in .config/kitty/
* GNOME by default sounds a bell alert when the backspace is pressed while there is no text to delete. This can disabled in the kitty.conf file.
* The kitty.conf file can also be used to assign terminal text colors.
<br>
<br>

## Rofi
Application Launcher.
* Customized with the config.rasi and theme.rasi files in .config/rofi/.
* Generally recommended to not use images here as they will load slower than the rest of the launcher.
<br>

## [Monaspace Krypton](https://github.com/githubnext/monaspace) (Static)
My preferred font to use for Kitty, Waybar, and Rofi.
* Must be moved into the /usr/share/fonts/ folder for it to work across the system.
* Once inserted the font cache must be reloaded using ```fc-cache -f -v```.

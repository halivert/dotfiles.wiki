# Monitors
```conf
# /etc/X11/xorg.conf.d/10-monitors.conf
Section "Monitor"
	Identifier	"HDMI-1"
	Option		"PreferredMode" "1920x1080"
EndSection

Section "Monitor"
	Identifier	"eDP-1"
	Option		"RightOf" "HDMI-1"
EndSection
```

# Cursors
Install desired cursor theme, by instance _Breeze_Obsidian_
`paru -Sy breeze-obsidian-cursor-theme`

Then update the gtk config
```ini
# ~/.config/gtk-3.0/settings.ini
[Settings]
gtk-cursor-theme-name=Breeze_Obsidian
```

Then link the system default to desired cursor theme
```sh
rm /usr/share/icons/default/cursors
ln -s /usr/share/icons/Breeze_Obsidian/cursors /usr/share/icons/default/cursors
```

# Keyboard
```conf
# /etc/X11/xorg.conf.d/00-keyboard.conf
Section "InputClass"
  Identifier  "system-keyboard"
  Option      "XkbOptions" "compose:ralt"
EndSection
```

```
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
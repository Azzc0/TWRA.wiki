![OSD](images/OSD.png)
# OSD
The On-screen display will show **your** assignments and the current section name. It will also display warnings for the current section.

By default the OSD shows up when a navigation happens and the main view is not currently shown. If it shows up this way it will auto hide after the set amount of time (3s). Moving the mlouse into the window stops this if you need more time to read (and restarts the timer when leaving).

The OSD can also be called in a more permanent way by using the keybind "TWRA_SHOW_OSD". Beware that hovering the minimap icon uses the same functionality and will hide the frame even if called in this way.

The leftmost icon gets chosen depending on your role. In this image we're healing.

The assignment gets presented differently depending on your role, Tank, Heal, Other:
- [Tank] Tank - [RaidIcon] Target: w/ [ClassIcon] Tank2 & [ClassIcon] Tank 3
- [Heal] Heal - [ClassIcon] Tank1 & [ClassIcon] Tank2 tanking [RaidIcon] Target
- [Other] Other - [RaidIcon] Target tanked by [ClassIcon] Tank1 & [ClassIcon] Tank2

The warning footers are clickable for raid announcement.
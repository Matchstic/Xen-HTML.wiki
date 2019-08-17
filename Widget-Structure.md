Note: the following information is planned to become deprecated in the near future. This is due to it effectively being a combination of legacy naming schemes. See Proposed Changes at the end of this page.

## Anatomy

The typical layout of a Xen HTML widget is as follows:

`folder root`

∟ `LockBackground.html OR Wallpaper.html OR Widget.html`

∟ whatever else you need

As seen, the name of the widget's main entry point is different depending on where the widget is installed.

## Installation Locations

**Lockscreen**

If you want your widget to be available on the Lockscreen, place its folder in:

`/var/mobile/Library/LockHTML/`

and name the main HTML file of the widget as `LockBackground.html`

**Homescreen**

If you want your widget to be available on the Lockscreen, place its folder in:

`/var/mobile/Library/SBHTML/`

and name the main HTML file of the widget as `Wallpaper.html`

**Both**

If you want your widget to be available on both the Lockscreen and Homscreen, place its folder in:

`/var/mobile/Library/iWidgets/`

and name the main HTML file of the widget as `Widget.html`

## Proposed Changes

As noted prior, the above information will soon become deprecated in favour of a new naming scheme (which is yet to be implemented!).

Proposed anatomy:

`folder root`

∟ `index.html`

∟ whatever else you need

Proposed installation locations:

**Lockscreen**

`/var/mobile/Library/Widgets/Lockscreen/`

**Homescreen**

`/var/mobile/Library/Widgets/Homescreen/`

**Both**

`/var/mobile/Library/Widgets/Universal/`
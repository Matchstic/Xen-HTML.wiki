Widgets can provide optional metadata to Xen HTML, which then enables rich content when users are selecting widgets or changing settings.

## WidgetInfo.plist

If included in the root folder of your widget, this will be parsed by the Settings panel of Xen HTML. The following options are available:

**`isFullscreen`**

Configures whether the widget's size in 'points' should be set to the display's size, or to the `size` option.

```
<key>isFullscreen</key>
<false/>
```

**`size`**

Configures the size of the widget in 'points', and is typically used in conjunction with `isFullscreen`.

A useful size guide can be found [here](https://developer.apple.com/library/archive/documentation/DeviceInformation/Reference/iOSDeviceCompatibility/Displays/Displays.html).

Please note that a specific size set here will not be scaled for other devices.

```
<key>size</key>
<dict>
  <key>width</key>
  <integer>100</integer>
  <key>height</key>
  <integer>100</integer>
</dict> 
```

**`useOptionsPlist`**

Configures whether to use Options.plist to provide settings for this widget.

```
<key>useOptionsPlist</key>
<true/> 
```

**`widgetCanScroll`**

Configures whether the widget can scroll vertically when in use, such as how a typical webpage functions.

```
<key>widgetCanScroll</key>
<true/> 
```

Example widget that provides this metadata: [download](https://incendo.ws/documentation/xenhtml/downloads/WidgetInfoPlistExampleWidget.zip)

## Options.plist

This file allows for specifying a preference pane for your widget in a declarative style. It defines a list of settings items, each with their own type (number, string, etc) and global JavaScript variable name they then map onto.

It originates from iWidgets, but remains in use in Xen HTML.

Xen HTML will display settings from this file to the user if either of the following conditions is met:

- `WidgetInfo.plist` is present and has `useOptionsPlist` set to `true`
- The widget is installed to `/var/mobile/Library/iWidgets`

Each settings item is defined as a dictionary item with the usual plist syntax:

```
<dict>
</dict>
```

For each item, the following options are available:

**`type`**

Configures what type the setting is.

```
<key>type</key>
<string>_option_goes_here_</string>
```

Available options:

`switch` - specifies that the setting is a simple true/false toggle

`edit` - allows the user to enter any text or number for this variable

`select` - allows the user to select a number of possible settings from a list

**`name`**

This setting is the name of the global JavaScript variable this settings item maps onto.

```
<key>name</key>
<string>someVariable</string>
```

**`label`**

This setting is the variable's formatted name displayed to the user when configuring settings.

```
<key>label</key>
<string>Some Variable</string>
```

**`default`**

The default value for this settings option.

If using `switch` as the type:

```
<key>default</key>
<true/>
```

If using `edit` as the type:

```
<key>default</key>
<string>val</string>

or:

<key>default</key>
<integer>1</integer>
```

If using `select` as the type:

```
<key>default</key>
<string>Options Title</string>
```

Where the value is equal to the <key> in the dictionary supplied in `options` (see below).

**`options`**

This provides the list of available options the user can pick from when using the `select` type. The other two types don't need this key.

```
<key>options</key>
<dict>
  <key>First Title</key>
  <string>firstval</string>
  <key>Second Title</key>
  <string>secondval</string>
</dict>
```

For each line in the dictionary provided to this key, the `<key>` is what is displayed to the user in Settings, and the following line is the variable in your code it corresponds to.

Example `Options.plist`: [download](https://incendo.ws/documentation/xenhtml/downloads/Options.plist.zip)

## config.js

If you don't wish to use the above two files to provide metadata, Xen HTML provides a rich editor for files named the following in the root level of your widget:

- `config.js`
- `Config.js`
- `options.js`
- `Options.js`

It is assumed that this file is layout like follows:

```
var variableOne = 'test';
var variableTwo = 123;
```

and so forth. 

The user will be presented with a form that displays the name of each variable, alongside basic controls to edit them. If you wish to add subtitles to each variable listed, layout this file like so:

```
var variableOne = 'test'; // Subtitle goes here
var variableTwo = 123; // Subtitle goes here
```

## Screenshots

Xen HTML allows for placing an image named `Screenshot.png` in your widget's root folder. This is displayed to the user when they are scrolling through the list of widgets available on their devices in Settings.

This image can be any size, but will be scaled to a height of 80pts (e.g., 160px on a @2x device) with the aspect ratio being preserved.
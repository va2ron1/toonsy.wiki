# Welcome to the Toonsy wiki!

Static and Animated Icon theming platform for iOS 11-13 (Fingal Successor w/ Improvements)

# Designers
## Themes path
`/var/mobile/Library/Toonsy/`

Fingal themes also works with Toonsy, for that you will need Fingal Dummy from my repo (https://repo.va2ron1.com).

## Structure
 * Example.theme <- **directory**
   * [Icons](#icons) <- **directory**
   * [Info.plist](#Info)
   * preview.png

## Icons
The icons should be named with the bundle identifier, the following extensions are compatible:
* `.gif` - An animated gif image
* `.png` - An static image

For Dark Mode, the respective icon should end with `-dark`.

**Example**: List of icons
* com.apple.Music.gif
* com.apple.Music-dark.gif

## Info
The theme will require this file, containing the preview icon and the theme name.
`<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>icon</key>
	<string>preview.png</string>
	<key>displayName</key>
	<string>Example Theme</string>
</dict>
</plist>
`

Also there are extra options for the calendar app.
For date name:
* `dateX` - horizontal position 
* `dateY` - vertical position
* `dateFontSize` - font size
* `dateColor` - hex color

For date day:
* `dayX` - horizontal position
* `dayY` - vertical position
* `dayFontSize` - font size
* `dayColor` - hex color

All calendar options are math expressions (except colors), you can use `width` and `height` string to make calculations with the icon size.

For any report, feel free to add an issue [here](https://github.com/va2ron1/toonsy/issues/new) or contact me on Twitter @va2ron1
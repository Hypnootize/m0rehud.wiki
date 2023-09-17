![](https://i.imgur.com/AP3cOiT.png)

HUD Crosshairs can be enabled and edited directly from m0rehud's Customizations Menu but they also offer extra features not yet implemented in the menu:

### Crosshair Positioning
The HUD Crosshair, once enabled, can be manually repositioned from `m0rehud/Scripts/Crosshairs/HudCrosshairs_Base.res` by editing the `"xpos"` and `"ypos"` under `"CustomCrosshair"`, it will be set to `"cs-0.5"` by default which I find the best positioning method as it allows the use of decimal values to almost perfectly center the crosshair. For example, you can use values such as `"cs-0.515"`, to move the crosshair pixel by pixel until is perfectly aligned!

### Multiple Crosshairs
Inside `m0rehud/Scripts/Crosshairs/HudCrosshairs_Base.res` you can find two crosshair elements `"CustomCrosshair"` which is the main crosshair that is directly edited by the customizations menu and `"CustomCrosshair2"` which can be used as an extra crosshair along side the main one, this is the one we want to focus on.

The extra crosshair can be enabled by setting it's `"visible"` value to `"1"`, while the style can be changed by editing the `"labelText"` (you can see which values you can use from the screenshot above) and the size by editing the `"font"` value, the size goes from `10` to `32` but only takes even numbers!

### Flashing on Hit
If you wish to have the HUD crosshair change it's color when you hit an enemy you can do so from `scripts/hudanimations_manifest.txt`, in this file uncomment, by removing the double `//`, the `"file" "scripts/animations/hudanimations_crosshairs.txt"` line, like so:

BEFORE:
```
//"file" "scripts/animations/hudanimations_crosshairs.txt"
```
AFTER
```
"file" "scripts/animations/hudanimations_crosshairs.txt"
```

By default the HUD Crosshair will flash to a red color, to change that you can edit the RGBA value of `"Crosshair Flash"` inside `m0rehud/resource/scheme/colors_scheme.res`

### Using the HUD Crosshair as Hitmarker
The HUD Crosshair can also be used as a Hitmarker, meaning it will only be visible when you hit an enemy, to achieve that first follow the `Flashing on Hit` guide above, once the flash on hit is active navigate simply set the crosshair color to be fully transparent by editing the `"Crosshair"` alias inside `m0rehud/resource/scheme/colors_scheme.res` to `"0 0 0 0"`

By doing so the crosshair will normally be blank, as the `"Crosshair"` alias uses an invisible color, and when an enemy is hit it will display `"Crosshair Flash"` color effectively making it work as a hitmarker
# Quick Navigation

* [ASPECT RATIO](https://github.com/Hypnootize/m0rehud/wiki/Customization_New/_edit#aspect-ratio)
* [COLORS](https://github.com/Hypnootize/m0rehud/wiki/Customization_New#hud-colors)
* [FONTS](https://github.com/Hypnootize/m0rehud/wiki/Customization_New#hud-fonts)
* [DAMAGE](https://github.com/Hypnootize/m0rehud/wiki/Customization_New#damage-numbers)
* [SPEEDOMETER](https://github.com/Hypnootize/m0rehud/wiki/Customization_New#speedometer)
* [CROSSHAIRS](https://github.com/Hypnootize/m0rehud/wiki/Customization_New#crosshairs)
* [MORE CUSTOMIZATIONS](https://github.com/Hypnootize/m0rehud/wiki/Customization_New#more-customization)

***

# ASPECT RATIO
Applying the correct aspect ratio settings will make sure that both the scoreboard, specifically the stats at the bottom, and the spectator HUD will stay inbetween the boundries of your screen's aspect ratio.

## ADAPTING THE ELEMENTS FOR CUSTOM RESOLUTIONS

If your exact screen size isn't shown between the options you can choose to manually adapt the elements, the HUD is already set up for this:

- First make sure to type `res_custom` in console, this is needed to enable the custom presets

- Navigate to `m0rehud\resource\ui\customizations\resolution` then open both `scoreboard_custom` and `spectatortournament_custom`

### SCOREBOARD ADJUSTEMENTS
Inside `scoreboard_custom` you will find a series of lines representing each one of the scoreboard stats, they will look like this `"wide" "92"`, each line will feature the same value to make sure the stats are aligned, in this case `92`. 

You want to decrease or increase *(depending on your resolution)* each value until all the scoreboard stats are visible in the screen, for example [THIS](https://i.imgur.com/slme6oG.jpg) is what it should normally look like.

As an extra step, if the ping of each player isn't fully visible you can increase the `"ping_width"` value at the start of the file!

### SPECTATOR ADJUSTEMENTS
Inside `spectatortournament_custom` you will fine two lines:

`"team1_player_base_offset_x"` used to move the blue team players in the left side

`"team2_player_base_offset_x"` used to move the red team players in the right side. 

Adjust the values until the class icon on both sides touches the edge of your screen.

***

# HUD COLORS
The HUD features different color presets that can be applied from the customization menu, the choosen theme color will be applied in every area where the HUD features an accent color such as menu buttons, health buffs, full ubercharge and more!

In the menu you can choose to apply the colors to either the shadows or the numbers directly. Here is an example of both with the blue theme:

![](https://i.imgur.com/dFzuzU1.png)

In the chance that the color you are looking for isn't part of the presets, you can opt to edit the colors manually.

First make sure to type in console `theme_reset`, once the theme is reset you want to navigate to `resource/scheme/colors_scheme.res`, in this file you will find a [set of color aliases](https://github.com/Hypnootize/m0rehud/blob/development/resource/scheme/colors_scheme.res#L5-L74), representing most HUD elements, which can be modified at your pleasure by editing the `R(Red) G(Green) B(Blu) A(Alpha)` code attached to each color name!

**Note: Any change made inside `colors_scheme.res` will require a game restart to take effect!**
***

# HUD FONTS



# SPEEDOMETER

# CROSSHAIRS

# MORE CUSTOMIZATION
The HUD features different color presets that can be applied from the customization menu, the choosen theme color will be applied in every area where the HUD features an accent color such as menu buttons, health buffs, full ubercharge and more!

In the menu you can choose to apply the colors to either the shadows or the numbers directly. Here is an example of both with the blue theme:

![](https://i.imgur.com/dFzuzU1.png)

In the chance that the color you are looking for isn't part of the presets, you can opt to edit the colors manually.

First make sure to type in console `theme_reset`, once the theme is reset you want to navigate to `resource/scheme/colors_scheme.res`, in this file you will find a [set of color aliases](https://github.com/Hypnootize/m0rehud/blob/development/resource/scheme/colors_scheme.res#L5-L74), representing most HUD elements, which can be modified at your pleasure by editing the `R(Red) G(Green) B(Blu) A(Alpha)` code attached to each color name!

**Note: Any change made inside `colors_scheme.res` will require a game restart to take effect!**
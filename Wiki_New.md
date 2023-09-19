![](https://i.imgur.com/HVyxIC3.png)

# WELCOME TO THE M0REHUD WIKI!
Here you can find some extra information about the HUD and it's customizations, use the side bar to navigate through the wiki pages!

## BEFORE YOU START
Before making any edit to the HUD make sure to get a proper text editor to prevent any problem while editing the `.res` files! I highly suggest the use of [Notepad++](https://notepad-plus-plus.org/downloads) or [VSCode](https://code.visualstudio.com)

This isn't directly mentioned in the wiki pages but when working on a certain HUD element you can reload the HUD by using the `hud_reloadscheme` in console, this will work for most HUD elements short of scheme files, which can't be reloaded without a game restart, and menu files which instead can be reloaded by using the `toggle mat_aaquality` command.

## CONTACTS
If you happen to need further help you can:

* Contact me on discord @ Hypnotize#3781
* Leave a message on the [TeamFortress.TV Thread](https://www.teamfortress.tv/34115/m0re-hud)
* Get help from me or other users in the [HUDS.TF public Discord](https://discord.com/invite/Hz3Q4Z8)
* _Don't add me on steam, I barely go online anymore_

# INSTALLATION

## HUD DOWNLOAD
First choose which version you would like to download, you can choose between two versions:

`Normal m0rehud:` This is the latest version of m0rehud, it features an integrated customization system as well as the integrated minmode version, it also features a lot of upgrades and fixes all around the HUD

`Classic m0rehud:` A version aimed to keep the HUD as close as it's original form as possible, doesn't feature any extra customizations or editing, it's basically an updated 2011 m0rehud

You can find a download here for the [LATEST VERSION](https://github.com/Hypnootize/m0rehud/archive/refs/heads/master.zip) and [CLASSIC VERSION](https://github.com/Hypnootize/m0rehud/archive/refs/heads/classic.zip)

## EXTRACTIN AND INSTALLING THE HUD
The HUD archive `m0rehud-master.zip` can be extracted with any extraction software such as [7Zip](https://www.7-zip.org/download.html) or [WinRar](https://www.win-rar.com) Once the HUD is extracted we should have our `m0rehud-master` folder ready to install.

Now open Steam and right click on `TF2 > Properties > Installed Files > Browse` then open `tf > custom` (if the `custom` folder is missing you can simply create one), and paste the `m0rehud-master` folder inside

If the HUD is installed correclty your custom folder should look something like this:

![](https://i.imgur.com/kypCqhn.png)

The first time TF2 is lauched after installing the HUD you will be presented with a one time message asking you to choose your game resolution. If the game fails to apply the choosen settings make sure to check the troubleshooting steps!

## INSTALLATION TROUBLESHOOT
If you ran into any problem while installing the HUD, or using the customizations menu, check out the [TROUBLESHOOT](https://github.com/Hypnootize/m0rehud/wiki/Troubleshoot) section to see the fixes for the most common problems!

# TROUBLESHOOT
Quick list of issues and solutions to the most common problems during HUD installation and usage.

## INSTALLATION
* **The HUD still shows as default after the installation:**

   - Make sure you move the HUD folder to the correct path `C:\Program Files (x86)\Steam\steamapps\common\Team Fortress 2\tf\custom\m0rehud-master` and inside the `m0rehud-master` you want to have: 

     - `cfg`
     - `materials` 
     - `resource` 
     - `scripts` 
     - `sound`
     - `info.vdf`

   - Make especially sure the resource,scripts and info.vdf are present, if any of these folders is missing consider re-downloading the HUD as the HUD might be corrupted

   - Make sure you are installing the HUD in the same drive as TF2 is installed, to avoid installing the HUD in the wrong drive browse the game files directly from steam by opening `Steam > TF2 > Properties > Installed Files > Browse` then open `tf > custom`

* **The HUD looks different than whats shown in the screenshots:**

  - Make sure you don't have multiple HUDs inside the custom folder.
  - If no other HUD is present then it might be caused by another MOD inside custom using the same files featured inside the HUD.

## CUSTOMIZATIONS AND RESOLUTIONS MENUS

If the game fails to apply the choosen settings inside the customization menu, or for example the resolution menu doesn't go away after clicking continue, then it's likely that your custom folder features another MOD that makes also use of the `valve.rc` file

To get around that simply add these two lines to your `autoexec.cfg`

```
exec m0re_customizations.cfg
exec m0re_crosshairs.cfg
```

# CUSTOMIZATIONS
![](https://i.imgur.com/nyJUXYs.png)

With the introduction of m0rehud 7.0 all customizations can be directly managed from the HUD Customizations Menu, making them quick and easy to apply. The menu can be opended by clicking `HUD OPTIONS` in the main menu, inside the menu you can find a vast list of HUD customization that can be applied by simply clicking on the preview and then pressing the `APPLY CHANGES` button!

**NOTE: each customization is applied the moment the preview is clicked, the `Apply Changes` button is only used to reload the game and close the menu, on the same page, pressing the close button after a customization preview was clicked will mean that the customization is still applied but the game wasn't reloaded!** *This might change in the future for a clearer usage*

If you want to learn more on how this customization method works check out the [Basefile Script Integration](https://github.com/JarateKing/TF2-Hud-Reference/blob/master/1-APPENDIX/BasefileScriptIntegration.md) guide by JarateKing. As always feel free to make suggestion on new customizations and improvements!

If you are looking for more informations about the featured customizations, you can brows the following pages:
- [Aspect Ratio]()
- [HUD Colors]()
- [HUD Fonts]()
- [Health - Ammo - Uber Edits]()
- [Damage]()
- [TargetID]()
- [Player Model]()
- [HUD Crosshairs]()
- [Speedometer]()
- [Transparent Viewmodels]()
- [Chat]()
- [Menu Background]()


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
m0rehud features many alternative fonts gathered from the most popular TF2 HUDs, here is a showcase of all preinstalled fonts:

![](https://i.imgur.com/DcoGSMF.png)

Each showcased font can be enabled from the HUD's customizations menu, a game restart will be needed each time a font change is made!

**Note: the HUD is built around `Surface Medium` therefore any alternative font might come with some slight miss-alignments**

## Adding Custom Fonts
If the font you are looking to use is not featured in the pre-installed fonts then you can opt to manually add it! This will require two main steps:

### 1) Font installation:
First of all add your font file inside `resource/scheme/fonts/fonts_optional`, next open `resource/scheme/fonts/fonts_customization/font_paths.res`, at the end of this file you want to add the installation path to your custom font, I'll use `Roboto` font for this example:

![](https://i.imgur.com/kJnz94N.png)

First make sure you use a free installation slot, `"252"` in this example, then set the path to your custom font, in this case `"font"	"resource/scheme/fonts/fonts_optional/roboto.ttf"` depending on the font type it's extention might be either `.ttf` or `.otf` make sure to double check if you are using the correct one! Last set the font `"name"`, you can check what your font's family name is by right clicking on the font files and selecting the details tab like shown above.

Once the font is installed you can replace m0rehud's default font by opening `resource/scheme/fonts/fonts_customization/font_custom.res`, inside this file all you want to do it replacing each one of the `"MYFONT"` instaces with your custom font `"name"` you previously set inside `font_paths.res`.

In my case, with `roboto` it will looks like this:
```
"m0refont9"
{
   "1"
   {
      "name"   "Roboto Bold"
   }
}
```

You might also want to rename the file name to feature your font name, for example `font_roboto.res` instead of `font_custom.res`, this is not a needed step but it will keep everything cleaner if more fonts were to be added in the future!

### 2) Set the font as active:

Now that the font is installed it's time to set it as the active font:

navigate to `m0rehud/cfg/customizations.cfg` and under the `FONT` section create a new alias line, I'll keep using `Roboto` for this example so it will look like this:

```
alias "font_roboto" "font_clear; font_log; echo #base ../resource/scheme/fonts/fonts_customization/fonts_custom.res; console_unlog"
```

You can ignore most things in this line and focus on the alias name which ideally should feature font_ + your font name, like `"font_roboto"`.

_Note: if you edited the file name to be different from `fonts_custom.res`, like mentioned before, make sure to also update the #base path to feature the new name!_

If everything was done correctly you should now be able to run the alias in console, for example `font_roboto`, and after a game restart your new custom font should be fully functioning

# HEALTH - AMMO - UBERCHARGE
m0rehud offers different customizations regarding the Health, Ammo and Ubercharge elements, it's possible to select the general font size of each element as well as many different health and uber styles, all from the customizations menu!

### POSITIONING
In order to quickly adjust the positioning of the health, ammo or ubercharge, m0rehud offers a quick and easy system. Inside all: health, ammo and uber dedicated .res files you can find an anchor element:
```
Resource/UI/HudPlayerHealth.res > "HealthAnchor"
Resource/UI/HudAmmoWeapons.res > "AmmoAnchor"
Resource/UI/HudMedicCharge.res > "UberAnchor"
```
By editing each one of these `Anchor` elements `xpos` and `ypos` values you will effectively be able to move the whole Health, Ammo or Uber panel as a whole

Notes: 
- Depending on the HUD version, you might be looking to use HudPlayerHealth_Base.res and HudMedicCharge_Base.res instead
- Regarding the health, `"PlayerStatusHealthBonusImage"` is the only element that, sadly, the anchor is not able to move for different reasons, therefore some manual repositioning will be needed!

## Ammo Flashing Animation

![](https://i.imgur.com/L8MwgJp.gif)

The ammo flash animation can be enabled from the `m0rehud/Scripts/HudAnimations_Manifest.txt` file, inside the file simply uncomment, by removing the double `//`, the `"file" "scripts/animations/animations_ammo_flash.txt"` line and then comment the `"file" "scripts/animations/animations_ammo.txt"` line instead to disable the default ammo animation, here is an example of how it should looks before and after:

**BEFORE**
```
"HudAnimations_Manifest"
{
	"file" "scripts/hudanimations.txt"

	"file" "scripts/animations/animations_health.txt"
	"file" "scripts/animations/animations_ammo.txt"
	"file" "scripts/animations/animations_uber.txt"
	"file" "scripts/animations/animations_misc.txt"
	"file" "scripts/animations/animations_removed.txt"

	//"file" "scripts/animations/animations_crosshairs.txt"
	//"file" "scripts/animations/animations_counter.txt"
	//"file" "scripts/animations/animations_ammo_flash.txt" //comment animations_ammo.txt if active

	"file" "scripts/hudanimations_tf.txt"
}
```

**AFTER**
```
"HudAnimations_Manifest"
{
	"file" "scripts/hudanimations.txt"

	"file" "scripts/animations/animations_health.txt"
	//"file" "scripts/animations/animations_ammo.txt"
	"file" "scripts/animations/animations_uber.txt"
	"file" "scripts/animations/animations_misc.txt"
	"file" "scripts/animations/animations_removed.txt"

	//"file" "scripts/animations/animations_crosshairs.txt"
	//"file" "scripts/animations/animations_counter.txt"
	"file" "scripts/animations/animations_ammo_flash.txt" //comment animations_ammo.txt if active

	"file" "scripts/hudanimations_tf.txt"
}
```

## Enemy Ubercharge Counter

![](https://i.imgur.com/rzaaVaQ.gif)

This consists in a counter used to track the enemy medic ubercharge amount, it counts from `0` to `100` in 50 seconds which is roughly the amount of time needed to build a full ubercharge. The counter can be started by opening and closing any of the voice commands menus, which by default are bound to `C` `X` and `Z`

To enabled the uber counter navigate to `m0rehud/Scripts/HudAnimations_Manifest.txt` and uncomment the `"file" "scripts/animations/animations_counter.txt"` by removing the double `//` like so:

**BEFORE**
```
//"file" "scripts/animations/animations_counter.txt"
```

**AFTER**
```
"file" "scripts/animations/animations_counter.txt"
```

# TARGETID

![](https://i.imgur.com/Xrk2DaD.png)

m0rehud features some new customizations regarding the TargetID, you can choose to display the target health as simple numbers or as a health cross as well enabling and disabling the background.

### Uber Icons
Last you can now choose to display the medigun name as a normal name or as an icon. The uber icons option was born from the need of having a shorter and cleaner TargetID, it makes use of a custom font where some of it's glyphs are replaced with icons, the icons are then applied to the medigun names with the use of ChatEnglish.res where the custom glyph is added in from of each medigun name.

The icon will change depending on the medigun name, that's why if a medigun is renamed the icon will not be displayed, this is not a huge problem as even with a full name you wouldn't be able to tell the type of medigun when renamed.

Note: The stock medigun for whatever reason doesn't feature a name inside tf_english.res therefore no icon will be displayed when it's equiped.

## Increasing The TargetID Uber Size
Outside of all the already present customizations regarding the TargetIDs, one edit that is often discussed is the ubercharge percentage size, this is something that hasn't been implemented in the customization menu yet, so if you wish to tweak the size of this element you will need to follow three steps:

### Font Size Increase:
First it's needed to increase the size of the font used by the ubercharge percentage, the fonts in question are inside `resource/scheme/fonts_scheme.res` and they are called `"TargetID"` and `"TargetIDSmall"`, with the latter being used for the minmode variant. 

Note: If the `Medigun Icons` customization is active you will be looking to use `"TargetIDIcons"` and `"TargetIDIconsSmall"` instead!

In order to increase the font size simpy tweak the `"tall"` value for each one of the fonts.

### Uber Percentage Adjustements:
Once the fonts size it's been increased open `Resource/UI/TargetID_Base.res`, depending on how much the font size has been increased there is a good chance the uber percentage is a little cut off like shown here:

![](https://i.imgur.com/oBX9IuO.png)

To fix that increase the `"tall"` value of `"TargetDataLabel"` until the uber percentage is fully visible.

### TargetID Adjustements

The last action will most likely result in the uber being missplaced, like so:

![](https://i.imgur.com/50usG5X.png)

 this is normal and to fix that you want to move a couple of elements down by editing their `ypos`, in particular:
```
"TargetIDBG_Spec_Blue"
"TargetIDBG_Spec_Red"
"TargetBGshade"
"TargetNameLabel"
"SpectatorGUIHealth"
```
You want to increase the `ypos` for each of the listed elements by the same amount to ensure everything will stay aligned! The result should look something like this:

![](https://i.imgur.com/e64ogC4.png )

Again this might or might not result in some of the listed elements being cut off at the bottom and to get around that you will need to also increase the `"tall"` value of `scripts/layouts/layout_m0re.res` > `"CMainTargetID"`, `"CSpectatorTargetID"` and `"CSecondaryTargetID"` until the whole TargetID is fully visible and working

# PLAYER MODEL

### 3D MODEL
m0rehud features two different styles of 3D player model, specifically a version where the model faces forward and another where it faces the right side, if you are looking for a different variation you can manually edit it from `resource/ui/hudplayerclass_base.res`.

![](https://i.imgur.com/PBnNW2z.png)

The model can be repositioned by editing the `"xpos"` and `"ypos"` values of `"ClassModelPanel"` as for the rotations and size you are looking to edit these parameters for each one of the TF2 classes:
```
"fov"	     ""		// Model Size / Camera Zoom
"angles_x"   ""		// Forward-Back Rotation
"angles_y"   ""		// Angle at which the model aims
"angles_z"   ""		// Left-Right Rotation
"origin_x"   ""		// Model distance from the camera
"origin_y"   ""		// Move Left-Right
"origin_z"   ""		// Move Up-Down
```

### 2D MODEL
![](https://i.imgur.com/tqLZRcn.png)

If instead you wish to re-enabled the 2D Player Model (which comes disabled by default) you are looking to edit the `"alpha"` value of `"PlayerStatusClassImage"`, it's normally `"0"` but you can bring it back to `"255"` to re-enabled the model!
In order to be visible instead of the 3D variant you will be required to use `cl_hud_playerclass_use_playermodel 0` or simply disable the 3D Model from the customizations menu!

# SPEEDOMETER
The Speedometer is located in `resource/ui/customizations/speedometer`, depending on which version of it is enabled you are looking to edit either `speedometer_absolute.res` or `speedometer_horizontal.res`.

Positioning wise, `speedometer_horizontal.res` features and anchor element at the start of the file for easy repositioning, use the `xpos` and `ypos` of `"Speed_Anchor"` to move the speedometer around, as for `speedometer_absolute.res` the concept is the same but you are looking to use `"Speedometer"` instead.

The speedometer can also be re-colored by editing the `"DrawColor"` for each one of the elements in the file!

# TRANSPARENT VIEWMODELS

![](https://i.imgur.com/PFmb0Qj.png)

Transparent Viewmodels can be enabled and disabled from the Customizations Menu, they require DirectX lever of 9 or higher in order to work, DX8 doesn't support refracts which is key to make things work, therefore if the viewmodels are enabled with DX9 or lower they will simply not be displayed.

If the transparent viewmodels fail to show up even with DirectX 9 or higher then something inside the config is most likely blocking some needed commands, here is a list of commands you can run in console to help optimize the viewmodel transparency
```
mat_motion_blur_enabled 1
mat_motion_blur_strength 0
mat_disable_bloom 1
mat_hdr_level 0
mat_colcorrection_disableentities 1
mat_colorcorrection 0
```

# CHAT
The chat can be edited from `Resource/UI/BaseChat.res`, it can be moved by editing the `xpos` and `ypos` of the `"HudChat"` element:
```
"HudChat"
{
	"ControlName"	"EditablePanel"
	"fieldName"	"HudChat"
	"visible"	"1"
	"enabled"	"1"
	"xpos"		"2"
	"ypos"		"17"
	"wide"		"260"
	"tall"		"120"
}
```
as well as resized by editing it's `"wide"` and `"tall"` values

# CROSSHAIRS
![](https://i.imgur.com/AP3cOiT.png)

HUD Crosshairs can be enabled and edited directly from m0rehud's Customizations Menu but they also offer extra features not yet implemented in the menu:

### Crosshair Positioning
The HUD Crosshair, once enabled, can be manually repositioned from `m0rehud/Scripts/Crosshairs/HudCrosshairs_Base.res` by editing the `"xpos"` and `"ypos"` under `"CustomCrosshair"`, it will be set to `"cs-0.5"` by default which I find the best positioning method as it allows the use of decimal values to almost perfectly center the crosshair. For example, you can use values such as `"cs-0.515"`, to move the crosshair pixel by pixel until is perfectly aligned!

### Multiple Crosshairs
Inside `m0rehud/Scripts/Crosshairs/HudCrosshairs_Base.res` you can find two crosshair elements `"CustomCrosshair"` which is the main crosshair that is directly edited by the customizations menu and `"CustomCrosshair2"` which can be used as an extra crosshair along side the main one, this is the one we want to focus on.

The extra crosshair can be enabled by setting it's `"visible"` value to `"1"`, while the style can be changed by editing the `"labelText"` (you can see which values you can use from the screenshot above) and the size by editing the `"font"` value, the size goes from `10` to `32` but only takes even numbers!

### Flashing on Hit
If you wish to have the HUD crosshair change it's color when you hit an enemy you can do so from `scripts/hudanimations_manifes`, in this file uncomment, by removing the double `//`, the `"file" "scripts/animations/animations_crosshairs.txt"` line, like so:

BEFORE:
```
//"file" "scripts/animations/animations_crosshairs.txt"
```
AFTER
```
"file" "scripts/animations/animations_crosshairs.txt"
```

By default the HUD Crosshair will flash to a red color, to change that you can edit the RGBA value of `"Crosshair Flash"` inside `m0rehud/resource/scheme/colors_scheme.res`

### Using the HUD Crosshair as Hitmarker
The HUD Crosshair can also be used as a Hitmarker, meaning it will only be visible when you hit an enemy, to achieve that first follow the `Flashing on Hit` guide above, once the flash on hit is active navigate to `m0rehud/Scripts/Crosshairs/HudCrosshairs_Color.res` and edit the file like shown:

```
// #base "../../cfg/m0re_hudcrosshair_color.txt"
x{CustomCrosshair{fgcolor blank}}
```

# DAMAGE

## FLOATING DAMAGE NUMBERS

For floating damage is intended the damage numbers that appear above the enemy head

### Floating Damage Style

![](https://i.imgur.com/LNUwLJ7.png)

All the shown styles can be applied directly in the customization menu, as of now m0rehud offers some different damage numbers styles including three different sizes and the possibility to remove the `-` sign for a cleaner look! .

### Floating Damage Color

![](https://i.imgur.com/c4r26vd.png)

m0rehud features 18 different present colors for damage numbers, you can choose the wanted color from the customization menu. If the color shade you are looking for isn't present in the menu you can choose to manually edit the color by using the following commands in console:

`hud_combattext_red`

`hud_combattext_green`

`hud_combattext_blue`

along each one of these commands you can add a value between `0` and `255`

for example `hud_combattext_red 255; hud_combattext_green 255; hud_combattext_blue 255` will result in white damage numbers

### Extra Commands

`hud_combattext` can be used to enable and disable the floating damage numbers

`hud_combattext_batching` when set to `1` stacks up the damage done in a certain window, very useful for classes like pyro where instead of showing many damage values it will only show the sum of all the damage done in a set time frame

`hud_combattext_batching_window` can be used to control the time frame in which `hud_combattext_batching` is active, can go from `0.1` to `2` seconds

## STATIC DAMAGE NUMBERS

![](https://i.imgur.com/WqLTFx4.png)

Also known as Last Damage Done, is an extra display of the damage done that can be used along side the floating numbers. As shown in the picture, a couple of different styles can be selected which will display the damage above the health, ammo, or in the center of the screen.

When enabled the color of the static damage numbers can be changed from `m0rehud/Resource/Scheme/Colors_Scheme.res` and edit the color of `"Last Damage Done"`

## HEALING NUMBERS

![](https://i.imgur.com/xrhRwhp.png)

This is the positive damage that, for, example, appears when an arrow is hit on a teammate as medic. It uses the same font as the normal damage numbers and it will be green by default, if you wish to change it's color you can do so by editing the color of `"Heal Numbers"` inside `m0rehud/Resource/Scheme/Colors_Scheme.res`

# MENU
## HOW TO USE CUSTOM BACKGROUNDS

If you wish to change the default background with a custom one here are the main needed steps:

* Convert the image you want to use as background into a .vtf (if you don't know how to do this checkout this quick [GUIDE](https://steamcommunity.com/sharedfiles/filedetails/?id=626439672))
* Make two copies of the .vtf and call them `background_upward` and `background_upward_widescreen`
* Navigate to the `m0rehud/materials` folder and inside it create a new one called `console`
* Paste your `background_upward` and `background_upward_widescreen` vtfs inside the `console` folder

Now in order to make your background show up 100% of the time you will need to add one more file called `chapterbackgrounds.txt` which has the power of tweaking the TF2 background rotation to ensure your background will always be visible, to do so:

* Navigate to `m0rehud/scripts`
* Inside `scripts` create a new text (.txt) file called `chapterbackgrounds`
* Inside the file paste this text:

```
"Chapters"
{
	1	"background_upward"
	2	"background_upward"
	3	"background_upward"
	4	"background_upward"
}
"BackgroundMaps"
{
	1	"background_upward"
	2	"background_upward"
	3	"background_upward"
	4	"background_upward"
}
```

You should now be able to see the new background in the main menu!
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

The ammo flash animation can be enabled from the `m0rehud/Scripts/HudAnimations_Manifest.txt` file, inside the file simply uncomment, by removing the double `//`, the `"file" "scripts/animations/hudanimations_ammo_flash.txt"` line and then comment the `"file" "scripts/animations/hudanimations_ammo.txt"` line instead to disable the default ammo animation, here is an example of how it should look before and after:

**BEFORE**
```
"HudAnimations_Manifest"
{
	"file" "scripts/hudanimations.txt"

	"file" "scripts/animations/hudanimations_health.txt"
	"file" "scripts/animations/hudanimations_ammo.txt"
	"file" "scripts/animations/hudanimations_uber.txt"
	"file" "scripts/animations/hudanimations_misc.txt"
	"file" "scripts/animations/hudanimations_removed.txt"

	//"file" "scripts/animations/hudanimations_crosshairs.txt"
	//"file" "scripts/animations/hudanimations_counter.txt"
	//"file" "scripts/animations/hudanimations_ammo_flash.txt" //comment hudanimations_ammo.txt if active

	"file" "scripts/hudanimations_tf.txt"
}
```

**AFTER**
```
"HudAnimations_Manifest"
{
	"file" "scripts/hudanimations.txt"

	"file" "scripts/animations/hudanimations_health.txt"
	//"file" "scripts/animations/hudanimations_ammo.txt"
	"file" "scripts/animations/hudanimations_uber.txt"
	"file" "scripts/animations/hudanimations_misc.txt"
	"file" "scripts/animations/hudanimations_removed.txt"

	//"file" "scripts/animations/hudanimations_crosshairs.txt"
	//"file" "scripts/animations/hudanimations_counter.txt"
	"file" "scripts/animations/hudanimations_ammo_flash.txt" //comment hudanimations_ammo.txt if active

	"file" "scripts/hudanimations_tf.txt"
}
```

## Enemy Ubercharge Counter

![](https://i.imgur.com/rzaaVaQ.gif)

This consists in a counter used to track the enemy medic ubercharge amount, it counts from `0` to `100` in 50 seconds which is roughly the amount of time needed to build a full ubercharge. The counter can be started by opening and closing any of the voice commands menus, which by default are bound to `C` `X` and `Z`

To enabled the uber counter navigate to `m0rehud/Scripts/HudAnimations_Manifest.txt` and uncomment the `"file" "scripts/animations/hudanimations_counter.txt"` by removing the double `//` like so:

**BEFORE**
```
//"file" "scripts/animations/hudanimations_counter.txt"
```

**AFTER**
```
"file" "scripts/animations/hudanimations_counter.txt"
```
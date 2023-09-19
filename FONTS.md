m0rehud features many alternative fonts gathered from the most popular TF2 HUDs, here is a showcase of all preinstalled fonts:

![](https://i.imgur.com/DcoGSMF.png)

Each showcased font can be enabled from the HUD's customizations menu, a game restart will be needed each time a font change is made!

**Note: the HUD is built around `Surface Medium` therefore any alternative font might come with some slight miss-alignments**

## Adding Custom Fonts
If the font you are looking to use is not featured in the pre-installed fonts then you can opt to manually add it! This will require two main steps:

### 1) Font installation:
First of all add your font file inside `resource/scheme/fonts/fonts_optional`, next open `resource/scheme/fonts/fonts_customization/font_paths.res`, at the end of this file you want to add the installation path to your custom font, I'll use `Roboto` font for this example:

![](https://i.imgur.com/kJnz94N.png)

First make sure you use a free installation slot, `"252"` in this example, then set the path to your custom font, in this case `"font"	"resource/scheme/fonts/fonts_optional/roboto.ttf"` depending on the font type it's extension might be either `.ttf` or `.otf` make sure to double check if you are using the correct one! Last set the font `"name"`, you can check what your font's family name is by right clicking on the font files and selecting the details tab like shown above.

Once the font is installed you can replace m0rehud's default font by opening `resource/scheme/fonts/fonts_customization/font_custom.res`, inside this file all you want to do it replacing each one of the `"MYFONT"` instances with your custom font `"name"` you previously set inside `font_paths.res`.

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

_As an extra step you can chose to rename the file to feature your font name instead, for example `font_roboto.res` instead of `font_custom.res`, again, this is not a needed step but it will keep everything cleaner if more fonts were to be added in the future!_

### 2) Set the font as active:

Now that the font is installed it's time to set it as the active font:

navigate to `m0rehud/cfg/customizations.cfg` and under the `FONT` section create a new alias line, I'll keep using `Roboto` for this example so it will look like this:

```
alias "font_roboto" "font_clear; font_log; echo #base ../resource/scheme/fonts/fonts_customization/fonts_custom.res; console_unlog"
```

You can ignore most things in this line and focus on the alias name which ideally should feature font_ + your font name, like `"font_roboto"`.

_Note: if you edited the file name to be different from `fonts_custom.res`, like mentioned before, make sure to also update the #base path to feature the new name!_

If everything was done correctly you should now be able to run the alias in console, for example `font_roboto`, and after a game restart your new custom font should be fully functioning
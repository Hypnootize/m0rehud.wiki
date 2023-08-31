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

### 2) Config Alias Addition:

As a last step you can add an alias to quickly enable your custom font, to do so open `m0rehud/cfg/customizations.cfg` and under the `FONT` section
create a new alias line, I'll keep using `Roboto` for this example so it will look like this:

```
alias "font_roboto" "font_clear; font_log; echo #base ../resource/scheme/fonts/fonts_customization/fonts_roboto.res; console_unlog"
```

You can ignore most things in this line and focus on the alias name which should always feature font_ + your fonts name like `"font_roboto"` and same goes for the file path `../resource/scheme/fonts/fonts_customization/fonts_roboto.res`

If everything was done correctly you should now be able to run the alias in console and after a game restart your new custom font should be fully functioning

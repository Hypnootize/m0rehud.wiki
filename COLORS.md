![m0re_colors](https://github.com/user-attachments/assets/501f399b-f049-4e23-91fe-ea866b040fcb)

The HUD features different color presets that can be applied from the customization menu, you can choose to either apply a custom theme or manually fine tune each color.

> [!NOTE]
> All color changes, `Damage` preset excluded, require a game restart

## THEMES & MANUAL COLOR SELECTION

When a theme is selected the HUD will automatically apply the selected theme color to certain HUD elements: `Health Buff`, `Full Ubercharge` and `Menu Accents`

If you wish to change some aspect of the theme you can then manually fine tune the color by using the preset color pickers under each HUD element.

Here is a quick showcase of the colors:

![](https://github.com/user-attachments/assets/b29112d5-8300-4b26-babd-a78806f3ecf6)

## AREA OF APPLICATION

You can choose to apply the selected colors to the HUD shadows or directly to the numbers, here is a showcase of both:

![](https://github.com/user-attachments/assets/7cca85d6-90c1-4739-be60-a7b1a6fc9c8f)

## MENU COLORS

Menu Themes are also available, the theme colors will be applied to the main menu and every sub menu such as backpack, loadouts and more!
![m0re_menu_themes](https://github.com/user-attachments/assets/ae238f23-2ada-436e-a1fa-c15e56df177e)

## EDITING COLORS FROM THE .RES FILE

In the chance that the color you are looking for isn't part of the presets, you can opt to edit the colors directly from `m0rehud/resource/scheme/colors_scheme.res`, in this file you can find a long list of color aliases which can be modified at your pleasure by editing the `R(Red) G(Green) B(Blu) A(Alpha)` code attached to each color name!

> [!WARNING] 
> The colors that were previously applied from the menu will have priority over this file, however this is only true for [this part](https://github.com/Hypnootize/m0rehud/blob/master/resource/scheme/colors_scheme.res#L5-L67) of the file, any edit made to these colors won't be shown unless the previously applied colors are reset. To reset the colors run this command in the TF2 console: `m0_colors_reset; m0_menu_theme_clear`
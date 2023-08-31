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
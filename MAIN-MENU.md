# HOW TO USE CUSTOM BACKGROUND IMAGES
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

# HOW TO EDIT THE MAIN MENU BUTTONS
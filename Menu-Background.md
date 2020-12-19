# MENU BACKGROUND
## HOW TO USE CUSTOM BACKGROUNDS

* Convert the image you want to use as background into a .vtf (if you don't know how to do this checkout this quick [GUIDE](https://steamcommunity.com/sharedfiles/filedetails/?id=626439672))
* Make two copies of the .vtf and call them `background_upward` and `background_upward_widescreen`
* Navigate to the m0rehud root folder and from there create a new folder called `materials` if you don't have one already
* Open the `materials` folder and inside it create a new one called `console`
* Paste your `background_upward` and `background_upward_widescreen` vtfs inside the console folder

Now in order to make your background show up 100% of the time you will need to add one more file called `chapterbackgrounds.txt` which has the power of tweaking the tf2 background rotation to ensure your background will always be visible, to do so:

* Navigate to `m0rehud/scripts`
* Inside `scripts` create a new text (.txt) file called `chapterbackgrounds`
* Inside the file paste this text:

```
"chapters"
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

Enjoy your new background!

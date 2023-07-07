# Files
First, for any of the following steps you will need to open the AutoModder menu in Song Info. To do this, go to the Song Info screen of a map. There, you can press the AutoModder button. This will open [a menu with 3 choices](https://github.com/LightAi39/ChroMapper-AutoModder/wiki/Menus#file-creationloading-menu) for loading/creating a file.
> Any reference to menus on this page can be clicked to go to an explanation/overview of that menu

## Creating a file
In the menu opened in the first step, you can click on `Create new` to create a new map file.

## Loading a file you've created
In the menu opened in the first step, you can click on `Autoselect file`. This will automatically search for a valid review file in the current songs' directory. If none is found, you will have to either create a new file or select a file.

## Loading a file you've been sent
In the menu opened in the first step, you can click on `Select file` to open the file picked dialogue. From there you can navigate to and select a review file (`.lreview`)

## Saving a file
When a file has been loaded you will be able to save the file in either the [AutoModder menu](https://github.com/LightAi39/ChroMapper-AutoModder/wiki/Menus#review-details-menu) in the Song Info screen or in the [escape menu](https://github.com/LightAi39/ChroMapper-AutoModder/wiki/Menus#esc-menu-overlay) in-editor.  
In both of these menus, you will find a `Save file` button. This will save the review file with any changes made, across any difficulty. These are stored in the `reviews` folder in the folder of the map.

## Deleting a file
Similar to saving a file, you can do so in the [AutoModder menu](https://github.com/LightAi39/ChroMapper-AutoModder/wiki/Menus#review-details-menu) in the Song Info screen if a review file is loaded. You will find a `Delete file` button, which will prompt you to confirm you want to delete the file when you click it. This is not reversible.

## Using backups
Backups are saved every time the review file is unloaded, this includes unexpectedly closing the editor whenever it was possible to save. The files are saved with the same naming convention as normal files, with `BACKUP` appended to their name. These files will never be loaded via the `Autoselect file` button, so they should be loaded via the `Select file` button manually.

# Exporting to text
You can export the comments to text with this plugin. There are buttons for exporting every difficulties' comments as well as the song info comments on the AutoModder menu on the Song Info screen, as well as an export button in the plugins (`tab`) menu in-editor.

The comments get copied to your clipboard so they are ready to paste into Discord.
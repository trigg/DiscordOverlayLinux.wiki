### NEW METHOD

As of commit 3af2728 there is now an easier way to have the view follow you from room to room. First go through the overlays you already have and remove any which will later cause duplicates. Next, decide on a name and create a new overlay. Set the position and then head into 'Layout' and decide any tweaks, select 'Voice', select a server and the choose "All rooms"

### OLD

As of commit 157ba7c it is now possible to configure the overlay to follow you from room to room and even server to server.

Warning: Testing this on large amounts of rooms has not been done, but will very likely take excessive memory and cpu resources. This was tested with 8 rooms with no notable impairment


First, Create enough overlays in the settings window for each room you want to see.
![Example overlays](https://user-images.githubusercontent.com/535772/83159597-0be64880-a0fe-11ea-8d7c-90a4da289ad0.png)

For each overlay, choose the room and select 'Hide voice channel when inactive'
![Setting to hide channels](https://user-images.githubusercontent.com/535772/83159743-3b955080-a0fe-11ea-891d-1730d76d1412.png)

Place the overlays in the same visual location on your screen and save!

Whenever you move from room to room one overlay will hide and the other will show.
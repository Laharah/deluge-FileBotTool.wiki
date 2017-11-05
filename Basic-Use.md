# How to sort a torrent:

1. [Install the plugin](https://github.com/Laharah/deluge-FileBotTool/wiki/Installation)
1. right click the torrent(s) you want to sort and select FileBotTool:

    ![right-click-menu](http://i.imgur.com/mVfmfnr.png)

1. Fill out the settings you'd like to use. For example:

    ![basic_tv_settings](http://i.imgur.com/fZeur6i.png)

    See [this page](https://github.com/Laharah/deluge-FileBotTool/wiki/Option-Detalis) for more details about each setting 
1. On a single torrent, you can use the "Dry Run" button to preview the result
1. Once you're happy with the settings, click "Execute Filebot":

    ![execute_button](http://i.imgur.com/ZynoIKq.png)

FileBotTool will sort the torrent files and re-route the deluge-paths so the torrent will continue seeding from the new location.

# How to Revert a Torrent:
Sometimes you will want to "undo" an incorrect sort. Here's how.

1. Right click on the torrent that's been sorted incorrectly and select FilebotTool

2. Click on the "FileBot History" tab at the top of the window:

    ![history tab](http://i.imgur.com/qIbzZ4w.png)

3. Clicking on the "revert" button at the bottom of the page will revert the torrent to it's previous state. **Note that this will only "undo" renames and moves that have been preformed by FileBot.**
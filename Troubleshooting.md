##Plugin does not show up, or will not launch.

First be sure to download and install **both** .egg files from the [latest release](https://github.com/Laharah/deluge-FilebotTool/releases/latest). Deluge will choose the correct one to use. If the install process still does not work, check deluge's plugin folder and place both .egg files there manually.

On windows the plugins folder can be found at:
    %APPDATA%\deluge\plugins

and on linux and OSX:
    ~/.config/deluge/plugins

##The rename dialog shows "FileBot not found" even though I already have filebot installed.

If you are running deluge in client/server or thin-client mode (classic mode is unchecked in the preferences) FileBot must be installed and accessible on the **server** machine.

**note for linux users**

This message can also show up if you're install of FileBot is non-functional. Ensure FileBot can be run from the command line by typing `filebot -version`. FileBot 4.5 and above requires the oracle-jre, and may throw an error if it is not found. Follow the instructions at this link to fix your FileBot installation:

http://ubuntuhandbook.org/index.php/2015/07/install-filebot-4-6-ubuntu-15-10/

##FilebotTool shows an error message when I try to rename a torrent that has foreign characters.

This is a known issue on windows versions of python2 caused by passing "wide" characters to spawned processes and unfortunately cannot be fixed. Currently FilebotTool only supports passing characters in the UTF-8 and Latin-1 characterset on windows. You can workaround this limitation by temporarily renaming problem files using only ASCII characters, and then running FilebotTool on the torrent. 

If you encounter this problem on a non-windows machine, please [open an issue](https://github.com/Laharah/deluge-FileBotTool/issues).
# Mod

This is a non-exhaustive list of the mod's features and extra information about them.

## Badges

Badges show you what other players in your current world are also using this mod by displaying an icon in the tab list and the nametag.

### Privacy

This sends your uuid to our server (which is running a fairly simple python backend, find the code in the `API` directory),
which then tells other clients requesting your uuid whether you are currently online or not.

Your uuid is only stored in the database for the time your are actively playing and removed afterwards via a `DELETE` request.


## Screenshot Sharing

Screenshot Sharing allows you to simply upload screenshots from your game to a server and have an easy way for others to view them.
This works by (mis-)using the simple pastebin-like service hosted by [gart](https://gart.sh) at https://bin.gart.sh to store 
images encoded in Base64. This obviously happens with gart's consent and support.

### Privacy

The image is stored (in its encoded form) for 1 week (168 hours) and then automatically deleted by the server.
No personal information ever gets sent from your computer to any server, including this one.
The only information that is sent to the server is the name of the image file (e.g. `2023-01-01_10.57.59.png`) and the actual
image data (encoded in Base64). 

The image data is stored unencrypted on the server, only protected by the random id that identifies this specific paste.

# Launcher

- WIP


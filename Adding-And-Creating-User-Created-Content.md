Currently ButterflyVR does not have any permanent servers open, or any system for downloading content packages to your device. Therefore, in order to see user created content such as avatars when joining a server you must first manually download and add the content. Currently there is no form of sdk or other tooling for creating content, so the process of doing so is also listed here.

### Adding user generated content
> [!CAUTION]
> While ButterflyVR takes steps to ensure content cannot contain malicious scripts, these protections have not been rigorously tested. You install content at your own risk
1. download the content you wish to add, a channel for posting avatars is available at our [discord](https://discord.gg/vHdewgkj3e)

2. If you are on windows, navigate to ``%appdata%\\ButterflyVR\\avatars`` (you must start the game at least once for this to appear)

    If you are on linux, navigate to ``.local/share/ButterflyVR/avatars`` (you must start the game at least once for this to appear)

3. If the download content is a zip file, extract it so that you have a single folder container the avatar info and pck

4. Place the folder in your avatars folder

5. If the game is currently running, close and reopen your avatar menu to see the new avatars, and click "reload all avatars" if other users equipped the avatar.

### Creating user generated content
currently there is no tooling for creating avatars, as such the process is manual. Additionally, content created this early in development is prone to breaking changes. If you wish to create content anyways please follow the following steps.

1. Download or clone the ButterflyVR repository
2. Open the project in the [godot editor](https://godotengine.org/) 4.4.1
3. Add the content you want to add to the game, this can consist of a single 'root' scene, subscenes within the main scene, and resources used by the scenes
4. Ensure you are not using any GDScripts otherwise your content will not be loaded, if you only intend to use the content privately you can allow scripts be following [these instruction](https://github.com/Butterfly-VR/ButterflyVR/wiki/FAQ#how-do-i-enable-scripts-for-avatars--i-get-a-warning-in-the-console-when-trying-to-load-a-custom-avatar)
5. (optional) If you are using a humanoid skeleton consider setting up and using the IKMarker node, more info is available in its docs
6. Once the content is complete use the export option, select only the root scene and choose "export selected and all dependancies", then export as pck
7. Locate the exported file, place it in a folder along with the following avatar.info file (placeholders in **s):
```
[metadata]
name="*avatar name*"
scene_path="res://*path to the root scene, cannot be the location of an existing file on the client*"
id=*random number, i recommend at least a few digits to avoid collisions*
```
8. you now have a complete avatar that can be loaded in the game
9 (optional) you can rename either the pck or info files as long as the file extension remains the same
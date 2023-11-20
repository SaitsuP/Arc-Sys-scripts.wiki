**To use this script, you'll need [FModel](https://fmodel.app/).**

It is recommended to use this script alongside [importCameraFromJson.py](https://github.com/SaitsuP/Arc-Sys-scripts/wiki/importCameraFromJson.py)
Look for the camera file you wanna import with FModel, right click and Save Properties.
![image](https://github.com/SaitsuP/Arc-Sys-scripts/assets/71902961/8f9b0f1e-2e81-4f32-88d8-c6965cd7a0c8)

In Blender, set your Scene frame rate to 60, then add a light source, make sure it's named "Sun" and open the script.
With the lpight source selected, run the script and navigate to where FModel saved your .json file (in my case it's in `ModdingUE4\Output\Exports\RED\Content\Chara\GKS\Common\Camera` then load it. Your light source should now have the lighting information from the game.
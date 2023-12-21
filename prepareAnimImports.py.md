Whenever you import Arcsys animations into Blender, you need to tweak them a bit before they become usable. That's easy if you're looking at just one or two animations, but this becomes very unwieldy when that numbers grows to 300+.

This script performs the following operations, in bulk, for all animations:
* Sets all animations to constant interpolation.
* Removes the object suffix from all NLA tracks & actions.
* Clamps bone scale to prevent absolute zero (which can cause issues in UE4).

Immediately after importing a mesh & animations, open prepareAnimImports.py (in Blender!), select the top level object in the 3D viewer, then run the script.

Stinky yuck eww before:
![script_b4](https://github.com/SaitsuP/Arc-Sys-scripts/assets/61998126/5dc97240-d1d4-44d8-a869-d0441b188ad5)

Shiny awesome yessss after:
![script_afta](https://github.com/SaitsuP/Arc-Sys-scripts/assets/61998126/a68b1551-d342-4a49-9213-f9767e990ed2)

**Before starting, keep in mind this works by bone names, so if there's any typos or slight differences in bone names between skeletons, this will not work.**
**As well, if skeletons were exported through different means, there's a chance this will not work. For example, a skeleton imported through gltf and a skeleton exported through Noesis.**

Select your destination skeleton, then hold down shift and select the source skeleton, like this:
![Screenshot_8](https://github.com/SaitsuP/Arc-Sys-scripts/assets/71902961/ea16a596-500b-4324-8aef-6b771e37c168)
After this, open the Scripting tab, open the script and simply run it.
![Screenshot_9](https://github.com/SaitsuP/Arc-Sys-scripts/assets/71902961/333ac38b-97ec-49d1-9b8c-7eb2373d8584)
This will result in the destination skeleton now having its bones positioned to the bones of the source skeleton.
![Screenshot_10](https://github.com/SaitsuP/Arc-Sys-scripts/assets/71902961/78ac28f6-a469-499f-a180-bcf40380a407)
To apply these changes, go into Pose Mode in Blender, press ctrl A and select "Apply Pose as Rest Pose"
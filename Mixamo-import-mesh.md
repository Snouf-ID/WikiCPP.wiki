Select armature, object->apply_all_transform
After, select Mesh, object->apply_all_transform
Now you can go back to mixamo with this new mesh, without scale and rotation, and import with "fbx" méthode.
Your animation will be good.

-> https://blender.stackexchange.com/questions/194201/why-applying-scale-to-my-armature-moves-its-position

It's because your armature has currently a pose, once you've applied the scale, go in Pose mode and reset the pose (AltR, AltS, AltG) and the armature will be back to its default position.

You've given your armature a pose, poses take the bones position in local space into account, if you apply the scale it changes the distances.
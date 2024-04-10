Hybrid Mode lets the developer create Unreal Engine Skeletal Meshes within Turbo Sequence Meshes.
The most common way:
- Unreal Engine Skeletal Mesh or UE Animation Systems in a range from 0 to 40 Meter
- Turbo Sequence Meshes with the faster Animation System in a range after this UE Systems 40 to 1000 Meters
- Of course 40 Meters is just a value which works good, you can always tweak the ranges

**The Hybrid Mode has a default fading behavior, which means it can smooth fade in and fade out between UE and TS**

### Default Hybrid Mode

1. Create a Data Asset derived from `TurboSequence_FootprintAsset_Lf`, or inherit `TurboSequence_FootprintAsset_Lf` from your own class, which allows modding.
2. Open it, and fill out the settings.
4. Assign the created Data Asset into one of your mesh spawn data, `FTurboSequence_MeshSpawnData_Lf` somewhere in your own animation controller where it makes sense for you.

You can tweak the functionality, create a derived class from `TurboSequence_FootprintAsset_Lf` and override the functions in C++, make sure the Data Asset is derived from your created override class.
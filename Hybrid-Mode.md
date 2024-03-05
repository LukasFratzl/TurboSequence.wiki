Hybrid Mode lets the developer create Unreal Engine Skeletal Meshes within Turbo Sequence Meshes.
The most common way:
- Unreal Engine Skeletal Mesh or UE Animation Systems in a range from 0 to 40 Meter
- Turbo Sequence Meshes with the faster Animation System in a range after this UE Systems 40 to 1000 Meters
- Of course 40 Meters is just a value which works good, you can always tweak the ranges

**The Hybrid Mode has a default fading behavior, which means it can smooth fade in and fade out between UE and TS**

### Default Hybrid Mode

1. Create a Blueprint derived from `TurboSequence_FootprintAsset_Lf`
2. Open it, and inside the Details Panel there is a property called `Unreal Engine Mesh Instance`, use your UE Mesh there
3. Create the Default Behavior as shown in the picture below:
 ![Footprint behavior](https://github.com/LukasFratzl/TurboSequence/blob/main/TS_WikiResources/DefaultFootprintBehavior.png)
4. Assign the created blueprint into one of your mesh spawn data, `FTurboSequence_MeshSpawnData_Lf` somewhere in your own animation controller where it makes sense for you

You can tweak the functionality how you prefer and like inside this BP or inside C++. By default, the Hybrid Mode works with a smaller ring: UE Mesh, greater ring: TS Mesh
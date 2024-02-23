# New Mesh Checklist

Skeletal Meshes are not compatible with Turbo Sequence; every skeletal mesh has to get converted into a Turbo Sequence Mesh Asset.

Here is a little checklist from the import of the Mesh to the production-ready Turbo Sequence Mesh:

### 1) Create a Material

- Materials for Turbo Sequence need to have the Turbo Sequence Position Offset Node plugged into the World Position Offset Pin
- The Material should have a Turbo Sequence Normal Calculation; there is Tangent Space and World Space, as well as an optional Flat Normal
- Turbo Sequence uses Niagara Static Meshes to render the Instances, which means the Material needs to have the Niagara Mesh Particle render feature
- Assign the Material to your Archetype Skeletal Mesh Character

### 2) Create the Static Meshes

- Open the Turbo Sequence Control Panel and follow the instructions until you generate the Mesh

### 3) Write or Use an Animation Controller

- Navigate to Plugins\TurboSequence\Resources and find BP_TurboSequence_MeshTester_Lf, drag and drop it into your map and assign the mesh
- Most Projects need to write specific Animation Controllers, in this case, there is a C++ API -> [Here](https://github.com/LukasFratzl/Turbo-Sequence/wiki/Get-Started-with-the-Scripting-API)

# Materials

The Material needs to support Niagara Mesh Particles, it needs a World Position Offset Pin.

Here a default Turbo Sequence Material in the most minimal way:

![Most Minimal Material](https://github.com/LukasFratzl/Turbo-Sequence/blob/main/TS_WikiResources/MostMinimalTSMaterial.png)

Turbo Sequence comes with prebuilt material functions; the use case is somehow clear by title.

![Material Function](https://github.com/LukasFratzl/Turbo-Sequence/blob/main/TS_WikiResources/MaterialFunctions.png)


# Control Panel

### How to show the Control Panel

Turbo Sequence has a custom Control Panel interface in Unreal Engine.
The Control Panel can be accessed from the drop-down menu.

![ShowCP](https://github.com/LukasFratzl/Turbo-Sequence/blob/main/TS_WikiResources/ShowControlPanel.png)

It has three sections:
- Reference Section
- Generate Setion
- Tweaks Section

It goes like this: reference the Mesh Asset, Generate the Mesh and optional tweak settings

## Reference Section

The Reference Section is a key part of Turbo Sequence.
It requires a Mesh Asset, without it, nothing works in the Control Panel. 
You can create a Mesh Asset by right click in the content browser of UE.

![Control Panel Reference Section](https://github.com/LukasFratzl/Turbo-Sequence/blob/main/TS_WikiResources/ControlPanelReference.png)

## Generate Section

Turbo Sequence works this way:
It does render a Static Mesh Model with Niagara, and the Material is deforming the Vertices of this Static Mesh to make it animate.
In order to animate a Mesh, you need bones and skin weight information, and TS gets this info from the Archetype Skeletal Mesh Model.

![Control Panel Generate Section](https://github.com/LukasFratzl/Turbo-Sequence/blob/main/TS_WikiResources/ControlPanelGenerate.png)

So the Generate Section is taking several steps:
- It lets you define a Skeletal Mesh Archetype for the generation (The Model you like to animate)
- It Generates Static Mesh, Level of Details based on your selection, 8–13 LODs is a good range
- It writes Bone information and Skin Weights into the Mesh Asset

After generating your model successfully, it should be ready for use.

## Tweak Section

The tweaks section is optional; sometimes you need to tweak the texture size to fit your personal mesh targets.
It highly depends on your target device; sometimes it makes sense to lower or raise it, but it always should be as close as possible to your target.

![Control Panel Tweaks Section](https://github.com/LukasFratzl/Turbo-Sequence/blob/main/TS_WikiResources/ControlPanelTweaks.png)

# Mesh Assets

Mesh Assets are Data Assets that store info about the Mesh, like all TS Mesh properties and Level of detail, as well as hidden data like Skin Weights, and bone indications for working with the CPU and GPU.

![Mesh Asset](https://github.com/LukasFratzl/Turbo-Sequence/blob/main/TS_WikiResources/MeshAssetExample.png)

When Tweaking the Mesh Asset, you can optimize a lot of CPU and GPU Times by simply iterating over, adjusting the settings and play testing.
Some performance optimization best practices can be found [Here](https://github.com/LukasFratzl/Turbo-Sequence/wiki/Performance-Optimization-Guidelines).
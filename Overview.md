# Turbo Sequence Overview

Turbo Sequence is a modern way to render Skeletal Meshes.
It's using GPU Instancing with Niagara to bypass draw calls which are mostly the bottleneck of traditional rendering systems.
Turbo Sequence is using bones to animate the meshes, which allow IK and Sockets and Layer Mask Blending per Bone.

## What is Turbo Sequence

Turbo Sequence is a Plugin for Unreal Engine 5 which is Open Source with the MIT Licence.
The advantage point from using VATs is the fact that Turbo Sequence is using bone joint bending instead of pre computed animations.
Turbo Sequence is trying to bypass draw calls to one draw call per archetype which has an advantage point compared to traditional Skeletal Meshes.

## Features

* Playing Animations
* Stop Animation
* Get IK Transform
* Set IK Transform
* Tweak Animation ( Speed, Weight, Start/End Transition )
* Most Possible Skeleton Rig Support without Bugs
* Blend Spaces
* Switch Material
* Switch Mesh
* Editor UI
* Windows Support
* Linux Support
* Dynamic Chunked Async Animation Loading
* Get Socket Transform
* Get Animation Curves
* Root Motion
* Animation Layer Masks Per Bone
* Optimization: 16 or 32 bit Textures
* Optimization: Smart Vertex iterations on the Material
* Optimization: Update Groups
* Smooth, Flat Normals
* Level Of Details
* Multi-Mesh-Character Animations
* Blueprint Support
* Hybrid Animation Mode between UE System and TS System
* Add Instances
* Remove instances
* Per Instance Custom Data

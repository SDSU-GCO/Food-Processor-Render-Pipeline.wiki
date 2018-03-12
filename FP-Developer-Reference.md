## Food Processor Lighting Engine

### Description
Food Processor (abbreviated FP) is a Scriptable Render Pipeline (SRP) developed by GCO. Our goal is to build a powerful, yet flexible and easily extendable rendering system in order to meet the creative desires of the team. 

#### Motivation
Currently, Unity is developing (or has developed) two SRPs, Lightweight and HD. Lightweight is too limited to reach the visual quality desired, and HD is being tuned for consoles where the GPUs are often more powerful than the CPUs. However, our primary target is PC, both gaming and non-gaming computers. Non-gaming computers often rely on integrated graphics components. While integrated GPUs are not powerful, they support the latest graphics APIs (DirectX 12 and Vulkan). While past APIs such as DirectX 11 and OpenGL required driver optimizations for each game (which economically made no sense for integrated graphics), the latest APIs allow a lightweight driver to achieve near-maximal performance by giving more control the the game developers. Both AMD and Intel are in full support of this. This change makes targeting integrated graphics feasible while still maintaining spectacular image quality for higher-end systems. 

#### Design Considerations
Our main objective is to build a system that can scale down to integrated graphics without having to limit high-end visual quality or re-author our visuals for the lower-end hardware. We want to support hundreds of realtime lights and shadows as well as all of the volumetric visual effects, cinematics, and decals. But in order to make a minimalist version of this system work on low-end hardware, we need to take into account the problematic areas of rendering and mitigate their impact. Integrated graphics suffer from 4 major issues: slower clocks, less threads, low bandwidth, and less cache. However, they use modern architectures that allow for cohesive branching and compute to be effective unlike mobile GPU implementations. As such, our goals are to reduce the amount of texture sampling, reduce the number of heavy lightloop pixel shader invocations, and migrate as much of the work to the CPU as is reasonable.

#### Implementation
Our solution is heavily based off of the work of Hawar Doghramachi and Jean-Normand Bucci in GPU Zen V.01. The technique is referred to as Deferred+ and completely decouples geometry from surface information by storing only the screen-space geometry data in the GBuffers. This drastically reduces texturing overdraw (a problem with traditional deferred rendering) yet still benefits from reducing the lighting calculations to the visible pixels. However, where our approach differs is that we will be doing all culling, batching, and cluster light assignments on the CPU utilizing Unity's new C# job system. Because material information needs to be separated from the rendered objects, all objects have to be drawn via command buffers rather than through the traditional SRP API. This will likely be a major performance loss at first, but will improve with the addition of the burst compiler and will allow more aggressive LOD solutions and ECS design optimizations in the future.

#### Target Features
We hope to reach equal or superior rendering quality to Unity's HD pipeline. This includes:
* Camera Relative Rendering
    * Unlike HD, we can actually support this CPU-side
* Lighting
    * Lightloop with support for hundreds of lights (Clustered lighting)
    * Area lights
    * Light cookies
    * Optimized shadowmap rendering for static lights 
    * Contact shadows for main lights
    * Volumetric lighting for all light sources
* Decals
    * Deferred override decals (cheap)
    * Blended decals (via clusters)
* PBR and NPR materials
    * PBR surface types
    * Subsurface Scattering
    * Non-photo-realistic surface types (stylized)
    * Unity's Shader Graph
    * Texture array packing
    * **Does not support layered multi-UV texturing!**
* Visual Effects
    * Phenomenological Transparency
    * Distortion
    * GPU Particles
    * GPU Particle Lights (maybe)
    * TressFX Integration
* Unity's Post-Processing Stack V2 Integration
* Course Pixel Rasterization 
* Separate Stencil Buffers for geometry and materials
    * Stencil buffer order-independent depth masks out of the box
    * Stencil buffer portals and reflections
    * Fresh stencil buffer for materials and post-processing
* Enumerated culling classifications separate from Unity layers
* May eventually support n-1 rendering
* Supports completely custom renderer types 
* Async computer support optimizations
    * Volumetric lighting
    * GPU skinning
    * Particle simulations
    * Procedural skeletal animations (like trees in wind)

#### Limitations
There are some downsides to this system that should be made note of.
* Only one UV channel supported for materials
    * All other textures need to be sampled in geometry pass and stored in GBuffer (lightmaps do this)
    * Detail textures are really tough (except when triplanar texturing is used). Possible solutions:
         * Volume-encoded UVs (tough to author, but completely eliminate problem and reduce bandwidth)
         * Dependent UV texture (untested)
         * Re-rasterize or early shade nearby objects (similar to clustered forward with or without depth prepass)
    * Splat particles can't work in lightmap space
* No MSAA (used for course pixel rasterization instead)
* Not great out-of-the-box performance for consoles (may improve in time)
* No Unity native occlusion culling support (anyone want to build a Unity shader-compatible rasterizer out of C# job system?)

***

### API
Nothing here yet! (Coming Soon™)
***

### Milestones
#### Phase 1 - Get our feet wet.
* `[100% Complete]` **Goal 1: Create a simple custom render pipeline and renderer.**

   * Build a simple _Scriptable Renderer Pipeline_(SRP) which clears the camera and loops through all of the custom renderers in the scene and draws some value (likely a constant color) associated with the custom renderer on the objects. Use command buffers for the rendering.
   * Build a custom mesh renderer that adds itself to the global list during `OnEnable()` and removes itself during `OnDisable()`. It requires Unity's mesh renderer component.

#### Phase 2 - Core algorithms.
* `[0% Progress]` **Goal 2: Write a naive C# frustum culling job and a debugging system.**

   * Utilizing the Unity C# job system, design and create a C# frustum culling job and a debugging system to accompany it.
   * Write filtering jobs that will separate renderers into several different queues based on a Queue Mask, static vs dynamic, and a Layer Mask (or pre-filter them into separate global lists which might be a win if this data is constant).

* `[0% Progress]` **Goal 3: Develop a Multi-pass system.**

   * Pass 1. Draw the G-buffer.  
   * Pass 2. Encode materials into the depth buffer.  
   * Pass 3. Draw the material properties. (Draw a basic unlit texture)  

* `[0% Progress]` **Goal 4: Produce a *light-list* and assign it to clusters.**

   * Create a custom light component that is added to a global list.
   * Create a global buffer for two types of lights: non-clamped light (Directional Light) and clamped light (Clamped Directional Light, Point Light, Spot Light, Area Light, Line Light, ect.)
   * Create a starting offset 3D buffer for the clusters.
   * Create the cluster linked list of light indices. Bonus points if the lights are consecutive in a cluster.

#### Phase 3 - Features we can add as we want them. Steal this from Unity as much as possible.
* `[0% Progress]` **Goal 5: Add proper shading and lighting calculations for opaque objects.**

   * Implement PBR Standard.
   * Implement PBR Anisotropic.
   * Implement PBR Clear Coat.
   * Implement PBR Transmission.
   * Implement PBR Subsurface Scattering (Split Lighting).
   * Implement PBR Irridescence.
   * Implement Cel Shaders.
   * Support Shader Graphs and/or surface shaders to feed the above shading models.

* `[0% Progress]` **Goal 6: Add shadow support.**

   * Generate static shadow atlas.
   * Render directional light (non-clamped) shadow cascades for dynamic objects (or everything if the light moved).
   * Render clamped light shadows for dynamic objects (or everything if the light moved). Associate this per visible light rather than all lights in scene.

* `[0% Progress]` **Goal 7: Add Light Cookies support.**

   * Generate 2D cookie atlas.
   * Generate 3D cookie atlas.

* `[0% Progress]` **Goal 8: Add transparent object support.**

   * Use a set of forward passes for transparency.
   * Note this does not include alpha testing.
   * Implement Phenomenological Transparency Algorithm.
   * Add distortion support.
   * Add shader models which take advantage of transparency properties.

* `[0% Progress]` **Goal 9: Add post-processing support.**

   * Render out required properties such as normals and reflection strength and motion vectors.
   * Fill in Post Processing Stack callback parameters.

* `[0% Progress]` **Goal 10: Add decal support.**

   * For non-blending decals, draw the decal to the GBuffer after the opaque pass. 
   * For blending decals, store in a clustered acceleration structure (cheese structure).

* `[0% Progress]` **Goal 11: Optimize Everything.**

   * Use a Bounding Volume Hierarchy or mega-voxel structure for culling.
   * Implement some form of occlusion culling.
   * Add instancing renderers.
   * Add offscreen low res particles support.
   * Add LOD renderers.
   * Add custom renderer types and hooks.

* `[0% Progress]` **Goal 12: Add Global Illumination and ambiance support.**

   * Use either Enlighten lightmapping or voxel cone tracing for GI.
   * Add volumetric effects such as atmospheric scattering.
   * Add procedural skybox with cloudscapes.


***

### Goal 1 Details
The first place you need to go to is here: [Basic Render Pipeline](https://github.com/Unity-Technologies/ScriptableRenderPipeline/blob/master/TestbedPipelines/BasicRenderPipeline/BasicRenderPipeline.cs)

Notice that there are three classes in this particular C# file. The first is `BasicRenderPipeline` inheriting from `RenderPipelineAsset`. RenderPipelineAsset inherits from `ScriptableObject`, which means it is an asset type and we can create instances of it in the project folder. This class has two jobs: store predefined settings and generate class instances that drive the rendering and lighting.

So what kind of settings can this RenderPipelineAsset hold? It can hold the number of clusters the screen is divided into, or it could hold the number of waffles in a tile. It may hold the max number of lights that can be viewed at once, the max number of indices to lights that can be stored in the Cheese structure, the number of lights that are allowed to cast realtime shadows, the max number of cookies, the max number of decals in the Cheese structure, MSAA sampling mode, default shaders and materials, you get the point. If not, here is an example that has some of these things: [Lightweight Pipeline Asset](https://github.com/Unity-Technologies/ScriptableRenderPipeline/blob/master/ScriptableRenderPipeline/LightweightPipeline/LWRP/Data/LightweightPipelineAsset.cs)

The second thing you'll see in the BasicRenderPipeline is some code that allows for the creation of the asset using a menu item. This has a hardcoded path. You can see how LightweightPipeline does it where it adds an icon and allows the user to edit the name, and then once the name editing is done, the actual asset is created. In that case, all the code regarding LightweightPipelineResource does not apply. 

So your first challenge is to create our lighting engine branding. HDRenderPipeline is already taken, so come up with a name for our render pipeline as {CustomName}RenderPipeline. 

Second, you need an icon that brands our render pipeline. Find a square image (like a 512x512) and import it into your Unity Project wherever it makes sense.

Third, create a new script named {CustomName}RenderPipelineAsset. Edit this script to include a namespace (you can make it an extended namespace if you like) and make the class inherit from RenderPipelineAsset. Include the following code at the top:
```csharp
using UnityEngine;
using UnityEngine.Experimental.Rendering;
#if UNITY_EDITOR
using UnityEditor;
using UnityEditor.ProjectWindowCallback;
#endif
```

First add a public color field to the class.

Now add some code that will add a menu and create an asset. The menu should be at "{CustomName} Rendering/Create/Render Pipeline Asset". You'll need to wrap it in a `#if UNITY_EDITOR #endif` block. After you get that working, your next step is to create the asset the fancy way. First, fetch your icon using the following:
`var icon = EditorGUIUtility.FindTexture({string of your icon name});` Then use:
`ProjectWindowUtil.StartNameEditingIfProjectWindowExists(0, ScriptableObject.CreateInstance<{Some inner class name that inherits from EndNameEditAction}>(), "{Default Asset Name}.asset", icon, null);`

I'll let you figure out from the example how to write the EndNameEditAction inheriting class. The steps in the Action override that you need are: Create Instance, Initialize the color of the instance, create asset, and call `ProjectWindowUtil.ShowCreatedAsset({instance});`

Now that that's done, you should be able to create and delete these assets in the project window in Unity. However, you'll notice the icon doesn't stick. To make the icon stick, select the script, and click on the C# icon. The "other" option will let you select the icon. It will change the icon of the C# script, as well as all the assets the script produces.

Everything that we have done so far works for any ScriptableObject, not just RenderPipelineAsset types. So let's get into building a custom render pipeline!

Create a script called {CustomName}RenderPipeline. Add the same namespace as the previous script and use the UnityEngine.Experimental.Rendering namespace as well as the UnityEngine.Rendering namespace. This class will inherit from `RenderPipeline`. 

Unlike the asset, a RenderPipeline is a runtime-only class. Our asset can actually create several of them and swap between them if we want it to, but we won't because these RenderPipeline classes can reserve quite a bit of memory, especially VRAM. 

Now the coolest thing about RenderPipeline classes is that we actually get to define their constructor and destructor! So let's take advantage of that constructor. We'll use it to get a reference back to the asset and read its values. Add a private reference field, and then request the asset in the constructor. Then inside the constructor, assign the field. 

Let's head back to {CustomName}RenderPipelineAsset.cs. This is our factory of our custom RenderPipelines, so we want to be able to create our custom RenderPipeline from here. Look back at `BasicRenderPipeline.cs` and see if you can't figure this one out!

Got it?

Good.

Now let's get into some rendering! To start, we need to attach our asset to Unity so it knows to create our pieplines. Edit->ProjectSettings->Graphics is where we need to go.

Our next step is to override the `Render` method. Here's the documentation for this: [RenderPipeline.Render](https://docs.unity3d.com/2017.3/Documentation/ScriptReference/Experimental.Rendering.RenderPipeline.Render.html)

The first thing we need to do is call the base class Render method. This just does some validation for us. After that, we get to do what we want. You may have noticed that BasicRenderPipeline delegates all the rendering to a static class. If we were drunk, we could delegate our rendering to a MonoBehaviour attached to a rock at the bottom of the lake in World 1. But we're going to try to keep our code close to home and not deal with a pasta mess.

Your next challenge is to clear all of the cameras render to the color chosen in the asset. To do this, you need to employ the power of a `CommandBuffer`. Documentation here: [CommandBuffer](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Rendering.CommandBuffer.html)

However, this is a class, which means it is a reference type. That means that when we destroy them or let them go out of scope, we accumulate garbage that our garbage collector has to deal with. Since CommandBuffer instances can be reset, we could cache them, but then we have to pass these references all over the place and keep track of them in three different places (fields, constructors, and methods using them). YUCK! 

The better solution is something called pooling, and fortunately Unity already figured this one out for us. Copy [this script](https://github.com/Unity-Technologies/ScriptableRenderPipeline/blob/master/ScriptableRenderPipeline/Core/CoreRP/CommandBufferPool.cs) into your project. It is a static class, so call `CommandBufferPool.Get("Optional argument to name your shiny new CommandBuffer")` when you need a CommandBuffer and call `CommandBufferPool.Release({your CommandBuffer variable}) when you are done with it.

To get a better understanding of what we will be doing next, you need to understand Command Queues. Command Queues are a set of instructions stored in a queue that will get executed later on. `ScriptableRenderContext` and CommandBuffer are both command queues. Calling most methods to them simply adds a command to their queue. And CommandBuffers can even be cleared with `Clear()`. What is important to note is that adding an `ExecuteCommandBuffer` command copies the contents of the CommandBuffer to the ScriptableRenderContext, so it is safe to dump the contents of a CommandBuffer immediately afterwards. CommandBuffers are automatically cleared when released to the pool and are always empty when fetched from the pool.

The other thing to know about is render targets (essentially GPU pixel outputs, be it texture or monitor display). The is only one active render target (or array of render targets) a GPU can process at a time, so we often have to switch targets before executing anything. 

So to clear the cameras to a background color, you need to do the following for each camera: `SetupCameraProperties` (the method handles setting the active render target to the camera's), clear the active render target to the desired color using a CommandBuffer, and attach the CommandBuffer to the ScriptableRenderContext. Don't forget to submit your context when you are done!

Did you get it working? Can you change the background color by changing the color value? Sweet!

Alright. Ready to get that custom renderer Monobehavior? Make that script, tell it to execute during edit mode, and require it to have a MeshRenderer. Store the MeshRenderer as a property with a public get private set during OnEnable. Then in the {CustomName}RenderPipelineAsset, create a public static list of your custom renderers. Each custom renderer component should add itself to that static list during OnEnable and remove itself during OnDisable. 

During rendering, you'll be able to fetch these along with the cached MeshRenderers where you can find the material. You'll need to use pass at index 0 and your materials should use an unlit color shader, and all rendering should be done using CommandBuffers. For this unlit color shader, you can use the one below, but make sure to change the name of the RenderPipeline as noted in the comments.

```shaderlab
//Update your path name for selecting the shader here
Shader "YouForgotToGiveThisShaderAPathName/Unlit Opaque Color"
{
    Properties
    {
        _Color("Tint", Color) = (0.5, 0.5, 0.5)
    }

    

    SubShader
    {
        //Update to use your render pipeline. It should be named after the runtime class (LightweightPipeline), not the asset (LightweightPipelineAsset)!
	Tags { "RenderType" = "Opaque" "RenderPipeline" = "YouForgotToUpdateTheNameOfYouRenderPipelineHere"}
		
	Pass
        {
            //Lightmode is the shader pass name
	    Tags { "LightMode" = "Base" }
            HLSLPROGRAM
            #pragma multi_compile_fog
            #pragma vertex Vertex
            #pragma fragment Fragment

	    #include "UnityCG.cginc"

	    half3 _Color;

	    struct Attributes
	    {
		float4 position : POSITION;
	    };

	    struct Varyings
	    {
		float4 position : SV_POSITION;
	    };

	    Varyings Vertex(Attributes input)
	    {
		Varyings output;
		output.position = UnityObjectToClipPos(input.position);
		return output;
	    }

	    half4 Fragment(Varyings input) : SV_Target
	    {
		return _Color;
	    }

            ENDHLSL
        }
    }
}
```

If you manage to finish all that, your next step is to clean up the code and project file structure. Then commit this to GitHub as a new branch named {CustomName}_2017_3.
***

### Milestone 2 Details
It's time to start implementing the core algorithms. We're going to switch gears towards the Unity 2018.1 beta to help us out. Start by installing the Unity Hub Beta. This is a cool tool for managing multiple different versions of Unity. Afterwards, we can install the Unity 2018.1 beta directly through the Hub. This is going to take a while, so there's a few things you should do while you are waiting. The first is to clean up the code and rename your scripts appropriately to whatever is the name of your custom render pipeline. This is mandatory, or else I'm not going to be able to tell you if your code looks right or not. Second, you can check out this link: [Assembly Definition Files](https://docs.unity3d.com/Manual/ScriptCompilationAssemblyDefinitionFiles.html) Eventually we will want to get this working, but our codebase isn't big enough yet to matter. Up to you if you want to get it working now or later. The third thing you can do is read all the way through the next few goals, so that it becomes apparent what will or will not be discussed and why you are doing the things you are about to do.

**The following single paragraph is outdated. The project was upgraded to 2018.1 rather than recreated and the dependencies were added via Unity's Package Manager. **
Once the installations complete, we are going to create a new project via the Hub for the 2018.1 beta using the Lightweight (non-VR) preset/template/starter/Whatever they call it when you get to this step. This template is going to set up a bunch of stuff we care about, along with some stuff we don't. Once the project opens, you'll probably want to create a new scene right away, so go ahead and do so. Afterwards, you can start migrating some of your C# files. You want have to migrate CommandBufferPool because that was included in this template (along with all of the Core SRP scripts).
**End outdated info.**

Make sure things are still working. Odds are, there's a few things that are broken.

1. Icons don't show up in the scene view.

Add the following into your camera rendering loop:
```csharp
#if UNITY_EDITOR
                // Emit scene view UI
                if (camera.cameraType == CameraType.SceneView)
                    ScriptableRenderContext.EmitWorldGeometryForSceneView(camera);
#endif
```

2. You get errors regarding supported rendering features.

In your RenderPipeline constructor, create a new instance of [SupportedRenderingFeatures](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Experimental.Rendering.SupportedRenderingFeatures.html), fill it out (false and none for probably everything, we'll enable these features later down the line), and assign it to the `active` static property.

All set now? Good! Let's talk about performance and performance targets. We are currently targeting PC, where either everything is strong (gaming computers), or the CPU is way better than the GPU (integrated graphics). Consoles are usually the other way around, but we won't worry about them for now. There's a couple of simple solutions to that problem.

So in our game, we want to remove as much work from the GPU as possible, and then when we have a good GPU to work with, we can add all sorts of extra effects. These include particle lights, wind blowing in trees (with more accurate physics), more moving shadowed lights, ect. 

Our algorithm limits the amount of times we do all the heavy texturing and lighting calculations to the bare minimum. However, to do this we have to write a large amount of data per pixel per every visible triangle we draw. Right now that's 128 bits + 32 bits for Unity's native GI solution + 32 bits for detail texture UVs. We could potentially get this down to 96 bits using Volume Encoded UVs and Voxel GI, but we'll discuss that later once we have a better idea of what kinds of models people make and what kind of texturing quality we desire.

However, the GPU can't figure out which triangle pixel is the topmost until we run it through the vertex shader and rasterize it. On high end GPUs, this doesn't matter at all because of Async Compute allows the idle math units to chomp down numbers while the rasterizer does its thing. But on the low end? That rasterizer isn't going to keep up at 30 frames per second for a scene with 500 million polygons!

We can drastically reduce the number of polygons we process by reducing the number of objects we draw. Most of the objects in our 3D view can't be seen by the camera anyways, so we can skip those without any visual difference. We call this "culling". There's two types of culling: View Frustum Culling and Occlusion Culling. We can do this on the CPU on a per object basis. It don't have to catch everything. As long as we don't cull anything that should be visible, we are fine. As such, we'll take as many shortcuts as we can to make this task simple for the CPU. 

We extend this concept even further for lights, in which we only want the lights affecting the clusters to be taken into account. There's not a huge number of lights, so it would actually be faster to calculate the light assignment on the GPU assuming each cluster had it's own array, but we would also be limiting ourselves to a maximum number of lights per cluster and wasting a lot of VRAM. Or we could pack it all into a linked list, but that can be slow on a GPU whereas CPUs are pretty fast at that. For now we'll assume our bottleneck is the GPU and put our light assignment algorithm on the CPU. 

So ultimately, Goals 2 and 4 are really just CPU math data problems not at all different from physics, flocking systems,  Minecraft's block behavior system, Breath of the Wild's large open world object management, or procedural generation. 
***

### Goal 2
**During the 2/23/18 GCO meeting, we came up with a powerful algorithm to solve this problem. Skip down below for the solution.**

This goal states out two components: cull and classify. We eventually need several lists of visible objects for the different stages of rendering. We want to separate the opaque objects from the transparent objects. And cutouts are in their own class. We also want to group objects together by material, and distinguish between static and moving geometry. We could pre-filter many of these things by having the renderers add themselves to separate lists from the start, but some of the objects might show up in more than one list, like a glass window on a building making the building have both opaque and transparent parts. So do we cull a master list that contains lists of indices to all the duplicates in the other lists? Don't forget we have to add and remove renderers from these lists at runtime as GameObjects are enabled and disabled. Did you follow that? If so, I will tell you to use a stack to keep track of indices that are empty when elements are removed (by assigning null) so that you aren't shifting items around. Otherwise I think you see this is a fairly complicated problem. Let's break down the rules:

First, we need to talk about state changes. Basically, if we have two sets of objects, one with material A and one with material B, it is faster to draw all the A objects and then all the B objects than to alternate. This is due to the "state change" or the instructions of what and how to draw, changing between every draw call wasting time on both the CPU and GPU. If we have the same mesh with the same material, we can just repeat draw it several times at different locations in one go. We call this "instancing". But there's also a trick we can use for objects that don't move. If all the objects share the same material (even if the mesh data is different), then we can group them together as a single mesh and just draw ranges of triangles rather than the full mesh. We call this "static batching". However, at the same time we want to be drawing objects closer to the camera first because depth testing can save pixel shader invocations. And now this got really complicated again, as we have a lot of materials with a lot of textures and colors and sliders that we want to group and sort and batch and match.

Except we don't.

We actually only have a few materials. Why? Because we are deferring all of the "material" properties that describe the surface coloring. When we draw the initial geometry, all we care about is the vertex data and what modifications we do to it. Truth is, most of our objects do one of the same 3 or 4 things to the vertex data. So theoretically, we could pack all of our static objects into one giant mesh and draw 80% of our scene in one draw call, just submitting the ranges of the mesh we want to draw in an array. Except Unity is stupid and doesn't expose the multi-draw API that would let us do exactly that. If you want you can go pester Unity on the forums about adding mesh multidraw support for custom static batching. But for now we'll stick to just submitting one triangle range at a time. It will still be fast as we won't be changing the mesh buffer between draws.

There's one other aspect we should take into account, and that is draw order of visual effects. We might want to draw holes or portals or mirrors or silhouettes of a character otherwise occluded. I'll go into more details on how we can do these things in Goal #3, but for now we need to know that we'll need a group of objects called masks which will render before anything else. 

So with all this in mind, what do we need to cull, sort, and classify? And what can we pre-filter?

Well, for one, an object can only be static or dynamic, so we can easily pre-filter that. An object also either has bone animations or doesn't. And the ones that do are always dynamic.

Each camera needs to perform frustum culling and may also cull based on layers.

Masks need to be extracted first, as each mask could potentially activate another camera.

You'll need to separate the objects based on their transparency settings. Opaque, Alpha-Tested Cutout Opaque, Early Transparency, and Late Transparency.

For each transparency group, you will want to separate objects by static batches and by instanced meshes.

For opaque and alpha-tested opaque, you'll want to sort the renderers in closest-to-camera to farthest-from-camera within their batches and instances (as well as the leftovers). The two transparency stages are sorted farthest to closest.

For moving shadow-casting lights, you'll want to apply the same steps as the cameras.

For static shadow-casting lights, only the non-static objects have to be included.


And to make things more challenging, if we want to multi-thread this, all our operations have to happen on lists (or native lists, which is a new Unity type for the jobs system) of structs which only contain value types (and all this data has to be stored in another struct inheriting from IJob). You'll have to use indices to refer back to the renderer Monobehaviours (or lists that hold compacted renderer data).

Spend some time drawing out how you want to manage the data structures, and take baby steps when writing the algorithms. It is ok to start with a single-threaded algorithm not dispatched by a C# job. 

So to summarize, you'll need to filter the following data:
1. Render Layer (a 32 bit bitmask)
2. Render Mask
3. Opacity Stage (Opaque, Cutout, Early Transparent, Late Transparent)
4. Renderer Type (Mesh, Skinned Mesh, Particle System, Line)
5. Renderer Mobility (Static, Dynamic)
6. Vertex Material
7. Static Batch 
8. Instancing Mesh

What about UI? I'll get to that later. But first, let me give you some more details about culling.

First, let's define the difference between frustum culling and occlusion culling. Frustum culling checks what would be theoretically visible in the camera view if everything was partially transparent. Occlusion culling checks what objects are completely hidden by other objects in the camera view. 

Occlusion culling is an interesting topic. Some games do it completely on the CPU, others do it completely on the GPU, some do a mix. Some games make use of the previous frame's rendering to get a close starting guess, but this breaks whenever the camera teleports or moves quickly. Unity uses an middleware called Umbra to do occlusion culling. Umbra does it's work by building a visibility acceleration structure for static objects, constructing optimized occlusion meshes, and then CPU rasterizing these occlusion meshes into a low-res buffer to check occlusion. It is honestly a pretty slick system. However, Unity does not expose enough API for us to use it in our own culling, and Unity does not give us the list of Renderers after doing its own culling, which we need to extract the materials. So there's a second thing to bug Unity about on the forums. Oh well. Unity occasionally borks the Umbra integration anyways. Long story short, we can implement it later if we feel like it. Keep your eyes open for algorithms!

But now let's talk about frustum culling, the type of culling nearly every game uses because it is simple and effective. But rather than me introduce to you some concepts, I'll let this video do it: [Video Link](https://www.youtube.com/watch?v=4p-E_31XOPM)

Instead, I'll just point out some cool optimizations. First off, Unity uses world-space axis-aligned bounding boxes. You can fetch these from the Unity Renderer component. The camera frustum culling planes can be fetched from ScriptableCullingParameters. You'll have to set up a CullResults with the camera to get these. You can use the normal of the plane to determine which point of the bounding box to test. You can look up the algorithm and figure out how to optimize it. Another optimization is that if an object fails a plane test, it is most likely going to fail that same plane test. So you can cache it in the renderer Monobehaviour for each culling frustum and get a bunch of early outs. There's other tricks and papers you can read if you wish to get the most performance out of the algorithm. Lastly, using a bounding volume hierarchy might offer some massive speedups for eliminating several objects in a single check. But maintaining the BVH for non-static objects could be tricky.

What about UI, lights, decals, probes, ect?

We'll be using Unity's built-in culling system to handle UI. At that point, we'll also have the choice of whether or not we want Unity to cull the lights and probes or if we should do them ourselves. This is because unlike renderers, Unity exposes these after culling in the form of C# lists. We'll have to do our own culling for decals. Decals, lights, and probes will all need further processing in Goal #4.

I suggest having one person focus on the filtering and binning while the other focuses on the frustum culling.

I haven't had the chance to practice with the C# Job system yet so I'll let you fish out your own information on how to use it.

#### The Noodle Solution
The basic idea of the algorithm is that we can represent the entire classification information as a 64 or 128 bit integer. Then by sorting these integers, we end up with an ordered list of renderers to draw such that we can quickly iterate through and batch the renderers appropriately. The classification IDs are generated either at editor time or at runtime through game logic.

The solution makes heavy use of Unity's C# Job system. Unity provides several container types designed for the C# Job system. I'll refer to these containers as *Native Containers* in the following text.

The algorithm works in three stages for each camera: Cull and filter, Sort the Renderers, and Fill the Command Queues. The first two stages can be run in parallel for each camera and forced complete during the third stage. 

**Stage 0: Data**

First, we keep two lists of renderers: Static and Dynamic. Since most of our cameras in the scene will only want access to dynamic renderers, having this separation can save us having to filter these out. We can either use .Net lists or we can create our own that allows for empty spaces and keeping track of those spaces for faster adding and removal. 

Second, our lists of renderers cannot be accessed inside a C# Job (and thus can't be used in multi-threaded code) which means our access to this array should be minimized as much as possible during rendering. To fix this, we can move the info in our renderers needed for the C# Jobs into Native containers. This is an ECS approach, where our Renderer componenets contain indices into the array with the actual data rather than store it directly. 

We need two different Native containers with different struct types used throughout the algorithm.

```csharp
public struct FPRenderFilterData
{
    // This provides a means to get back to our FPRenderer component.
    // It might not actually be necessary if we make our algorithm rock-solid.
    public int index;

    // This provides a means to get to the Noodles in a C# Job
    public int noodlesStart;
    public int noodlesCount;

    // This is optional depending on the C# Job execution techniques used.
    public bool visible;

    // Filter information
    public int layer;

    // ...

    // Bounds: Can either be UnityEngine.Bounds
    public Bounds bounds;

    // or a subset
    public Vector3 minBounds;
    public Vector3 maxBounds;

    // As a side note, using the early-out plane testing is actually not optimal 
    // in this algorithm due to the number of potential cameras and additional 
    // required bandwidth. BVH culling will provide enough optimization for us.

    // BVH data
    // Whatever BVH data is needed goes here...
}

public struct FPNoodleData
{
    // This index back to the FPRenderer IS necessary.
    public int index;

    // This will either be 64 or 128 bits split into 2 64 bit numbers.
    // Needs to be unsigned for sorting to work with encoded enums
    public ulong noodleKeyA;
    public ulong noodleKeyB;
}
```

**Stage 1: Camera Filtering**
Culling and sorting is used to cut down the number of objects down as much as possible as fast as possible. It involves 3 steps: course culling, filtering, and fine culling. The coarse culling is optional.

*Step 1: Coarse culling.*
Coarse culling is where we take whole groups of objects that won't be moving and cull them all at once without having to iterate through the group. This is done using an *axis-aligned bounding volume hierarchy (AA BVH)*. Depending on the implementation, building this could be fairly expensive and slow down our Unity Editor and the work of the level designers. If this is implemented, add a dirty flag that allows this step to be bypassed once an object has been added or removed until the BVH is rebuilt. For performance reasons, the BVH should only be 1 to 3 levels deep.

There's a couple of ways the BVH could be built. One method (and probably the fastest) is to build this right into our static list of objects. Since this is happening either at editor time or once during level load, garbage collection isn't a big concern here. However, the BVH would have to be built into a List or NativeArray (or NativeList once that comes out). If built using a .Net List, be sure to update the mirrored FPRenderFilterData Native container.

At runtime, there should be a FPRenderFilterData in a Native container with a built BVH that can be sent to a C# Job. The job will then parse the BVH given the camera frustum and output only the objects in the bounding volume hierarchies that passed the frustum culling test into a new FPRenderFilterData Native container. If done correctly, less than about 25 frustum tests should be needed to cull 80% of the objects in the objects in the scene.

*Step 2: Filtering*
A camera may only want to render certain types of objects, such as objects on a certain layer or with a specific type or renderer. At the same time, the camera might want to exclude a particular object. The filter step is a C# Job (or two, see note after step 3) that takes all the camera filters and a FPRenderFilterData Native container of objects containing these filterable properties. It outputs a new FPRenderFilterData Native container with only the objects that passed the filter.

If this process becomes more expensive compared to Step 3, the two steps can be swapped.

*Step 3: Fine Frustum Culling*
This step uses a C# job (or two) to perform frustum culling on the remaining objects in order to reduce the number of objects to what is visible by the camera. The optimization uses the plane intersection test along all 6 planes. At meetings I have mentioned an optimization in which we keep track of the last failed plane, but the amount of data tracking to actually do that is prohibitive when we have multiple cameras. Instead, if you are really desperate to improve performance, see if you can use some heuristic that can be evaluated in less than 5 multiples and 10 adds.

*Notes on C# Jobs for Steps 2 and 3*
Steps 2 and 3 can each perform two different processes that can be either combined or separated. The first process determines visibility while the second builds the output Native container. There are performance tradeoffs as to combining or separating the processes and I honestly don't know which is actually faster.

In combining the processes, an element that passes the test is immediately added to the output Native container. This saves Native container space (and consequently bandwidth) at the cost of a branch and having to process the data sequentially.

In separating the processes, each element is first tagged as a pass or fail. Then the elements are iterated over again and for each element tagged "pass", the element is added to the output Native container. This allows the actual testing iteration to use IJobParallelFor (can multi-thread the individual job) and removes a branch divergence away from the test math code, but it comes at a memory cost and having to iterate through each of the elements twice. 

After Step 3, the input to Step 3 can be discarded.

Step 3 can also output a stripped-down version of FPRenderFilterData to save bandwidth.

**Stage 2: Sorting**
Sorting is used to organize the visible objects such that they can be easily consumed and processed by the GPU. The sorting parameters should be pre-packed into integers called "Noodles" which is what makes this algorithm simple and fast.

We first start off with our FPRenderFilterData Native container and the static FPNoodleData Native container. Using the index ranges in the FPRenderFilterData to index and copy the values out of the static FPNoodleData Native container, we build up a new FPNoodleData Native container which we will apply the sort to. Some of the data might be dynamically altered during this process too. For example, most objects will want to encode how far away they are from the camera. This happens in a C# Job of course. 

As for what sorting algorithm to use, note that log2 n at worst case will be less than 20. So O(n log2 n) algorithms will actually beat out O(kn) algorithms if k > 20 (this is the case for radix sort). Quick sort is probably the best option, but there might be others that are equally valid.

Also, I don't know if we can use recursion directly in a C# Job. However, we can give a job a pre-requisite job that needs to be completed first, so that's cool. We'll need to test this stuff. And if we need to multi-thread this, we can easily separate the most significant bits into buckets, and then sort each of the buckets with a bunch of scheduled jobs, and then finally recombine the buckets with one last job.

Input for sorting is the Native container of noodles, and output is a sorted Native container of noodles. Doesn't matter if the output is the same container or a new one. Use whichever is faster.

**Stage 3: Filling the Commands (Drawing)**
This stage mostly operates on the main thread, and uses the sorted Native container of noodles as well as direct access to the List of FPRenderers. For each camera, the main thread is going to force the camera's C# Jobs to complete. (Note we don't force all the cameras to complete at once, as some of the later camera jobs can run on helper threads while we fill our commands on the main thread for the current camera.) 

The details of how this command filling works will be handled in later goals. It will use a little bit of polymorphism, some masking, and a ton of batching techniques. It will also be the most heavy main-thread code in our entire system, and we might try to figure out how to multi-thread some of this in the future as Unity evolves.

But for now, there's one more C# Job we need to take care of during this step.

There's two types of cameras in our game: cameras that render data, and cameras that do actual lighting and shading. The latter requires a little bit more information about our renderers that ideally we would like to calculate off the main thread while the main thread is building the CommandBuffers. We need the screenspace bounds for each type of surface material. This involves taking the bounding box of each corner of each rendered object and multiplying it by the camera's view-projection matrix. Then these values need to be min and maxed in 2D for each surface material that the object uses.

We'll have to discuss how we want to obtain the surface materials and handle this task in person.

***

### Goal 2.5 - Fun with stencils
This is a little fun exercise to help ease the transition between massive data management and GPU stuff. We'll be making a really cool effect where one object will cut holes out of another. Depending on which goals have made significant progress so far, you might need a little bit of setup. 

Our renderer needs some important data. It needs an 8 bit render bitmask that can ideally be configured in the editor as well as a boolean or two representing if the renderer is a mask caster or receiver. Bonus points if you let them have different masks for cast and receive (such that you can cut a hole out of another hole). 

Mask casters should be rendered first for performance reasons. This might be set up elaborately in Goal 2 or you may need to make a quick secondary list to drop the casters into (and unregister and re-register (if enabled) within the OnValidate callback of the FP renderer component). 

So lets talk depth and stencil tests. When drawing opaque 3D objects, objects write to something called a *depth buffer*, also referred to as the *z-buffer* since it is on the z axis in camera space. This keeps track of how far away an object is from the camera at a per-pixel level and thus can figure out if one pixel covers another. We can declare whether or not the depth test *passes* by setting a qualification test (<, <=, ==, >=, >). Depth is usually stored in 24 bits and is mapped pretty weird. But obviously computers would rather work in 32 bit blocks than 24 bits, so the GPU packs another buffer for the pixels known as the *stencil buffer*. 

A stencil buffer does exactly what it sounds like, it can mask out which pixels can be drawn when depending on a multitude of variables. It can specify a single reference value that can be used in comparisons or written to when an object draws. But it has individual masks for reading and writing. You can choose from several different stencil comparison operations as well as what to do with the stencil value for every combination of z test passing or failing and the stencil test passing or failing. However, it is only when the depth and stencil tests pass that the object is drawn. For more info, search "stencil" in the Unity scripting references and see what you discover.

So about making holes, lets start with the simple case where holes can't cut holes into other holes. Essentially, casters can't be receivers at the same time. 

The casters are rendered first (unless you isolate the receivers as well from the don't cares, see next paragraph), with a stencil reference of 255 and a write mask matching the casting render bitmask. They write the stencil with *replace* only if they pass the depth test.

The meshes that have no bits in the bitmask (normal objects) will simply zero out all 8 stencil bits if they pass the depth test. Additionally, these could be rendered before everything else with the stencil completely disabled, which might be better for performance. 

The receivers are tricky, as how they behave changes depending on several pass/fail factors. In the case that a receiver fails the depth test, nothing should happen to the stencil. This is the *keep* case. Otherwise, we have to play some trickery. The receiver needs to clear out the stencil bits for the holes it isn't affected by since it will now be covering them up (think tree leaves waving over the ground from a higher-altitude camera), but it needs to leave all the bits alone if it fails the stencil test since it won't actually exist at that pixel. At the same time, if just 1 of the bits fails, then the stencil test needs to fail.

Here's how to do it: Set the reference to 0, set the read mask to the receive bit mask, and make the pass condition *equal*. Then, bitwise invert the receive bit mask and set that as the write mask. Only if the depth test passes and the stencil test passes should the stencil be modified. The two options for modification are *replace* and *zero* which are effectively the same. 

Cutting holes into other holes is a little more complicated, but I will leave that as an exercise for you. You might need a pre-pass in which you clear the stencil buffer to all 1s to start with.

So how do we get these into code? Well unfortunately, stencils in Unity have to be written in the shaders rather than C# in Unity. I think Unity was trying to be clever by doing this, but it ended up making things quite backwards. They fixed in in SRPs, but you can only set it when using Unity's built-in culling, not the way we are doing our drawing. But fortunately, we can do some clever shenanigans to set this up cleanly using something called **MaterialPropertyBlocks**. What these things do is allow us to override some of the material properties for a single renderer without reloading or duplicating the whole material. We can use these to drive our stencil properties from C#, as long as we set up the properties in shader code first. So let's look at our very simple shader first (or this can be done to the g-pass shader if Goal #3 is that far).

At the top we have the `Shader` declaration followed by the menu path. Just below that is the `Properties` block. This is kinda like the `public` fields of a MonoBehaviour in that these are values that by default show up in the Unity inspector. In fact, you can even add MaterialPropertyDrawer attributes to the properties to make things become exponential sliders or not show up in the inspector. There's all sorts of inputs you can add to these. You can read about them here: [Shader Properties](https://docs.unity3d.com/2018.1/Documentation/Manual/SL-Properties.html)

Next up is the `SubShader` block. There's only a couple of useful things we actually put directly inside this block. The first is we specify the type of transparency features as well as the SRP we are using. We can also set the `PreviewType` to be something other than a sphere (assuming the unlikely that that feature works when you are working through this). In addition, an `LOD` value can be given (outside of the tags block without quotes). We can set up different SubShaders for different LOD levels and lower the maximum LOD level allowed for weaker hardware through C#. 

Inside the SubShader block we see one or more nested blocks called `Pass` blocks. At first, we can specify in the tags either the lightmode or the pass name. At the time of writing this, I haven't figured out which we'll need to use when rendering with CommandBuffers. But that's where it will go.

Underneath the name is where we can set up the stencil, depth test functions, and color alpha blending settings. In the example shader, these are omitted and left to defaults. We'll come back to this.

Next, we see the `HLSLSPROGRAM` block. Everything underneath this until `ENDHLSL` is hlsl code, which is very much C-like. If you look on the internet, you might see "CG" replace "HLSL" in these contexts. They are almost identical, to the point where I probably couldn't tell you the differences. We use hlsl because it is modern and Microsoft actually has pretty good documentation.

Right off the bat, we see our main pre-processor directives. One of those is a multi_compile_fog that shouldn't be there. But multi_compile type statements are used to make different shader variations. Essentially, we can define several pre-processor keywords and choose which ones are active for the shader at runtime. This creates "variant" copies of the shader though so it should only be used where the cost of swapping shaders is worth the optimization. More often, we'll use these to define features that can be enabled or disabled in the game's graphics settings (shadows, GI, volumetric lighting, detail textures, ect.). A directive missing from the example is a `#pragma target 5.0` directive. This says what kind of graphics hardware and API are required for the shader to work. We'll be using some pretty advanced tech so we set this value to the highest to start with. We can pull these numbers back if we need to. But for now, we are pretty safe for Windows for anything Ivy Bridge or higher. Not sure where MAC support is at yet. After that, we define our shader functions. In this example, we only use vertex and fragment shaders, but we could add geometry and tessellation stages too. And then we have our includes. We'll be defining our own includes as well as including things from a shader library, but for now we are just using an include built right into Unity's engine.

Afterwards, we define a global variable that has the same name as the property. This is the actual variable Unity will be writing into right before our shader is run. We call such a variable a **uniform** as it is the same for all threads running the shader with the current material settings.

Next, we define some IO structures. The first is the `Attributes` struct. The name could be anything. But what this one defines is the vertex data that our vertex shader needs. Inside, we define our data types, variable names, and then there's that colon and all caps word. We call that a **SEMANTIC** and it tells Unity what to put into the variable so that we can name the variable whatever we want. It may seem weird at first, but it is kinda cool. In our case, we want the 3D position (which is actually a float4 because of perspective correction math) but don't need anything else. We could have asked for the TANGENT, NORMAL, vertex COLOR, or uvs TEXCOORD0 - TEXCOORD3 and possibly more. The second struct defines the data that gets output by our vertex shader, interpolated, and sent to the fragment shader. Here the important semantics are SV_POSITION, and TEXCOORD0 - TEXCOORD31. If you need all 32, I'm guessing you are doing some either incredibly optimized or just plain wrong. Note that despite having the same name, the varyings TEXCOORD values can be used for just about anything. 

Now we are at our vertex shader. It does one thing, call a Unity-defined function that multiplies our vertex position by a matrix defining how it should appear on the screen. We could do the multiplication ourselves using the matrix which is defined as a uniform in an include file we included, but this way prevents us from screwing it up. 

And finally we reach our fragment shader. Notice there's a semantic here too. We could have packed our output into a struct, which we do when we render to multiple textures at once, but this shows another way semantics can be used. And finally we end our shader code. Right before the last } we could have added a command defining a custom material editor gui. But the default was good enough for us. 

So how do we add stencil support to this? Well first we need to add `Properties` for all the different stencil enums and masks. These will all be of type `Float` but will not have the uniform variables defined below. They will also have the attribute [HideInInspector] in front of them. 

Next, you can write out your depth and stencil blocks in the pass outside of the hlsl block based on this documentation: [Stencil Shaderlab](https://docs.unity3d.com/2018.1/Documentation/Manual/SL-Stencil.html) Use [_PropertyName] for the values you want to use. Make sure the property defaults are set to whatever your "don't care" objects should use. The enum values match the C# values found at the following: [StencilOp](https://docs.unity3d.com/ScriptReference/Rendering.StencilOp.html) and [CompareFunction](https://docs.unity3d.com/ScriptReference/Rendering.CompareFunction.html) You will probably need to type these into Visual Studio to figure out the actual values. 

If everything goes correctly, the shader should compile and everything should be the same. 

We'll drive these values using OnValidate using the following APIs: [Renderer Overrides](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/Renderer.SetPropertyBlock.html) and [MaterialPropertyBlock](https://docs.unity3d.com/2018.1/Documentation/ScriptReference/MaterialPropertyBlock.html). Note that the string name of the variable is the actual Property variable name, not the display name in quotes in the shader.

I'm going to guess that by this point you can figure out what you need to do to the C# code. If not, read the documentation I linked a little more carefully. And if you are still stuck, let me know what you are stuck with. If you can't answer that question, then stop playing trial and error and start thinking about the problem you are trying to solve.

To test, you'll need a hole-like mesh. Or you can use a quick and dirty trick where you set the shader's culling mode to front face. You'll notice that cutting holes can sometimes expose the hollow insides of other objects. It looks weird, but with the right combination of meshes, looks awesome!

Good luck! Have fun!
***

### Background
* Forward Rendering
* Deferred Rendering
* Tiled Rendering
* Clustered Rendering
* Deferred Texturing with Clustered Lighting
* Job System
***

### Terminology
 * **Waffle:** Group of threads in lock-step.  
 * **Salad Pass:**  The texturing and the shading pass.  
 * **Cheese Structure:** Clustered Light Acceleration Structure.
***
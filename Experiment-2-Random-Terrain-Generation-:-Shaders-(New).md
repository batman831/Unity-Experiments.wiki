Algorithm for terrain generation is nice and good, but a plain terrain without any textures and water looks boring. So the next step is to add texture to our terrain.

## Terrain Shaders
It is reasonable to texture terrain not with one single texture but with many textures depending upon say height, or slope of that surface of terrain. So for example, we could have flat region in terrain to be shaded as grasslands whereas sloppy region of terrains to be shaded as mountains.

Since the texturing/painting of terrain is context dependent, that is texture on a particular vertex of terrain depends on its height/slope, we have to write a custom shader to achieve this effect. Here I've used the new unity Shader Graphs which enable us to create shaders in a visual node-based interface rather than writing the code.

The idea is as follows -
Terrain may be painted using colors for simple purposes or texture or noisy color for more advanced purposes. Moreover, differentiation between a mountain and grassland could be determined by 2 methods -
1. Via **height**- that is, any part of surface above a particular height is mountain and any part of surface of terrain below it is a grassland. By using a smooth-step function it is possible to create consistent shaded/textured terrains.
2. Via **slope**- that is, instead of using height as a distinguishing factor we use 'slope' of that vertex as the deciding factor. Slope of a vertex in terrain is defined as dot-product of normal vector with Vector3.up, we could classify the vertex as belonging to mountain surface if it's slope is greater than some threshold value. Again, by using a smooth step function it is possible to create smoothly shaded terrains. _Terrains shaded/textured using this method look more realistic_ as the algorithm itself is more organic.
The implementation of these methods is slightly different than the theory for we also need to consider another classification - sand (where there is sand, there should be water). Also shaders are normally coded without using any ifs and else so the implementation is slightly complex. Refer to shadergraphs for exact detail on implementation.

So, we have 3 modes of texturing - color or noise or texture, and we have 2 shading methods - height or slope. This gives a total of 6 possibilities and thus you will find 6 terrain materials in the `materials` folder and corresponding shadergraphs in `shaders` folder.

## Water shaders

The terrain is still incomplete, for the lack of water. As a hack, right now to implement water another terrain is created which is of same dimensions as that of original terrain but is instead flat. By setting the y-coord of this mesh to be equal to sea-level we can simulate water.

Plain water looks rather ugly. So the water uses a animated shader. An animated shader is one which textures a mesh such that the texture and/or it's properties change with time. In water shader called `WaterMoving.shadergraph` 2 things happen - 

1. **Vertex translation to produce waves** - By generating a voronoi map and using it as height map for vertex of water map and then animating the voronoi by making angle offset as function of time, we can simulate standing waves in the water.

2. **Texture offset to produce movement** - By animating the offset of water texture we can simulate the water as moving.

These 2 effects combined create a simple moving and waving water shader.
## Setup instructions

Clone the folder Raycast Shadow into your desktop and simply drag and drop into your unity assets folder. I guess it should work if you open the scene Raycast Shadow.unity, you should see everything setup already (The script Raycaster would be disabled by default, make sure to enable it back).

In case the things don't work out as expected and you are unable to load the unity scene file you would have to create your scene for test. Just drag some cubes and sphere into a plane. For best results arrange them such that no 2 cubes are _parallel_ to each other. If you absolutely want to make them parallel at least add a slight change to rotation of one cube. Next choose an object as a Raycaster for this scene. Add the Raycaster.cs script to it. Now, create another object (empty!) and add MeshRenderer and MeshFilter to this new object. Set them up and leave the mesh in MeshFilter as None. Attach the MeshCreator.cs script to this object. This object would be responsible to generate mesh in runtime. 

**Important** - By default mesh renderer does not have any material, in such cases a pink plane is rendered. Add a material to mesh renderer.

Now set up the parameters in Raycaster.cs. For default use NUMBER_RAYS = 180, RANGE=10, SKIP_FACTOR = 5, ITERATION_PASS = 5 and drag the reference to MeshCreator in mcr. This should do it.

If you need to also see lines in raycast as I have shown them in examples, do this - open the script Raycaster.cs, search for Debug.DrawLine in code. Un-comment those lines. Save, and return to scene. Now make sure Gizmos is turned on in your scene view/game view. Now, you should be able to see lines when you hit Play.

You are ofcourse encouraged to experiment with different parameters to see which suits best for your use case.
## The insight
The terrain generation algorithm uses a pretty simple (and original) and beautiful algorithm. Here is the insight.
Suppose we have a 256 X 256 canvas. Let's spray it all HSV(0, 0, 0.5). If you are not familiar with HSV values just understand that this represents the grayscale color 50% black (or 50% white). Our canvas now looks like -

![img of 50% black canvas](https://imgur.com/6KxaE1k.png)

Now, suppose we are only working in grayscale and we have all colors from 0% black to 100% black. We pick one color at random (the probability distribution is such that colors at extremes have higher chance to be picked) and _spray_ it on our canvas. By _spray_ I mean that brush tool in most photo editors like GIMP or Photoshop with diffused texture selected. 1 Spray means selecting that brush tool, picking a random color and clicking anywhere on screen once. Let's do a few more sprays. After about 50 sprays we end up with something like this -

![Canvas with 50 sprays](https://imgur.com/4IsuXUr.png)

Observe how the sprays blend into each other. There is not distinctive color boundary. After a few more sprays we end up with -

![Canvas with 200 sprays](https://imgur.com/kSp7e6X.png)

^200 sprays complete

![Canvas with 300 sprays](https://imgur.com/xtZJYIJ.png)

^after 100 more sprays. Looks kind of ugly but that's not the point. What if we take a blank canvas (like we just did), and then randomly do 100 sprays on it (like we just did) and use the image we just obtained as a heightmap for generating a terrain? We could agree on the convention that HSV(0, 0, 0.5) = mean sea level and use what we just obtained to create a terrain? By the nature of blending of color sprays we are guaranteed a smooth terrain without doing anything mathematical or anything involving vector calculus in our algorithm! Isn't that amazing.

This is the core of algorithm here. Using sprays to create random smooth terrains.

## The code

### First steps

First step to implement such an algorithm would be too create a script that can create a mesh out of height map. To test it, I created some heightmaps in external software (GIMP) and imported them into unity as Textures. Now, I created a script that takes a `Tex2D` heightmap, reads it vertex by vertex and sets the height of corresponding vertex in generated according to grayscale value of that vertex in texture.

The basic idea is to first lay out a flat terrain mesh and then raise each vertex to some height read from heightmap. If you are not sure how to create a mesh at runtime, it's a good time to read Unity manuals on procedural mesh generation. Also, have a look at Tex2D scripting reference for methods to read from texture file.

The first part of process is complete. Now, it's time to generate random heightmaps of our own. Since it's inefficient to actually create a texture file first and then read from it, the code maintains a 256 X 256 float matrix which is supposed to be filled by grayscale values of pixel at that point with assumed convention that HSV(0, 0, 0.5) = 0.0f, thus each float in that matrix is assigned a value in range [-0.5, 0.5]

### Simulating the 'Spray' in code

It's easy too do spraying in a software like GIMP but it's not so easy when you have to do it in your code, because now you need to bother yourself with spraying actually works. The basic idea is simple, when you spray at any point, the point at which you spray gets max effect of spray and effect of spray decreases with distance in some _fashion_. But we need to know what fashion exactly? Let's save ourselves the trouble of figuring out the formula ourselves and use Unity's help instead. I initialize a `public AnimationCurve spray_texture` and plot what I feel is the _fashion_. Right now, I use something like this -

![Curve of spray intensity vs distance](https://imgur.com/tnnvEAp.png)

What you see is a _distance-normalized_ curve of spray intensity (effect of spray) vs distance of point from point of spray. Of course it's not hard coded and is thus fully customizable. If you did not follow what I just did and wondering where does an _Animation_ Curve fit into the picture, it's good time to consult Unity docs for AnimationCurve. AnimationCurve is a powerful tool in unity and is used for lots of other purposes than just animation.

So now, we have our spray ready except for one thing - the color of spray. The effect of spray at any point is equal to `spray intensity at that point * spray color (grayscale value, ofcourse)`. So we have this spray color missing from our equation. I could have decided to choose a random color from black or white, but instead I did something more customizable and interesting. I again initialized `public AnimationCurve height_probability` to something like -

![Curve of height_probability](https://imgur.com/uvVGnsn.png)

What you see is something very similar to probability curve but not quite it. It is actually a inverse cumulative probability graph. Put simply, on the Y-Axis you have possible values (outcomes) and on the X-axis we have our random variable. The graph is such that points in Y-Axis which correspond to flatter slope are more likely to occur. Now, it's trivial how we are going to use this in our code. Using `Random.value` we chose a random value between 0.0 .. 1.0 and evaluate the height_probability at this point. The answer obtained is our value for spray color. By construction the height_probability graph as show is such that there is a higher chance for extreme grayscale values to be picked.

Final algorithm for spray -
1. Pick a random point in 256 * 256 space.
2. Choose a random spray_color as discussed above
3. Iterate over all points in neighborhood (-r <= x, y <= r)
4. For each point, **increment** it's value by  spray_intensity (calculated for that point) * spray_color

### Putting it all together

Now that we've our spray tool ready, we can finish generating the random height map. Let's we are doing 100 sprays

1. Loop 100 times
2. Each time, spray at a random point

The float matrix after this operation would be our height-map. Now just set the mesh vertices to heights accordingly.

### Mixing them together

Since generating actual terrain and generating heighmap are 2 independent concepts here, we can have the heightmap randomly generated and a custom height created by some external program mixed together.

`return GetHeightFromTex(x, y) * weight + GetHeightFromFloatMap(x, y) * (1-weight);`

where `weight` is 0.0 .. 1.0

This allows us to create more dynamic terrains. For example, you could be in a need of random terrain but you require that terrain has a mountain at it's centre or maybe walls surrounding it from sides? Superimposing enables you to preserve this creative freedom.
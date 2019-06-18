## Batching

We saw the need to reduce both the number of rays as well as triangle count of our mesh to increase performance. We will first try to optimize mesh by reducing triangle count without sacrificing resolving power (that is, number of rays fired).

Let's get started. The first thing to note is, _if the surface is planar_ we don't really need too many rays to scan it. A ray at the surface start and a ray at surface end is enough to map the surface into our mesh. This is what I am talking about -

![Batching in action](https://imgur.com/9xXbb6C.png)

Look how I ignore all the rays except the 2 rays at 2 ends of that cuboid. Because really, these many (2) rays are enough to represent the surface of cuboid. This is **batching**. Although we are still firing 180 rays, we are ignoring all except the rays at the start and begin of surface.

### How it works?

During firing rays, An array of end points is maintained and the last filled position. Next, we have a concept of _normal_ and _slope_. Normal is just the normal vector of surface, nothing new, except for one thing even the end points corresponding to ray not hitting any surface are also given a normal vector. These are given a normal vector called `NO_NORMAL` which equals `Vector3.down` just for convention.
Slope is defined as change in normal vector. `slope = normal_now - normal_before`
There are a total of 4 variables maintained in code - `normal_now`, `normal_before`, `slope_now`, `slope_before`
The condition is that if `slope_now` and `slope_before` are different then either the surface is curved or we are at 'end' point of a surface. Why the concept of slope is used instead of normal is something worth pondering over.

There is, however, an interesting catch. It is implicitly assumed that if `slope_now` == `slope_before` then the 2 points lie on the same surface. It is again interesting to ponder over why this assumption is not completely correct. Nevertheless, the algorithm makes this assumption as the fail case is relatively quite rare and in our particular scene care has been taken to completely eliminate it.

### The algorithm

1. Add the very first end point (end point of first ray of 180 rays) without any question into the array.
2. Afterwards, for every end point keep calculating slope_now and normal_now
3. Check if slope_now is equal to slope_before, in that case have this point replace the previous stored point in array (can be easily done by not incrementing the counter of last filled position). This is the batching step.
4. Otherwise if slope's are different _proceed for iterative optimization (covered in next article)_ or otherwise just add this point to array at a new position (increment the counter of last filled position).

## Skip-batching

Batching is good for rays that fall directly on a planar surface. But remember we also assigned a normal `NO_NORMAL` to all the end points which do not correspond to any surface. By assigning them all with the same normal we are essentially treating them as being in same surface. Thus, the previous algorithm would also batch them together. This is unwanted because these points correspond to a curved trajectory indeed and not a planar one. It is best to not batch them together but at the same time we probably do not want so many of them. We want to approximate the curved trajectory but is a little overkill to store end points at a difference to 2 degrees. This is where I used skip-batching. Basically, batch together points in intervals. Like say, batch every 2 points together. This is equivalent to saying skip 1 point every time. Similarly we could say, skip 5 points every time and so on to reduce triangle count while still tracing out a curved trajectory. To illustrate -

![Batching in action](https://imgur.com/9xXbb6C.png)

(Without skip-batching)

![Skip-batching enabled](https://imgur.com/LDVLkwk.png)

(Skip batching enabled and skip factor set to 5 (or 4 I don't remember))

Note :- Skip batching is different then just reducing the number of rays. Reducing the number of rays reduces the _resolving power_ of the system. Skip batching is a way to reduce triangle count without compromising with the resolving power. It gives performance increase by giving less triangles to create every frame not by casting lesser rays!
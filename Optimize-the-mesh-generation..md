## Batching

We saw the need to reduce both the number of rays as well as triangle count of our mesh to increase performance. We will first try to optimize mesh by reducing triangle count without sacrificing resolving power (that is, number of rays fired).

Let's get started. The first thing to note is, _if the surface is planar_ we don't really need too many rays to scan it. A ray at the surface start and a ray at surface end is enough to map the surface into our mesh. This is what I am talking about -

![Batching in action](https://imgur.com/9xXbb6C.png)

Look how I ignore all the rays except the 2 rays at 2 ends of that cuboid. Because really, these many (2) rays are enough to represent the surface of cuboid. This is **batching**. Although we are still firing 180 rays, we are ignoring all except the rays at the start and begin of surface.

### How it works?

During firing rays, An array of end points is maintained and the last filled position. Next, we have a concept of _normal_ and _slope_. Normal is just the normal vector of surface, nothing new, except for one thing even the end points corresponding to ray not hitting any surface are also given a normal vector. These are given a normal vector called `NO_NORMAL` which equals `Vector3.down` just for convention.
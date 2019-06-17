## What's this?

You might have seen this effect already if you have played many stealth games. It's a command mechanic to mimic line of sight of player/enemy to give games a more realistic stealth feel. This is the effect in action.
![Screenshot showing effect in action](https://imgur.com/jp64lFg)
The white light you see here is not actually a light but rather a mesh generated at run-time and which changes it's shape according to object's surroundings! No lights were used during the process :)

##How it works?

Basically, raycasts. If you are not sure what raycasting is, it is a good time to look up Unity docs.
Surroundings are _perceived_ by firing many rays throughout 360deg. This gives you something like this-
![Image showing raycasting in action](https://imgur.com/RHadZFz)
The current setup uses about 180 rays, so that's 1 ray every 2 degrees. Max range of ray is set to 10, so if a ray does not hit any object before that it stops at distance of 10.
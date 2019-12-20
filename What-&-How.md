## What Is It?

Simulate this effect on mobile:
  1. Transparency varies with water depth.
  2. Color changes according to water depth.
  3. Shadow simulation on water.

***

## How To Use?

You don't have to use water texture. All you need is a water normal map and a alpha texture map.
## 
<div align=center><img src="https://github.com/RavenTKF/High-performance-water-shader/blob/master/img/AlphaTex.png" width="128" height="128" /></div>

alpha texture map contains red channel for water depth and green channel for shadow.

<div align=center><img src="https://github.com/RavenTKF/High-performance-water-shader/blob/master/img/R.png" width="128" height="128" /><img src="https://github.com/RavenTKF/High-performance-water-shader/blob/master/img/G.png" width="128" height="128" /></div>

Color and light direction can be modified in inspector.

<div align=center><img src="https://github.com/RavenTKF/High-performance-water-shader/blob/master/img/Inspector.png" width="256" height="512" /></div>

LightColorSelf：Sun color
LightDir：Sun Dir (Y means the distance between sun and water,it can effect water color)


***

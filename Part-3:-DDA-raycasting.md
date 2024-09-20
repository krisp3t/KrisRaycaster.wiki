## DDA Algorithm
In Part 2, we discussed the naive approach to raycasting, where rays were cast in small increments until they hit a wall. However, this approach has significant performance drawbacks due to the number of calculations per ray and the risk of missing walls altogether.

To improve both the speed and accuracy of our raycasting, we use the **Digital Differential Analyzer (DDA) algorithm**. The key idea behind DDA is that instead of incrementally moving the ray by a fixed distance, we calculate the exact distance needed to move to the next horizontal or vertical grid line. 

We will once again loop through every screen column every frame:
```cpp
for (int16_t screenCol = 0; screenCol < SCREEN_WIDTH; screenCol++)
{
// ...
}
```

We need to convert X coordinate of our camera (current screen column) to screen space:
```cpp
float cameraX = 2 * screenCol / static_cast<float>(SCREEN_WIDTH) - 1;
```

Then, we calculate our ray vector. On the image, we can see rays when cameraX is -1, 0 and 1. Ray vector direction will tell us the direction of every next step (towards pos/neg X, pos/neg Y). We will also need the informate whether the ray hit a tile horizontally or vertically later.

![Ray vector](https://lodev.org/cgtutor/images/raycastingcamera.gif)

```cpp
Vec2f rayDir = { dir.x + cameraPlane.x * cameraX,
                 dir.y + cameraPlane.y * cameraX };
Vec2 step = { rayDir.x > 0 ? 1 : -1,
              rayDir.y > 0 ? 1 : -1 };
bool isHitVertical = false;
```
We will not use the distance of this ray vector in our algorithm, we only care about its direction. However, we will define **`deltaFactor`**. `deltaFactor.x` tells us the scalar by which we have to scale rayDir that its x-component will be 1 (since we will move by 1 tile horizontally at a time), Similarly, `deltaFactor.y` scales rayDir so that its y-component becomes 1 to help us move vertically one tile at a time.

![Vector dx dy](https://www.physicsthisweek.com/wp-content/uploads/2017/03/Vector-Course-Image-1.svg)
```cpp
Vec2f deltaFactor = { std::abs(1.0f / rayDir.x), std::abs(1.0f / rayDir.y) };
```

Now, we need to figure out how much we need to travel from player position to first horizontal edge and first vertical edge.



## Resources
- [Lode's Computer Graphics Tutorial: Raycasting](https://lodev.org/cgtutor/raycasting.html)

In-depth explanation of efficient DDA raycasting algorithm. (Explanation images of grid taken from there)

- [Super Fast Ray Casting in Tiled Worlds using DDA](https://www.youtube.com/watch?v=NbSee-XM7WA)

- [ssloy/tinyraycaster](https://github.com/ssloy/tinyraycaster/wiki)
- [Ray casting in early computer games](https://en.wikipedia.org/wiki/Ray_casting#Ray_casting_in_early_computer_games)
- [vinibiavatti1/RayCastingTutorial](https://github.com/vinibiavatti1/RayCastingTutorial)
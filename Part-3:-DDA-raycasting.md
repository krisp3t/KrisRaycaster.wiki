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

## Resources
- [Lode's Computer Graphics Tutorial: Raycasting](https://lodev.org/cgtutor/raycasting.html)

In-depth explanation of efficient DDA raycasting algorithm. (Explanation images of grid taken from there)

- [Super Fast Ray Casting in Tiled Worlds using DDA](https://www.youtube.com/watch?v=NbSee-XM7WA)

- [ssloy/tinyraycaster](https://github.com/ssloy/tinyraycaster/wiki)
- [Ray casting in early computer games](https://en.wikipedia.org/wiki/Ray_casting#Ray_casting_in_early_computer_games)
- [vinibiavatti1/RayCastingTutorial](https://github.com/vinibiavatti1/RayCastingTutorial)
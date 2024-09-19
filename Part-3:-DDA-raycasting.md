## DDA Algorithm
In Part 2, we discussed the naive approach to raycasting, where rays were cast in small increments until they hit a wall. However, this approach has significant performance drawbacks due to the number of calculations per ray and the risk of missing walls altogether.

To improve both the speed and accuracy of our raycasting, we use the **Digital Differential Analyzer (DDA) algorithm**. The key idea behind DDA is that instead of incrementally moving the ray by a fixed distance, we calculate the exact distance needed to move to the next horizontal or vertical grid line. 


## Drawing floor and ceiling
Texture mapping floor and ceiling is quite complicated and more performance intensive, so I've decided to simply draw horizontal lines with linearly interpolating starting and ending color, which still gives a nice visual result. On top of these walls will be drawn later.

```cpp
void Raycaster::drawHLines(uint16_t* fb, uint16_t x, uint16_t y, uint16_t width, uint16_t height, uint16_t fromColor, uint16_t toColor)
{
    // Assert arguments are valid...

    // Assuming RGB565 format
    uint8_t fromR = (fromColor >> 11) & 0x1F; 
    uint8_t fromG = (fromColor >> 5) & 0x3F;
    uint8_t fromB = fromColor & 0x1F;

    uint8_t toR = (toColor >> 11) & 0x1F;
    uint8_t toG = (toColor >> 5) & 0x3F;
    uint8_t toB = toColor & 0x1F;
  
    for (uint16_t i = 0; i < height; i++) {
        float t = static_cast<float>(i) / (height - 1);
        uint8_t r = static_cast<int>(fromR + t * (toR - fromR));
        uint8_t g = static_cast<int>(fromG + t * (toG - fromG));
        uint8_t b = static_cast<int>(fromB + t * (toB - fromB));
        uint16_t interpolatedColor = (r << 11) | (g << 5) | b;
	for (uint16_t j = 0; j < width; j++) {
            fb[SCREEN_WIDTH * (y + i) + x + j] = interpolatedColor;
	}
    }
}
```

![Ceiling, floor](https://i.ibb.co/Sf6sfXx/Screenshot-2024-09-19-143332.png)

## Resources
- [Lode's Computer Graphics Tutorial: Raycasting](https://lodev.org/cgtutor/raycasting.html)

In-depth explanation of efficient DDA raycasting algorithm. (Explanation images of grid taken from there)

- [Super Fast Ray Casting in Tiled Worlds using DDA](https://www.youtube.com/watch?v=NbSee-XM7WA)

- [ssloy/tinyraycaster](https://github.com/ssloy/tinyraycaster/wiki)
- [Ray casting in early computer games](https://en.wikipedia.org/wiki/Ray_casting#Ray_casting_in_early_computer_games)
- [vinibiavatti1/RayCastingTutorial](https://github.com/vinibiavatti1/RayCastingTutorial)
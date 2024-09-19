## Raycasting
Raycasting is a efficient rendering technique to create an illusion of a 3D world from a 2D playing field. The most well known example is id Software's [Wolfenstein 3D](https://en.wikipedia.org/wiki/Wolfenstein_3D) from 1992, considered the first 3D shooter ever.

![wolfenstein](https://lodev.org/cgtutor/images/wolf3d.jpg)

These were the days before graphics cards - everything was software rendered, blitting pixel by pixel without much parallelism. True software 3D rendering is very slow, but raycasting could work on computers slower than our STM32. 

The idea is to cast a ray for every vertical slice of the screen until it hits a solid object. Based on the distance from player's eyes to collision, we can calculate object height to create an illusion of perspective, in which objects further away appear smaller.

### Limitations
The player cannot look up or down or only in limited angles with shearing distortion.

## Map
We define the map as an array, which we can imagine as a 2D grid. In our example, the map grid is size 16x16. It can be whatever integer size, but we make an assumption that grid will be square.

Preview (we will create such minimap later):

![Map preview](https://i.ibb.co/dpNJ9VN/Screenshot-2024-09-19-130449.png)

Warning: The outer edge of the map must be surrounded by walls, otherwise ray will never collide and you will have to define some upper bound manually.
```c
// uint8_t[]
08 08 E1 E1 08 08 75 08 08 08 75 75 08 08 E1 08
03 .. .. .. .. .. .. .. .. .. .. .. .. .. .. 24
02 .. 11 11 01 .. .. .. .. .. .. .. .. .. .. 24
03 .. 21 .. .. .. .. .. 13 13 18 13 .. .. .. 24
12 .. 23 .. .. .. .. .. 77 .. .. .. .. .. .. 24
13 33 .. .. .. .. .. 78 .. .. .. .. .. .. .. 24
22 12 .. .. .. .. .. 02 .. 34 .. 08 09 08 .. 24
21 .. .. .. 05 05 05 03 .. .. .. .. .. .. .. 24
03 .. .. .. 05 .. .. 45 17 17 E1 A1 .. .. C3 24
02 .. .. .. 05 .. .. 17 .. .. .. .. .. B3 .. 24
03 .. .. .. 3C .. .. 17 .. .. .. .. 93 .. .. 24
02 .. .. .. .. .. 15 15 .. .. .. A3 26 26 .. 24
03 33 2D 3E .. 15 .. .. .. .. D3 .. 26 .. .. 24
02 66 .. .. .. .. .. .. .. 82 .. .. 26 .. .. 3C
03 34 .. .. .. .. .. .. .. .. .. .. .. .. .. 24
15 15 15 75 15 15 15 15 75 75 75 15 15 15 75 75
```
Values '..' are transformed into '00' at reading and represent empty space. (This is just for easier editing, because it's easier to see where the empty spaces lie that way.)

Values from '01'-'FF' represent walls. Different values mean different textures applied to the wall.

## Naive approach to casting rays
For every vertical stripe of the screen, we cast a ray (vector) starting at player location (`float` within bounds of the map) in the direction of the player's looking direction. We move the ray forward in small increments until we hit a wall. Calculate the distance of the vector to determine height of wall on the screen (how many pixels). The closer the wall, the bigger it's on screen, the further, the smaller.

![Raycast grid](https://lodev.org/cgtutor/images/raycastgrid.gif)
![Raycast grid](https://lodev.org/cgtutor/images/raycastmiss2.gif)

However, there are two problems with this simple approach.

## Resources
- [Lode's Computer Graphics Tutorial: Raycasting](https://lodev.org/cgtutor/raycasting.html)

In-depth explanation of efficient DDA raycasting algorithm.

- [Super Fast Ray Casting in Tiled Worlds using DDA](https://www.youtube.com/watch?v=NbSee-XM7WA)

- [ssloy/tinyraycaster](https://github.com/ssloy/tinyraycaster/wiki)
- [Ray casting in early computer games](https://en.wikipedia.org/wiki/Ray_casting#Ray_casting_in_early_computer_games)
- [vinibiavatti1/RayCastingTutorial](https://github.com/vinibiavatti1/RayCastingTutorial)
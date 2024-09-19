# Texture atlas
I've created a texture atlas - all my textures are composed in one 512x512 texture atlas. I've used open-source [Faithful](https://faithfulpack.net/) resource pack for Minecraft which has a similar format, composing of 32x32 textures.

![Faithful](https://i.ibb.co/phK3s1y/wall.png)

## Importing into TouchGFX
TouchGFX makes importing images very straightforward. You simply select the desired format and memory section in which to place the image.
![image](https://github.com/user-attachments/assets/5c54dc4f-b810-4de1-8ebf-a5b41260c5fa)

You can then get pixel data simply by:
```cpp
touchgfx::Bitmap mapSource(BITMAP_WALL_ID);
const uint16_t* texData = (const uint16_t*)mapSource.getData();
```

## Use
Getting the texture by its index can be done by figuring out x and y value from texture size and atlas stride:
```cpp
touchgfx::Rect Raycaster::getMapRect(uint8_t cellType)
{
    int16_t rectX = ((cellType - 1) % TEXTURE_STRIDE) * TEXTURE_SIDE;
    int16_t rectY = ((cellType - 1) / TEXTURE_STRIDE) * TEXTURE_SIDE;
    return touchgfx::Rect{
		rectX,
		rectY,
		TEXTURE_SIDE,
		TEXTURE_SIDE};
}
```
## Intro to TouchGFX
TouchGFX is a user-friendly graphical C++ tool for creating powerful embedded touch applications, made by STMicroelectronics.

It is primarily built for creating graphical applications with retained mode GUI and optimized only to redraw parts that were changed. We will create a game in which we will redraw the screen every frame, which is not the primary use case, however, I have chosen to use TouchGFX because it abstracts away a lot of boilerplate work.

## Why TouchGFX?
When you create a new TouchGFX project, the necessary screen drivers, the HAL (Hardware Abstraction Layer), and the CubeMX project are all generated automatically. This includes setting up the required pin configurations and device clocks. Additionally, the TouchGFX Engine manages screen updates, user input events, and timing, so we don't need to handle these manually or write any assembly code.

TouchGFX also takes care of writing interrupt handlers and invoking event handlers, which we can override in our GUI to implement the desired behavior. This greatly reduces the amount of low-level code we need to write, which is also very dependent on the board chosen.

## Rendering Loop
All main loops in renderers have a structure like:
```c
while (true) {
    collect();    // Collect events from outside
    update();     // Update the application UI model
    render();     // Render new updated graphics to the framebuffer
    wait();       // Wait for 'go' from display
}
```
In **collect** phase, TouchGFX connects click, drag and gesture touch events and exposes them to input handlers, which we can later override with custom methods.
In **update** phase, we will move the player based on received touch events. We will also recalculate all the pixels of the first-person view.

### Delta-time


## Alternatives
The most barebones solution without any unnecessary overhead would certainly be to create a raw framebuffer (ideally double buffers) and manually synchronize transmitting data to the display.

This would however mean manually setting up CubeMX project with configuring appropriate clock speeds, pins, display drivers and HAL and other hardware settings. It is very board-specific (thus non-portable) and requires lots of digging through reference manuals and trial-and-error, which is not beginner friendly.

Event handlers would also be needed to be implemented manually. VSYNC display synchronization with DMA transfers needs to be handled with care. Also, what happens if framebuffer is not ready for transfer yet? We need to define and implement a strategy (TouchGFX just resends the old buffer) and figure out a way to measure dropped frames.

***
## Resources
- [TouchGFX: Basic Concepts -> Main Loop](https://support.touchgfx.com/docs/basic-concepts/rendering)
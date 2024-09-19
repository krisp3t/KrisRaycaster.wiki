![Screenshot 2024-09-19 130407](https://github.com/user-attachments/assets/11a4b902-f356-4496-87ec-af4e095ffe77)

## Running simulator
To avoid having to flash the memory each time we compile the application, which is slow and wears down embedded flash, we can use the simulator provided by TouchGFX Designer. Click the middle button to open it.

![Screenshot 2024-09-19 130412](https://github.com/user-attachments/assets/3a617219-119a-43ac-83d1-6e26d3847b1d)

You can also use the simulator in Visual Studio and use its debugging capabilites, which I found very convenient.
Open the Visual Studio project located in `src\stm32\KrisRaycaster\TouchGFX\simulator\msvs`.

![image](https://github.com/user-attachments/assets/54a3653c-a9c0-42fd-8f14-4462b9f01611)

## Flashing to memory
![Screenshot 2024-09-19 130412](https://github.com/user-attachments/assets/3a617219-119a-43ac-83d1-6e26d3847b1d)

Press the rightmost button to flash program to embedded memory. If you have a different board than mine, you will have to edit build settings in TouchGFX Designer. I recommend you copy build settings from one of the example projects provided by TouchGFX, which will be auto-generated to work on your board. Atherwise you can tailor the defaults to your needs.
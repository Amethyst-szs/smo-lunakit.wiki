# Custom Stage Plugins

LunaKit is designed to support custom map makers, and as such supports custom stage plugins! This allows instant warping between any map file that a custom stage may add!  

more info soon lol

# Custom Theme Plugins

LunaKit supports custom themes from the SD card, designed to be as easy as possible for people to create brand new looks however they like it

- [Built-in Themes](#built-in-themes)
- [Creating Custom Themes](#creating-custom-themes)

## Built-in Themes
- Default Theme
![Default](https://user-images.githubusercontent.com/62185604/220538410-4a39eac2-be2a-4a73-a573-31fa5d28f5d7.png)
- Dark Theme
![Dark](https://user-images.githubusercontent.com/62185604/220538470-f8bdcf45-ecc1-4634-a54b-8f5cffa24256.png)
- Grayscale Theme
![Greyscale](https://user-images.githubusercontent.com/62185604/220538486-5ef8fa2f-3fbf-4a00-bdf8-a9d866d58c47.png)
- Light Theme
![Light](https://user-images.githubusercontent.com/62185604/220538493-3b16c383-3fae-4157-aa57-35e34af23b78.png)
- and High Contrast Theme
![High Contrast](https://user-images.githubusercontent.com/62185604/220538502-51c27ad2-a305-4bde-a266-4200b07c1c95.png)

## Creating Custom Themes
Start by navigating to LunaKit/LKData/Themes on your PC. In this folder you will find all built-in themes for LunaKit, and where you can make your own theme!
![Themes Folder](https://user-images.githubusercontent.com/62185604/220539884-1adb3500-64a7-431e-b28b-8d37b0c7be71.png)

Duplicate one of the byml files and give it a unique name, and then open the file in any byml editor of your choosing. For this example, I will be using [Switch Toolbox](https://github.com/KillzXGaming/Switch-Toolbox)! Once you open it up, make sure to edit the **ThemeName** parameter to be the name of your theme!
![Toolbox1](https://user-images.githubusercontent.com/62185604/220540306-6b882982-a8d9-48fb-8bda-3c86e588c373.png)

Important sidenote:  
If on the left you see a **Flags** category on your new theme, it is recommended to remove it! This is used by the **Default.byml** theme to mark itself as the default for new LunaKit users. If you include this in your theme, it may become the default and cause issues!  
  
Now that you have this file open you can edit any parameters of it that you want! The **Colors** category contains lots of RGBA colors that determine the visuals of the interface. The **Parameters** category allows for changing things like roundness and thickness of different elements. _Note that the thickness of borders should never go above 1!_  

After this you've completed your custom theme! Throw it on the switch in the correct folder and boot the game and give it a test! Hopefully whatever you made looks nice, my example one surely didn't ahaha
![Custom Theme](https://user-images.githubusercontent.com/62185604/220542009-4046af07-a848-421f-9143-18961075b347.png)

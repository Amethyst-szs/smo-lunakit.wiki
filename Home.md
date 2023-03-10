# Welcome!
![LunaKitText](https://user-images.githubusercontent.com/62185604/220027807-f77eef2b-12d3-4ee3-8132-1939ce4cfcfa.png)

This place should have all the information you need on everything related to LunaKit, whether you will be using it, adding things to it with the official plugin systems, editing it for your own projects, or looking to make a PR, you landed in the perfect place!

If you're here to create plugins or modify LunaKit, look at the sidebar! There you will find different pages for different sections of LunaKit, but if you just want additional info about using the tool itself, look at the table of contents below!

# Contents
- [Controls](#controls)
- [Features](#features)
  - [Home Bar](#home-bar)
  - [Parameter Editor](#parameter-editor)
  - [Info Viewer](#info-viewer)
  - [Memory Manager](#memory-manager)
  - [Actor Browser](#actor-browser)
  - [FPS Window](#fps-window)
- [Building from Source](#building-from-source)

# Controls  

General controls:
 - Open the interface by holding ZR + R and tapping L
 - Hide windows by pressing L-Stick

Mouse controls:
 - Click on different elements with your mouse! Just plug a mouse into your switch dock and it should work instantly!

Controller controls:
 - Only intended to be used if you don't have a mouse to use!

# Features
LunaKit features a large variety of different tools and features to help everyone from players to speedrunners to glitch hunters to developers! This section will break down each and every feature that LunaKit has to offer!  

## Home Bar
![Screenshot](https://user-images.githubusercontent.com/62185604/221371785-e55d53d7-c857-4109-a101-fb5c8991465d.png)  
The home bar is always present on the top of the screen when you have the LunaKit interface open and it features 6 distinct features accessible on a dime
- Game save file shortcuts
- Settings/Cheats
- Customizing the LunaKit interface
- Warp to Kingdoms
- Warp to Custom Stages
- Extras and Testing Tools  

Each one of these menus are designed to be very simple to navigate, however additional details about [custom themes](https://github.com/Amethyst-szs/smo-lunakit/wiki/LunaKit-Theme-Plugins) and [custom stages](https://github.com/Amethyst-szs/smo-lunakit/wiki/Custom-Stage-Support) can be found in their respective pages

## Parameter Editor
![Screenshot](https://user-images.githubusercontent.com/62185604/221371720-35dd2367-ded4-4060-b9d1-0f1266224731.png)  
This window is a compilation of different settings related to the player and save file! This window features tool tips to inform you of anything that you may not have known!

## Info Viewer
This window is not complete at the time of writing! Will update with more information soon!

## Memory Manager
![Screenshot](https://user-images.githubusercontent.com/62185604/221372353-24a2576e-78aa-4ce7-9e63-812647d080d6.png)  
The Memory Manager window is a fast way of viewing lots of information about the game and system's RAM
- Actor Kit (Total loaded objects in the stage compared to the max amount, more detailed actor info found in the Actor Browser window)
- Station Heap (This heap of memory is initialized right as the game is, this heap is used for LunaKit itself)
- Sequence Heap (Lot's of general game data loaded outside of the current stage or currently loaded assets)
- Scene Heap (All memory related to the currently loaded stage)
- Scene Resource Heap (All assets loaded into memory by the current stage, not the the WorldList)
- World Resource Heap (All assets loaded by the WorldList to persist between stages inside that specific world)

## Actor Browser
Search for any object loaded in the current stage with an on-screen keyboard, favorite different actors, and more!  
More information written here soon!

## FPS Window
![Screenshot](https://user-images.githubusercontent.com/62185604/221372405-649d102d-ecf4-41ca-8711-b809b7730012.png)  
Very basic FPS display/graph, what more do I say here?

# Building from Source
More info soon!
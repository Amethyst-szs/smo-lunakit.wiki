LunaKit is designed for both players and creators of custom maps, and includes fast warping between custom levels, including sorting them between different mods and categories

- [Using custom stage warps](#using-custom-stages)
- [Built-in custom stages](#built-in-custom-stages)
  - [Test Stages](#test-stages)
  - [Chroma Key Stages](#chroma-key)
  - [Boss Stages](#bosses)
- [Installing new plugins](#installing-new-plugins)
- [Creating plugins](#creating-plugins)

# Using Custom Stages
Custom Stages are part of the bar on the top of the interface, right next to **Kingdoms** labelled **Stages**
![Screenshot of placement of button in interface](https://user-images.githubusercontent.com/62185604/220805187-c805d0c4-e48f-4829-9605-e71d8d8553a8.png)

Inside this menu is a list of installed plugins (called resources internally ex. the class CustomStageResource) however by default the only option in the list is **Built-In.byml**. Inside every plugin is a list of categories, these categories are determined by the plugin's creator and are always subject to change. Inside each category is a list of stages that you can warp to.  

Sometimes these stage options are not select-able. This happens if you are currently in a state where you cannot warp to a stage (like already loading a stage) or if the stage file is missing. If you install a plugin but a stage isn't select-able, make sure the itself stage is actually installed!  

Assuming everything is good to go, just click on a stage to warp straight to it from anywhere!  
![image](https://user-images.githubusercontent.com/62185604/220805760-40515f50-ce42-40f4-af2c-c3a1dc35a191.png)

# Built-in Custom Stages
There are a large selection of custom stages and assets built into LunaKit by default, and those are all accessible through the **Built-In.byml** plugin!  

## Test Stages
Need somewhere to run around and test general movement? These stages serve as test grounds for different types of tests! See screenshots of each stage below!  

> **DevTestShapesStage**
![Screenshot](https://user-images.githubusercontent.com/62185604/220806216-dbe11421-b724-4f6a-8e80-3c2452495971.jpg)  

## Chroma Key
These stages are mainly built for video editors and graphic designers. These maps are giant empty skyboxes with nothing but Mario in them! Take whatever pictures you want in them, and crop Mario out of the background easy peasy!  
![Green Chroma](https://user-images.githubusercontent.com/62185604/220806503-c0f4711a-a494-4473-88e1-fffdc1952850.png) 
![Red Chroma](https://user-images.githubusercontent.com/62185604/220806457-14705f7d-2c8e-445f-8385-41c60622d9c8.png)
![Blue Chroma](https://user-images.githubusercontent.com/62185604/220806545-afe9506f-3759-4ba1-988d-170fda3c5372.png)

## Bosses
Lots of bosses in this game are only fight-able a single time (or only accessible through their boss refight), these custom stages allow for easy boss refights! _Screenshots below do not include every custom boss stage, there are way too many_  

> **DevBossKnuckleStage**
![Screenshot](https://user-images.githubusercontent.com/62185604/220806963-24106b54-62c1-41db-bca6-2de86b0b8f6f.png)  

> **DevBossRaidStage**
![Screenshot](https://user-images.githubusercontent.com/62185604/220807025-06950069-afed-4715-b36d-7bd9eb1e3f52.png)

> **DevMinibossTopperStage**
![Screenshot](https://user-images.githubusercontent.com/62185604/220807126-44298c03-ebe3-4939-adc3-d2c9b2bb8977.png)

# Installing New Plugins
When installing a new custom stage mod, look in your download for a **LunaKit** folder!  
_It should be placed next to the **atmosphere** folder_  
![Screenshot of an example mod](https://user-images.githubusercontent.com/62185604/220807590-9adc0a05-41bc-4bb3-9e3a-4ecd867c0a95.png)  

If this exists, awesome! Take a look inside this folder and you should find a **LKData** folder followed by **CustomStages**. This CustomStages folder should include a _ModNameHere_.byml! If this folder path or this file is missing, the custom stage creator didn't add support for LunaKit! Send them a message and ask them for support, it's super easy for anybody to set up and increases quality of life 10 fold.  

Now, assuming we've got a mod with LunaKit support, drag the whole thing to your SD card just like you would a normal mod! Make sure both the **atmosphere** and **LunaKit** folders end up on the root of your SD card, and then launch the game! Both the mod and LunaKit plugin support have been added! Awesome!

# Creating Plugins
Sounds like you're a custom stage builder looking for support with LunaKit! Awesome!  
Navigate to your LunaKit install (if installed on your switch's SD card, make a copy to your PC) and navigate to **LunaKit/LKData/CustomStages/**  

If you have no other plugins installed, you'll only see **Built-In.byml**. It's recommended to make a copy of this file so you don't have to make it from scratch! Once you have a new .byml file, open it in a .byml editor of your choice. Personally, I'll be using [Switch Toolbox](https://github.com/KillzXGaming/Switch-Toolbox)!  
![BYML editor screenshot](https://user-images.githubusercontent.com/62185604/220808697-764e6597-64a1-4c18-9d5f-77157b369579.png)

Assuming you copied the **Built-In.byml** file, yours will look a lot like this. To create your plugin, create a new dictionary (can be done through the normal editor or text editor, this guide won't cover basic fundamentals of byml writing) and add a:  
**CategoryName** _(String)_  
**CategoryDesc** _(String)_  
**StageList** _(Array)_  

Inside your **StageList** array, you can add as many strings as you would like pointing to your custom stages. If you are still confused about the file structure, just try copying/editing what already exists in the **Built-In.byml** file!  

Once you finish adding your stages to your file (you can have as many categories as you want, keep it organized!) you can save your new byml file! Add this file in the **LunaKit/LKData/CustomStages** path on your SD card and then launch the game! You should see your custom file, categories, and stages inside the **Stages** drop-down menu at the top of the screen!  

If it didn't work, here's some common issues:  
- If your plugin doesn't show up at all, make sure it's placed in the right folder!  
- If your category name or description displays incorrectly, you may of forgotten or broken them!  
- If your stages are never select-able make sure you:
  - Are loaded into the game fully (past the title screen)  
  - Your stage name ends in **Stage**, not **Map**, **Design**, or **Sound**  
  - Your StageMap file is correctly installed  

Otherwise, thank you for supporting LunaKit, you're awesome! Hope to play your stage sometime!  
# Welcome to the LunaKit Docs

_Last updated March 3rd 2023_  

LunaKit is a C++ add-on to Super Mario Odyssey, built off of [CraftyBoss's ImGui ExLaunch Base Repo](https://github.com/CraftyBoss/SMO-Exlaunch-Base/tree/imgui). This program is designed to be extremely modular and customizable for adding or editing its features. Every major element of LunaKit will be covered in this documentation wiki page, please refer to the table of contents below OR click the links in the code itself to jump straight to that part of the documentation

- [Manager (DevGuiManager)](#manager-devguimanager)
  - [General Information](#general-information)
  - [Current Application Version](#current-application-version)
  - [update() vs. updateDisplay()](#update-vs-updatedisplay)
  - [Anchors](#anchors)

- [Windows (windows/WindowBase)](#windows)
  - [What is a window](#what-is-a-window)
  - [Creating a window class](#creating-a-window-class)
  - [Anchored vs. Non-anchored](#anchored-vs-non-anchored)
  - [Window Config](#window-config)

- [Categories (categories/CategoryBase)](#categories)
  - [What is a category](#what-is-a-category)
  - [Creating a category](#creating-a-category)
  - [Adding a category to a window](#adding-a-category-to-a-window)

- [Home Bar Items (homemenu/HomeMenuBase)](#home-bar-items)
  - [What is the home bar](#what-is-the-home-bar)
  - [Creating a home bar item](#creating-a-home-bar-item)
  - [Adding a home bar item](#adding-a-home-bar-item)
  - [Recursion (Dos and Donts)](#recursion-dos-and-donts)

- [Primitives (DevGuiPrimitive)](#primitives)
  - [What is the Primitive Renderer](#what-is-the-primitive-renderer)
  - [Adding new renderer types](#adding-new-renderer-types)

- [Settings (settings/DevGuiSettings and settings/HooksSettings)](#settings)
  - [What are these settings](#what-are-these-settings)
  - [Why not just use standard variables](#why-not-just-use-standard-variables)
  - [How to add a new setting](#how-to-add-a-new-setting)
  - [How to access your setting](#how-to-access-your-setting)
  - [Adding settings hooks](#adding-settings-hooks)

- [Theme (theme/DevGuiTheme)](#themes)
  - [What are themes](#what-are-themes)
  - [Creating custom themes](#creating-custom-themes)
  - [How does the theme loader work](#how-does-the-theme-loader-work)

- [Save Data (savedata/DevGuiSaveData)](#save-data)
  - [What is the LunaKit save data](#what-is-the-lunakit-save-data)
  - [Where is the LunaKit save data](#where-is-the-lunakit-save-data)
  - [Understanding file writing](#understanding-file-writing)
  - [Editing save read write](#editing-save-read-write)
  - [Important disclaimer](#important-disclaimer)

- [Initialization (main.cpp)](#initalization)


# Manager (DevGuiManager)

## General Information
The DevGuiManager (LunaKit Manager) is the root class that controls every other part of LunaKit. Edits to this class are required to add nearly any new features, including new windows and home bar tabs.  
This class is a singleton, meaning there is only one static instance of it that exists at all times (initalized in the game's **GameSystem::init** function, hook found in main.cpp)  
_[Jump to table of contents](#welcome-to-the-lunakit-docs)_

## Current Application Version
LunaKit's current version is found at the very top of the DevGuiManager header as **LUNAKITVERSION**  
```cpp
// Current version of the application (change this if you make changes, especially changes that effect the save data!)
#define LUNAKITVERSION "V1"
```
It is recommended this string is updated to a new value any time a new feature/major change is added (new window, new feature, major overhaul, ect.) _This is not just as a note of current version for developers!!_ The current version is used to make sure the LunaKit save data is never using outdated information and causing issues.  
_[Jump to table of contents](#welcome-to-the-lunakit-docs)_

## update() vs. updateDisplay()
```cpp
void update(); // Update is always called every frame (on the sequence)
void updateDisplay(); // Update display is only used when the menu is currently open
```
The manager runs two seperate update functions during a frame, **update()** and **updateDisplay()**. Here are the key differences between these functions:  
  
**update()**: Update is called every frame off of the HakoniwaSequence hook, mainly used to execute code that affects the game. A good example of this is setting a boolean on clicking a box in updateDisplay(), and then handling that interaction in update(). In the update function, you have no control over the ImGui display and it is not recommended to try and use anything from the ImGui library in this function. It's worth noting that home menu tabs do NOT have standard update functions, everything set by those tabs should be run during the display update. _This function is always called every frame, even if the interface is closed_  
  
**updateDisplay()**: This function is called far later during ImGui's drawing process and is responsible for rendering every window, home menu tab, and everything else visual. Most features share updateDisplay functions that are called off of the manager including Windows, Home Tabs, and Categories. You can add your own code into this through classes that inherit from these classes and override their updateDisplay functions. _This function is not called if the interface is closed (hiding the windows with the left stick does not count as closed, code will still be run)_    
_[Jump to table of contents](#welcome-to-the-lunakit-docs)_

## Anchors
Anchoring is a system handled by the manager that controls how the windows are displayed.  
There are four different anchor positions:  
- Top
- Bottom
- Left
- Right

```cpp
// All positions the windows can be placed on the screen
enum WinAnchorType {
    ANC_TOP,
    ANC_BOTTOM,
    ANC_LEFT,
    ANC_RIGHT,
    ANC_TOTAL_SIZE
};
```

Window positions and sizes are refreshed any time that **refreshAnchor()** or **setAnchorType()** is called, the exact positioning of these windows is determined based on the Window's **setupAnchor()** function. Each window has can either be anchored or non-anchored, as well as having total anchor pages. The amount of pages determines the size of the window, the larger the number the more room will be given (proportional to total open windows/pages) More detail given at [Anchored vs. Non-anchored](#anchored-vs-non-anchored) in the [Window Documentation](#windows-windowbase).  
_[Jump to table of contents](#welcome-to-the-lunakit-docs)_

# Windows

## What is a window?
Every LunaKit window is a box inheriting from the WindowBase class and registered in the windows array of the DevGuiManger. _Note this excludes the home bar despite technically being a window, and includes both anchored and non-anchored windows, essentially any window class registered in the manager's window PtrArray_   

Windows have two update functions, `updateWin()` and `tryUpdateWinDisplay()`, for more information on these, check the [update() vs. updateDisplay()](#update-vs-updatedisplay) docs above!

## Creating a Window Class
Creating a window class is designed to be quite simple, only needing to override four functions for most functionality.  Each window has four main functions intended to be overridden by child classes, the **constructor**, **updateWin**, **tryUpdateWinDisplay**, and **setupAnchor**  

Here is a template for what a window class may look like:  
```cpp
#pragma once

// Do not have include directly to DevGuiManager to avoid issues
#include "devgui/windows/WindowBase.h"

#include "devgui/categories/CategoryBase.h"

class WindowCustom : public WindowBase {
public:
    WindowCustom(DevGuiManager* parent, const char* winName, bool isActiveByDefault, bool isAnchor, int windowPages);

    void updateWin() override;
    bool tryUpdateWinDisplay() override;
    void setupAnchor(int totalAnchoredWindows, int anchorIdx) override;

private:
    // Custom parameters and information here
};
```  

Please note that you don't need to override every single one of these functions if you aren't using them! For example, if your window is in the standard anchor list, there is no reason to override **setupAnchor**. If you want to see how these functions are implemented in the cpp files, look at the other already created windows as a reference.  

Once you have your window created, you'll need to add it to the window list in the Manager! This can be done by going to the function `DevGuiManager::createElements()` at the top of the cpp file. Inside here you can add your window by adding a new call to `createWindow` like this!
```cpp
createWindow<WindowBase>("Window Name", true/false: isActiveByDefault, true/false: isInAnchorList, int: anchorPages);
```

The class in <> will determine what type of window is being created  
The window name string will determine the name of each window in the title bar (VERY IMPORTANT EVERY WINDOW HAS A UNIQUE NAME!!)  
The `isActiveByDefault` boolean determines if (on a blank/new LunaKit save file) if the window is already open  
The `isInAnchorList` boolean determines if space should be made for this window when creating the list of anchored windows. [More info on anchors here](#anchors)  
The `anchorPages` integer sets how much space will be given for your window (IF ANCHORED). Most windows should use 1 here, but if you need more room, this can be increased.  

## Anchored vs. Non-Anchored
There are two types of windows, anchored and non-anchored.  
For more general information on the anchor system as a whole, [read this first](#anchors)

Anchored Windows: These types of windows are always positioned in a straight bar on any edge of the screen and their size is calculated based on what other windows are open (and how many pages each window takes up). Creating an anchored window is as simple as setting the `isAnchor` bool in the `createWindow<>()` to true and _not_ overriding the `setupAnchor()` function in your child class.  

Non-Anchored Windows: Creating a non-anchored window is a good bit more complex. These windows can be manually positioned anywhere on the screen, but this takes care to avoid overlap with the anchored section regardless of where the user decides to place their anchored windows. Start by adding your window to the `createWindow<>()` list with the `isAnchor` bool set to false. After this you'll need to override the `setupAnchor()` function to calculate your windows position and size manually. There is any number of ways you can do this, but here is the FPS window's custom anchor setup as an example.

```cpp
    WinAnchorType type = mParent->getAnchorType();

    // Setup window's position based on the anchor type
    switch(type) {
        case WinAnchorType::ANC_TOP:
            mConfig.mTrans = ImVec2(0, mConfig.mScrSize.y - mConfig.mSize.y);
            break;
        case WinAnchorType::ANC_BOTTOM:
            mConfig.mTrans = ImVec2(0, mConfig.mMinimumY);
            break;
        case WinAnchorType::ANC_LEFT:
            mConfig.mTrans = ImVec2(mConfig.mScrSize.x - mConfig.mSize.x, mConfig.mMinimumY);
            break;
        case WinAnchorType::ANC_RIGHT:
            mConfig.mTrans = ImVec2(0, mConfig.mMinimumY);
            break;
        default:
            break;
    }

    ImGui::SetWindowPos(mConfig.mTrans);
    ImGui::SetWindowSize(mConfig.mSize);
```

This example picks a corner not already occupied and sets the position and size based on where everything else has been positioned. If you (for some reason) wanted a small window in the dead center of the screen, you can easily do that by setting the position and scale to preset vectors and avoid calculations based on the anchor. Depends on a case by case basis.

## Window Config
Window Config is an additional struct included in every window (through the member `mConfig`) Modifying the parameters in this struct will change how your window is drawn.  

_It is not recommended to modify these parameters outside of the `setupAnchor()` function since it's not guaranteed the window will get updated with the changed parameters until the anchor is refreshed_  

To learn more about the window config's parameters, check the in-line code docs! You can find it near the top of the WindowBase.h header

# Categories

## What is a category
A category is a sub-menu within windows. Windows are not required to have categories, but if they do, they will be added to a list within the window and it will automatically draw a list of tabs, each tab being your different category classes.  

These are just a built in way of abstracting code for windows into separate boxes if appropriate for the window.

## Creating a category
In order to make a category, you'll want to make a new header and source file for your category. _It's recommended that you sort your categories into folders for each window! Technically, any category can be added to any window, so keeping it organized for each window is strongly recommended._  

Each category class looks roughly like this:
```cpp
class CategoryCustom : public CategoryBase {
public:
    CategoryCustom(const char* catName, const char* catDesc);

    void updateCat() override;
    void updateCatDisplay() override;

private:
    // Parameters or private functions go here
};
```

For information on the two different update functions, read the [update() vs. updateDisplay()](#update-vs-updatedisplay) docs from the manager. If your code only displays information without editing anything, it is likely you don't need to override the `updateCat()` func.  

## Adding a category to a window
In order to implement a category, you'll want to view your window's constructor! By default, category functionality is disabled on windows and all writing to the window is handled by the window itself, however adding a category to the list will make the window a category window and automatically use the code from each category.  

In order to add a category, add the following to the constructor:
```cpp
createCategory<CategoryClass>("Cat Name", "Cat Description");
```

Within the <>s, you'll want the class of the category you are creating, and the two parameters are just a name and description for your category. It's recommended to keep both the name and description as short as possible. 

# Home Bar Items

## What is the home bar
The home bar is the bar of drop downs at the very top of the screen whenever the interface is active. Home Bar Items are classes that add and run each button in this menu. It's not recommended to make too many different items to avoid making the list of options too long. If something isn't needed have quick access for all users, it's likely better as a window than a home menu item.

## Creating a home bar item
Each item is a separate class in a separate header and source file. In order to create a new home bar item, make a new header and use this as a reference:
```cpp
class HomeMenuCustom : public HomeMenuBase {
public:
    HomeMenuCustom(DevGuiManager* parent, const char* menuName);

    void updateMenu() override;
private:
    // Members and functions only accessible here
};
```

One key note is that home bars do NOT share the functionality of windows of having a update and updateDisplay as separate functions. This is due to the fact that all functionality from these are triggered on click or setting flags, not something that needed to be run every frame like windows.

## Adding a home bar item
Using a home bar item into the interface requires pushing your class into the bar list. Head to the Manager class and go to the first function in the source, `DevGuiManager::createElements()`. You'll need to add a new call to `createHomeMenuItem<>()`, which looks like this:
```cpp
createHomeMenuItem<HomeMenuClass>("Header Name");
```
Within the <>s, you'll want the class of the item you are creating, and the parameter determines the name of the item in the home bar.

## Recursion (Dos and Donts)
COMING SOON THANKU
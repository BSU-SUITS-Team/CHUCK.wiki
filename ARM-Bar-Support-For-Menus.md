# Overview
The ARM Bar itself sends button inputs to the Hololens. This page will help you determine what happens when a button press is received.

## Scripts
There are two primary scripts for ARM Bar inputs: [ArmbarInputManager](https://github.com/BSU-SUITS-Team/CHUCK/blob/main/Unity/Assets/Armbar/NewArmbar/ArmbarInputManager.cs) and [ArmbarControllable](https://github.com/BSU-SUITS-Team/CHUCK/blob/main/Unity/Assets/Armbar/NewArmbar/ArmbarControllable.cs).
- ArmbarInputManager processes inputs from the ARM Bar. If the button pressed on the ARM Bar was 1-6, it will check what menu the user is currently looking at and let the ArmbarControllable component on it determine what to do. If the button pressed on the ARM Bar was 7-8, it will trigger one of two "Dedicated" actions unrelated to any active windows. For the 2025-2026 challenge, these two buttons were used for toggling the AI Assistant or for closing all windows.
- ArmbarControllable determines what each button will do in the context of that menu. Since each menu has different functionality, this lets us customize the usage for each menu. Note: For the 2025-2026 challenge, buttons 1-2 were reserved for closing and pinning windows.

There are two additional scripts created to help navigate some of the technical limitations of the project:
[ArmbarButtonList](https://github.com/BSU-SUITS-Team/CHUCK/blob/main/Unity/Assets/Armbar/NewArmbar/ArmbarButtonList.cs) and [ArmbarToggleCollection](https://github.com/BSU-SUITS-Team/CHUCK/blob/main/Unity/Assets/Armbar/NewArmbar/ArmbarToggleCollection.cs).
- ArmbarButtonList lets the user scroll through the available buttons on a particular menu using 3 of the buttons (one to scroll up, one to scroll down, and one to select).
- ArmbarToggleCollection lets the user toggle specific MRTK collections as the MRTK plugin doesn't have a function to handle this compatible with UnityEvents.

## Preparing the Scene
If you're creating a new scene for your project, your scene will need one ArmbarInputManager script. This can be on any object, as long as there is only one. After adding the script to an object, configure what you'd like the two dedicated buttons to do in the inspector.

## Preparing Menus
### Setup
On the root object of each menu prefab (alongside the Window component), add the ArmbarControllable script. Then, configure the ButtonPressed UnityEvents in the inspector to do whatever you'd like. If you're keeping buttons 1 & 2 as close and pin, make sure you assign the proper events to those. 

### Helpful Tools
Here is some handy information to keep in mind:
- ArmbarControllable has a function to press MRTK buttons so you can define what MRTK button each ARM Bar button relates to rather than copying the UnityEvents from the MRTK button. To do this, set the ArmbarControllable component as the target, select ActiveMRTKButton as the function, and assign the related MRTK button as the parameter (this will only work if the button has the PressableButton component on it, which all MRTK buttons do).
- If you need to toggle MRTK collections, the ArmbarToggleCollection script has a function to do so. To set it up, put the ArmbarToggleCollection script on the collection object which has the MRTK ToggleCollection script on it. Then, for the UnityEvent to toggle the collection, set ArmbarToggleCollection as the target, select ArmbarSetSelection as the function, then the collection's index as the parameter.

### Scrolling Through Buttons
In situations where a menu has more MRTK buttons than ARM Bar buttons, it may be necessary to scroll through them. To set this up:
1. Add the ArmbarButtonList component to the window's root object (the object with ArmbarControllable)
2. Ensure all MRTK buttons (with the PressableButton component) that should be scrolled through are all children of the same object.
3. In the inspector for ArmbarButtonList, assign this object for the buttonListParent variable.
4. Add (or copy from another window) an object containing three indicators. These indicators should show what button is pressed to scroll up, scroll down, or select.
5. In the inspector for ArmbarButtonList, assign this object for the scrollAndPressIndicators variable. Then, assign the associated indicators for the scrollUpIndicator and scrollDownIndicator variables accordingly.
6. In the inspector for that window's ArmbarControllable component, add UnityEvents for the three buttons that will be used to scroll and select. Assign ArmbarButtonList as the target for all of them, then the MoveUp(), MoveDown(), and PressSelectedButton() as the functions accordingly.

### Indicators
1. After all UnityEvents have been configured properly, add indicators to the window to show what each button will do in the context of that window. There are prefabs in the [ArmbarControllerAssets](https://github.com/BSU-SUITS-Team/CHUCK/tree/main/Unity/Assets/Armbar/ArmbarControllerAssets/Prefabs) folder that can be used for this, but you're welcome to make your own if you prefer.
2. Add all of these indicator objects to the indicators variable on the ArmbarControllable component for that window.

If set up properly, indicators should appear when you look at a window and disappear when you look at a different window.

## Things to Remember
- The ARM Bar controls whatever menu was looked at most recently, meaning users can control menus they're not looking at so long as they haven't looked at a new one.
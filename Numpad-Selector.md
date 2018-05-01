Selecting is very time-consuming during animation. So I did a system for fast selection with hotkeys.

![pic19 - numpad sel](https://user-images.githubusercontent.com/8094238/39474963-9a5f7378-4d56-11e8-889f-64562a8318d4.gif)

**Setup**

Be sure that you have set your hotkeys correctly (you need to add them manually). Add them in Input Preferences under 3D View to Pose a section

![hotkeys](https://user-images.githubusercontent.com/8094238/39475080-28739d92-4d57-11e8-9d12-f3b5b8080d98.png)

add command “view3d.num_select” with right Num Key enumerator for all 0 to 9. Don’t forget to double click! (double press)

Now you have to initialize

![init](https://user-images.githubusercontent.com/8094238/39475082-2a7255d4-4d57-11e8-97f0-e63d10c99db7.png)

And setup your hotkeys as you wish

![pic21 - setup showcase](https://user-images.githubusercontent.com/8094238/39474965-9bf6cdda-4d56-11e8-8559-5c1be6460ae0.gif)


Now some line-by-line explanation:

* Normal - it is normal selection
* Spare - if normal is hidden, it will select a spare, it is great if you hide some component during IK switching
* Spare Repeat - if Spare is selected already it will select this
* Repeat - If Normal is selected it will select repeat
* Double - select when you double press a key

***

* Hand icon picker - picking with multiple object support
* Classic icon picker - picking with only one object support

***

* Changing manipulator - change manipulator in viewport
* Auto IK - turn ON / OFF for auto IK setting


***

**Location** Armature Properties + Set hotkey with 'view3d.num_select'

**Download** https://github.com/CenekStrichel/CendaTools/blob/master/cs_numpad_selector.py
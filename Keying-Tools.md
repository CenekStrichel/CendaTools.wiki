## New Keying System
Because I used many types of 3D software before Blender, I really don't like the keying behaviour in Blender. It is creating too many redundant keys. Autokey has the same problem as well. Although there is the **Only Insert Needed** setting in Options, you cannot use it to add static keys. So I am keying everything with my script. It turns off the **Only Insert Needed**, it keys only the unlocked channels and turns **Only Insert Needed** back to its previous state. 

With this behaviour I can use Autokey for only keying the modified channels and also add my own static keys.
I recommend turning on **AutoKey** and **Only Insert Needed** if you want to use this script.

For use my keying system with Armature, assign command "pose.key_all_unlocked" to your favourite hotkey.

There is also a menu for keying objects with the same keying logic:
Just add a hotkey command: "wm.call_menu" with "ANIM_MT_insert_keyframes_menu" parameter in **Input Preferences**.

## Timeline
![pic10 - timeline keying](https://user-images.githubusercontent.com/8094238/39474371-f71c9170-4d53-11e8-8930-7d04d49171f6.jpg)

_Timeline contains some useful commands_

## View3D

![autoik](https://user-images.githubusercontent.com/8094238/39474558-dafc4516-4d54-11e8-9295-1ed147c45623.png)

**Auto IK** - standard auto ik, only in headbar because it is faster :) I am using a hotkey for this function, but it is great as a state indicator too.

Button next to this one is **Copy and Paste Flipped**. Yes it is super simple and my first script ever :) But I very often need to copy and paste flipped. So it is done in one step.

## Dopesheet

![dopesheet](https://user-images.githubusercontent.com/8094238/39516293-d7e1a562-4dfc-11e8-90bd-f5bbac169d25.jpg)

[Enlarge preview](https://user-images.githubusercontent.com/8094238/39516293-d7e1a562-4dfc-11e8-90bd-f5bbac169d25.jpg)

In the Dopesheet there are tools for locomotion animation. Rember to check **Only selected** and animate just one side of the character. Then select the animated bones and click on **Offset** to get offsetted locomotion (offset is taken from frame range) OR disable **Auto** to have a mirrored locomotion with custom offset frame.

**Mirror Action** will just copy and paste flipped animation keys. So when your character is walking forward left, it will change to forward right. The script does a very simple thing, but it is used so often, it saves quite some time.

![pic14 - locomotion](https://user-images.githubusercontent.com/8094238/39474459-676e1d5e-4d54-11e8-87a2-a39fa86cb560.gif)

_Locomotion in action_

***

**Location** Timeline header, View3D header, Dopesheet (only selected mode) header

**Download** https://github.com/CenekStrichel/CendaTools/blob/master/cs_keying_tools.py

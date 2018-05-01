This will a bit hard to explain, but let's get to it :) Firstly, some explanation. Because I used many types of 3D software before Blender, I really don't like the keying behaviour in Blender. It is creating too many redundant keys. Autokey has the same problem as well. Although there is the “Only Insert Needed” setting in Options, you cannot use it to add static keys. So I am keying everything with my script. It turns off the “Only Insert Needed”, it keys only the unlocked channels and turns “Only Insert Needed” back to its previous state. With this behaviour I can use Autokey for only keying the modified channels and also add my own static keys.

I recommend turning on AutoKey and Only Insert Needed if you want to use this script.
**Location** Timeline header

![pic10 - timeline keying](https://user-images.githubusercontent.com/8094238/39474371-f71c9170-4d53-11e8-8930-7d04d49171f6.jpg)

There is also a menu for keying separate channels with the same keying logic:
Just add a hotkey command: “wm.call_menu” with “ANIM_MT_insert_keyframes_menu” parameter in Input Preferences.

**AutoIK & Flip**

![autoik](https://user-images.githubusercontent.com/8094238/39474558-dafc4516-4d54-11e8-9295-1ed147c45623.png)

In View3D you can also find Auto IK button. Auto IK - standard auto ik, only in headbar because it is faster :) I am using a hotkey for this function, but it is great as a state indicator too.

Button next to this one is “Copy and Paste Flipped”. Yes it is super simple and my first script ever :) But I very often need to copy and paste flipped. So it is done in one step.

**Dopesheet**

![pic12 - dopesheet keying](https://user-images.githubusercontent.com/8094238/39474384-06e75810-4d54-11e8-8c0d-e911e9a10aa9.jpg)

In the Dopesheet there are tools for locomotion animation. Rember to check “Only selected” and animate just one side of the character. Then select the animated bones and click on “Offseted” to get offsetted locomotion (offset is taken from frame range) OR “No Offset” to have a mirrored locomotion.
Mirror Action will just copy and paste flipped animation keys. So when your character is walking forward left, it will change to forward right. The script does a very simple thing, but it is used so often, it saves quite some time.

Locomotion in action:

![pic14 - locomotion](https://user-images.githubusercontent.com/8094238/39474459-676e1d5e-4d54-11e8-87a2-a39fa86cb560.gif)

***

**Location** Timeline header, View3D header, Dopesheet (only selected mode) header

**Download** https://github.com/CenekStrichel/CendaTools/blob/master/cs_keying_tools.py

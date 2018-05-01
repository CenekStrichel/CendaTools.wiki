I really love Modes in Blender (Pose, Edit, Weight) But if you want to make any changes, you still have to modify too many things. You need different bone layers for Pose, different layers for Weight, etc. Sometimes it is also better to change the draw display. Rig switcher is doing this in one step. It also hides lower LODs or makes meshes unselectable during Posing.

**Setup**

![pic6 - rig switcher setup](https://user-images.githubusercontent.com/8094238/39474192-02e0304e-4d53-11e8-9fce-958eac96e4eb.jpg)

“Setup Bones by Prefix” button is moving bones to the right layer by their Deform settings, DEF- prefix or MCH- prefix.

**Rig switcher Pie Menu**

![pic7 - rig switcher pie](https://user-images.githubusercontent.com/8094238/39474193-053cbfce-4d53-11e8-9bfa-48f3d7117318.jpg)

Add “wm.call_menu_pie” to Input Preferences with the parameter: “VIEW3D_MT_rig_switcher_menu” in 3D View section.

**Rig switcher in action**

![pic8 - rig switcher in action](https://user-images.githubusercontent.com/8094238/39474194-077b61aa-4d53-11e8-84ea-84e09be28576.gif)

***

**Location** Setup is in the Armature settings, Pie menu command must be added to the Input Preferences

**Download** https://github.com/CenekStrichel/CendaTools/blob/master/cs_rig_switcher.py

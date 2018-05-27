During game development you are doing so many changes and it is very tedious to constantly click FILE > EXPORT > FBX > set preset > find your file, etc. So here is a one-button solution.

![export](https://user-images.githubusercontent.com/8094238/39473172-bbf9884c-4d4d-11e8-903e-6e504d75cb1d.png)

Just fill the export paths (it is saved with scene), select objects for export and click the Export button. Backup is doing a copy of the exported FBX. It is prepared for exporting to Unity and fit to my workflow. Just change the code for different settings.

You can also export it from 3D view.

![exportpanel](https://user-images.githubusercontent.com/8094238/39473256-279ed926-4d4e-11e8-9716-0548bab88075.png)

Export can be done also per object so it override scene settings.

![exportoverride](https://user-images.githubusercontent.com/8094238/39473342-a91f75dc-4d4e-11e8-979d-8a40d1e93bd3.png)

Brackets "[" "]" in the name means that current object export is overriden.

![exportoverridepanel](https://user-images.githubusercontent.com/8094238/39473344-ab692a9a-4d4e-11e8-9d3b-a0cccb8fa097.png)

***

**Location** 3D View header & Properties (Scene settings) & Properties (Object settings)

**Download** https://github.com/CenekStrichel/CendaTools/blob/master/cs_export_fbx.py
# Valheim Unity Project Guide:
# Programs needed- uTinyRipper, ILSpy Preview 3, Unity3d 2019.4.20

### First open uTinyRipper and drag the entire Valheim Folder from steam into it and export to your desired folder(New unity project, so make it a new folder).
![](http://www.hexxen.studio/wp-content/uploads/2021/03/Step1.png)
### After its done exporting, open the unity project and let it update(Since youre using 2019.4.20 it will request to update API and such): You'll have a shader error, we'll fix that at the end.
![](http://www.hexxen.studio/wp-content/uploads/2021/03/updateproject.png)
### Now take ILSpy and set it to C#7.3: then drag all the dlls from the Valheims Managed folder into ILSpy
### Then highlight the 9 assembly_ 's,right click and save code, to a folder(I made a folder for the dump, but saving directly to the new projects scripts folder should be fine); You should see Ambiguous reference errors. Then move them over to the projects scripts folder if you didnt save directly there.
![](http://www.hexxen.studio/wp-content/uploads/2021/03/step2.png)
![](http://www.hexxen.studio/wp-content/uploads/2021/03/step3.png)
### Now in windows explorer or unity itself- in the projects scripts folder: I search for 1.cs files and delete them as pictured. I then also search for properties folders. Eeach of the assembly_ folders, should have it inside: and delete them as well.
![](http://www.hexxen.studio/wp-content/uploads/2021/03/step5.png)
### Then you'll want to delete/move the broken toonshader(Might not be necessary after changing deferred to built-in). Go into project settings -> graphics and set the deferred shader to built-in.
![](http://www.hexxen.studio/wp-content/uploads/2021/03/unitychangedeferred.png)
![](http://www.hexxen.studio/wp-content/uploads/2021/03/unitychangematerials.png)
### After all this you should have a clean Unity3d Project for valheim.

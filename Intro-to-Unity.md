Unity is a free to download development platform, and it's very use to use. 
The Unity editor is where you create, configure, and bring to life all your graphics, sounds, music, and other elements that go to make up your virtual world.

## The Unity Editor

The unity editor includes several windows that will help you organize, build and edit your project. It is highly customizable and includes some basic windows that will help you navigate and interact directly with your project.

* [Project Window](https://docs.unity3d.com/2018.4/Documentation/Manual/ProjectView.html)
* [The Scene View](https://docs.unity3d.com/2018.4/Documentation/Manual/UsingTheSceneView.html)
* [The Hierarchy Window](https://docs.unity3d.com/2018.4/Documentation/Manual/Hierarchy.html)
* [The Inspector Window](https://docs.unity3d.com/2018.4/Documentation/Manual/UsingTheInspector.html)
* [The Toolbar](https://docs.unity3d.com/2018.4/Documentation/Manual/Toolbar.html)
* [The Game View](https://docs.unity3d.com/2018.4/Documentation/Manual/GameView.html)

---

## GameObject
https://docs.unity3d.com/Manual/PositioningGameObjects.html

## Scale and Game Objects
Adding 2 Cubes & 2 Planes
> In the Hierarchy panel, click on the Create menu (or main GameObject menu) and choose 3D Object | Cube

### Adding the planes
Select GameObject | 3D Object | Plane from the menu.
A default white plane is added to the scene, centered on the ground plane at Position (, , ). (If necessary, select Reset from the Inspector panel's Transform component's gear icon). 
Name it Floor
Position X = 0 Y =0  Z = 5
Name it Wall
Position X = 0 Y =3  Z = 5
Rotation X= 270 X 0 Z 270
Scale X 1 Y 1 Z .6

###  Create a Cube
Move the cube onto the surface of the ground plane in the Inspector panel, set its 
Position X = -2.5 Y = 0.5:  Z = -2.5 
Rotation Y = 45 
Cube 2
Position X = -3 Y = 0.5:  Z = 3 
Rotation (Y = 20 )
Adding a sphere 
Select GameObject | 3D Object | Sphere from the menu
Position X 3.5 Y .5  Z 0

---
## Saving the scene

 From the main menu bar, select File | Save Scene and name it Diorama. 2. Also, navigate to File | Save Project for good measure. Note that in the Project panel, the new scene object was saved in the top level Assets folder.


### Adding color
In the Project panel, 

1. select the top-level Assets folder and select  Create | Folder. Rename the folder to Materials.
2. With the Materials folder selected, select Create | Material and rename  it to Red. 
3. In the Inspector panel, click the white rectangle to the right of Albedo,  which opens the Color panel. Choose a nice red. 
4. Repeat the preceding steps to make a blue material too.
5. Select Sphere from the Hierarchy (or Scene) panel. 
6. Drag the Red material from the Project panel into the Inspector panel for the sphere. The sphere should now look red. 
7. Select Cube from the Scene (or Hierarchy) panel. 
8. This time, drag the Blue material from the Project panel into the scene and drop it onto the cube. It should now look blue.


## Creating a metarial
Creating a material
In the Project tab, click on the Create and choose Material

### Adding an Image
Select the wall material in the Assets Folder 
Add the texture to the Albedo
Select the Floor material from the folder and add the tile texture to the ALbedo Add the grid texture
Under Tilign settings X 10 Y 10
Offset X .5 Y .5



## Navigating and views
In general, combinations of left/right mouse clicks with the Shift + Ctrl + Alt keys will let you perform the following actions:
Drag the camera around.
Orbit the camera around the current pivot point.
Zoom in and out.
Press Alt and right-click to swing the current eye orbit up, down, left, and right.
When the Hand tool is selected (in the upper-left icon bar), the right mouse button moves the eye. The middle-click of the mouse does a similar thing.

## Steam VR
Open the asset store tab 
Main menu Window > Asset store (Cmmd 9

Search for STEAMVR
Download
Imprt into Unity
Open the asset store tab 
Main menu Window > Asset store (Cmmd 9

Explore the sample interactions scne
SteamVR  > InteractionSystem > Samples > InteractionSystem


## Shurtcuts

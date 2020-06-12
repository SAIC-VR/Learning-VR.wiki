Tutrorial • 20 min

## Goal

To create a VR environment with consideration to size and scale in the virtual and physical space. 
VR character will be implemented at the end of the tutorial.

[[https://github.com/SAIC-VR/Learning-VR/blob/master/docs/Images/vr-diorama.png|alt=VR Diorama]]

## Sample Project 

[VR-diorama.unitypackage](https://github.com/SAIC-VR/Learning-VR/blob/master/VR-diorama.unitypackage)


You can download the project and import it into your Unity project by double clicking the downloaded file.

***
## Requirements: 
1. Unity Installed
1. [Steam and SteamVR set up](SteamVR-in-Unity)
1. HMD configured in your computer


## Contents
1. Creating a Unity Project (Unity 2018.4)
1. Asset workflow
1. Adding Objects to the scene
1. Manipulating objects
1. Materials and Textures

## Creating a Project 


[[https://github.com/SAIC-VR/Learning-VR/blob/master/docs/Images/CreateUnityProject.png|alt=Creating a Uity Project]]


## Scale and Game Objects
Adding 2 Cubes & 2 Planes
> In the Hierarchy panel, click on the Create menu (or main GameObject menu) and choose 3D Object | Cube

### Adding the 2 planes

To add a plane:
Select GameObject > 3D Object > Plane from the menu.

> A default white plane is added to the scene, centered on the ground plane at Position (, , ). (If necessary, select Reset from the Inspector panel's Transform component's gear icon). 

* Name it Floor
* Position X = 0 Y =0  Z = 5

### Add a new plane 
• Name it Wall
Position X = 0 Y = 3  Z = 5

Rotation X = 270 X = 0 Z 270

Scale X = 1 Y = 1 Z = .6

### Create a Cube
Move the cube onto the surface of the ground plane in the Inspector panel, set its transforms as follows:

Position X = -2.5 Y = 0.5:  Z = -2.5 
Rotation Y = 45 

### Create a second Cube 
Position X = -3 Y = 0.5:  Z = 3 
Rotation (Y = 20 )

### Create a Sphere 
• Select GameObject > 3D Object > Sphere from the main menu
• Position X 3.5 Y .5  Z 0

---
## Saving the scene

 From the main menu bar, select File | Save Scene and name it Diorama. 2. Also, navigate to File | Save Project for good measure. Note that in the Project panel, the new scene object was saved in the top level Assets folder.


## Adding color
In the Project panel, 

1. select the top-level Assets folder and select  Create | Folder. Rename the folder to Materials.
2. With the Materials folder selected, select Create | Material and rename  it to Red. 
3. In the Inspector panel, click the white rectangle to the right of Albedo,  which opens the Color panel. Choose a nice red. 
4. Repeat the preceding steps to make a blue material too.
5. Select Sphere from the Hierarchy (or Scene) panel. 
6. Drag the Red material from the Project panel into the Inspector panel for the sphere. The sphere should now look red. 
7. Select Cube from the Scene (or Hierarchy) panel. 
8. This time, drag the Blue material from the Project panel into the scene and drop it onto the cube. It should now look blue.


## Creating a Material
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
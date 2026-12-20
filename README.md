# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

1. Start Autodesk Fusion 360 and navigate to the Create Sketch option. Before starting the 3D design, change the workspace from Part Design to Hybrid Design.
2. **Component 1 (Base):** Select the Top Plane and click Create Sketch. Using the 2-Point Rectangle tool, draw a rectangle measuring 47 mm × 50 mm. Apply the dimensions with the Sketch Dimension tool, then hit Finish Sketch.
3. Activate the Extrude command, choose the rectangular profile, and input 6 mm as the value. Under the Operation option, select New Component and click OK. The seat is now complete.
4. **Component 2 (Left side – Back Post and Rear Leg):** Select the Left Plane and click Create Sketch. Using the Line tool, draw the side profile of the back post and rear leg as one continuous shape. Apply the dimensions indicated in the drawing: 40 mm (leg height), 6 mm (width), and 40 mm and 56 mm (back post height).

![Procedure 1](images/proc_1.png)

5. Use the Fillet tool with R2 and R3 to round the upper corners of the back post. Click Finish Sketch.
6. Activate Extrude, choose the profile, and input 6 mm as the value. Select New Component and click OK.
7. **Slots:** Select the component's inner face and click Create Sketch. Draw a 4 mm × 4 mm rectangle positioned 20 mm above the seat. Then draw a second 4 mm × 4 mm rectangle 16 mm above the first one. Click Finish Sketch.
8. Activate Extrude, choose the two rectangles, and set Operation to Cut with a 4 mm depth. Click OK. The ladder slats will be inserted into these slots.

![Procedure 2](images/proc_2.png)

9. **Component 3 (Right side – Back Post and Rear Leg):** Select the Right Plane and click Create Sketch. Repeat the same steps as for the left side, using identical dimensions and R2 and R3 fillets. Using New Component, extrude the profile by 6 mm.
10. Repeat the slot-making process to cut two 4 mm × 4 mm slots on the inner face.
11. **Component 4:** Select the Front Plane and click Create Sketch. Draw a 35 mm × 4 mm rectangle, then click Finish Sketch.

![Procedure 3](images/proc_3.png)

12. Activate Extrude and input 4 mm as the value. Select New Component and click OK.
13. In the Browser panel, select the slat component, then press Ctrl + C and Ctrl + V to create the second slat. Position it correctly using the Move command.
14. **Component 5 (Front Legs):** Select the Front Plane and click Create Sketch. Using the dimensions from the drawing, draw a 6 mm × 40 mm rectangle. Click Finish Sketch.
15. Activate Extrude and input 6 mm as the value. Select New Component and click OK.

![Procedure 4](images/proc_4.png)

16. Select the front leg component, then press Ctrl + C and Ctrl + V to create the second front leg.
17. **Assembly:** Open the Assemble menu and select Joint. Pick the two faces to be connected, for example the end face of a slat and the slot face on the back post. Set Joint Type to Rigid and click OK.
18. Repeat the same process to connect the seat, rear legs, front legs, and the two slats. Make sure every component is fixed correctly and stays in place.
19. **Final Drawing:** Once the assembly is finished, switch to the Drawing workspace and prepare the drawing in ISO standard format. Insert the front, side, and isometric views along with their dimensions. Review all the views, then save the final drawing.

![Procedure 5](images/proc_5.png)

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done

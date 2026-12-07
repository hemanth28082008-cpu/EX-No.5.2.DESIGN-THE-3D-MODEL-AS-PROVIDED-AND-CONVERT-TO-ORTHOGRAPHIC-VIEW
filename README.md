# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:20/11/2026

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Open Autodesk Fusion 360 and start a new design. Select Part Design.
2. Set up the document: in the Convert dialog, set Design Type = Hybrid so that several components can be assembled.

<img width="1001" height="657" alt="Screenshot 2026-12-07 144903" src="https://github.com/user-attachments/assets/3aed474f-a42e-41f6-ac68-db1aebd22495" />


3. Slab sketch: click CREATE > Create Sketch and choose the Top view (plane).

<img width="435" height="615" alt="Screenshot 2026-12-07 181831" src="https://github.com/user-attachments/assets/b19c2f57-1aa5-4b4b-b067-94e301421da2" />

   
5. Draw the slab outline: CREATE > Rectangle > Center Rectangle. Draw a square of side 30 mm, then draw small squares of side 2 mm at its four corners.
6. Extrude the slab: CREATE > Extrude. Select the slab area except the corner squares. Start = Profile Plane, Direction = One Side, Extent Type = Distance, Distance = 4 mm, Operation = New Component. Click OK.


<img width="831" height="515" alt="Screenshot 2026-12-07 181839" src="https://github.com/user-attachments/assets/4d4b2b2b-04b5-4e1e-871d-716ff384e344" />

7. Extrude the corner squares: CREATE > Extrude, select the corner squares, Distance = 2 mm, Operation = Join. Click OK. Component1:1 (the table slab) is now created.
8. Colour the slab: right-click Component1:1, select Appearance (A) and choose the required colour for the table top.
9. Leg sketch: click CREATE > Create Sketch, choose the Top view, then CREATE > Rectangle > 2-Point Rectangle and draw a square of side 2 mm.
10. Extrude the leg: CREATE > Extrude, Distance = 32 mm, Start = Profile Plane, Direction = One Side, Operation = New Component. The first leg is created as Component2:1.
11. Make the other three legs: right-click Component2:1 (leg 1), choose Copy, then Paste three times to get Component2:2 (leg 2), Component2:3 (leg 3) and Component2:4 (leg 4).


<img width="511" height="247" alt="Screenshot 2026-12-07 181858" src="https://github.com/user-attachments/assets/b80c82e0-79fc-46e2-a252-0735d170ed19" />

12. Right-click the components and select Ground To Parent so that they stay fixed in position.
13. Assemble the table: ASSEMBLE > Joint (J). Select the snap point of Component 1 (the slab), then the snap point of Component 2 (the leg), and click OK. Repeat for all four legs, placing each in a corner of the slab.
14. Create the orthographic drawing: right-click the design and choose Create Drawing > From Design (ISO, A3/A4, scale 1:1). Place the top view, front view and isometric view on the sheet.
15. Add the dimensions (30, 30, 4, 30, 2 and 2) and fill in the title block with Created by: Hemanth Raj and date 16-11-2026.
16. Export the drawing sheet as PDF and save the file.

<img width="1141" height="766" alt="Screenshot 2026-12-07 183725" src="https://github.com/user-attachments/assets/8734c5ef-599b-436c-8a46-25ba0be5c9f7" />


## INPUT
![image](https://user-images.githubusercontent.com/113594316/199412055-fa1f658d-65f4-42c2-9c3c-78c93512e905.png)

## OUTPUT


<img width="1098" height="771" alt="Screenshot 2026-12-07 182948" src="https://github.com/user-attachments/assets/1cb1a477-8910-4b0c-a0ca-7fcfbbf22db3" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.

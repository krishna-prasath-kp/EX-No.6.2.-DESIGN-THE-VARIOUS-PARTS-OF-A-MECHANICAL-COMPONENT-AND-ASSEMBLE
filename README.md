# **EX. NO. 6.2: DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE**

Register Number : 26017238

Name : Krishna Prasath P

Department : Information Technology

## **AIM**

To design the various parts of a mechanical component, assemble them using a bottom-up approach, and convert the assembly into orthographic views.

## **REQUIREMENTS**

1. Autodesk Fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

## **COMMANDS USED**

### **ALIGN**

With the Align tool, you can line up, space out, or organise selected elements, annotations, tags, and text along a specified axis. The Arrange feature automatically positions tags around the current view. The Autodesk Revit Align plug-in helps organise detailed drawings containing many annotations.

### **DERIVE**

Bring design elements, including components, bodies, sketches, work geometry, flat patterns, or parameters, into a design from another design. When the source design changes, the imported elements update to match.

### **MOVE**

Move a selected face, body, sketch, or construction geometry by a set distance or angle. Select the objects to change, then enter the distance or angle. Use **Set Pivot** to reposition the manipulator.

## **PROCEDURE**

1. Launch Autodesk Fusion 360 and start a new design. Switch the workspace from Part Design to Hybrid Design.

<img width="693" height="492" alt="image" src="https://github.com/user-attachments/assets/9d1c402e-6297-4a79-9a0c-ea53d6907878" />


2. **Component 1 (Base):** Choose the Top Plane and select **Create Sketch**. Use the 2-Point Rectangle tool to sketch a 47 mm × 50 mm rectangle. Add the dimensions using **Sketch Dimension**, then click **Finish Sketch**.
3. Choose **Extrude**, select the rectangular profile, and set the distance to 6 mm. Under Operation, choose **New Component**, then click **OK**. This creates the seat.

<img width="382" height="532" alt="image" src="https://github.com/user-attachments/assets/fe6fca63-f0da-42e0-84c5-0c99bb90b961" />

4. **Component 2 (Left Side — Back Post and Rear Leg):** Choose the Left Plane and select **Create Sketch**. Use the Line tool to sketch the side outline of the back post and rear leg as one continuous shape. Add the dimensions shown in the drawing: 40 mm leg height, 6 mm width, and 40 mm and 56 mm back-post heights.
5. Round the upper corners of the back post using the Fillet tool with R2 and R3. Click **Finish Sketch**.

<img width="692" height="662" alt="image" src="https://github.com/user-attachments/assets/b80b76aa-d100-44b9-aa99-2a08328f59ea" />

6. Choose **Extrude**, select the profile, and set the distance to 6 mm. Choose **New Component**, then click **OK**.
7. **Slots:** Select the component’s inner face and choose **Create Sketch**. Sketch a 4 mm × 4 mm rectangle 20 mm above the seat. Sketch a second 4 mm × 4 mm rectangle 16 mm above the first. Click **Finish Sketch**.
8. Choose **Extrude**, select the two rectangles, and set Operation to **Cut** with a 4 mm depth. Click **OK**. The ladder slats fit into these slots.
9. **Component 3 (Right Side — Back Post and Rear Leg):** Choose the Right Plane and select **Create Sketch**. Follow the same procedure as for the left side, using the same dimensions and R2 and R3 fillets. Choose **New Component** and extrude the profile by 6 mm.
10. Repeat the slot-making procedure to cut two 4 mm × 4 mm slots on the inner face.
11. **Component 4:** Choose the Front Plane and select **Create Sketch**. Sketch a 35 mm × 4 mm rectangle, then click **Finish Sketch**.
12. Choose **Extrude** and set the distance to 4 mm. Choose **New Component**, then click **OK**.
13. In the Browser panel, select the slat component and press **Ctrl + C** and **Ctrl + V** to create the second slat. Position it using the Move command.
14. **Component 5 (Front Legs):** Choose the Front Plane and select **Create Sketch**. Using the drawing’s dimensions, sketch a 6 mm × 40 mm rectangle. Click **Finish Sketch**.
15. Choose **Extrude** and set the distance to 6 mm. Choose **New Component**, then click **OK**.
16. Select the front-leg component and press **Ctrl + C** and **Ctrl + V** to create the second front leg.
17. **Assembly:** Open the Assemble menu and choose **Joint**. Select the two faces to connect, such as the end face of a slat and the slot face on the back post. Set Joint Type to **Rigid**, then click **OK**.

<img width="295" height="412" alt="image" src="https://github.com/user-attachments/assets/657b16c7-b258-4ee2-acab-433ca6c380a8" />

18. Repeat the process to connect the seat, rear legs, front legs, and both slats. Ensure each component is positioned and fixed correctly.
19. **Final Drawing:** Once the assembly is complete, switch to the Drawing workspace and prepare an ISO-standard drawing. Insert the front, side, and isometric views with their dimensions. Review the views, then save the final drawing.

## **INPUT**

<img width="790" height="410" alt="image" src="https://github.com/user-attachments/assets/bb107c41-cd96-47c3-a2a0-7e86146e8746" />


## **OUTPUT**

<img width="687" height="652" alt="image" src="https://github.com/user-attachments/assets/94a34fbe-294c-4cd4-b791-c10abcda01b3" />
<img width="702" height="510" alt="image" src="https://github.com/user-attachments/assets/d9929e0d-724d-477a-81eb-c355ee4eddd6" />


## **RESULT**

Thus, the various parts of a mechanical component have been designed and assembled using a bottom-up approach and shown in orthographic views.

# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.
## DATE:03.10.26

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE
Step 1: Create a New Sketch and Construction Reference  
Click Create Sketch and select the XY Plane.  
Select the Line tool (L) and enable Construction mode (X).  
Draw a vertical construction centerline passing through the origin.  
Draw horizontal construction lines to mark key height positions relative to the main 
center origin:  
Top Center: Vertical offset of 65 mm above the center origin.  
Side Centers: Vertical offset of 26 mm below the center origin.  
Bottom Center: Vertical offset of 26 mm + 24 mm = 50 mm below the center origin.  
Add horizontal construction dimensions for the side centers: 47 mm left and right of the 
vertical centerline.  
Step 2: Draw Central Geometry  
Switch back to normal lines (X to toggle off Construction).  
Central Pitch Circles & Slots: 
Draw two concentric reference circles from the main center: Ø40 mm and Ø66 mm.  
Create the internal cutout feature with internal rounded slots of radius R6 mm arrayed 
centrally around the Ø40 mm / Ø66 mm reference geometry using Circular Pattern.  
<img width="320" height="535" alt="image" src="https://github.com/user-attachments/assets/528aa22d-c13f-4eab-8d40-b65e908f13ae" />
Step 3: Draw Top, Bottom, and Side Circular Hubs  
Top Circles:  
Center at (0, 65):  
Inner hole: Ø20 mm  
Outer arc/circle: Ø32 mm (Radius 16 mm)  
Bottom Circles:  
Center at (0, -50):  
Inner hole: Ø10 mm 
Outer arc/circle: Ø20 mm (Radius 10 mm)  
Left & Right Side Circles:  
Centers at (-47, -26) and (47, -26):  
Inner holes: Ø7 mm (Radius 3.5 mm / labeled as R7 on inner circle)  
Outer arcs/circles: R10 mm (Ø20 mm)  
Step 4: Add Connecting Tangent Arcs  
Upper Outer Arcs:  
Use the 3-Point Arc or Circle tool to draw arcs connecting the top outer circle (Ø32) to the 
central body region on both sides.  
Apply a Tangent Constraint between each arc and the adjacent circles/arcs. 
Dimension both upper connecting arcs to R64 mm.  
Lower Outer Arcs (Side to Bottom):  
Draw arcs connecting the side outer circles (R10) to the bottom outer circle (Ø20). 
Apply Tangent Constraints to all intersections.  
Dimension both lower connecting arcs to R20 mm.  
Mid Outer Arcs (Side to Central Body):  
Connect the side outer arcs (R10) upward towards the main body with arcs of R20 mm, 
maintaining Tangent relationships on both sides.
<img width="295" height="453" alt="image" src="https://github.com/user-attachments/assets/d2142a65-edbe-42f0-b4d6-d0e5011d497c" />
Step 5: Trim and Finalize  
Select the Trim tool (T).  
Trim away all internal overlapping circular arc segments so that only the outer boundary 
and specified inner profile holes remain.
<img width="267" height="146" alt="image" src="https://github.com/user-attachments/assets/89fa58ac-1375-4596-89c8-ab135bbcdc47" />
<img width="427" height="507" alt="image" src="https://github.com/user-attachments/assets/40d35aa8-d876-4b15-bc38-c08dbe787520" />
Check that all sketch elements are fully constrained (lines will turn black). 
Click Finish Sketch.  
## OUTPUT
<img width="678" height="475" alt="image" src="https://github.com/user-attachments/assets/87847eec-7a74-42a3-b96b-3cdb440afbad" />
<img width="630" height="458" alt="image" src="https://github.com/user-attachments/assets/62869465-5277-42ef-b57d-606772784df3" />
RESULT
The given 2D component was successfully drawn in AutoCAD as per the 
specified dimensions.



## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.

---
layout: project
title: Pedestrian Bridge Proposal
description: My proposal for a lightweight pedestrian bridge across a narrow gorge in Ithaca. 
technologies:
  - None
featured: false   # change to true to always show this project on your home page
image: /assets/images/truss.jpeg
imagealt: Illustration of a truss
---

> **Executive Summary and Design Objectives** 

This proposal presents a structural design for a 12 m symmetrical pedestrian truss that is capable of supporting a distributed load of up to 30 kN across the 2.0 m width of the bridge. To satisfy a factor of safety of at least 2.0 and a maximum vertical deflection of 25 mm while minimizing the total weight of the structure, this design proposes using a Warren truss configuration with a height of 2.4 m with pin and roller supports. 

All members are constructed from 6061-T6 Aluminum using a 19.05 mm x 19.05 mm x 1.6 mm square tube. The full bridge structure comes out to a total weight of 32.20 kg. Under worst case symmetric loading, the compression member maintains a factor of safety of 2.83, and maximum vertical deflection is limited to 23.8 mm. By selecting cross-sectional dimensions to fit specific tensile and compressive load needs, the proprosed truss meets all safety criteria with minimal material usage. 

> **Initial Sketches and Proposed Truss Geometry**

I drew out three initial sketches for a possible bridge geometry, experimenting with different layouts of diagonal or vertical members. 

![Three Initial Ideas]({{ "/assets/images/initial-sketches.jpeg" | relative_url }}){: .inline-image-r style="width: 300px"}

The first idea, also known as a Warren truss uses a continuous zigzag of alternating diagonal members that form isosceles triangles with no vertical members. This means that loads across the span result in the members alternating between carrying tension and compression. The identical member lengths make this truss the simplest material wise, and also works well with uniformly distributed loads across the span.

The second idea, a Pratt truss, has vertical members and diagonal members that slope down towards the center. For loads on this truss, the vertical members carry compression while the diagonals carry tension. The different lengths of the diagonal and vertical members result in a less simple fabrication, and the design is more suited for concentrated or point loads.

The third idea shows a Howe truss, also has vertical and diagonal members like the Pratt truss, however the diagonal members in the Howe truss slope up towards the center. The diagonal members thus are in compression under loads while the vertical members are in tension. The diagonal members being in compression make this truss more suitable for timber structures as wood carries compression well. 

> **Dimensioned Engineering Drawing**

![Dimensioned Engineering Drawing]({{ "/assets/images/dimensioned-engineering-drawing.jpeg" | relative_url }}){: .inline-image-l style="width: 300px"}

After analyzing each initial idea, I decided to go with my first idea of the Warren truss with repeating isosceles triangles due to its simplicity in fabrication and its ability to handle evenly spread loads efficiently without vertical members, eliminating a large portion of bridge weight. 

For the dimensions, I went with a 6 panels of 2.0 m each and chose a height of 2.4 m in order to keep the diagonals short enough to prevent buckling, but also long enough to increase the lever arm to reduce forces on the members due to bending moment as well as decrease vertical deflection.

> **Free-body Diagrams**

![Free-body Diagrams]({{ "/assets/images/free-body-diagrams.jpeg" | relative_url }}){: .inline-image-t style="width: 600px"}

Free body diagrams of first the distributed load, followed by the resulting joint loads on the truss and the values of each load based on joint analysis. The load is 15 kN on one truss as the total load of 30 kN is distributed symmetrically across both trusses.

> **Complete Member-Force Analysis**

I then worked through analyzing each internal force in every member of the truss to determine the members that would have to govern the material and cross sections chosen for the truss. Below are example calculations. 

<div style="display: flex; gap: 16px; align-items: flex-start;">
  <img src="{{ '/assets/images/member-force-analysis-1.jpeg' | relative_url }}" alt="Method of Joints example" style="width: 50%; height: auto;">
  <img src="{{ '/assets/images/member-force-analysis-2.jpeg' | relative_url }}" alt="Method of Sections example" style="width: 50%; height: auto;">
</div>

<br>
<strong>Summary of Governing Members</strong>

| Member Group | Force (kN) | State |
| :--- | :---: | ---: |
| Top Chord (FH) | -9.38 | Compression |
| End Diagonals (AB, LM) | -6.77 | Compression |
| Bottom Chords (EG, GI) | 8.85 | Tension |

<details markdown="1">
  <summary><strong>Click to view data table of all members</strong></summary>

| Member | Force (kN) | State |
| :--- | :---: | ---: |
| AB | <strong>-6.77</strong> | Compression |
| AC | 2.60 | Tension |
| BC | <strong>6.77</strong> | Tension |
| BD | -5.21 | Compression |
| CD | -4.06 | Compression |
| CE | 6.77 | Tension |
| DE | 4.06 | Tension |
| DF | 8.33 | Tension |
| EF | -1.35 | Compression |
| EG | <strong>8.85</strong> | Tension |
| FG | 1.35 | Tension |
| FH | <strong>-9.38</strong> | Compression |
| GH | 1.35 | Tension |
| GI | <strong>8.85</strong> | Tension |
| HI | -1.35 | Compression |
| HJ | -8.33 | Compression |
| IJ | 4.06 | Tension |
| IK | 6.77 | Tension |
| JK | -4.06 | Compression |
| JL | -5.21 | Compression |
| KL | <strong>6.77</strong> | Tension |
| KM | 2.60 | Tension |
| LM | <strong>-6.77</strong> | Compression |

</details>
<br>
> **Material and Cross-Section Selection and Justification with Stress Analysis**

Chosen Material: <strong>6061-T6 Aluminum</strong> <br> 
&sigma;<sub>y</sub> = 240 MPa, E = 70 GPa, &rho; = 2710 kg/m<sup>3</sup>

![Governing Stress Analysis]({{ "/assets/images/governing-stress-analysis.jpeg" | relative_url }}){: .inline-image-r style="width: 300px"}

To determine the material and dimensions of each member, I decided to research materials that would fit the design requirements of the truss and then work through selecting cross sectional geometry for that material and seeing if it would support the design. I selected 6061-T6 Aluminum to satisfy the lightweight construction goal while meeting all structural requirements. Its low density minimizes the total bridge mass and self-weight, while its yield strength provides a minimum factor of safety above the 2.0 requirement and its elastic modulus keeps midspan deflection below the 25 mm limit. In addition, aluminum's natural corrosion resistance is well suited to damp, variable weather conditions in Ithaca. I opted to not consider buckling in this scenario, which removes the need to determine a specific cross-sectional shape, leaving only the cross-sectional area as the important factor to decide. To decide on the area, I found two equations for minimum area and tested different dimensions to understand the resulting values. 

Here I worked through finding minimum cross-sectional area requirements, and used a method called the Virtual Work Method to relate the forces and displacements of each joint in the truss and determine the deflection. 

![Virtual work method]({{ "/assets/images/virtual-work-method.jpeg" | relative_url }}){: .inline-image-l style="width: 300px"}

<p>&Delta; = &Sigma; (<i>FfL</i>) / (<i>EA</i>)</p> where 

F = axial force in the member from the real applied loads

f = axial force in the member from a virtual unit load (usually 1 lb or 1 kN) applied at the target joint in the vertical direction

L = original length of the member

E = Young's Modulus

A = cross-sectional area 

Then to determine the max force that occurs in the truss including both the loads as well as the self weight of the truss, I worked through calculating the weight of each member and then determining the internal forces that resulted from that, where each weight is W<sub>i</sub> = &rho;A<sub>i</sub>L<sub>i</sub>g. Example calculations shown below.

<div style="display: flex; gap: 16px; align-items: flex-start;">
  <img src="{{ '/assets/images/calculating-self-weight-joints.jpeg' | relative_url }}" alt="Calculating self weight joints" style="width: 48%; height: auto;">
  <img src="{{ '/assets/images/calculating-self-weight-members.jpeg' | relative_url }}" alt="Calculating self weight members" style="width: 48%; height: auto;">
</div>

I did the above steps for three different cross sectional areas of standard 6061-T6 Aluminum sizes to decide which one would be the most efficient and optimal for building the pedestrian truss. 

I focused on finding the max force, factor of safety, deflection, and total truss mass for each of iteration, making sure to incorporate each members self weight alongside the 30 kN pedestrian load. I used google sheets to help with keeping track of each value and automating certain calculations, where the screenshot below is an example of the calculations for iteration 3.

![Intermediate calculations for iteration 3]({{ "/assets/images/sheet-intermediate-calculations.png" | relative_url }}){: .inline-image-t style="width: 600px"}
![Calculated values for iteration 3]({{ "/assets/images/sheet-calculated-values.png" | relative_url }}){: .inline-image-t style="width: 600px"}

After doing the following calculations, I put together a summary of the final values for each iteration to better understand which is the best choice to go with.

<div style="display: flex; gap: 16px; align-items: flex-start;">
  <img src="{{ '/assets/images/fos-deflection-calculations.jpeg' | relative_url }}" alt="FoS and Deflection Calculations" style="width: 48%; height: auto;">
  <img src="{{ '/assets/images/truss-mass-calculations.jpeg' | relative_url }}" alt="2-Truss Mass Calculations" style="width: 48%; height: auto;">
</div>

| Iteration | Cross-Section Type | Cross-Section Area (mm<sup>2</sup>) | Max Force (kN) | Min FoS | Deflection (mm) | 2-truss mass (kg) |
| :--- | :---: | :---: | :---: | :---: | :---: | ---: |
| Iter. 1 | 63.5 x 63.5 x 3.2 mm tube | 771.8 | 10.07 | 18.39 | 3.67 | 222.54 |
| Iter. 2 | 25.4 x 25.4 x 3.2 mm tube | 284.1 | 9.63 | 7.08 | 9.53 | 81.92 |
| Iter. 3 | 19.05 x 19.05 x 1.6 mm tube | 111.7 | 9.47 | 2.83 | 23.8 | 32.20 |

> **Final Design Drawing and Engineering Recommendations**

After going through three different iterations of possible truss designs, Iteration 3 is the most optimized and efficient choice. All three iterations fall within the requirements of a FoS &ge; 2.0, &delta; &le; 25 mm, and supporting a load of 30 kN distributed evenly across both trusses. However, Iteration 1 is significantly overdesigned, with a 9x greater FoS and uses less than 15% of the deflection allowed. It also carries 190 kg more unnecessary weight than Iteration 3. Iteration 2 cuts mass by 63% from Iteration 1, but still underutilizes the deflection limit and has plenty of excess weight. Thus, Iteration 3 is the best choice to go with, as it minimizes material weight while maintaining a 41.5% safety margin above FoS = 2.0 mm and stays under the 25 mm deflection limit. One tradeoff with Iteration 3 is that its members are more slender (19.05 mm x 19.05 mm), so while buckling was excluded in this proposals calculations, when constructing the bridge it would be recommended to pair with lateral chords along the top of the truss to counter the lower buckling margin.

![Final Design Drawing]({{ "/assets/images/final-design-drawing.jpeg" | relative_url }}){: .inline-image-t style="width: 600px"}
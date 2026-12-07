---
layout: project
title: Lightweight Pedestrian Bridge
description: Truss design
technologies:
featured: false   # change to true to always show this project on your home page
image: /workspaces/portfolio/assets/images/bridge_cover.png
imagealt: Final truss design.
---

## Executive summary and design objectives
The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of
material used in its construction.

My task is to develop a suitable truss design:

1. Proposing a suitable truss configuration.
2. Selecting appropriate material, cross-sectional geometry and dimensions of each
member.
3. Verifying that the structure meets the required factor of safety.
4. Minimizing the total weight of the structure while satisfying all design requirements.

![Bridge Specs]({{ "/workspaces/portfolio/assets/images/bridge_specs.png" | relative_url }}){: .inline-image-l"}

• The bridge must support a uniformly distributed pedestrian load equivalent to a 30 kN total vertical load.
• The loading must be transferred symmetrically to the two longitudinal trusses.
• The self-weight of the truss members is checked.
• Design is rigid, constructed from straight members connected by idealized pin joints, and symmetrical about the centerline of the bridge.  

First, I chose a suitable truss configuration. Next, I evaluated the forces at each joint using the method of joints. Then, I used the unit-load method to evaluate the maximum deflection of the truss. I chose to keep the cross sectional area of each member of my truss to be uniform, as well as to be made of structural steel, as it is a common material used for trusses. Using my constraints, ie. a maximum deflection of 25mm and minimum FoS of 2, I found a cross sectional area of 41mm^2 that satisfied both conditions.

## Initial sketch and proposed truss geometry
![Inital sketch]({{ "/workspaces/portfolio/assets/images/bridge_initial.png" | relative_url }}){: .inline-image-l"}
![Cross section]({{ "/workspaces/portfolio/assets/images/cross_section.png" | relative_url }}){: .inline-image-l"}

I chose to go with a simple Warren truss, and the highest allowable height of 3m. Each member is made of structural steel with the same cross-sectional area.

## Free-body diagram
![FBD drawing]({{ "/workspaces/portfolio/assets/images/bridge_fbd.png" | relative_url }}){: .inline-image-l"}
Each frame has a 15 kN pedestrian load: 15 kN / 3 pins = 5 kN / pin  

Sum of forces in the x-direction is zero, thus Ax= 0  

In my design there are only two distinct members, 3 horizontal and 4 diagonal. I defined my unknown forces using the self weight which are related by the cross sectional area.
## Complete member-force analysis
![Method of Joints]({{ "/workspaces/portfolio/assets/images/method_joints.png" | relative_url }}){: .inline-image-l"}

I used the method of joints to define my unknown internal forces.
## Vertical deflection calculation
![Unit load]({{ "/workspaces/portfolio/assets/images/unit_load.png" | relative_url }}){: .inline-image-l"}

I used the unit-load method to evaluate the maximum deflection of the truss, which I identified to be at joint C.
![Inital sketch]({{ "/workspaces/portfolio/assets/images/bridge_initial.png" | relative_url }}){: .inline-image-l"}

Thus far, I defined everything in symbolic terms. This way, I can use Desmos to adjust the cross-sectional area until it satisfies the maximum deflection constraint. I found A=14mm^2 to satisfy this condition, but the factor of safety fell short.
Material and cross-section selection justification with stress analysis
![Inital sketch]({{ "/workspaces/portfolio/assets/images/bridge_initial.png" | relative_url }}){: .inline-image-l"}

Thus, I continued to increase A to 41mm^2. This gave a final FoS of 2.03 and max deflection of 8.17mm.
## Design iterations
![Inital sketch]({{ "/workspaces/portfolio/assets/images/bridge_initial.png" | relative_url }}){: .inline-image-l"}

I first approached this problem by setting the weight of every member equal to each other. Though the math looked easier, I abandoned this approach because that would mean making longer members thinner which meant they would be under increased stress. In this iteration, I realized that it made more sense to keep the cross sectional area uniform across all members.

![Inital sketch]({{ "/workspaces/portfolio/assets/images/bridge_initial.png" | relative_url }}){: .inline-image-l"}

Here, I calculated a cross sectional area of 11.74 mm^2 without self weight. I wanted to investigate how much the self weight mattered. I learned from this iteration that the estimated self weight at this A (31.66N) was much less than the pedestrian load (30kN). So overall, just based off of max deflection, the self weight was almost negligible. But meeting the factor of safety meant increasing the area further.

## Final design drawing and engineering recommendations
![Inital sketch]({{ "/workspaces/portfolio/assets/images/bridge_initial.png" | relative_url }}){: .inline-image-l"}

In conclusion, I recommend a truss bridge with the dimensions and self weight above to support up to a 30kN pedestrian load. The cross-sectional area of 41mm^2 was chosen to minimize the material and weight of the bridge, with a FoS of 2.03 that almost matches the minimum of 2. Thus, for safety reasons, the area may be increased further.

---
layout: project
title: "Statics: Pedestrian Truss Bridge"
description: "Design and analysis of a 12m truss pedestrian bridge for ENGRD2020 Statics & Mechanics of Solids."
Skills:
  - Statics
  - Method of joints
  - Euler buckling
featured: true
image: /assets/images/statics-bridge-cover.png
imagealt: "Hand-drawn diagram of the Warren truss with joint labels and dimensions"
permalink: /projects/pedestrian-truss-bridge/
---

**ENGRD 2020 · Fall 2026**

I designed a 12 m pedestrian bridge to span a gorge in Ithaca. My goal was to find the lightest design I could using one tube size throughout. The bridge had to carry a 30 kN pedestrian load plus the weight of the truss members, with a factor of safety of at least 2.0 and no more than 25 mm of vertical deflection.

## The Layout

I chose two identical four-panel Warren trusses, with each lateral truss connected via members that attach at points A-E. Each side is 2.5 m tall, with four 3.0 m panels, a pin at A, and a roller at E. The two trusses are spaced 2.0 m apart.

![Initial side and top sketches of the Warren truss]({{ '/assets/statics-bridge/initial-geometry.webp' | relative_url }})

*My first sketch showing the truss shape, spacing, and layout.*

## Forces from Pedestrian Loading

Each side carries 15 kN of pedestrian load. The bridge transfers 1,875 N to each end joint and 3,750 N to each interior joint. The two vertical reactions are 7,500 N each.

I used the method of joints to find the forces in one side truss under pedestrian loading. Members paired in the table carry the same force by symmetry.

| **Members** | **Axial force (kN each)** | **State** |
| :---------- | -----------------------: | :---------- |
| AB, DE      |                    3.375 | Tension     |
| AF, IE      |                    6.560 | Compression |
| FB, DI      |                    6.560 | Tension     |
| FG, HI      |                    6.750 | Compression |
| BG, HD      |                    2.190 | Compression |
| BC, CD      |                    7.875 | Tension     |
| GC, CH      |                    2.190 | Tension     |
| GH          |                    9.000 | Compression |

![Free-body diagram of one truss under pedestrian load]({{ '/assets/statics-bridge/pedestrian-fbd.webp' | relative_url }})

*The first free-body diagram with the pedestrian load on one side.*



## Choosing a Tube Size

I chose 6061-T6 aluminum as my material due to its higher relative Young's modulus and lighter weight and worked backward from the force in GH. The yield test required at least 74.7 mm² of cross-sectional area. The buckling test required a moment of inertia of about 237,900 mm⁴.

I kept the wall thickness at 2 mm and solved for the outside width. Buckling gave a minimum width of about 58.3 mm before self-weight, so I tested a **60 × 60 × 2 mm square tube**. Its nominal area is 464 mm², and its moment of inertia is 260,459 mm⁴.

![Handwritten square-tube sizing and moment-of-inertia calculations]({{ '/assets/statics-bridge/tube-sizing.webp' | relative_url }})

*My work for turning the buckling requirement into a tube width.*

## Adding the Weight of the Trusses

Each side has seven 3m horizontal members and eight 2.915m diagonal members. Using an aluminum density of 2,700 kg/m³, I calculated the mass of both longitudinal trusses:

**2 × 2,700 × 0.000464 × [7(3.000) + 8(2.9155)] = 111.06 kg**

I assigned half of each member's weight to each end joint, as we learnt in class. Adding those loads raised the vertical reactions to 7,772.37 N each.

![Updated free-body diagram with truss-member self-weight]({{ '/assets/statics-bridge/combined-fbd.webp' | relative_url }})

*The updated joint loads and support reactions.*

## Checking the Member Forces Again

I repeated the method of joints using the new loads. Each row gives the force in each listed member of one side truss.

| Members | Pedestrian only (kN each) | With self-weight (kN each) | State |
|---|---:|---:|---|
| AB, DE | 3.375 | 3.517 | Tension |
| AF, IE | 6.560 | 6.835 | Compression |
| FB, DI | 6.560 | 6.772 | Tension |
| FG, HI | 6.750 | 7.001 | Compression |
| BG, HD | 2.190 | 2.314 | Compression |
| BC, CD | 7.875 | 8.191 | Tension |
| GC, CH | 2.190 | 2.229 | Tension |
| GH | 9.000 | 9.338 | Compression |

GH has the largest axial stress at **20.12 MPa** in compression. Its yield factor of safety is **11.98**. Its Euler buckling load is **19.71 kN**, giving a buckling factor of safety of **2.11**. Buckling controls the design.

![Handwritten final member-force table and safety checks]({{ '/assets/statics-bridge/member-force-checks.webp' | relative_url }})

*My updated force table and final yielding and buckling checks.*

## Checking Vertical Deflection

I applied a virtual 1 N downward load at C. I solved the virtual member forces and combined them with the real forces using NnL/(AE). The sum gave the downward movement at C. I used the same method with the virtual load placed at the other joints to check where the largest displacement occurs.

![Virtual load diagram with the 1 N load at midspan]({{ '/assets/statics-bridge/virtual-load-fbd.webp' | relative_url }})


![Handwritten unit-load calculations and deflection sum at C]({{ '/assets/statics-bridge/deflection-work.webp' | relative_url }})

*The contribution of each member group to the midspan deflection.*

C had a vertical deflection of **5.34 mm**, well below the 25 mm limit.

## Comparing Tube Sizes & Ideas of Iteration

I used the 60mm tube as a starting point, then checked two smaller widths and one larger width. Every trial had a 2 mm wall and used the same section throughout. For each size, I updated the area and moment of inertia, recalculated mass, and accounted for the change in self-weight in the buckling check.

| Square tube (mm) | Area (mm²) | Moment of inertia (mm⁴) | Mass of both trusses (kg) | GH buckling FOS | Midspan deflection (mm) |
|---|---:|---:|---:|---:|---:|
| 50 × 50 × 2 | 384 | 147,712 | 91.91 | 1.20 | 6.42 |
| 55 × 55 × 2 | 424 | 198,785 | 101.48 | 1.62 | 5.83 |
| **60 × 60 × 2** | **464** | **260,459** | **111.06** | **2.11** | **5.34** |
| 65 × 65 × 2 | 504 | 333,732 | 120.63 | 2.70 | 4.94 |

The 55 mm tube would save about 9.6 kg, but its buckling factor of safety is below 2.0. The 50 mm tube falls even further below that limit. Going up to 65 mm improves the buckling margin and reduces midspan deflection by about 0.4 mm, but adds 9.57 kg. I kept the 60 mm tube because it was the lightest of these sizes that met both requirements.

![Handwritten comparison of GH buckling loads and factors of safety for four tube widths]({{ '/assets/statics-bridge/iteration-work.webp' | relative_url }})

*My comparison of the buckling checks. I used the same unit-load method to compare midspan deflections.*

## Final design

![Final dimensioned elevation, plan, square-tube detail, and member schedule]({{ '/assets/statics-bridge/final-drawing.webp' | relative_url }})

*Final drawing showing the bridge dimensions and the two member lengths.*

The final design uses **60 × 60 × 2 mm 6061-T6 aluminum square tubes** for all 30 longitudinal members. If using my design as a starting point for a real bridge, I would check for how firmly the two lateral trusses are actually connected and if the actual bridge deck transferred the load evenly onto them along with the supports at each end. Additionally, I would also add braces when connecting members together, as I assumed full rigidty when doing buckling calculations and to make it structurally sound.

## Full handwritten calculations

The 16-page report below shows the sketches, equations, and calculations behind each step.

<iframe
  src="{{ '/assets/statics-bridge/statics-final-portfolio.pdf' | relative_url }}"
  title="Full handwritten ENGRD 2020 project report"
  loading="lazy"
  style="display: block; width: 100%; height: 80vh; min-height: 500px; border: 1px solid #ccc;">
</iframe>

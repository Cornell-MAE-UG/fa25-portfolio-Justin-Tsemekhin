---
layout: project
title: Turbine Blade Design
technologies: [Fusion, 3D Printing, Matlab, Google Sheets]
image: /assets/images/turbine-cover.png
imagealt: Wind turbine blade design project cover
---

## **Blade Design**

For this project, our team was tasked with designing and testing a wind turbine blade that could generate as much power as possible at a target wind speed of 4.78 m/s. We decided to use the NACA 4412 airfoil because of its lift characteristics and the amount of existing data available for it. From there, we worked on determining how the blade geometry should change from the root to the tip. We made the blade wider near the root to account for larger bending loads, then gradually reduced the chord length toward the tip. We also added a twist along the blade to maintain a reasonable angle of attack across its length. Alongside the aerodynamic design, we used MATLAB to simulate the forces acting on the blade and evaluate the resulting stresses. This allowed us to estimate a factor of safety and check that the design could withstand the expected loading conditions before manufacturing. We then modeled the final geometry in CAD and manufactured the blades for testing.

## **Blade Testing**

![Power curves]({{ "/assets/images/power-curves.png" | relative_url }}){: style="width: 550px;"}

Once the blades were manufactured, we tested the turbine in a wind tunnel at 4.50, 4.78, and 5.50 m/s. At each wind speed, we adjusted the brake load and recorded the corresponding torque and rotational speed. We then used these measurements to calculate shaft power and create power curves. The highest power outputs we measured were 1.33 W, 1.80 W, and 2.17 W, respectively. At our target wind speed of 4.78 m/s, the turbine reached approximately 1.80 W before stalling around 1,589 RPM. This was higher than our original design speed of 1,300 RPM, meaning the blade did not quite perform as we had initially intended. We also compared our results to a blade from an earlier lab and saw a noticeable improvement in power generation. At the highest wind speed, however, we reached the brake's heat dissipation limit, so we couldn't determine the actual maximum power the turbine was capable of producing.

## **Takeaway**

![Power comparison]({{ "/assets/images/power-comparison.png" | relative_url }}){: style="width: 550px;"}

One thing I found interesting was how different the actual testing results were from what we expected based on our initial calculations. In particular, the blade began to stall at a higher rotational speed than we had designed for. Looking back, there are a few things I would change if we had more time to work on the design. I would look into other airfoil options that perform better at low Reynolds numbers, as well as adjusting the pitch near the root and the overall blade twist to give it more room before stalling. The project also gave me experience with several parts of the engineering design process, including aerodynamic calculations, MATLAB simulations, CAD modeling, manufacturing, and physical testing.

## **My Contribution**
Within my group, I was responsible for coming up with the overall design philosophy, so the airfoil we would use as well as obtaining the necessary data for angle of attack. Additionally, I set up an excel formula that calculated the Reynolds number at each station along the span, along with the relative angle of oncoming wind. This gave us working dimensions for the final airfoil, with local chord length and pitch, as well as overall dimensions. Finally, we tested and analyzed the data as a group with a cumulative design review and report as linked below. 

![cad file]({{ "/assets/images/turbine-cad.png" | relative_url }}){: style="width: 550px;"}

- [View Design Review Presentation]({{ '/assets/Wind-Turbine-Design-Review.pdf' | relative_url }})
- [View Full Report]({{ '/assets/Wind-Turbine-Report.pdf' | relative_url }})
## Overview

This repository contains code and data related to two problems:

1. **Super-radiance**
2. **DMC**

### Super-radiance

This project studies a finite quantum system consisting of multiple dipoles with finite polarization. The main goal is to reduce the computational cost of calculating the net electric field (which can also be interpreted as the emission probability).

According to the approach described in [Venkatapathi](https://arxiv.org/abs/1401.7744), the Schur complement method requires a total computational cost of **O(n⁴)**, where *n* is the number of dipoles in the system.

In this work, the **Woodbury matrix identity** is used to efficiently compute the inverses of multiple submatrices, reducing the overall computational cost to **O(n³)**.

The method is demonstrated on a physics set-up contaiing different dipole arrangements: Sphere, Cylinder and Cone with the experimental objective of studying how geometry affects the emission probability and decay rate. The results are consistent with physical expectations, showing that geometry has a noticeable impact on emission behavior. Among the tested configurations, the spherical geometry produced the most favorable emission characteristics.

### Files in `Super-radiance/`

1. **`cspl_4_supradiance_final.ipynb`**
   - Main notebook containing: (i) Geometry analysis and (ii) Runtime Comparison of Woodbury-based inversion and direct matrix inversion.

2. **`visual_cspl_4.ipynb`**
   - Visualization notebook containing plots of emission probability for the three geometries.

3. **Data Files**
   - `cone_avg_10_new.pt`
   - `cylinder_avg_10_new.pt`
   - `sphere_avg_10_new.pt`

   These files store the computed decay rates and net electric field values for the cone, cylinder, and sphere geometries, respectively.

4. **`timing_data.pkl`**
   - Runtime data (in seconds) for both the Woodbury and direct inversion approaches.

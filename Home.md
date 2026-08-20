# Gazebo 4D Imaging Radar Plugin Wiki

Welcome to the **Gazebo 4D Imaging Radar Plugin** documentation wiki!

This plugin is a modular, high-fidelity Gazebo Sim (\gz-sim\) sensor system plugin simulating **4D FMCW MIMO Automotive Imaging Radars** (77 GHz / 24 GHz / 60 GHz / 79 GHz).

---

### Wiki Topics

1. **[[Physics Models|Physics-Models]]**
   - Exact line-of-sight Doppler velocity kinematics ($\dot{r} = -\mathbf{v}_s \cdot \hat{\mathbf{u}}$).
   - Sensor rotation invariance.
   - FMCW Nyquist velocity folding / ambiguity modeling.
   - Radar range equation (/R^4$) & Lambertian cosine scattering.
   - Noise distributions (Gaussian jitter, Poisson clutter, detection dropouts).

2. **[[Integration Guide|Integration-Guide]]**
   - Adding radar sensors to robot SDF / URDF models.
   - Multi-radar 360-degree sensor setups.
   - RViz2 Doppler pointcloud visualization and color transformers.

3. **[[Algorithms & References|Algorithms-and-References]]**
   - Closed-form 3-point RANSAC Doppler velocity solvers.
   - Key academic citations and literature.

---

### Quick Links
* **Main Repository**: [Nandostream11/gz_4d_radar_plugin](https://github.com/Nandostream11/gz_4d_radar_plugin)
* **License**: Apache 2.0

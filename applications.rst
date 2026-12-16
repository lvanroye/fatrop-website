Applications
============

Robotics problems solved with Fatrop. The formulations are simplified.

.. _app-humanoid-walk:

Contact-implicit humanoid walking
---------------------------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/humanoid_walk.jpg" aria-label="Humanoid walking">
     <source src="_static/applications/humanoid_walk.mp4" type="video/mp4">
   </video>

A Unitree H2 humanoid walks 2 m forward. The solver decides when and where the feet touch the ground\ [#ci]_. The contact forces are shown in red. The initial guess is the robot standing still at the start, with a little noise on the joint angles. The problem is solved three times, each time with a stricter contact condition and starting from the previous solution.

In the reference :math:`\mathbf{q}^\text{ref}`, the pelvis moves forward at constant speed and the joints stay in the standing pose.
It contains no steps: the walking motion emerges entirely from the optimization.
The cost also penalizes the torques.
The constraints are the whole-body dynamics, friction, joint limits, and contact forces only at feet that touch the ground, without sliding.

.. math::

   \begin{aligned}
   \min_{\mathbf{q}, \mathbf{v}, \boldsymbol{\tau}, \boldsymbol{\lambda}} \quad & \sum_k \|\mathbf{q}_k \ominus \mathbf{q}_k^\text{ref}\|_{\mathbf{Q}}^2 + \|\boldsymbol{\tau}_k\|_{\mathbf{R}}^2 \\
   \text{s.t.} \quad & \mathbf{M}(\mathbf{q}_k)\dot{\mathbf{v}}_k + \mathbf{h}(\mathbf{q}_k, \mathbf{v}_k) = \mathbf{S}^\top \boldsymbol{\tau}_k + \mathbf{J}_c(\mathbf{q}_k)^\top \boldsymbol{\lambda}_k \\
   & \phi_c(\mathbf{q}_k) \geq 0, \quad \boldsymbol{\lambda}_{c,k} \in \mathcal{F}, \quad \phi_c(\mathbf{q}_k)\, \lambda^n_{c,k} \leq \varepsilon \\
   & \mathbf{q}_\text{min} \leq \mathbf{q}_k \leq \mathbf{q}_\text{max}
   \end{aligned}

Here :math:`\mathbf{q}` contains the pelvis pose and the joint angles, :math:`\phi_c` is the height of contact point :math:`c`, :math:`\boldsymbol{\lambda}_c` the contact force and :math:`\mathcal{F}` the pyramidal approximation of the friction cone.

.. [#ci] \M. Posa, C. Cantu and R. Tedrake, `A direct method for trajectory optimization of rigid bodies through contact <https://doi.org/10.1177/0278364913506757>`_, The International Journal of Robotics Research, 2014.

.. _app-quadrotor:

Quadrotor flight through obstacles
----------------------------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/quadrotor.jpg" aria-label="Quadrotor flight through obstacles">
     <source src="_static/applications/quadrotor.mp4" type="video/mp4">
   </video>

A quadrotor flies past a set of cylinders and a sphere and turns 90 degrees on the way. The initial guess (dashed) hovers along a straight line, through the obstacles.

The cost penalizes angular velocities and deviations from the hover thrust. The quadrotor avoids the obstacles, respects its altitude and thrust limits, and stops at the goal.

.. math::

   \begin{aligned}
   \min_{\mathbf{x}, \mathbf{f}} \quad & \sum_k w_f \|\mathbf{f}_k - \mathbf{f}_\text{hover}\|^2 + w_\omega \|\boldsymbol{\omega}_k\|^2 \\
   \text{s.t.} \quad & \mathbf{x}_{k+1} = \mathbf{F}(\mathbf{x}_k, \mathbf{f}_k), \quad \mathbf{x}_k = (\mathbf{p}_k, \mathbf{v}_k, \mathbf{R}_k, \boldsymbol{\omega}_k), \quad \mathbf{R}_k \in SO(3) \\
   & \|\mathbf{p}_k - \mathbf{c}_j\| \geq r_j \quad \text{for every obstacle } j \\
   & z_\text{min} \leq z_k \leq z_\text{max}, \quad \mathbf{0} \leq \mathbf{f}_k \leq \mathbf{f}_\text{max} \\
   & \mathbf{p}_K = \mathbf{p}_\text{goal}, \quad \mathbf{v}_K = \mathbf{0}
   \end{aligned}

The radii :math:`r_j` include the size of the quadrotor. For the cylinders only the horizontal distance counts.

.. _app-arm:

Collision-free motion of a robot arm
------------------------------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/arm.jpg" aria-label="Collision-free motion of a robot arm">
     <source src="_static/applications/arm.mp4" type="video/mp4">
   </video>

A UR20 moves to a given tool pose around five spheres. The initial guess (dashed) is a straight line in joint space that collides with four of them.

The cost is the squared joint velocity. Every link keeps a distance to every sphere, within the joint position and velocity limits.

.. math::

   \begin{aligned}
   \min_{\mathbf{q}, \dot{\mathbf{q}}} \quad & \sum_k \|\dot{\mathbf{q}}_k\|^2 \\
   \text{s.t.} \quad & \mathbf{q}_{k+1} = \mathbf{q}_k + h\, \dot{\mathbf{q}}_k, \quad \mathbf{T}(\mathbf{q}_K) = \mathbf{T}_\text{goal} \\
   & \text{dist}\big(\text{link}_i(\mathbf{q}_k),\, \mathbf{c}_j\big) \geq r_i + r_j + d_\text{safe} \\
   & |\mathbf{q}_k| \leq \mathbf{q}_\text{max}, \quad |\dot{\mathbf{q}}_k| \leq \dot{\mathbf{q}}_\text{max}
   \end{aligned}

The links are modelled as capsules with radius :math:`r_i`, and :math:`\mathbf{T}(\mathbf{q})` is the forward kinematics.

.. _app-retarget-dance:

Collision-free motion retargeting
---------------------------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/retarget_dance.jpg" aria-label="Motion retargeting">
     <source src="_static/applications/retarget_dance.mp4" type="video/mp4">
   </video>

A dance recorded with motion capture (grey) is transferred to the Unitree H2. The whole clip is one optimization problem. The initial guess comes from inverse kinematics on each frame separately, in which the robot still collides with itself.

The cost tracks the directions of the human body segments and penalizes joint velocities and accelerations. Planted feet stay where they are, and the robot cannot collide with itself.

.. math::

   \begin{aligned}
   \min_{\mathbf{q}, \mathbf{v}} \quad & \sum_k \sum_i w_i \|\mathbf{d}_i(\mathbf{q}_k) - \mathbf{d}_{i,k}^\text{human}\|^2 + w_v \|\mathbf{v}_k\|^2 + w_a \|\mathbf{v}_k - \mathbf{v}_{k-1}\|^2 \\
   \text{s.t.} \quad & \mathbf{q}_{k+1} = \mathbf{q}_k \oplus h\, \mathbf{v}_k, \quad \mathbf{q}_k \in SE(3) \times \mathbb{R}^{31} \\
   & \mathbf{T}_\text{foot}(\mathbf{q}_k) = \mathbf{T}_\text{footprint} \quad \text{while the foot is planted} \\
   & \|\mathbf{p}_a(\mathbf{q}_k) - \mathbf{p}_b(\mathbf{q}_k)\| \geq r_a + r_b + d_\text{safe} \quad \text{for body spheres } a, b \\
   & \mathbf{q}_\text{min} \leq \mathbf{q}_k \leq \mathbf{q}_\text{max}, \quad |\mathbf{v}_k| \leq \mathbf{v}_\text{max}
   \end{aligned}

Here :math:`\mathbf{d}_i` is the direction of body segment :math:`i`. The motion comes from the `LAFAN1 <https://github.com/ubisoft/ubisoft-laforge-animation-dataset>`_ dataset.

.. _app-forklift:

Pallet picking with a forklift
------------------------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/forklift.jpg" aria-label="Pallet picking with a forklift">
     <source src="_static/applications/forklift.mp4" type="video/mp4">
   </video>

A rear-steered forklift picks up a pallet between two occupied bays, at the end of a narrow aisle. The initial guess is just the goal pose (dashed) at every time step.

The maneuver time is minimized. The constraints are the kinematics of the vehicle, with a maximum steering angle of 50 degrees and limits on the steering rate, speed and acceleration. The forklift stays at least 5 cm away from the racks and the other pallets. At the end it has to line up with the pallet, drive straight into it and stop.

.. math::

   \begin{aligned}
   \min_{\mathbf{x}, \mathbf{u}, T} \quad & T + \text{small control penalty} \\
   \text{s.t.} \quad & \mathbf{x}_{k+1} = \mathbf{F}(\mathbf{x}_k, \mathbf{u}_k, T), \quad \mathbf{x}_0 = \mathbf{x}_\text{start}, \quad \mathbf{x}_K = \mathbf{x}_\text{pallet} \\
   & \text{dist}\big(\mathbf{c}_i(\mathbf{x}_k),\, \mathcal{O}_j\big) \geq r_i + d_\text{safe} \\
   & |\delta_k| \leq 50^\circ, \quad v_\text{min} \leq v_k \leq v_\text{max}, \quad |\dot{\delta}_k| \leq \dot{\delta}_\text{max}, \quad |a_k| \leq a_\text{max}
   \end{aligned}

Here :math:`\delta` is the steering angle, :math:`v` the speed and :math:`a` the acceleration. The vehicle is covered by discs with centres :math:`\mathbf{c}_i` and radii :math:`r_i`, and the obstacles are :math:`\mathcal{O}_j`.

.. _app-truck-trailer:

Reversing a truck with two trailers
-----------------------------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/truck_trailer.jpg" aria-label="Reversing a truck with two trailers">
     <source src="_static/applications/truck_trailer.mp4" type="video/mp4">
   </video>

A truck with two trailers backs into a loading bay. It first has to pull forward to line up the trailers. The initial guess (dashed) is a straight line that ignores the vehicle kinematics.

The maneuver time is minimized. The constraints are the kinematics of the truck and both trailers, with a maximum steering angle of 35 degrees and limits on the steering rate, speed and acceleration. The angle at each hitch is at most 60 degrees, to avoid jackknifing. The whole vehicle stays at least 10 cm away from the dock, the parked trailers and the fence, and has to stop straight in the bay.

.. math::

   \begin{aligned}
   \min_{\mathbf{x}, \mathbf{u}, T} \quad & T + \text{small control penalty} \\
   \text{s.t.} \quad & \mathbf{x}_{k+1} = \mathbf{F}(\mathbf{x}_k, \mathbf{u}_k, T), \quad \mathbf{x}_0 = \mathbf{x}_\text{start}, \quad \mathbf{x}_K = \mathbf{x}_\text{bay} \\
   & \text{dist}\big(\mathbf{c}_i(\mathbf{x}_k),\, \mathcal{O}_j\big) \geq r_i + d_\text{safe} \\
   & |\beta_{1,k}| \leq 60^\circ, \quad |\beta_{2,k}| \leq 60^\circ \\
   & |\delta_k| \leq 35^\circ, \quad v_\text{min} \leq v_k \leq v_\text{max}, \quad |\dot{\delta}_k| \leq \dot{\delta}_\text{max}, \quad |a_k| \leq a_\text{max}
   \end{aligned}

Here :math:`\beta_1` and :math:`\beta_2` are the hitch angles. The other symbols are the same as for the forklift.

.. _app-slam:

Pose-graph SLAM
---------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/slam_2d.jpg" aria-label="2D pose-graph SLAM">
     <source src="_static/applications/slam_2d.mp4" type="video/mp4">
   </video>

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/slam_3d.jpg" aria-label="3D pose-graph SLAM">
     <source src="_static/applications/slam_3d.mp4" type="video/mp4">
   </video>

A robot estimates its trajectory from odometry and loop closures, in 2D and 3D. The initial guess is the odometry alone, which drifts. The videos show the iterates of Fatrop.

The cost is the mismatch with the measured relative poses. The poses live on :math:`SE(2)` or :math:`SE(3)`.

.. math::

   \begin{aligned}
   \min_{\mathbf{X}_0, \dots, \mathbf{X}_N} \quad & \sum_{(i,j)} \big\| \mathbf{r}_{ij} \big\|_{\boldsymbol{\Omega}_{ij}}^2, \quad \mathbf{r}_{ij} = \text{Log}\big(\mathbf{Z}_{ij}^{-1} \mathbf{X}_i^{-1} \mathbf{X}_j\big)
   \end{aligned}

Here :math:`\mathbf{Z}_{ij}` is the measured pose of :math:`j` relative to :math:`i` and :math:`\boldsymbol{\Omega}_{ij}` its information matrix.

.. _app-slam-robust:

Robust SLAM with wrong loop closures
------------------------------------

.. raw:: html

   <video class="app-video" autoplay loop muted playsinline poster="_static/applications/slam_robust.jpg" aria-label="Robust pose-graph SLAM">
     <source src="_static/applications/slam_robust.mp4" type="video/mp4">
   </video>

Some loop closures are wrong (red), and least squares alone would then give a useless map. Each loop closure gets a switch :math:`s_{ij}`, optimized together with the poses, that can turn it off\ [#sc]_. The initial guess is the one that comes with the dataset, with all loop closures turned on.

Turning off a loop closure is penalized, and the switches are bounded between 0 and 1.

.. math::

   \begin{aligned}
   \min_{\mathbf{X}, \mathbf{s}} \quad & \sum_{\text{odometry}} \|\mathbf{r}_{ij}\|_{\boldsymbol{\Omega}_{ij}}^2 + \sum_{\text{loops}} s_{ij}^2\, \|\mathbf{r}_{ij}\|_{\boldsymbol{\Omega}_{ij}}^2 + (1 - s_{ij})^2 \\
   \text{s.t.} \quad & 0 \leq s_{ij} \leq 1 \quad \text{for every loop closure}
   \end{aligned}

The switches make the problem much more challenging numerically. Fatrop deals with them well because it is an interior-point method, which handles the bounds on the switches directly.

.. [#sc] \N. Sünderhauf and P. Protzel, `Switchable constraints for robust pose graph SLAM <https://doi.org/10.1109/IROS.2012.6385590>`_, IROS 2012.

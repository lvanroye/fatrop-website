Fatrop
======

Fatrop is a nonlinear optimization solver that exploits problem structure.
It builds on the `Ipopt <https://coin-or.github.io/Ipopt/>`_ algorithm and uses `BLASFEO <https://github.com/giaf/blasfeo>`_ for fast linear algebra.
It handles equality and inequality constraints directly, without penalty methods, supports exact Hessians, and can start from any (potentially infeasible) initial guess.
Fatrop also supports optimization on Lie groups such as :math:`SO(3)` and :math:`SE(3)`.

.. raw:: html

   <div class="app-grid">
     <a href="applications.html#app-humanoid-walk"><video autoplay loop muted playsinline poster="_static/applications/humanoid_walk.jpg"><source src="_static/applications/humanoid_walk.mp4" type="video/mp4"></video><span>Contact-implicit humanoid walking</span></a>
     <a href="applications.html#app-quadrotor"><video autoplay loop muted playsinline poster="_static/applications/quadrotor.jpg"><source src="_static/applications/quadrotor.mp4" type="video/mp4"></video><span>Quadrotor flight through obstacles</span></a>
     <a href="applications.html#app-arm"><video autoplay loop muted playsinline poster="_static/applications/arm.jpg"><source src="_static/applications/arm.mp4" type="video/mp4"></video><span>Collision-free motion of a robot arm</span></a>
     <a href="applications.html#app-retarget-dance"><video autoplay loop muted playsinline poster="_static/applications/retarget_dance.jpg"><source src="_static/applications/retarget_dance.mp4" type="video/mp4"></video><span>Collision-free motion retargeting</span></a>
     <a href="applications.html#app-forklift"><video autoplay loop muted playsinline poster="_static/applications/forklift.jpg"><source src="_static/applications/forklift.mp4" type="video/mp4"></video><span>Pallet picking with a forklift</span></a>
     <a href="applications.html#app-truck-trailer"><video autoplay loop muted playsinline poster="_static/applications/truck_trailer.jpg"><source src="_static/applications/truck_trailer.mp4" type="video/mp4"></video><span>Reversing a truck with two trailers</span></a>
     <a href="applications.html#app-slam"><video autoplay loop muted playsinline poster="_static/applications/slam_3d.jpg"><source src="_static/applications/slam_3d.mp4" type="video/mp4"></video><span>Pose-graph SLAM</span></a>
     <a href="applications.html#app-slam-robust"><video autoplay loop muted playsinline poster="_static/applications/slam_robust.jpg"><source src="_static/applications/slam_robust.mp4" type="video/mp4"></video><span>Robust SLAM</span></a>
   </div>

The optimization problems behind these examples are described on the :doc:`applications <applications>` page.

Fatrop supports three classes of problems, each with its own linear solver: optimal control problems, graph-structured problems, and small dense problems.

The source code is available on `GitHub <https://github.com/meco-group/fatrop>`_.
Most of it is licensed under BSD-2-Clause; a few files derived from Ipopt are licensed under EPL-2.0.

.. toctree::
   :maxdepth: 2
   :caption: Contents:
   :hidden:

   Home <self>
   applications
   installation
   getting_started
   fatrop_casadi_cookbook
   citing

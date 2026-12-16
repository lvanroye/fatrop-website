Fatrop
======

Fatrop is an efficient, structure-exploiting solver for constrained nonlinear optimization in robotics that achieves high numerical robustness.
It solves problems ranging from easy ones, in less than a millisecond, to hard, very nonlinear ones with thousands of variables.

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

Fatrop is a structure-exploiting nonlinear optimization solver based on the algorithm of `Ipopt <https://coin-or.github.io/Ipopt/>`_, with fast linear algebra from `BLASFEO <https://github.com/giaf/blasfeo>`_.
It handles equality and inequality constraints without penalty methods, can use exact Hessians, and can start from any initial guess, also an infeasible one.
Variables can live on Lie groups such as :math:`SO(3)` and :math:`SE(3)`.

It supports optimal control problems, graph problems such as SLAM, and small dense problems such as inverse kinematics, each with its own linear solver.
The one for optimal control is a `generalized Riccati recursion <https://onlinelibrary.wiley.com/doi/full/10.1002/oca.3064>`_.

The code is on `GitHub <https://github.com/meco-group/fatrop>`_.
Most of it has a BSD-2-Clause license, except for some files derived from Ipopt, which have an EPL-2.0 license.

Citing
------

If you use Fatrop in your research, please cite the `Fatrop paper <https://arxiv.org/abs/2303.16746>`_:

.. code-block:: bibtex

   @inproceedings{vanroye2023fatrop,
     title={Fatrop: A fast constrained optimal control problem solver for robot trajectory optimization and control},
     author={Vanroye, Lander and Sathya, Ajay and De Schutter, Joris and Decr{\'e}, Wilm},
     booktitle={2023 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
     pages={10036--10043},
     year={2023},
     organization={IEEE}
   }

.. toctree::
   :maxdepth: 2
   :caption: Contents:
   :hidden:

   Home <self>
   applications
   installation
   getting_started
   fatrop_casadi_cookbook

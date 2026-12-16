Fatrop CasADi Cookbook
======================

Fatrop is interfaced with CasADi's Opti framework.
This page walks through a quadrotor trajectory optimization problem, based on this
`full example <https://github.com/meco-group/fatrop/blob/main/examples/casadi/quadrotor_example.py>`_.

1. Dynamics
~~~~~~~~~~~

Define the states, controls and continuous dynamics, and discretize them.
The physical parameters and ``state_dot`` come from the full example.

.. code-block:: python

   import casadi as ca

   x, y, z = ca.MX.sym('x'), ca.MX.sym('y'), ca.MX.sym('z')
   vx, vy, vz = ca.MX.sym('vx'), ca.MX.sym('vy'), ca.MX.sym('vz')
   phi, theta, psi = ca.MX.sym('phi'), ca.MX.sym('theta'), ca.MX.sym('psi')
   p, q, r = ca.MX.sym('p'), ca.MX.sym('q'), ca.MX.sym('r')
   state = ca.vertcat(x, y, z, vx, vy, vz, phi, theta, psi, p, q, r)

   omega = ca.MX.sym('omega', 4)  # controls: rotor speeds
   w1, w2, w3, w4 = ca.vertsplit(omega)

   state_dot = ...  # see the full example
   f_dyn = ca.Function('f_dyn', [state, omega], [state_dot]).expand()

   K, T = 100, 5.0  # number of time steps, horizon length
   f_intg = ca.Function('f_intg', [state, omega], [state + T/(K-1)*f_dyn(state, omega)]).expand()

Wrap expressions reused at every time step in a CasADi function,
so they are not duplicated in the expression graph.

2. Constraint and Cost Functions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: python

   # Initial and final states
   x0 = ca.DM.zeros(12)
   xf = ca.DM([5, 5, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0])

   # Rotor speed, roll and pitch limits
   omega_max, angle_max = 600.0, ca.pi/4
   f_path = ca.Function('f_path', [state, omega], [ca.vertcat(omega, phi, theta)]).expand()
   lb = ca.DM([0, 0, 0, 0, -angle_max, -angle_max])
   ub = ca.DM([omega_max]*4 + [angle_max]*2)

   f_cost = ca.Function('f_cost', [omega], [ca.sumsqr(omega/omega_max)]).expand()

3. Variables
~~~~~~~~~~~~

Fatrop needs the problem structure.
Define the variables in the order ``x[0], u[0], x[1], u[1], ..., x[K-1], u[K-1]``:

.. code-block:: python

   nx = [12]*K           # states per time step
   nu = [4]*(K-1) + [0]  # controls per time step, none at the last one

   opti = ca.Opti()
   x, u = [], []
   for k in range(K):
       x.append(opti.variable(nx[k]))
       u.append(opti.variable(nu[k]))

4. Constraints, Objective and Initial Guess
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

For each time step, add the dynamics first and then the path constraints:

.. code-block:: python

   for k in range(K):
       if k < K-1:
           opti.subject_to(x[k+1] == f_intg(x[k], u[k]))
           opti.subject_to((lb <= f_path(x[k], u[k])) <= ub)
       if k == 0:
           opti.subject_to(x[k] == x0)
       if k == K-1:
           opti.subject_to(x[k] == xf)
   ng = [18] + [6]*(K-2) + [12]  # path constraints per time step

   opti.minimize(sum(f_cost(u[k]) for k in range(K-1)))

   for k in range(K):
       # Straight line, offset to avoid singularities
       opti.set_initial(x[k], x0 + k/(K-1)*(xf - x0) + 0.1)
       if k < K-1:
           opti.set_initial(u[k], 495.0)  # hover speed

5. Solve
~~~~~~~~

Pass the structure to Fatrop with manual structure detection:

.. code-block:: python

   options = {
       'structure_detection': 'manual',
       'nx': nx, 'nu': nu, 'ng': ng, 'N': K-1,
       'expand': True}
   opti.solver('fatrop', options)
   sol = opti.solve()

   X_sol = sol.value(ca.horzcat(*x))

Performance
~~~~~~~~~~~

Expanding Functions
-------------------

``'expand': True`` expands the functions Fatrop evaluates into scalar (SX) expressions.
This usually speeds up evaluation, but can create large expressions with duplicated code
and long compile times with JIT or code generation. It is off in the snippets below.

JIT Compilation
---------------

CasADi can compile the functions when it creates the solver:

.. code-block:: python

   opti.solver('fatrop', {**options, 'expand': False, 'jit': True, 'jit_options': {'flags': '-O3'}})
   sol = opti.solve()

Code Generation
---------------

The whole solver can be wrapped in a CasADi function and generated as C code:

.. code-block:: python

   opti.solver('fatrop', {**options, 'expand': False})
   opti.to_function('quadrotor_ocp', [], [opti.x]).generate('quadrotor_ocp.c', {'with_header': True})

The generated code needs Fatrop and BLASFEO, but not CasADi.
Compile it with ``PREFIX`` set to your :doc:`installation directory <installation>`:

.. code-block:: bash

   gcc -fPIC -shared -O3 quadrotor_ocp.c -o quadrotor_ocp.so -I$PREFIX/include -L$PREFIX/lib -Wl,-rpath,$PREFIX/lib -lfatrop -lblasfeo

Load the library back into CasADi with ``ca.external('quadrotor_ocp', './quadrotor_ocp.so')``, or call it from C/C++
as in `examples/casadi <https://github.com/meco-group/fatrop/tree/main/examples/casadi>`_.

Further References
~~~~~~~~~~~~~~~~~~

- `Video on Fatrop in CasADi <https://www.youtube.com/watch?v=X-nS4i8jJyM>`_
- `Fatrop CasADi demo repository <https://github.com/jgillis/fatrop_demo>`_
- `CasADi website <https://web.casadi.org/>`_

* Mujoco used **generalized coordinates** meaning I cannot directly set the Cartesian coordinates of a body, the end-effector, for example. I would need to first do inverse kinematics.
* **Floating Bodies**: are connected to the world with a free joint and are represented with ``mjData.qpos`` and ``mjData.qvel``. These can be manipulated directly.

# MjData
* State vector represents a *generalized state* ``x = (mjData.time, mjData.qpos, mjData.qvel, mjData.act)``. ``mjData.act`` is used only for modelling actuators.
* Frame orientations are stored as *3x3* matrices: ``xmat``.
* ``mjData.qpos`` and ``mjData.qvel``: joint position and velocity
* Quantities that start with **x** are expressed in *global coordinate frame*. eg, ``mjData.xpos``, ``mjData.xquat``, etc. These are computed by forward kinematics with ``mj_kinematics`` or ``mj_fwdPosition``.

# MjModel

# API
* **Quaternions**: ``(w, x, y, z)``

# Robosuite
## MJCF
* ``utils.mjcf_utils`` has methods to construct elements, joints, sites, bodies, etc.
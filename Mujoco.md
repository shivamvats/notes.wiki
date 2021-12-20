* Mujoco used **generalized coordinates** meaning I cannot directly set the Cartesian coordinates of a body, the end-effector, for example. I would need to first do inverse kinematics.
* **Floating Bodies**: are connected to the world with a free joint and are represented with ``mjData.qpos`` and ``mjData.qvel``. These can be manipulated directly.

# MjData
* State vector is ``x = (mjData.time, mjData.qpos, mjData.qvel, mjData.act)``. ``mjData.act`` is used only for modelling actuators.
* Quantities that start with **x** are expressed in *global coordinate frame*. eg, ``mjData.xpos``, ``mjData.xquat``, etc.
* Frame orientations are stored as *3x3* matrices: ``xmat``.
* ``mjData.qpos`` and ``mjData.qvel``: joint position and velocity

# MjModel

# API
* **Quaternions**: ``(w, x, y, z)``
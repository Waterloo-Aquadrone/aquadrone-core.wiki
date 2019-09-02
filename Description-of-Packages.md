# aquadrone_description

This package contains files which describe the simulated model of the sub. This includes graphics, kinematics, and interfaces to simulated sensors.

# aquadrone_msgs

This package contains custom messages for us to use.

# aquadrone_sim_demos

This package contains launch files which compose sim_worlds, controls, etc. in order to launch a full simulation demo.

# aquadrone_sim_worlds

This package contains desciptions of different simulated worlds, and will later hold descriptions of simulated obstacles in those worlds.

# simple_sim

Soon to be deleted.

# stability

Currently contains code for our roll-pitch-yaw control. We will likely move other kinds of stability controls into this package.

# thruster_control

Contains code for managing simulated and real thrusters. Also manages the transition from force/moment commands to thruster commands, and the accumulation of these different commands.
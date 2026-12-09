# Comparative-Analysis-of-SRM-and-SynRM-Drives-Matlab-Modeling-
Speed-controlled 6/4 Switched Reluctance Motor drive in MATLAB/Simulink, with hysteresis current control and a SynRM drive for comparison.
This project is a speed-controlled drive for a 6/4 Switched Reluctance Motor (SRM), built in MATLAB/Simulink using Simscape Electrical.

The rotor position decides which phase is switched on. Each phase has its own asymmetric H-bridge converter, and a hysteresis (relay-based) current controller keeps the phase current close to its reference. The model runs on a 100 V DC bus with a fixed 10 µs step, and the motor settles at about 115 rad/s under a 20 N·m load.

I'm now building a Synchronous Reluctance Motor (SynRM) drive in the same setup so the two can be compared on speed, torque and current.

Tools: MATLAB, Simulink, Simscape Electrical

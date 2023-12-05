# Welcome to the Railway Scheduling Wiki!
In this project we are trying to solve the [Flatland Project](https://flatland.aicrowd.com/intro.html) with Answer Set Programming and [clingo](https://potassco.org/clingo/).

## Summary of the problem:
Vehicle scheduling problem (VSP) is the problem of finding the optimal path for multiple agents to its
respective destination, all while considering constraints and objectives. In railway networks it
represents a problem of finding the optimal schedule to run multiple trains across multiple tracks and
switches.

The flatland framework bases itself on the vehicle rescheduling problem (VRSP) which is an extension
of the VSP, where trains get random delays on the network. The system then needs to reschedule
trains as fast and optimal as possible to keep the trains on time.

VRSP is an NP-complete problem when taking into account all real-world variables (safety, delays,
physical limitations) of the railway network with thousands of trains, tracks and switches.
Flatland therefore provides a simplified environment to test solutions that minimize the time it takes
to bring all agents to their respective targets.


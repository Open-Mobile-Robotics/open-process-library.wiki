# Agenda

## Quick introduction of everyone

## What?

What is a Process Library: the basic objects needed to build an process automation project. 
Some typical examples are:
* analog input
* digital input (for example level switch high)
* valve
* control valve
* motor
* speed controlled motor
* PID controller
* ...

There is a standard that should be followed when designing a process automation project called ISA-88, often abbreviated to S88.
In S88 these objects are known as 'Control Modules'.

The major DCS systems typically come with a built-in process library.
PLC systems are also often used for process automation, and there the current situation is that system integrators each build their own process libraries, or some vendors still try to provide a starting point, but often closed source, locked code and/or limited license.
There is currently one openly licensed library built by DMC (US system integrator) with matching WinCC objects. And there have been some separate effort to add Inductive Vision, and an even more limited effort for Inductive Perspective.

Each 'object' in the library typically consists of 3 elements:
- PLC block
- HMI faceplate (the dynamic icon on the screen)
- HMI popup (opens when the user clicks on the faceplat, showing more information and allowing to change settings and give commands)
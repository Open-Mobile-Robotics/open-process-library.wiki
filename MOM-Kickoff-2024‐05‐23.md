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

## Why?

* Have an open-licensed and open-sourced library that people and companies can use, extend and build upon freely
* Have a library that spans multiple systems (for example Siemens TIA, Siemens AX, Rockwell, Codesys, Codesys Go, ...) -> how explained later
* Have a library that conforms to ISA-101
* Stop reinventing the wheel (the amount of libraries and library variations in the field must be thousands ...)
* Save time on the projects
* Allow to pick systems and platform without having to worry about the basic process library
* Bring modern software approaches to the automation world. This is an ideal example (collaboration and source control through git, code generation, automated testing, ...)
* Open Process Automation (OPA) is releasing the first DCN hardware this year (powerful software-independent hardware that replaces PLC and DCS), and there will be a need for these libraries
* ...

## Long-term goals

* Get considerable market adoption (yes this is ambitious)
* Integration with OPA, MTP, UNS, DevOps, ... (might be separate projects building on top of this)
* ...

## First milestone and task list

First milestone: build everyting around the valve object, including workflows, specs and documentation

Tasks:

* [ ] move the collaboration from the SASE slack to this repo
* [ ] make specifications for the valve object
* [ ] make a figma design for the valve faceplate (ongoing)
* [ ] make a figma design for the valve popup
* [ ] decide on the master system for the HMI/SCADA (Ignition Perspective proposed, to confirm)
* [ ] decide on the master system for the PLC (difficult because technical limations and restrictive licensing)
* [ ] make the user docs for the valve
* [ ] set up the (ideally automated) conversion to at least one other PLC system, and one other HMI system
* [ ] set up the automated tests for the PLC block
* [ ] set up the automated tests for the HMI
* [ ] ...

The biggest issue/headache at this moment is the master system for the PLC. A system like Simatic AX seems to have everything technically needed, but the licensing is very restrictive.
Other options:
- Codesys / Codesys Go (not released yet)
- B&R
- Beckhoff
- Siemens TIA
- Higher level language
- Open source PLC IDE and runtime (for example https://github.com/beremiz/beremiz)
- ... ? 

## Governance and organization

Not discussed because of time constraints.
---
title: "Electronics"
description: "Electronics of the Garrins Metàl·lics Eurobot 2027 robot."
---

The team designs its own circuit boards instead of using commercial ones. The same principles apply to all of them:

- **Power and logic kept apart.** The stages that drive motors, pumps and valves are separated from the logic, so their noise does not disturb the microcontrollers.
- **Protection first.** Every board protects itself against overcurrents and voltage spikes before anything else is connected.
- **Configured by software.** Drivers and sensors are set up from the firmware, so the hardware does not need to be touched to tune the robot.
- **Checked automatically.** The design files go through automatic checks beyond the standard ones (see [AI-assisted PCB design](ai_pcb_design.md)).

| Page | What it covers |
|------|----------------|
| [Base board](base_board.md) | Powers and controls the four wheels, with laser sensors to keep the position precise |
| [Actuator board](actuator_board.md) | Controls the pumps, valves and motors of the actuator |
| [AI-assisted PCB design](ai_pcb_design.md) | How the boards are designed |

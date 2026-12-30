---
title: "Challenge 2026-2027"
description: "Overview of the Garrins Metàl·lics multi-robot system for Eurobot 2027."
---

```{figure} ../../images/garrinator_render.jpg
:alt: CAD render of Garrinator, a red robot with a mecanum base, an internal tower and vacuum grippers on two sides
:width: 100%

CAD render of Garrinator, the main robot for Eurobot 2027.
```

## The 2027 challenge: The Legend of Camelot

The 34th edition of [Eurobot](https://www.eurobot.org/eurobot-contest/eurobot-2027/) is set in the legend of King Arthur. Each team builds its own castle on the table, raises its Grail inside it and can attack the opponent's castle. The full game and robot requirements are in the official [Eurobot 2027 rules](https://www.eurobot.org/wp-content/uploads/2026/10/Eurobot2027_Rules_ES.pdf) (Spanish; also available in [English](https://www.eurobot.org/wp-content/uploads/2026/10/Eurobot2027_Rules_EN.pdf)).

- **The match.** Two teams, yellow and blue, play 100-second matches on a 3 × 2 m table. The robots are fully autonomous: no remote control once the match starts.
- **Build the castle.** Robots carry stone blocks from a quarry to build walls, towers and a gate.
- **Raise the Grail.** The Grail is placed inside the castle, and lifting it higher scores more.
- **Attack.** Small independent units, the knights, and foam cannonballs can be used against the opponent's side.
- **Return of the king.** At the end of the match, the main robot goes back to its own start zone.
- **Free choice.** No action is mandatory and there is no fixed order, so each team chooses what its robots do.
- **Size limits.** The main robot and the knights each have a maximum perimeter and height, at the start and when deployed.

## Our system

For this challenge the team is building a coordinated multi-robot system on ROS 2, made up of four parts:

| Part | Role |
|------|------|
| **Main robot (Garrinator)** | Omnidirectional base with mecanum wheels. It moves on the table, plans its own route and carries the actuator. |
| **Modular actuator** | The mechanism that handles the game elements. |
| **SIMA robots** | Eight small secondary robots, our knights, in the design phase. |
| **Computing Zone** | The station beside the table. It watches the table through an overhead camera, locates the robots, coordinates the SIMA robots and shows the match live. |

## Sections

| Area | Pages |
|------|-------|
| System | [How the robots work together](system-architecture/index.md) |
| [Garrinator](garrinator/index.md) | [Software](garrinator/software/index.md) · [Electronics](garrinator/electronics/index.md) · [Mechanics](garrinator/mechanics/index.md) |
| [SIMA robots](sima/index.md) | [Software](sima/software/index.md) · [Electronics](sima/electronics/index.md) · [Mechanics](sima/mechanics/index.md) |
| [Web programming](web-programming/index.md) | [Garrinator dashboard](web-programming/robot_dashboard.md) · [Computing Zone](web-programming/computing_zone.md) |

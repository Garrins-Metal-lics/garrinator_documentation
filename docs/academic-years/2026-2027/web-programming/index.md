---
title: "Web Programming"
description: "The two web interfaces of Garrins Metàl·lics, connected to ROS 2: the Garrinator dashboard and the Computing Zone screen."
---

:::{admonition} In short
:class: tip
During a match the team has to know whether the robot is ready and what is happening on the table, without opening a terminal. For that, the team develops two web interfaces connected to ROS 2.
:::

The two interfaces are separate because they are used at different moments:

| Interface | Where | What it is for |
|-----------|-------|----------------|
| [Garrinator dashboard](robot_dashboard.md) | The robot's own screen | Preparing and checking the robot before it goes out on the table |
| [Computing Zone](computing_zone.md) | The station beside the table | Following the whole team of robots and the vision system |

## Implementation

Both interfaces are built with **React, Next.js and TypeScript** and talk to ROS 2 through **rosbridge**. The state of each component comes from the ROS 2 **diagnostics**; everything else reaches the interfaces only through the controllers' broadcasters and topics. Because they are web applications, they can be opened from any device on the same network with a browser.

In the Computing Zone, the video is streamed separately with **web_video_server**, at reduced resolution. Sending it through rosbridge meant recompressing 1920 × 1200 images and overloaded the processor.

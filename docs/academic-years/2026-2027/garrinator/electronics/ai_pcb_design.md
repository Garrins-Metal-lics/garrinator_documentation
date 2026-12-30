---
title: "AI-Assisted PCB Design"
description: "How Garrins Metàl·lics designs its circuit boards with an AI agent inside EasyEDA Pro, with extra automatic checks."
---

:::{admonition} In short
:class: tip
The team designs its circuit boards with an AI assistant that works inside the design software. The engineer sets the rules and approves the changes, and extra automatic checks catch errors that the standard checks miss.
:::

## How it works

An AI agent, Claude (by Anthropic), is integrated directly into the circuit design software **EasyEDA Pro**. It does not just give advice in a chat: it works inside the tool. It reads the schematic and the board, places components, routes tracks and checks the result against the program's own rules, while the engineer watches the changes live.

The engineer stays in control. They give the design rules in plain language (for example the use of each layer, the maximum board size, or routing by hand with 45° angles at most), review each version and approve the important steps.

The agent also brings together information that is usually looked up separately: component datasheets, manufacturers' design guides, the project documentation, an impedance calculator and the board manufacturer's parts catalogue. Every design decision is therefore backed by data that can be checked.

## Checks beyond the standard ones

Around this workflow the team added automatic checks that the design software does not include:

- the connections of the schematic are compared with those of the board;
- physical collisions between components are searched for in the 3D model; this check found a collision that the standard rule check had missed;
- the manufacturing files are compared layer by layer;
- the stock of every part is checked in the manufacturer's catalogue.

## Reusable

The limitations found along the way are documented, so the method can be reused in future seasons to design faster and with fewer errors.

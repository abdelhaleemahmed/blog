---
title: "circuit-draw.js: schematics you can draw, route and simulate in the browser"
date: 2026-12-14
categories: ["electronics"]
tags: ["javascript", "svg", "circuits", "simulation", "spice", "open-source"]
---

When I started writing electronics articles for
[Circuitpedia](/blog/posts/circuitpedia/), I needed circuit diagrams, a lot of
them. Drawing each one in a graphics editor meant that changing a resistor value
meant redrawing the picture, and the pictures could never tell you whether the
circuit actually worked. So I wrote a small library instead.

Six months and about 145 commits later, that library is
[**circuit-draw.js**](https://abdelhaleemahmed.github.io/circuit-draw/). It
**draws** schematics from a short description, **routes the wires** itself, and
**simulates** the circuit so it can print the real voltages and currents on the
diagram. It's six plain JavaScript files, with no framework and no build step,
and it's now open source under the MIT licence.

![The circuit-draw.js home page, with a live solved circuit](images/circuit-draw-landing.png)

## Three ways to describe a circuit

How much control you want decides which API you use:

1. **Templates**, the easiest. `autoTemplate('led', 'my-div', { source: { value: '5V' }, resistor: '330Ω' })`
   draws a complete LED circuit. There are 11 templates, from a voltage divider to
   a motor driver.
2. **Auto-layout.** You list the parts and how they connect
   (`'bat.+ → R1 → Q1.C'`) and the library works out where everything goes.
3. **Manual placement.** You place each part yourself, but you still never draw a
   wire by hand: you name the two terminals (`['R1.2', 'Q1.B']`) and the router
   finds the path.

That last rule, *always connect terminals by name, never by pixel coordinates*,
is what makes diagrams survive edits. Move a part and the wires follow.

## The router

Wires are routed with **A\*** search on a grid, the same algorithm games use for
path-finding, tuned for schematics. It prefers straight runs, charges extra for
every bend and every crossing, and keeps a little distance from other parts. When
a later wire gets boxed in, the router **rips up** earlier wires and routes them
again. Where three or more wires meet, it adds the junction dot automatically, so
a crossing and a connection never look the same.

## The simulator

This is the part I'm proudest of. circuit-draw.js includes a **DC simulator**:
it builds the circuit's equations using **modified nodal analysis**, the same
method SPICE uses, and solves them in the browser. Diodes and LEDs use the real
**Shockley** equation instead of a fixed 0.7 V drop, so an LED's forward voltage
settles where the physics puts it.

To be sure the numbers are right, I compared them with **ngspice**, the standard
open-source circuit simulator, and the library can export any circuit as a SPICE
netlist so anyone can check it the same way.

Here is one circuit, two LED branches on a 9 V battery, shown five ways: the
schematic with the solved currents (about 21 mA through the 330 Ω branch and
7 mA through the 1 kΩ one), the electrical checks, the operating point, the SPICE
netlist and the text a screen reader hears:

![Feature showcase: one circuit, solved and checked](images/circuit-draw-showcase.png)

## The editor

For people who'd rather click than type, there's a **visual editor**: drag parts
from a palette, click two terminals to wire them, then press **Run**. *Values*
prints every voltage and current, *Probe* pins the reading at one point, and
*Flow* animates the current, faster where more current flows. When you're done,
it exports SVG or PNG, or gives you the code to paste into your own page.

![The visual editor with an LED circuit](images/circuit-draw-editor.png)

## Accessible by default

A diagram is a picture, and a picture is invisible to someone using a screen
reader. So every diagram circuit-draw.js produces carries a text description:
the parts, their values and how they're connected. You get it without doing
anything.

## Tutorials built on it

The library now powers an **11-lesson electronics course** with Arduino: diodes,
transistors, biasing, LEDs, the transistor as a switch, a common-emitter
amplifier, problems and troubleshooting, ending with an audio preamp project.
The circuits in the lessons are live: they're simulated, not pictures.

![Lesson 5: the transistor as a switch](images/circuit-draw-tutorial.png)

## Tested like real software

A drawing library is easy to break without noticing: one change to the router
and a wire somewhere starts cutting through a resistor. circuit-draw.js has
**261 automated tests** (103 for the router, 68 for the layout, 81 for the
simulator and 9 for accessibility), plus **golden images**: seven reference
circuits whose SVG output is compared, line by line, after every change.

Publishing it found one more bug, and that's the point of publishing. The
connection checker warned that any terminal joined to `VCC` or `GND` through a
*net label* "had no wire connected", although it was connected. It's fixed, and
the fix also repaired an amplifier diagram in one of my Circuitpedia articles
that had never rendered.

## Try it

- **Home and live demo:** https://abdelhaleemahmed.github.io/circuit-draw/
- **Editor:** https://abdelhaleemahmed.github.io/circuit-draw/editor.html
- **Tutorials:** https://abdelhaleemahmed.github.io/circuit-draw/tutorials/01-arduino-led-transistor/index.html
- **Documentation:** https://abdelhaleemahmed.github.io/circuit-draw/apidocs/_build/html/index.html
- **Source (MIT):** https://github.com/abdelhaleemahmed/circuit-draw

The documentation has an Arabic, right-to-left edition set up, and translating
it is next on my list. If you use circuit-draw.js in a page of your own, I'd like
to see it.

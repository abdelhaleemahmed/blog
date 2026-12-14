---
title: "Circuitpedia: from one resistor calculator to an electronics toolbox"
date: 2026-12-14
categories: ["electronics"]
tags: ["resistors", "calculator", "javascript", "education", "arabic"]
---

It started with one small annoyance. I needed a resistor value, the nearest one I
could actually buy, and its colour bands, and every online calculator I tried
either rounded "nearest" values with a formula instead of the real standard tables,
or buried the answer under adverts. So in March I wrote my own.

Nine months and nearly 70 commits later, that resistor calculator has become
[**Circuitpedia**](https://abdelhaleemahmed.github.io/circuitpedia/): **23
tools**, a tool that **reads resistor bands through a camera**, and a
**learning centre of 23 articles in English and Arabic**. It runs entirely in your
browser, with no account, no server and no adverts.

![Circuitpedia home: calculators grouped by component](images/circuitpedia-home.png)

## The resistor calculator: real tables, not approximations

Resistors come in "preferred values" defined by the **IEC 60063** standard: the E
series. E12 has twelve values per decade (10, 12, 15, 18, 22 …), E24 has
twenty-four, and so on up to E192 for precision parts. Many calculators generate
these values with a formula. The formula is close, but it's wrong for several
values, because the standard rounds some of them by hand. In E24, for example,
the standard has 2.7, 3.0, 3.3, 3.6, 3.9, 4.3, 4.7 and 8.2, where the formula gives
2.6, 2.9, 3.2, 3.5, 3.8, 4.2, 4.6 and 8.3.

So Circuitpedia uses the **literal tables from the standard**, E3 to E192. Type a
value, pick a series, and it tells you:

- whether your value is in the series exactly,
- the **nearest lower** and **nearest higher** preferred values, with the error in
  percent,
- the **colour code** for 4, 5 or 6 bands, following **IEC 60062**.

It also works backwards: click a band to change its colour and the value updates.
That's handy when you're holding a resistor and want to know what it is.

![The resistor colour-code calculator with 4.7 kΩ](images/circuitpedia-resistor.png)

## 23 tools for the bench

Once the resistor calculator existed, the next tools followed from whatever I
needed at the bench that week:

- **Resistors:** colour code, series/parallel, LED current-limiting resistor, SMD
  codes (3-digit, 4-digit and EIA-96), and the camera band reader.
- **Capacitors and inductors:** RC and RL time constants, series/parallel, and
  reactance.
- **Transistors:** a **BJT bias design** calculator. Give it the supply voltage,
  the collector current you want and the transistor's gain, and it designs the
  whole voltage-divider bias network: R1, R2, RC and RE (with the nearest standard
  values), the Q-point, and the small-signal gain.
- **General:** Ohm's law (with an interactive formula wheel), voltage divider,
  power dissipation, battery life, wire gauge and PCB trace width, LC resonance,
  a dB converter and a unit converter.
- **ICs:** the 555 timer, in astable and monostable modes.
- **Extras:** a stopwatch and a history of your recent calculations.

![BJT bias design: 12 V supply, 2 mA, hFE 200](images/circuitpedia-bias.png)

The SMD converter is a good example of a small tool that saves real time. A tiny
resistor marked `01C` doesn't look like 10 kΩ, but in the EIA-96 system it is:

![SMD code 01C decoded as 10 kΩ, ±1%](images/circuitpedia-smd.png)

## Reading resistor bands with a camera

The most interesting part to build was the **Camera Band Identifier**. Point a
camera at a resistor, tap each band from left to right, and it matches each colour
to the nearest standard band colour and works out the value.

Getting it right taught me more about cameras than about electronics:

- **The magnifier has to use the real sensor pixels.** My first version enlarged
  the already-shrunk on-screen image, so it was blurry no matter what. The loupe
  now crops the full-resolution camera frame and enlarges that.
- **Never measure from an enhanced image.** There's an *Enhance* toggle that
  sharpens the loupe so you can see the band edges, but the colour you tap is
  always read from the raw pixels. An early version also boosted saturation in
  Enhance, and that turned brown bands red, which is exactly the mistake you
  can't afford on a resistor.
- **A webcam simply isn't enough.** A band on a small resistor covers about 15
  blurred pixels on a normal webcam; reliable colour needs 30–50 sharp ones. The
  answer turned out to be hardware: a cheap **USB microscope**. Most of them
  present themselves as an ordinary webcam, so the app has a camera picker to
  choose it, plus a colour slider, a focus meter and a **Flip** button that
  reverses the reading direction without turning the resistor around.

The next step is **automatic band detection**: point the camera and let it read
the value by itself. That needs image segmentation (probably OpenCV.js, an 8 MB
download), so it's a project of its own.

## A learning centre, in English and Arabic

Calculators give answers; they don't explain them. So Circuitpedia has a
**Learning Centre** with **23 articles in 7 categories**, from Ohm's law and
Kirchhoff's laws through op-amps, amplifier design and frequency response, to
power supplies, protection circuits, thermal design, PCB layout and soldering.

![The Learning Centre: 23 articles from fundamentals to design](images/circuitpedia-learn.png)

Every article is also available **in Arabic**, with a switch at the top of each
page. Good electronics material in Arabic is still hard to find, and after years
of teaching I know how much faster students learn in their own language.

![The Ohm's law article in Arabic](images/circuitpedia-article-ar.png)

## How it's built

Circuitpedia is deliberately plain:

- **No framework and no build step.** Each calculator is a small JavaScript
  module, such as `e_series.js` for the IEC tables or `colors.js` for band colours,
  so any of them can be reused in another page with a single import.
- **No server.** Everything is calculated in your browser, and nothing you type
  is sent anywhere.
- **Light and dark themes**, a layout that works on a phone, and deep links: every
  calculator has its own address, for example
  [`#resistor`](https://abdelhaleemahmed.github.io/circuitpedia/#resistor) or
  [`#bias`](https://abdelhaleemahmed.github.io/circuitpedia/#bias), so you can
  bookmark the ones you use.

## Try it

- **Use it:** https://abdelhaleemahmed.github.io/circuitpedia/
- **Learning Centre:** https://abdelhaleemahmed.github.io/circuitpedia/learn.html
- **Code:** https://github.com/abdelhaleemahmed/circuitpedia

If you find a value that looks wrong, or a tool you wish it had, open an issue on
GitHub. Most of Circuitpedia exists because I needed something at the bench, and
I'd like the next tool to come from someone else's bench.

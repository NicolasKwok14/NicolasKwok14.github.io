---
title: "Microfluidic Pinch Flow Device"
excerpt: "A resin printed mold for a PDMS microfluidic chip that uses enhanced pinched flow fractionation to sort 53–63 μm and 125–150 μm particles into separate outlets."
header:
  image: /assets/img/ufluidic-banner.jpg
  teaser: /assets/img/ufluidic-device-top.jpg
gallery:
  - image_path: /assets/img/ufluidic-cad-iso.png
  - image_path: /assets/img/ufluidic-sketch-dims.png
  - image_path: /assets/img/ufluidic-mold.jpg
  - image_path: /assets/img/ufluidic-device-top.jpg
  - image_path: /assets/img/ufluidic-device-top2.jpg
  - image_path: /assets/img/ufluidic-device-hand.jpg
  - image_path: /assets/img/ufluidic-withdraw-pumps.jpg
  - image_path: /assets/img/ufluidic-pump-buffer.jpg
---

## Overview

I was given the task of designing a microfluidic device that could sort particles by size. However, the device came with a few specifications: it had to separate two groups of particles (53–63 μm and 125–150 μm) into their own collection tubes, it had to fit exactly on a 25 mm × 75 mm slide, and the mold had to be resin printed. From there, the mold gets cast in PDMS and sealed to a glass slide.

This page walks through how pinch flow fractionation works, how I picked the dimensions of my channels, the steps to make the device, what I observed during testing, and what I would change for the next iteration.

{% include figure image_path="/assets/img/ufluidic-device-top.jpg" alt="Finished PDMS device bonded to the glass slide" %}

## What Is Pinch Flow Fractionation?

To understand exactly the task at hand, we must first understand what pinch flow fractionation (PFF) is.

PFF is a way to sort particles by size using nothing but the shape of the channel. The device has two inlets: one carries the particles, and the other carries a buffer with no particles in it. When the two streams meet in a narrow section called the pinch, the buffer pushes all of the particles up against one wall.

The key observation is that a particle can't get any closer to the wall than its own radius. So, a small particle's center ends up closer to the wall than a large particle's center. Once the channel opens up into the much wider broad section, the streamlines spread out, and that tiny difference in position gets scaled up into a gap big enough to actually collect from ([Yamada et al., 2004](https://doi.org/10.1021/ac049863r)).

y<sub>PFF</sub> = (w<sub>p</sub> − D/2) × (w<sub>b</sub> / w<sub>p</sub>)

Here, w<sub>p</sub> is the pinch width, w<sub>b</sub> is the broad width, and D is the particle diameter.

### Enhanced Pinch Flow

The problem with regular PFF is that the equation above is the ideal case. In reality, the particles don't land exactly where the math says they will, so the gap between the two groups needs to be bigger to leave some room for error.

Enhanced pinch flow fractionation (EPFF) fixes this by adding a snake-like divider into the broad section, which splits the flow into two paths. The sink path pulls away most of the buffer, which has no particles in it anyway. The enhancing path catches only the thin layer of fluid that actually has the particles, and since only that thin layer gets spread out, the particles end up much further apart ([Vig & Kristensen, 2008](https://doi.org/10.1063/1.3028652)).

y<sub>EPFF</sub> = (R<sub>e</sub> / R<sub>s</sub> + 1) × (d<sub>e</sub> / w<sub>p</sub>) × r<sub>p</sub>

How far the particles spread depends on the ratio between the hydraulic resistance of the enhancing path (R<sub>e</sub>) and the sink path (R<sub>s</sub>). The resistance of each rectangular channel was found with:

R = 12ηL / [w h<sup>3</sup> (1 − 0.63 h/w)]

### Where Is This Actually Used?

In fact, sorting small particles comes up a lot in medical testing. One example is pulling white blood cells out of a blood sample. White blood cells are bigger than red blood cells, but they only make up a tiny fraction of the sample, so they need to be separated out before they can be tested. Researchers have used a modified pinched flow device to do exactly this, enriching white blood cells straight from blood ([Cupelli et al., 2013](https://doi.org/10.1007/s10404-012-1073-9)).

One would think a regular filter could do the same job. However, a filter physically blocks the larger particles, so it slowly clogs up and has to be cleaned or replaced. PFF never traps anything, so it can run continuously, and it's gentler on the cells since they aren't being squeezed through a membrane.

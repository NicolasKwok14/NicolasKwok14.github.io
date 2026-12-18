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

I was given the task of designing a microfluidic device that can sort particles by size. The device had to separate two groups of particles, **53–63 μm** and **125–150 μm**, into their own collection tubes. To do this, I designed a mold in Fusion, resin printed it on the **Form 4**, cast the device out of **PDMS**, and then sealed it to a glass slide.

This page walks through how pinch flow fractionation works, how I picked the dimensions of my channels, the steps to make the device, how testing went, and what I would change for the next iteration.

{% include figure image_path="/assets/img/ufluidic-device-top.jpg" alt="Finished PDMS device bonded to the glass slide" %}

## Introduction

### What is Pinch Flow Fractionation?

Pinch flow fractionation (PFF) is a way to sort particles by size using nothing but the shape of the channel. The device has two inlets: one carries the particles, and the other carries a particle-free **buffer**. When the two meet in a narrow section called the **pinch**, the buffer pushes all of the particles flat against one wall.

The key observation is that a particle can't get any closer to the wall than its own radius. So, a small particle's center sits closer to the wall than a large particle's center. Once the channel opens up into the much wider **broad section**, the streamlines spread out, and that tiny difference in position gets scaled up into a gap you can actually collect from ([Yamada et al., 2004](https://doi.org/10.1021/ac049863r)).

**y<sub>PFF</sub> = (w<sub>p</sub> − D/2) × (w<sub>b</sub> / w<sub>p</sub>)**

Here, **w<sub>p</sub>** is the pinch width, **w<sub>b</sub>** is the broad width, and **D** is the particle diameter.

### How Enhanced Pinch Flow Separates Them Further

The problem with regular PFF is that the equation above is an ideal case. In reality, the particles don't land exactly where the math says, so the gap between the two groups needs to be bigger to leave room for error.

Enhanced pinch flow fractionation (EPFF) solves this by adding a snake-like divider into the broad section, which splits the flow into two paths. The **sink path** pulls away most of the particle-free buffer, while the **enhancing path** catches only the thin sheet of fluid that actually has particles in it. Since only that thin sheet gets spread out, the particles end up much further apart ([Vig & Kristensen, 2008](https://doi.org/10.1063/1.3028652)).

**y<sub>EPFF</sub> = (R<sub>e</sub> / R<sub>s</sub> + 1) × (d<sub>e</sub> / w<sub>p</sub>) × r<sub>p</sub>**

How much the particles spread depends on the ratio between the hydraulic resistance of the enhancing path (**R<sub>e</sub>**) and the sink path (**R<sub>s</sub>**). The resistance of each rectangular channel was found with:

**R = 12ηL / [w h<sup>3</sup> (1 − 0.63 h/w)]**

### Application

One application where sorting small particles really matters is separating **white blood cells** from the rest of a blood sample. White blood cells are larger than red blood cells and make up only a tiny fraction of the sample, so they need to be pulled out before they can be tested. Researchers have used a modified pinched flow device to enrich white blood cells directly from blood ([Cupelli et al., 2013](https://doi.org/10.1007/s10404-012-1073-9)).

Compared to a traditional filter, PFF has a few advantages. A filter physically blocks the larger particles, so it slowly clogs and has to be cleaned or replaced. PFF never traps anything, so it can run continuously, and it's gentler on cells since they aren't being squeezed through a membrane.

## Design

{% include figure image_path="/assets/img/ufluidic-cad-iso.png" alt="CAD model of the mold" %}

{% include figure image_path="/assets/img/ufluidic-sketch-dims.png" alt="Top view of the mold sketch with critical dimensions (mm)" %}

The whole model was set up with **user parameters**, so the outlet positions are calculated straight from the equations above. If I change the pinch width or a channel length, the outlets move with it instead of me having to redraw anything. Keep in mind that anything modeled as a solid on the mold becomes a channel in the PDMS.

### Channel Dimensions

The pinch was kept at a **2:1** width to height ratio, and the broad section well past **10:1**, to keep the flow laminar.

| Parameter | Value |
| --- | --- |
| Channel height (h) | 0.30 mm |
| Pinch width (w<sub>p</sub>) | 0.60 mm |
| Pinch length | 3.0 mm |
| Broad width (w<sub>b</sub>) | 18.2 mm |
| Enhancing path, narrow segment | 2.5 mm wide × 16 mm long |
| Enhancing path, wide segment (d<sub>e</sub>) | 9.5 mm wide × 12 mm long |
| Sink path | 8.7 mm wide × 28 mm long |
| Inlet / outlet posts | 1.0 mm diameter |
| Bonding zone (no features) | 3 mm from the edge |

### Placing the Snake

The snake divider doesn't start right at the pinch. The streamlines need some distance to spread out after leaving the pinch, so I placed the entrance of the enhancing path further down the broad section.

For the enhancing path, I made the entrance (the narrow segment) **2.5 mm** wide. A narrower entrance means a higher resistance, which means more separation. However, if it's too narrow, it won't catch the largest **150 μm** particles. The sink path, on the other hand, is short and wide so it has a low resistance and pulls away most of the buffer.

| Segment | Resistance (Pa·s/mm³) |
| --- | --- |
| Enhancing, narrow | 3.08 |
| Enhancing, wide | 0.57 |
| **Enhancing total (R<sub>e</sub>)** | **3.65** |
| **Sink (R<sub>s</sub>)** | **1.46** |

Plugging these into the EPFF equation gives a multiplier of about **55**. In other words, every 1 μm of particle radius moves the particle about 55 μm further from the top wall.

### Placing the Outlets

With the multiplier known, I calculated where the smallest and largest particle of each group should end up.

| Particle | Diameter | Distance from top wall |
| --- | --- | --- |
| Small | 53–63 μm | 1.47–1.74 mm |
| Large | 125–150 μm | 3.46–4.15 mm |

There's about a **1.7 mm** empty gap between the two groups. I put the split between the small and large outlets at **2.71 mm**, which is halfway between the average small and average large particle. Placing it in the middle of the gap gives the most room for error on both sides, and everything past the large particles goes to the buffer outlet.

## Instructions

1. **Model the mold in Fusion.** Start from the provided 25 × 75 mm base, keep channels 3 mm from the edge, and use 1.0 mm posts for the inlets and outlets.
2. **Print on the Form 4.** Orient the bottom of the mold so it's parallel to the resin vat, which keeps the bonding surface flat.
3. **Post process.** Wash for 5 minutes on the build plate and 5 minutes off of it, let it dry upside down for 30 minutes, then do a 60 second surface cure. Don't touch the inside of the mold.
4. **Cast the PDMS.** Mix Sylgard 184 at a 10:1 ratio, pour it into the mold, and let it cure.
5. **Bond to glass.** Demold the device, plasma treat the PDMS and the slide, and press them together.
6. **Test.** Hook the inlets and outlets up to the syringe pumps and run the particles through.

{% include figure image_path="/assets/img/ufluidic-mold.jpg" alt="Resin printed mold" %}

{% include figure image_path="/assets/img/ufluidic-plasma.jpg" alt="Plasma treating the device" %}

{% include figure image_path="/assets/img/ufluidic-device-hand.jpg" alt="Cast PDMS device" %}

## Testing

Instead of relying on channel resistance to split the outlet flow, every inlet and outlet is controlled by its own syringe pump. Two pumps push fluid in and three pumps pull it out, so **1.0 mL/min** goes in and **1.0 mL/min** comes out.

The two inlets were set to **0.1 mL/min** for the particle stream and **0.9 mL/min** for the buffer.

| Inlet | Rate |
| --- | --- |
| Particle inlet (infuse) | 0.1 mL/min |
| Buffer inlet (infuse) | 0.9 mL/min |

For the outlets, I calculated how much flow each one needs to pull so it matches the streamlines it's collecting. The calculated rates came out to **0.149**, **0.351**, and **0.478 mL/min**, which only add up to about **0.98 mL/min**. Since the outlets have to pull exactly what the inlets push in, I scaled them up so they add up to 1.0, then rounded them to the rates I actually set on the pumps.

| Outlet | Calculated | Scaled to 1.0 | Set on Pump |
| --- | --- | --- | --- |
| Outlet 1 (M3) | 0.149 mL/min | 0.15 mL/min | 0.10 mL/min |
| Outlet 2 (M2) | 0.351 mL/min | 0.36 mL/min | 0.40 mL/min |
| Outlet 3 (M1) | 0.478 mL/min | 0.49 mL/min | 0.50 mL/min |
| **Total** | **0.978 mL/min** | **1.00 mL/min** | **1.00 mL/min** |

{% include figure image_path="/assets/img/ufluidic-withdraw-pumps.jpg" alt="Withdrawal pump controller" %}

{% include figure image_path="/assets/img/ufluidic-pump-buffer.jpg" alt="Infusion syringe pump" %}

{% include video id="z1kPhhzWXdw" provider="youtube" %}

In the video, a **red particle** can be seen traveling along the top of the channel and into its outlet tube. It's hard to see at full size, so the clip has it circled.

That being said, the video also shows a lot of **bubbles** stuck along the walls of the channel. Bubbles were the biggest problem during testing, since a trapped bubble restricts flow in that line and pushes extra flow into the other outlets.

## Discussion

### Why Resin Printing?

The main reason is resolution. The Form 4 has a **50 μm** pixel size and **25 μm** layer height, which is small enough to print a 0.6 mm pinch and 0.3 mm tall channels accurately. An FDM printer can't get close to that, and the layer lines would leave the surface too rough for the PDMS to seal against glass.

The usual way to make these molds is photolithography, but that needs a cleanroom, masks, and a lot more time. With resin printing, I can change a parameter in Fusion and have a new mold the same day, which makes it much easier to iterate.

### Scaling Up / Wider Particle Range

Since the model is fully parametric, it can be adjusted for a different set of particles by changing the particle sizes and letting the outlets move on their own. To sort more than two sizes, more outlets could be added along the enhancing path. The separation could also be pushed further by making the enhancing path even more resistive compared to the sink path.

To handle more volume, several of these channels could be placed side by side and run in parallel instead of making one big channel.

### Lower Size Limit

The smallest particle this can sort is mostly set by the printer. The pinch can't be printed much narrower than a few pixels, and the narrower the pinch, the more a tiny particle stands out. On top of that, the surface roughness of a resin print is around **50 μm**, so anything smaller than that bump size will just follow the roughness of the wall instead of a clean streamline.

For really small particles, Brownian motion also starts to matter. The particles get knocked around randomly, so they don't stay on one streamline long enough to be sorted.

## Picture Gallery

{% include gallery caption="Microfluidic Pinch Flow Device Gallery" %}

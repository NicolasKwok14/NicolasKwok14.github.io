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

## Design

{% include figure image_path="/assets/img/ufluidic-cad-iso.png" alt="CAD model of the mold" %}

I set the whole model up with user parameters, so the outlet positions are calculated straight from the equations above. That way, if I change the pinch width or a channel length, the outlets move with it instead of me having to redraw anything. One thing to keep in mind is that anything modeled as a solid on the mold ends up as a channel in the PDMS.

{% include figure image_path="/assets/img/ufluidic-sketch-dims.png" alt="Top view of the mold sketch with critical dimensions (mm)" %}

### Channel Dimensions

To keep the flow laminar, I kept the pinch at a 2:1 width to height ratio and made the broad section way past 10:1.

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

For the enhancing path, I made the entrance (the narrow segment) 2.5 mm wide. A narrower entrance means more resistance, which means more separation. However, if it's too narrow, it won't be able to catch the biggest 150 μm particles. The sink path, on the other hand, is short and wide, so it has a low resistance and pulls away most of the buffer.

| Segment | Resistance (Pa·s/mm³) |
| --- | --- |
| Enhancing, narrow | 3.08 |
| Enhancing, wide | 0.57 |
| Enhancing total (R<sub>e</sub>) | 3.65 |
| Sink (R<sub>s</sub>) | 1.46 |

Plugging these into the EPFF equation gives a multiplier of about 55. In other words, every 1 μm of particle radius pushes the particle about 55 μm further away from the top wall.

### Placing the Outlets

With the multiplier figured out, I calculated where the smallest and largest particle of each group should end up.

| Particle | Diameter | Distance from top wall |
| --- | --- | --- |
| Small | 53–63 μm | 1.47–1.74 mm |
| Large | 125–150 μm | 3.46–4.15 mm |

That leaves about a 1.7 mm empty gap between the two groups. I put the split between the small and large outlets at 2.71 mm, which is halfway between the average small particle and the average large particle. Putting it right in the middle of the gap gives the most room for error on both sides. Everything past the large particles goes to the buffer outlet.

## Instructions

1. Model the mold in Fusion. Start from the provided 25 × 75 mm base, keep the channels 3 mm away from the edge, and use 1.0 mm posts for the inlets and outlets.
2. Print on the Form 4. The bottom of the mold needs to be parallel to the resin vat so the bonding surface comes out flat.
3. Post process. Wash it for 5 minutes on the build plate and 5 minutes off of it, let it dry upside down for 30 minutes, then do a 60 second surface cure. Don't touch the inside of the mold.
4. Parylene coat. Have the mold coated in parylene so the PDMS cures properly against it.
5. Cast the PDMS. Mix Sylgard 184 at a 10:1 ratio, pour it into the mold, and let it cure.
6. Bond it to glass. Take the PDMS out of the mold, plasma treat the PDMS and the slide, and press them together.
7. Test. Hook the inlets and outlets up to the syringe pumps and run the particles through.

{% include figure image_path="/assets/img/ufluidic-mold.jpg" alt="Resin printed mold" %}

{% include figure image_path="/assets/img/ufluidic-plasma.jpg" alt="Plasma treating the device" %}

{% include figure image_path="/assets/img/ufluidic-device-hand.jpg" alt="Cast PDMS device" %}

## Testing

Instead of relying on channel resistance to split the outlet flow, every inlet and outlet is controlled by its own syringe pump. Two pumps push fluid in and three pumps pull it out, so 1.0 mL/min goes in and 1.0 mL/min comes out.

The two inlets were set to 0.1 mL/min for the particle stream and 0.9 mL/min for the buffer.

| Inlet | Rate |
| --- | --- |
| Particle inlet (infuse) | 0.1 mL/min |
| Buffer inlet (infuse) | 0.9 mL/min |

For the outlets, I calculated how much flow each one needs to pull so it matches the streamlines it's collecting. The calculated rates came out to 0.149, 0.351, and 0.478 mL/min, which only add up to about 0.98 mL/min. Since the outlets have to pull out exactly what the inlets push in, I scaled them up so they add up to 1.0, then rounded them to the rates I actually set on the pumps.

| Outlet | Calculated | Scaled to 1.0 | Set on Pump |
| --- | --- | --- | --- |
| Outlet 1 (M3) | 0.149 mL/min | 0.15 mL/min | 0.10 mL/min |
| Outlet 2 (M2) | 0.351 mL/min | 0.36 mL/min | 0.40 mL/min |
| Outlet 3 (M1) | 0.478 mL/min | 0.49 mL/min | 0.50 mL/min |
| Total | 0.978 mL/min | 1.00 mL/min | 1.00 mL/min |

{% include figure image_path="/assets/img/ufluidic-withdraw-pumps.jpg" alt="Withdrawal pump controller" %}

{% include figure image_path="/assets/img/ufluidic-pump-buffer.jpg" alt="Infusion syringe pump" %}

{% include video id="z1kPhhzWXdw" provider="youtube" %}

In the video, you can see a red particle travel along the top of the channel and into its outlet tube. It's pretty hard to see at full size, so I circled it in the clip.

That being said, the video also shows a lot of bubbles stuck along the walls of the channel. Bubbles were the biggest problem during testing, since a trapped bubble restricts the flow in that line and pushes extra flow into the other outlets.

## Discussion

### Why Resin Printing?

The main reason is resolution. The Form 4 has a 50 μm pixel size and a 25 μm layer height, which is small enough to print a 0.6 mm pinch and 0.3 mm tall channels accurately. An FDM printer can't get anywhere close to that, and the layer lines would leave the surface too rough for the PDMS to seal against the glass.

The traditional way to make these molds is photolithography, but that needs a cleanroom, masks, and a lot more time. With resin printing, I can change a parameter in Fusion and have a new mold the same day, which makes it a lot easier to iterate.

### Why Parylene?

Before casting, the mold gets coated in parylene. Resin prints still have a small amount of uncured resin on the surface, even after washing and curing, and it stops the PDMS from curing where it touches the mold. This leaves the channels sticky and makes the device hard to peel out. The parylene coats the whole mold in a thin layer that seals the resin off from the PDMS, so the PDMS cures fully and releases cleanly.

### Scaling Up / Wider Particle Range

Since the model is fully parametric, it can be adjusted for a different set of particles just by changing the particle sizes and letting the outlets move on their own. To sort more than two sizes, more outlets could be added along the enhancing path. The separation could also be pushed further by making the enhancing path even more resistive compared to the sink path.

To handle more volume, several of these channels could be placed side by side and run at the same time instead of making one big channel.

### Lower Size Limit

The smallest particle this can sort mostly comes down to the printer. The pinch can't be printed much narrower than a few pixels, and the narrower the pinch, the more a tiny particle stands out. On top of that, the surface roughness of a resin print is around 50 μm, so anything smaller than that will just follow the bumps in the wall instead of a clean streamline.

For really small particles, Brownian motion also starts to matter. The particles get knocked around randomly, so they don't stay on one streamline long enough to get sorted.

## Limitations

If I had more time, these are the changes I would make:

- Bubbles. Adding rounded corners and a short degassing step before testing would help keep bubbles from getting stuck along the channel walls.
- Pump rates. The rates I set on the pumps were rounded, so the outlet flows didn't exactly match the calculated values. Setting them to two decimal places would line the outlets up closer to the streamlines.
- Snake placement. I would test a couple of different distances between the pinch and the snake entrance to see how much it actually affects the separation.

## CAD Model

<iframe
  src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf02c5a34f2aedd8b2?mode=embed"
  width="800"
  height="600"
  allowfullscreen="true"
  webkitallowfullscreen="true"
  mozallowfullscreen="true"
  frameborder="0">

</iframe>

## Picture Gallery

{% include gallery caption="Microfluidic Pinch Flow Device Gallery" %}

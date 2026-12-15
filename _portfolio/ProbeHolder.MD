---
title: "Ultrasound Probe Holder"
excerpt: "A two-part PLA and TPU probe holder modeled top-down from a 3D scan of an ER nurse's arm, press-fitting both a slim and a large ultrasound probe."
header:
  image: /assets/img/probeholder-banner.jpg
  teaser: /assets/img/probeholder2.jpeg
gallery:
  - image_path: /assets/img/probeholder1.jpeg
  - image_path: /assets/img/probeholder2.jpeg
  - image_path: /assets/img/probeholder3.jpeg
  - image_path: /assets/img/probeholder-cad-iso.jpg
  - image_path: /assets/img/probeholder-cad-top.jpg
  - image_path: /assets/img/probeholder-cad-bottom.jpg
---

## Overview

I was given the task of designing and 3D printing an ultrasound probe holder for Ellie, an ER nurse. However, the holder came with a few specifications: it must fit both of her probe sizes, sit close to her palm, hold up to germicidal wipes, and be safe for skin contact. On top of that, the whole thing had to be modeled using a top-down approach, where the geometry is driven directly by a 3D scan of Ellie's arm and the probe models themselves.

This page walks through Ellie's need, how the top-down model came together, the design choices behind the two parts, what I observed during testing, and what I would change for the next iteration.

## Ellie's Need

To understand exactly the problem at hand, we must first understand how Ellie currently does it.

Right now, Ellie holds the probe against her hand using tape. While tape does technically work, it comes with two main problems. The first is that the probe shifts over time, especially when she applies pressure to the patient. The second is that tape looks makeshift.

So, the goal was a holder that keeps the probe from moving under pressure, fits both the slim and large probe, and actually looks like a professional piece of equipment.

## Top-Down Modeling

Rather than designing each part on its own and hoping it fits, a top-down model starts from the things the part has to fit around. I started by importing and grounding the 3D scan of Ellie's arm, then brought in the slim and large probe models. Every part of the holder was built in context relative to these references.

The design is made up of two custom components, which I like to think of as two C's connected back to back:

### The Arm Support (PLA)

The first C wraps around Ellie's arm. Its curved profile was offset directly from the arm scan, so the inner surface follows the actual shape of her arm instead of a generic circle. I set this up with user parameters so the fit could be adjusted without redrawing anything:

- 2 mm padding thickness
- 0.5 mm clearance
- 4 mm wall thickness
- 60 mm support length

A flat 30 mm × 60 mm pad sits on top of the C, which gives the second part a flat surface to bolt onto. I also cut two 23 mm × 4 mm slots near the open ends of the C so a 22 mm silicone band can thread through and strap the support onto her arm.

### The Probe Holder (TPU)

The second C holds the probe, and its geometry was driven by the probe models. Before modeling anything, I measured the cross-section of both probe handles. The large probe measured roughly 44 mm × 22 mm at its widest, while the slim probe measured roughly 36 mm × 24 mm.

The key observation was that both handles get wider moving from the cable end toward the head. Instead of designing two separate holders, I took advantage of this and treated the holder almost like a sock or a cup. The cavity tapers from 40 mm wide at the palm side down to 28 mm at the wrist side, so the further the probe is pushed in, the tighter it gets. When Ellie presses the probe against a patient, the force pushes it deeper into the taper, which actually makes the grip stronger rather than weaker.

The gap along the top of the holder also plays a big role. Because the TPU is flexible and the top is left open, the two sides of the holder can be pulled apart to fit the probe in, and once they are let go, the TPU springs back and clamps down on the probe. The holder is also open at the back, so the probe's wire can come straight out from behind instead of being pinched or bent inside the holder.

Other key features of the holder:

- 22 mm cavity height
- 3 mm TPU walls with a 6 mm floor
- A 16 mm gap along the top for clamping and for the probe cable
- Two M3 clearance holes in the floor, spaced 24 mm apart

### Joining the Two Parts

The two C's are held together with two M3 × 16 mm bolts. The bolts go in from the bottom, through the PLA pad, and come out through the floor of the TPU holder, where an M3 nut sits on top. Since the holder was modeled in position on top of the pad, I used an as-built rigid joint to lock the two components together in the assembly.

### Assembly Instructions

1. Push two M3 × 16 mm bolts up from the bottom of the PLA arm support, through the holes in the flat pad.
2. Set the TPU probe holder on top of the pad so the bolts come up through the two holes in its floor.
3. Thread an M3 nut onto each bolt inside the holder and tighten until the holder no longer shifts on the pad.
4. Thread the 22 mm silicone band through the two slots on the arm support.
5. Slide the arm support onto the arm and tighten the band.
6. Pull the two sides of the TPU holder apart, push the probe in from the palm side until it is snug, then let go. The probe's cable comes out the back.

{% include figure image_path="/assets/img/probeholder-cad-iso.jpg" alt="CAD model of the full assembly" %}
{% include figure image_path="/assets/img/probeholder-cad-top.jpg" alt="Top view showing the M3 nuts inside the holder" %}
{% include figure image_path="/assets/img/probeholder-cad-bottom.jpg" alt="Bottom view showing the M3 bolt heads and strap slots" %}

## Why This Design?

I initially thought that fitting two different probe sizes would require some sort of adjustable clamp or multiple inserts. However, that turned out not to be the case.

A lot of the inspiration for this design came from my [needle-nose pliers](/portfolio/Pliers/) project. In the pliers, a rigid PLA body handled the load while a flexible TPU spring did the bending, and I wanted to bring that same idea over here. By pairing a rigid PLA base with a flexible TPU holder, each material does the job it's best at. The PLA keeps the overall shape and gives the bolts something solid to grab onto, while the TPU flexes and bends just enough to grip whichever probe is pushed into it. This rigid plus flexible pairing is also common in 3D-printed orthoses, where PLA inserts are used to stiffen TPU orthoses in areas like the wrist ([Journal of Manufacturing and Materials Processing](https://mdpi.com/2504-4494/8/1/29)).

## Testing

I tested the printed holder on the plaster model of Ellie's hand with both probes.

Note: The final design is meant to be held on with the 22 mm silicone strap threaded through the slots in the arm support. The strap is not shown in the photos below, since for testing I just had her hold the holder in place against the hand model. I also did not get a photo with a probe sitting in the holder, so the photos below only show the holder mounted on the hand model.

{% include figure image_path="/assets/img/probeholder1.jpeg" alt="Probe holder mounted on the plaster hand model" %}

Overall, the holder fit really well on the arm, and the arm support sat comfortably along the curve of the wrist. The probes also fit really well, and this mostly came down to the TPU. Because the TPU is flexible and bendable, the walls were able to open up slightly for the larger probe and still squeeze tight around the slim one, so both stayed in place.

{% include figure image_path="/assets/img/probeholder2.jpeg" alt="Top view of the holder showing the bolt and cable slot" %}

That being said, Ellie's feedback pointed out a couple of things I hadn't considered:

- Placement. Even though the holder fits well on the wrist, she would ideally want it to sit further forward on the end of her fist. Having it on the wrist limits her range of motion, while having it on her hand would let her move more freely.
- Rotation. For future iterations, she would like the probe on top to have two degrees of movement so she can rotate it. However, the rotation should be stiff, so the probe stays where she puts it instead of flopping around.

{% include figure image_path="/assets/img/probeholder3.jpeg" alt="Front view of the holder on the hand model" %}

## Limitations

If I had more time, these are the changes I would make:

- Move the mount forward. Re-reference the model so the arm support wraps around the end of her fist rather than the wrist, giving her a better range of motion.
- Add stiff rotation. Replace the fixed bolted joint with a two-axis joint that has some friction built in, so the probe can be angled but still holds its position.
- Bolt length. The M3 × 16 mm bolts stick up slightly past the nut inside the holder. A shorter bolt, or a thicker floor, would keep the bolt end completely away from the probe.

## Material Choice

Since the holder sits directly on Ellie's skin and has to be wiped down between patients, the material choice mattered just as much as the geometry.

- PLA (arm support). PLA has been studied as a material for 3D-printed protective masks that needed to be disinfected repeatedly, and common disinfectants like ethanol, 70% isopropanol, and a hypochlorite-based disinfectant did not cause major changes to the PLA surface ([PeerJ](https://peerj.com/articles/10259)).
- TPU (probe holder). TPU is widely used for orthoses and prostheses because it is flexible, comfortable against the skin, and easy to clean. Certain TPU grades have also been tested as noncytotoxic and nonirritating for devices with long-term skin contact ([Digital Engineering 24/7](https://www.digitalengineering247.com/article/essentium-and-vorum-advance-biocompatible-3d-printing/Additive-Manufacturing)).

## Specifications

| Spec | Value |
| --- | --- |
| Arm support length | 60 mm |
| Arm support wall thickness | 4 mm |
| Bolt pad size | 30 mm × 60 mm |
| Strap slots | 23 mm × 4 mm (for a 22 mm band) |
| Holder cavity width (palm / wrist end) | 40 mm / 28 mm |
| Holder cavity height | 22 mm |
| Holder wall / floor thickness | 3 mm / 6 mm |
| Top gap width | 16 mm |
| Fasteners | 2 × M3 × 16 mm bolts + 2 × M3 nuts |
| Number of printed parts | 2 (PLA arm support + TPU probe holder) |

## Print Settings

| Setting | Arm Support | Probe Holder |
| --- | --- | --- |
| Material | PLA | 95A TPU |
| Layer height | 0.3 mm | 0.2 mm |
| Infill | 15% Gyroid pattern | 25% Gyroid pattern |
| Print speed | 80 mm/s | 45 mm/s |
| Nozzle temperature | 215 °C | 230 °C |
| Bed temperature | 65 °C | 60 °C |
| Supports | On | On |

## CAD Model

<iframe
  src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf23772909ea726655?mode=embed"
  width="800"
  height="600"
  allowfullscreen="true"
  webkitallowfullscreen="true"
  mozallowfullscreen="true"
  frameborder="0">

</iframe>

## Picture Gallery

{% include gallery caption="Ultrasound Probe Holder Gallery" %}

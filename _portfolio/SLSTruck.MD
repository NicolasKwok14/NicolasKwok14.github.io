---
title: "Generative Design SLS Skateboard Truck"
excerpt: "An electric longboard truck hanger and motor mount combined into one part using generative design in Fusion, then printed in nylon on a powder bed printer."
header:
  teaser: /assets/img/slstruck-teaser.jpg
gallery:
  - image_path: /assets/img/slstruck-setup.png
  - image_path: /assets/img/slstruck-loads.png
  - image_path: /assets/img/slstruck-alsi10mg.png
  - image_path: /assets/img/slstruck-174ph.png
  - image_path: /assets/img/slstruck-final.png
  - image_path: /assets/img/slstruck-print.jpg
  - image_path: /assets/img/slstruck-print-hand.jpg
---

## Overview

I was given the task of redesigning the rear truck of an electric longboard using generative design. The stock setup has a truck hanger and a separate motor mount that gets clamped onto it. The goal was to combine these two into a single part that is as light as possible while still holding up to the forces of riding.

However, the task came with a few specifications. The part had to be generated for two metals (AlSi10Mg and 17-4 PH stainless steel), meet a safety factor of 2, and use the unrestricted manufacturing method. One of the two outcomes was then printed in nylon on a powder bed (SLS) printer to check the shape and fit.

## What Is Generative Design?

To understand the project, we must first understand what generative design actually does.

In a normal CAD workflow, I decide the shape and then check if it is strong enough. Generative design flips that around. Instead of drawing the part, I tell Fusion three things:

- What has to stay (preserve geometry)
- Where material is not allowed to go (obstacle geometry)
- How the part is held and what forces act on it

Fusion then works out the lightest shape that connects everything and still survives the loads.

## Why Powder Bed Fusion?

The shapes that come out of generative design are organic and almost bone-like. They are very hard to machine, which is why generative design is usually paired with powder bed fusion (PBF). In PBF, a laser fuses powder layer by layer, and the loose powder around the part acts as its own support. This means the printer does not care how complex the shape is.

This pairing shows up a lot in automotive and aerospace because it allows for part consolidation, which is when several parts are combined into one. A good example is the seat bracket General Motors designed with Autodesk. The original bracket was eight separate pieces welded together. The generative version is a single 3D-printed stainless steel part that is 40% lighter and 20% stronger ([Autodesk](https://www.autodesk.com/customer-stories/general-motors-generative-design)). GE took the same idea even further on its Catalyst turboprop engine, where 855 conventionally made parts were reduced to 12 printed ones ([GE](https://www.ge.com/news/reports/mad-props-3d-printed-airplane-engine-will-run-year/)).

My truck follows the same idea on a much smaller scale. The hanger and the motor mount go from two parts to one.

## Setting Up the Study

I started from the full longboard truck assembly so that every piece of geometry was built in position relative to the real parts.

### Preserve Geometry

These are the features that other parts touch, so they had to stay exactly the same.

- The two axle ends, where the wheels and bearings sit
- The pivot, which sits in the pivot cup on the baseplate
- The bushing seat with the kingpin hole
- The motor mount plate with its four M4 slots and the shaft slot

### Obstacle Geometry

These are the spaces that have to stay empty. Without them, Fusion would happily grow material straight through the belt or a wheel.

- Both wheels
- The belt and the drive pulley
- The motor and motor shaft
- The kingpin and the pivot cup
- Access for the motor bolts and an Allen key
- The deck

{% include figure image_path="/assets/img/slstruck-setup.png" alt="Preserve geometry in green and obstacle geometry in red" %}

### Constraints

The truck is fixed at the pivot and at the bushing seat, since these are the two places where the hanger is actually held by the baseplate. The axle ends and the motor plate were left free because that is where the loads come in.

## Load Cases

The load cases are the most important part of the setup. Fusion only designs for the forces it is given, so if a force is missing, the part will have no material to resist it. For example, if I only applied the rider's weight, the truck would be strong vertically but could fold the first time I leaned into a turn.

To choose my forces, I thought about what a rear truck actually goes through when riding: standing on it, landing on it, turning, and the motor pulling on it. I assumed a 100 kg rider with about 60% of the weight on the rear truck.

| Force | Magnitude | Where | Rationale |
| --- | --- | --- | --- |
| Rider weight | 300 N per side | Both axle ends, vertical | 100 kg rider with about 60% of the weight on the rear truck, split between two wheels |
| Landing impact | 450 N per side | Both axle ends, vertical | Extra force from dropping off a curb, about 2.5 times the standing weight in total |
| Carving side load | 200 N per side | Both axle ends, along the axle | Sideways grip of the wheels when leaning into a turn |
| Belt tension on axle | 560 N | Axle end on the motor side | 8 N·m of motor torque divided by the 14.3 mm pulley radius |
| Belt tension on motor mount | 560 N | Motor mount plate | Same belt pulling the motor toward the axle, equal and opposite |
| Wheel traction force | 355 N | Axle end on the motor side | 8 N·m through the 2:1 pulley ratio, divided by the 45 mm wheel radius |
| Motor torque | 8 N·m | Motor mount plate | Peak torque of the Flipsky 6374 motor trying to twist the mount |

The landing impact, belt tension, and wheel traction force are the loads I added on my own.

{% include figure image_path="/assets/img/slstruck-loads.png" alt="Preserve geometry with the loads applied" %}

## Study Settings

| Setting | Value |
| --- | --- |
| Objective | Minimize mass |
| Safety factor | 2 |
| Manufacturing method | Unrestricted |
| Materials | AlSi10Mg and 17-4 PH stainless steel |
| Preserve bodies | 5 |
| Obstacle bodies | 20 |

## Outcomes

Both materials converged after 27 iterations.

| | AlSi10Mg | 17-4 PH |
| --- | --- | --- |
| Mass | 0.153 kg | 0.425 kg |
| Volume | 57,485 mm³ | 54,450 mm³ |
| Max von Mises stress | 120 MPa | 122 MPa |
| Minimum safety factor | 2.0 | 4.9 |

{% include figure image_path="/assets/img/slstruck-alsi10mg.png" alt="AlSi10Mg outcome" %}
{% include figure image_path="/assets/img/slstruck-174ph.png" alt="17-4 PH outcome" %}

What surprised me was how similar the two shapes are. I expected the steel version to be much thinner since steel is a lot stronger. However, the steel outcome only uses about 5% less volume, and because steel is almost three times as dense, it ends up weighing nearly three times as much.

The safety factor explains why. The aluminum outcome sits right at the limit of 2.0, so every strut is doing its job. The steel outcome is at 4.9, which means it is far stronger than it needs to be. My guess is that Fusion hit a minimum strut thickness and could not go any thinner, so the extra strength of steel goes to waste. For these loads, AlSi10Mg is clearly the better choice, and it is the one I printed.

## Final Part

After turning the AlSi10Mg outcome into a regular design, I made a few small changes:

- Cut my name into the outside face of the motor mount plate
- Trimmed about 0.3 mm off each axle shoulder, since the generated shape was slightly too thick for the washer and inner bearing to slide on
- Checked the part against the rest of the assembly to make sure it clears the wheels, belt, pulleys, motor, and bolts

{% include figure image_path="/assets/img/slstruck-final.png" alt="Final hanger with motor mount" %}

<!-- TODO: render of the longboard assembly with the generative truck -->

## Results

The part was printed in nylon on the powder bed printer and came out as one solid piece. All of the preserve geometry printed cleanly, including both axle ends, the pivot, the bushing seat with the kingpin hole, and the motor mount plate with its bolt slots and shaft slot. The organic struts also came out smooth with no broken or missing sections.

{% include figure image_path="/assets/img/slstruck-print.jpg" alt="Nylon SLS print of the generative truck" %}
{% include figure image_path="/assets/img/slstruck-print-hand.jpg" alt="Holding the print to show the motor mount plate and axle" %}

<!-- TODO: write about how it fit on the deck (did the pivot seat in the cup, did the bushings and kingpin fit, did the washers and bearings slide on, did the belt and motor clear) -->

<!-- TODO: photo of the print on the deck -->

<!-- TODO: GIF 1, truck turning to show clearance -->

<!-- TODO: GIF 2, motor rotating the pulley, belt, and wheel -->

## Critique of Generative Design

Generative design is impressive, but it is not magic.

- It only knows what I tell it. The part is designed for my seven loads and nothing else. A crash, a pothole, or years of fatigue are not in the study, so the part has no reason to survive them.
- The setup takes longer than the solve. Most of my time went into building the preserve and obstacle geometry. The actual generation took about 20 minutes.
- The result still needs a human. The raw outcome had axles that were too thick for the bearings, which I only found by checking it against the assembly.
- It is tied to how the part is made. These shapes only make sense with powder bed fusion. In metal, that is expensive and slow compared to casting a normal hanger.
- The print is not the real thing. My part was sized for aluminum but printed in nylon, so it works for checking shape and fit, not for riding.

## CAD Models

### AlSi10Mg (printed)

<!-- TODO: paste the Fusion embed for "Truck GD Output - AlSi10Mg (printed, grade this)" -->

### 17-4 PH

<!-- TODO: paste the Fusion embed for "Truck GD Output - 17-4 PH (grade this)" -->

## Picture Gallery

{% include gallery caption="Generative Design SLS Truck Gallery" %}

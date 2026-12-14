---
layout: post
title: "Accessible Ground Penetrating Radar Using Common Components"
description: "Designing an open-source GPR out of discrete parts — built for people without access to funding, institutions, or online component suppliers."
status: "In Progress"
---

## Abstract

Is it possible to make a low-cost ground penetrating radar? What would the methodology be
to make it as accessible as possible, catering to archaeological purposes, and how would
it be advantageous to communities on a global scale?

Archaeologists use radar systems regularly to map subterranean areas. It's a technology
that's vital for mapping and "seeing" what's underground without having to dig up or
disturb the area. GPR is used in a variety of occupations and for a variety of purposes.
It is also expensive, and inaccessible to those who don't have substantial funding or
connections to institutions.

The goal of this project is to create an open source, affordable, accessible GPR. For this
to be possible, objectively universal components must be used, and some subsystems may
have to be redesigned.

## Choosing the Frequency Band

Most GPRs transmit and receive radio frequencies anywhere from low (10 MHz) to high
(2.6 GHz). Lower frequencies are better for passing through denser material and travel
further; higher frequencies offer more detailed data but don't penetrate as deep.

Using mid frequencies — 200–500 MHz — offers the best of both worlds. Because the goal is
affordability, this is advantageous: the radar can be designed around specific frequencies.

| Band | Penetration | Detail |
|---|---|---|
| ~10–100 MHz | deep | coarse |
| **200–500 MHz** | **moderate** | **enough to resolve walls, structures, objects** |
| 1–2.6 GHz | surface only | fine |

Mid-range wavelengths are good for archaeology because they are detailed enough to make
out some objects, old structures and walls, but also go deep enough — most of the time —
to detect and map these subterranean objects, as opposed to RF in the low GHz range which
will only penetrate the surface. The reality is that archaeological remnants and artifacts
are most likely buried a little deeper than a foot underground.

## Prior Art, and What "Universal" Means

I found many GPR signal processing software packages available on the internet, all open
source, predominantly on GitHub. I found a few GPRs already made, the cheapest going for
$300. It seemed as if my dream of being the first to create an open source GPR had somewhat
failed — and then it struck me.

Although that design was low cost and used somewhat universal components, I could make my
own using components that are *even more* universal. So accessible that I imagine a
scenario where someone wishing to conduct archaeological research in a place with low
resources could build it with found and salvaged materials and parts. All they would need
is the internet to access my schematics.

Designing an optimal GPR is relatively simple for the experienced tinkerer; subsystems and
signal synthesizers can be purchased for relatively cheap. The problem is that these
pre-built complex components aren't widely accessible. Not everyone has access to Amazon,
DigiKey, Mouser, or online marketplaces to purchase niche products. It's objectively easy
to build a radar system using these prebuilt modules, and that radar will also have a high
level of accuracy.

**I'm trading accuracy for accessibility, for now.**

Considering my philosophy for this project is for it to be built using universal
components, it's pretty rudimentary. Before I get into the actual design, here is my
definition of a universal component:

- **Discrete components** — capacitors, transistors, resistors, inductors. The most
  commonly found parts in circuit design.
- **Very common integrated circuits** — 555 timers, CMOS logic.

Non-discrete components such as specialised ICs and microcontrollers are more expensive
and higher in complexity, so I aim to avoid them.

## Why GPR Is So Expensive

In the US, a full day of ground penetrating radar surveying costs anywhere from
**$1,000–5,000 a day**, plus interpretation of the data. A brand new radar costs anywhere
from **$14,000–35,000**. Renting is expensive, a new machine is expensive, and a
professional who knows how to use a GPR and interpret the data on the receiving end is
also expensive.

So why are they so expensive? The hardware is precise, durable and complex.

A ground penetrating radar, like any radar, has a signal generator which generates a sine
wave oscillating at millions to billions of cycles per second. This signal is in the radio
frequency range, and propagates through space. These waves are amplified, then transmitted
through an antenna. The electromagnetic fields propagate through the ground, bounce back,
return to the radar, are received by an antenna, amplified again, processed, and compared
to the transmitting end.

The radio waves are reflected depending on the water and salt content of the ground. Salt
makes the water conductive, causing the radio waves to be absorbed and lose energy. Radio
waves are also reflected by water: the oxygen in water is electronegative, meaning it pulls
hydrogen's electrons towards it, which causes a high permittivity.

**The time it takes for the radio waves to bounce back is on the order of nanoseconds.**
The timing system must be extremely accurate — for a good ground penetrating radar there
is little margin for error at that scale. This is one of the primary reasons they're so
expensive: to achieve the required accuracy, the engineering becomes intricate. The timing
is also how we derive the actual ground composition, since the time it takes for the radio
waves to return depends on the elemental composition of the ground.

## The Transmitter

<!--
  NOTE TO SELF: this section still needs the reference channel.
  Filtered noise has random phase, so there is nothing to compare the return
  against and no way to recover travel time. Split the noise before the antenna:
  one copy transmits, one copy becomes a reference, then correlate the two.
  The delay at which correlation peaks is the travel time. (Random noise radar.)
-->

Usually there is an expensive signal generator, a complicated amalgamation of components.
We need to derive a variety of frequencies, from 200 MHz up to 500 MHz. Something must
generate the signal, then amplify, filter and transmit it — starting at 200 MHz and
increasing by 10 MHz each transmission.

For the noise generator I used a very unconventional approach: a **reverse-biased
transistor**, which generates white noise — a concoction of many frequencies. The white
noise is amplified via an op-amp stage and some transistors adding current and voltage
gain.

Next, the white noise goes through a bandpass filter: an LC in series plus an LC shunt
tank, shunting all noise to ground except for 200–500 MHz. These are the desired
frequencies.

I need each 'chirp' of frequency to last a short duration — 2 ms. The transmitter steps
upward from there: 200 MHz for 2 ms, 210 MHz for 2 ms, and so on until 500 MHz is reached
and the cycle restarts.

I knew I needed something to set the timing, and what better than the most manufactured
integrated circuit ever — the **555 timer**. The 555 outputs a square wave whose on-cycle
lasts 2 ms. That square wave goes to the clock pin of a **CD4017**, another one of the most
widely used and simplistic ICs. This sets the timing and the output of Q0–Q9, which
introduces DC to diodes 1–9. Once there is a steady voltage across the diodes, they allow
the RF to pass through to a large section of LC bandpass filters.

Each filter increases from 200 MHz to 500 MHz in 10 MHz increments, which means **31 bands**
are needed to transmit. The CD4017 only has 10 outputs, so my solution is to chain several
together — Q9 goes to the enable pin on the next one, and so on.

## The Receiver

On the receiving end, essentially the same system is used without the signal generation.
The 555 timer and CD4017 set the 2 ms timing and cycle through many LC filters, resonating
at 10 MHz increments, receiving and then processing the signal.

## Why This Matters

### Unmarked graves in the United States

In the US there are multiple organised crowdsourcing efforts to save up for ground
penetrating radars. The majority of these are attempting to scan areas containing unmarked
graves of people who were predominantly enslaved Black Americans. One group in Hagerstown,
Maryland has raised up to $1,500 toward a goal of at least $3,500 to rent a GPR.

There have been instances of unmarked grave estimates turning out to be completely wrong.
A cemetery in Charlottesville has a plaque estimating 300 unmarked graves in the area;
radar identified 641.

The US ran at least 367 forced assimilation boarding schools for Native American children.
There are estimated to be unmarked graves at most of these schools, where children faced
horrific conditions and violence. They were also spread throughout Canada, where hundreds
of suspected unmarked child graves were identified recently at Kamloops Indian Residential
School. These schools operated from the late 1800s until the 1970s.

### Mass graves abroad

Outside the US, ground penetrating radar is in just as high demand, if not more.

Since the Assad regime fell in Syria, 66 mass graves have already been discovered a year
after the regime change. The government estimates 120,000–300,000 people are still
unaccounted for. GPR is useful for finding the borders of mass graves, so remains can be
exhumed with precision and without damage.

In Iraq, the government estimates 250,000–1 million unidentified people are buried, most of
the locations in remote areas.

Identifying and finding mass and unmarked graves is a high impact, very important task, and
one an accessible, affordable GPR would make a real difference to. For grave identification
the band I chose — 200–500 MHz — is well suited, because these radio waves penetrate the
right distance at enough detail for identification, making it ideal for both locating graves
and archaeological artifacts.

### Sites disappearing

Archaeological sites are disappearing at a rapid rate due to climate change, with an
estimated hundreds of thousands of sites threatened globally. In Orkney and Shetland there
are thousands of sites at risk alone, in addition to more that probably haven't been found.
In Tocra, Libya, sites are disappearing due to erosion, often too fast to be studied by
archaeologists. Sites are also in danger from looting and from rapid development of land.

A simple and accessible DIY radar enables researchers to quickly collect data about
archaeological sites — and to find them in the first place, before they can be damaged by
climate change, looters or urban development. Even merely locating a site could protect it.

## Conclusion

An open source ground penetrating radar made with common components would be impactful in
the archaeological world, and for other purposes such as finding unmarked and mass graves.
These technologies are expensive, and if we don't strive to make scientific instruments
like them more accessible to everyday people, we will continue to lose archaeological sites
— or never find them in the first place.

If there is a way for everyday people to conduct non-invasive ground radar work, we could
mitigate the destruction of archaeological sites and increase accessibility through
independence from institutions.

## Links

- [Source and files on GitHub](https://github.com/MaxwellMrks)

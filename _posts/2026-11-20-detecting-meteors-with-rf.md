---
layout: post
title: "Detecting Meteor Scatter"
description: "Listening for meteor trails by forward scatter and turning the pings into sound. This project is multifaceted, there is a musical component, as well as scientific."
pinned: true 
order: 2
status: "In Progress" 
---

## Abstract

We can detect meteors burning up in the upper atmosphere by tuning into a pilot station with a very specific MHz frequency that's unreachable during normal conditions. When a meteor passes between the receiver and distant signal being transmitted, the signal reflects off of the ionization trail being produced by the meteor and enables us to receive the distant pilot signal momentarily. The length of the signal made audible, is dependent on the size of the meteor - and the duration of time it takes to decay. The sounds produced by the ionization of meteors are unique because of this factor, the sound is only repeatable if the size of the meteor remains the same, which the probability of is low.


I'm using an ICOM-PCR1000 which is an analogue low noise receiver, and a Yagi antenna. I'm using Spectrum Labs to analyze the signals. 

## Build Log

## Day 1 — 11/20
Set up the hardware and downloaded the software. Having a blast searching for different stations - I ran a wire 40 feet to the roof of my apartment building from my bedroom window, as a makeshift janky antenna. I can listen as far as Philly confirmed - maybe 700khz Cincinnati at night but haven't confirmed for sure due to interference. New York stations such as 710Khz interfere. 

## Day 2 - 11/23
I finally got a real antenna, a Yagi, which I set up on the roof of my building. I pointed it southwest and fed coaxial cable from the antenna to my room. 
I found stations, 40-80 MHz to tune into. I identified several pilot waves, and what I believe to be airplanes judging by the frequency changing in time, due to doppler shift. As the object of reflection moves farther away, the signal decreases in frequency. See below, from the station 54.308400 MHz.

![Fifteen minutes of Doppler-shifted aircraft reflections](/7630840015mins.jpeg)
*Planes over fifteen minutes*

![Aircraft reflections picked up toward Philadelphia](/82.308400%28philly%29.jpg)
*More planes*


I just keep seeing planes. Until I found a very interesting signal on 76.3084 MHz. 

![Unidentified modulation on 76.3084 MHz](/weird_modulationspectrogram.jpeg)
*Unidentified modulation on 76.3084 MHz*

# Day 3 - 11/28 
I found what I believe to be my first meteor; it seems to be one that has broken into two smaller meteors, one with lower shifted frequencies then the other, meaning it probably was moving at a faster velocity away from me then the other, due to doppler shift. 

![Potential Meteor MHz](/meteor1.jpeg)

I filtered away the background noise and was left with a nice wav file, enabling us to "hear" the meteor well. 

I've been using spectrum labs, and audacity to record and manually comb through 12 hours of data at a time. It's too much, and too time consuming. With the help of Claude code, I created a better way to analyze data. A python script to enable the bookmarking of astronomical "events" that is; airplanes, moon reflections, satellites, the ISS, the meteors we are trying to find. Spectrum Labs is a rather amazing software in my opinion. The problem is it specializes in live analysis and FFTs, I needed to analyze recordings instead. The software is open source and on my GitHub 

![2 Pronged meteor](/meteor1.jpeg)

# Day 4 12/8 
I now have two ICOM radio receivers; one leads to a Yagi pointed 265 degrees northwest. I haven't set up the other yet, however I will point it in the opposite direction, enabling me to compare the two spectrograms, and theoretically figure out the trajectory and origin of the meteors. 

Dr. Helio Takai has told me that higher ozone concentrations are correlated with shorter duration of ionization trails left by the meteors - O3 is electronegative and pulls the free electrons into orbit. 

This piques my interest; I wonder how much data we can extrapolate from meteor scatter. In theory, we could infer the density and material composition of the meteor, however this probably will be hard to do because the time decay is also determined by the concentration of electronegative atoms in the upper atmosphere. 

I at least want to figure out the trajectory and origin of the meteors.

# Day 12/14 
I've found some fascinating meteor prospects and other strange signals. I found the strongest meteor candidate as well so far, although I don't want to claim anything as definitively a meteor yet - until I have the other receiver and antenna set up.

![strong candidate](/meteor2.jpeg)

It's about to be the end of Geminids, I've been collecting strange vertical signals, I'm struggling to figure out the cause. 
I've been running the 10-hour wav files through Claude - I have Claude sort through events and filter based on decibel level, change in Hz (doppler shift) and other factors. 
I've been comparing maps from each night and see several consistencies; the most important being that events increase dramatically in frequency from 4-8 am, dip in frequency, then increase again, 9 - 11 am. 
I think this means I've been identifying both meteors and aircraft, 4-8am are the hours of highest meteor numbers. After that, air traffic increases. 

I've pointed the antenna north-west and tuned into 76.3084MHz. There's a steady pilot carrier, then another carrier which varies in DB. Sometimes in comes in strong, other times not so much. I'm still working out why, however this farther away transmitter is good for detecting scatter. 

I noticed a trend where this carrier increases in DB into the morning; I believe this could be reflection off of the ionosphere. Besides for that, it doesn't seem to follow any obvious pattern. I have a theory, maybe the signal drifting in and out could be from more precipitation in the air. Oxygen's electronegavity, maybe is causing high levels of reflection. 

Here are some of the events filtered out from the Geminid weekend, 12/12/26 to 12/16/26, displayed in grid format.
The 76.3084MHz signal post mixing is seen around 1400Hz, which is the digital TV carrier pilot. This is coming from a transmitter relatively close by. There is another carrier pilot slightly lower in Hz from a transmitter farther away, that comes in sporadically, I believe depending on weather, and the amount of ionization in the ionosphere. Overtime, the weaker carrier can be seen getting stronger in the morning. I believe this weak carrier's strength is dependent on the condition of the ionosphere, as well as amount of percipitation in the atmosphere between the transmitter and receiver (me).


{% include slider.html match="meteor-images/meteor/1212/" caption="December 12th" %}

{% include slider.html match="meteor-images/meteor/1213/" caption="December 13th" %}

{% include slider.html match="meteor-images/meteor/1215/" caption="December 15th" %}

{% include slider.html match="meteor-images/meteor/1216/" caption="December 16th" %}

There are patterns which are indicative of typical meteor signals, for instance take these events. 
When a object of reflection, which is a mass of free electrons (metal, plasma) comes between the transmitter of the weak carrier and receiver, the transmitted signal comes in stronger in DB.

![Typicalmeteor](/12.13Meteor.png)
![Typicalmeteor](/meteor1.png)
![Typicalmeteor](/12.13Meteor.png)

Typically, there is a lack of doppler shift, and sudden emergence of the signal seemingly from nowhere. 
Then there are signals which I believe to be meteors but appear differently in geometry, for instance take these events below. 

![Typicalmeteor](/Meteor2.png)

I find this signal to be particularly interesting, although the signal smears across many frequencies in a seemingly vertical line, there is actually an extremely slight angle to it, a decrease in frequency in a very short amount of time, this cold be indicadive of a very fast meteor but needs closer analaysis.

![Typicalmeteor](/meteor2.jpeg)



## Links

- [Source and files on GitHub](https://github.com/MaxwellMrks)

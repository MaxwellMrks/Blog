---
layout: post
title: "Detecting Meteors with RF: Meteor Music?"
description: "Listening for meteor trails by forward scatter, and turning the pings into sound."
---

<!--
  ─────────────────────────────────────────────────────────────────────
  SCAFFOLD — replace the sections below with your own writing and delete
  this comment. The headings are a suggestion; cut or reorder freely.

  Filename matters: it must stay YYYY-MM-DD-title.md in _posts/, because
  Jekyll reads the date from the filename to order the blog.

  Images: put the file in /assets/ and reference it as
      ![Antenna](/assets/antenna.jpg)
      *Antenna*
  The italic line directly after an image becomes a caption.

  Audio: a sound file works the same way as video —
      <audio controls src="/assets/meteorping.mp3"></audio>
  Keep audio files out of git if they're large; host long recordings
  on YouTube or SoundCloud and embed instead.
  ─────────────────────────────────────────────────────────────────────
-->

## Abstract

We can detect meteors burning up in the upper atmosphere by tuning into a pilot station with a very specific MHz frequency that's unreachable during normal conditions. When a meteor passes between the receiver and distant signal being transmitted, the signal reflects off of the ionization trail being produced by the meteor and enables us to receive the distant pilot signal momentarily. The length of the signal made audible, is dependent on the size of the meteor - and the duration of time it takes to decay. The sounds produced by the ionization of meteors are unique because of this factor, the sound is only repeatable if the size of the meteor remains the same, which the probability of is low.


# Hardware 
I'm using an ICOM-PCR1000, an analogue low noise receiver, and a Yagi antenna. 

## Turning Pings Into Sound

Soon

## What It Sounds Like

Soon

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


## Links

- [Source and files on GitHub](https://github.com/MaxwellMrks)

---
layout: post
title: "Plasma Entropy Source"
subtitle: "V.2 — Build Log"
pinned: true 
status: "In Progress"
order: 1
description: "Measuring the noise spectrum of a 1970s Soviet GSH-1 gas-discharge tube, and hunting for the plasma frequency"
---
![Waveform](/Finished1.jpeg)
*Finished Instrument*
## Abstract

The GSH-1 is a 1970s-era hot cathode, neon-fill gas-discharge tube the Soviets
manufactured for radar calibration. This is the second and final iteration of this
project. My goal is to measure and identify the electrical noise spectrum, which is
broadband in nature and produced by a combination of shot noise, thermal, and gas
ionization factors. The intention is to try and identify the plasma striation
frequency as well as predict and identify the plasma frequency. How will it appear? In what frequency? 

Special thanks to Dr. Helio Takai and Prof. Adam Apostolos for supporting this project. 

## Current Status
Identified and confirmed plasma striations, proved the striations to be a 3kHz sawtooth. Designing signal chain to measure plasma frequencies speculated to be in the microwaves.

## Schematic

![Schematic of the full instrument](/FullInstrumentSchematic.jpg)
*Schematic of the full instrument*

![Schematic of the logic level PCB](/GSH1LogicLevelPCB.jpg)
*Logic level PCB*

## Build Log

### Day 1 — 10/15

The main issue in the circuit topology of the Plasma Entropy Source V.1 was the anode,
where 200 VDC, 10 kVAC and the decoupling capacitors all met. The 200 VDC took the path
of least impedance and traveled through the 10 kV strike line instead of through the
tube. To combat this issue, I decided to essentially redesign the power supply. Instead
of these three components meeting at one node, I removed the 10 kV strike voltage and
opted for preliminary ionization through an external coil (capacitive coupling). I put
the tube inside of an aluminum spring and connected one end of the 10 kV supply output
to it. I got the positive column fully extended, but the tube won't sustain on solely
DC yet.

![The positive column fully extended](/GSH2.JPG)
*Cathode dark region*

### Day 2 — 10/17

I started working on the power supply. It's imperative to this project that I minimize
electrical noise, so I'm avoiding switching power supplies and am instead using a
transformer I found in an old radio receiver. I need two or three 12 VDC and one 6 VDC.
In order to filter mains ripple out, I put one 7500 µF or 8500 µF capacitor per output
of half-wave rectifier. As predicted, the ripple is 60 Hz post-rectification. For
whatever reason I noticed some higher frequency noise as well on my oscilloscope, the
Vpp in the mV, so noise of relatively low amplitude. I added linear regulators (L7812)
and 0.1 µF and 100 µF on the output. Now the noise is in the mV in amplitude.

![Filter capacitors on the linear supply](/FATCAPs.jpeg)
*The linear supply, built around a transformer salvaged from an old radio receiver*

### Day 3 — 10/19

I finally got the GSH-1 tube to sustain on DC. This is how the day went.

At first, I couldn't figure out exactly why it wasn't working and why I was only getting
3 V across my 1 kΩ ballast — that's 3 mA. For whatever reason there was practically no
current passing through the tube. When I turned up the RF 10 kV module, the DC passing
through increased exponentially. I figured this was because of charge carriers being
added to the mix, the plasma becoming more excited and therefore more conductive. It was
still far lower than I needed, however.

I decided to do some casual research and noticed an obvious flaw all of a sudden. On the
cathode side, I didn't tie one of the filament electrodes to the same ground plane as
the 0 V coming from the DC boost module. They had to be tied in order for the electrons
to properly flow from the cathode. I tied the two pins together — however, the tube
still wouldn't sustain. At this point I knew I was missing something, because this was
defying logic. The only thing I noticed was that now, across my 1 kΩ ballast, I was
reading 7 mA. A serious increase from 3 mA.

![Building the driver](/GSH3.JPG)
*Building the driver*

I started troubleshooting. I'd turn the strike voltage input down as much as I could
from my lab supply until the ionization would go out; I started at 12 V in and went down
to 5 V, at which the RF 10 kV strike voltage module would go out. I noticed that with
the decreasing RF, I could more easily see the effects of the DC boost module. At this
time I had turned up the output voltage to 300 VDC, so the tube's emissions were
especially bright. Because I was only feeding 5 V to the RF 10 kV module, the ionization
was mostly caused by the 300 VDC, yet it still needed the 10 kV strike on at all times
to sustain.

I noticed there was a strange oscillation happening — the tube was blinking very
quickly, at the same rate at which an LED on the DC boost was flickering. From this data
I deduced that the supply was starved for current. I was right: across the input I read
9 V, and it needed anywhere from 12–24 V. I fed it 20 V and the tube finally sustained.
What a beautiful and satisfying feeling it was, seeing the tube glow truly as intended
for the first time.

The GSH-1 sustains at 293 VDC, 87 mA. At no less than 290 VDC will the tube sustain.
Although it's rated for 250 V, I assume that because it's from the 1970s the pressure
has changed, or maybe even helium atoms have penetrated the glass envelope over time —
these factors causing the required voltage to rise. A favorite feature of mine in the
tube's emission is this little congregation of plasma on the cathode. It's what I
believe is the cathode dark zone. Either way, super cool to see.

![Plasma congregating at the cathode](/GSH4.JPG)
*The congregation of plasma at the cathode*

### Day 4 — 10/20

With the tube finally sustaining, I now had to see what the noise spectrum looked like.
Unfortunately, all I have in terms of measurement methodology is a cheap handheld
oscilloscope which doesn't even have a frequency analyzer, but it'll do for now. I
connected to the anode of the tube, grounded the scope, and noticed a variety of
electrical noise from 10 kHz all the way up to 300 kHz. I assume this is from the HV
boost converter and that I was reading switching noise.

I designed an LC circuit at the output of the DC boost converter. It's a low-pass
filter with a cutoff frequency of 610 Hz. I put a 68 µF 500 V rated cap in series with a
10 mH inductor and read 2–6 kHz at the output, relatively steady. Seeing the semi-steady
frequency noise on the output was satisfying; I successfully removed higher frequency
noise, although I need to mitigate the noise further.

### Day 5 — 10/25

I designed several filters to try and filter out the 3 kHz noise. Although I
successfully filtered out the high ends, something was amiss — the math wasn't
'mathing'. My first LC filter (Day 4) wasn't filtering out the 2–6 kHz noise despite the
cutoff being set at 193 Hz.

F =  1/(2π√(0.01 × 68e-6))  =  193 Hz


I decided to design several more filters and test each one. I designed four total,
including the original. The last one worked the best: a 68 µF cap going to ground, a
10 mH inductor in series, a 10,000 pF cap going to ground, a 1 kΩ 25 W ballast, another
10,000 pF to ground, and only then connected to the anode of the tube. This is
essentially an LC and RC filter in series. Despite the unconventionality, it worked very
well. So well, in fact, that I grew suspicious.

I was reading an extremely stable 3.02 kHz signal on the anode, in a warped sawtooth
waveform. It was so stable I first assumed it was a relaxation oscillation set by the
1 kΩ ballast and 10,000 pF capacitor — however, the time constant worked out to 15 kHz,
not 3 kHz. So I knew it wasn't that.

Through all of this filtering, I realized this noise had to be occurring 'downwind' in
the chain of components that is my instrument so far. The only possible noise source
downwind is the tube itself, leading to an exciting epiphany: what if this was plasma
striations I was measuring? It fit — a relatively low frequency oscillation which was
stable. I had to know for sure.

An interesting thing I keep thinking about is how in Plasma Entropy Source V.1 I had a
frequency spectrum set up in Python, and the peak with the most amplitude was around
3 kHz. And now I'm still seeing that, but with better methodology (e.g. filtering) and
instrumentation — and I can see the waveform.

I needed to test my power supply (HV boost) directly, which is where it went comically
wrong. I had to supply a load to the boost supply to test what switching noise it
produced. I couldn't use a resistor unless it was very high wattage, because it would
burn off excessive heat. I had to get more creative, and used a halogen bulb — which is
essentially a resistor anyway, just one in a vacuum.

![Halogen bulb test](/HalogenTest.jpg)
*Using a halogen bulb as a high-wattage load*

I connected the bulb and fired up the converter. To my satisfaction the waveform was
different: more sinusoidal and much higher frequency, moving around quite a bit but
averaging around 200 kHz, which I assume was my switching noise. According to this
logic, I can deduce the 3 kHz is coming from the tube itself.

Unfortunately, I didn't account for how much current the converter was drawing — I was
using rectifier diodes rated for 3 A. The diode eventually exploded, quite violently.
Half-wave rectification was now destroyed, and a full amplitude sine wave of 20 V, most
likely 26 V peak, was supplying the converter. Two capacitors exploded even more
violently than the diode, and my discovery of potential neon plasma oscillations was now
an afterthought.

### Day 6 — 10/26

I forgot to mention: throughout testing and building the power supply for this tube, I
taught myself KiCad, and have been preparing to order my first PCB.

![The finished PCB](/PCBpic2.jpg)
*Board layout in KiCad*

### Day 7 — 10/28

Whilst awaiting my PCB delivery, I had to be certain of what this 3 kHz waveform was. I
started to collect some data, studying how the amplitude and dimensionality of the
waveform changed with current and voltage. I want it to be plasma striations, but I
cannot make a baseless claim without evidence.

I cranked the sustain voltage up and down, measuring the voltage across the resistor and
calculating the current draw from that:

```
V / R  (V across R) = I
```

Here is my first small dataset.

| Supply (V) | Current (mA) | Tube voltage (V)\* | Oscillation frequency (kHz) | Amplitude (Vp-p) |
|---|---|---|---|---|
| 272 | 67  | 205 | 4.20 | 4.20 |
| 285 | 85  | 200 | 2.89 | 7.30 |
| 290 | 96  | 194 | 2.88 | 8.00 |
| 295 | 109 | 186 | 3.02 | 9.00 |

\* Tube voltage = supply − (current × 1 kΩ ballast). Measured at the anode with a
handheld scope, AC-coupled.

There is a distinct correlation between current draw, amplitude, and frequency of the
oscillation. Interestingly enough, I noticed that as the current and voltage rise, the
frequency at which the tube is oscillating stays more stable — very stable at exactly
3.02 kHz. At lower voltage and current the frequency is less stable, rising and falling
by 1 kHz. I also noticed the tube flicker off once due to being current starved, and I
saw the waveform drop to 0 Hz. I need to collect more data.

![Striations](/Striations2.jpg)
*Striations*

Simultaneously to this I also finished the power supply, adding terminals for easy
installation, and 3D printed top and bottom pieces to hold the capacitors for easy
consolidation and transportation.

![Finished power supply](/PSUfinal.jpg)
*The finished supply, with terminals and printed capacitor mounts*

### Day 8 — 11/8

Got my PCB in the mail. Haven't tested the op-amp stage, but the power supply control
works well.

### Day 9 — 11/9

Really fun day today. Dr. Helio Takai and I took a look at the noise spectrum in the
tube, and the near and far fields as well. We used a bipodal antenna and witnessed
predominantly 0–50 kHz noise. More data certainly needs to be taken, but so far the tube
is noisy in nature — not quite as broadband as the Soviets advertised. That's alright,
however - they didn't have frequency analyzers in the 1970s, and non the less they were fabulous engineers. 

![The antenna setup](/Antenna.jpeg)
*The antenna setup*

Our methodology went as follows. We started out by setting up the antenna as close to
the tube as possible, plugging the antenna into the oscilloscope and observing the
frequency analyzer. We saw FM radio stations and environmental noise typical of an urban
environment. We turned the tube on and off, sweeping from the low ends all the way up to
2 GHz. We couldn't see anything, which was disappointing — however, I wondered whether
the noise amplitude was just too low for the antenna to pick up.

I wrapped a wire around the tube, settling for inductively picking up the noise being
emitted from the tube. I had hoped the proximity of our makeshift inductive coil would
allow us to detect the noise if it was indeed there, just low in amplitude. It actually
worked. We were able to see that the GSH-1 is inherently noisy in nature, even via
inductive coupling. We first looked at the high ends and didn't see much until we
spotted a lot of noise at 60 MHz and below. Tube off versus on, below.


![100mhz tube off](/IMG_0420.jpeg)

![100mhz tube on](/IMG_0419.jpeg)

We noticed a change and we're able to isolate that change to be around 60mhz, see below. 

![60mhz tube on](/60mhz.jpeg)

But it was really the low ends which lit up when the tube was ignited. 

![Spectrum with the tube off](/TubeOffFFT.jpeg)
*tube off*

![Spectrum with the tube on](/TubeOnFFT1.jpeg)
*tube on*

### Day 10 - 11/11
Dr. Takai is helping me figure out what the plasma frequency of the tube would be. 
In order for him to do this, he must know the volumn of electrons moving throughout the tube. 
The variables needed are pressure, current, and diameter of the tube. The only unknown is pressure. 

He hypothesizes the frequency to be somewhere in the 3.5GHz range, which means due to the sampling limit of the oscilloscope we were using (2.1ghz) we wouldn't of seen it.
I also have a feeling the amplitude is very small, and to get a reading of it I'm going to have to amplify the signal if there, and process it accordingly. 


### Day 11 - 11/13
I've been playing around today with coupling capacitors, and what the audio would sound like because of the significant amount of noise in the audio range. I started off by wiring a 68uF and 10nF cap in parallel, with a 100k resistor to ground, forming an RC filter with a very low cut off. To my amusement I accidently created a pulse tube - the caps filling up and dumping 300v into the tube, dumping 3.3 joules of energy according to my math. It pulses, and it's quite entertaining to watch. I also did a little experiment and coupled the tube signal through the 10nF capacitor to a Darlington pair of two BJT transistors to add some gain to the signal, then sent that signal to a speaker. I didn't need to amplify the signal because the 3khz sine had an amplitude of 7-10VPP. Out from the speaker came an annoying shrill 2-3khz sine as expected. I compared it to a verified 3khz sine wave, and it sounded identical - Dr. Takai told met to download the program Audacity in order to see if it's a pure 3khz sine. 

## Day 12 - 11/16 
I've started fabricating the sheet metal enclosure. Although the whole start up sequence; (filament, strike, sustain) would've been nice fully automated just as the V.1 was, I realized that for this application (V.2), which is solely instrumental, I prefer to have more autonomy over the workings/start-up of the tube. For example, I can choose to run it on just RF or run it without the filament on. There are more variables I have control over when there is a switch to control each one, as opposed to the alternative, which is a single switch, that starts the automated logic which starts the tube. Therefore, I've opted to not use the PCB, the logic board which starts the tube, and that I spent so much time on. If this instrument's purpose was demonstrational, I would've opted for the PCB, but the purpose of this is to study the plasma noise spectrum, and discharge characteristics. 

# Day 13 - 11/22 
The fabrication is going well, I'm almost done with the enclosure of the cathode side , essentially the instrument will be modular , two seperate anode and cathode enclosures connected through metal tubing. 
![FabProgressCathode](/TubeOnFFT1.jpeg)


# Day 14 - 11/30 
"Day 14" isn't entirely accurate at this point, although the circuitry, power-supply design, and pcb design didn't take very long - the fabrication of the enclosure has taken a while.... but I will say that it looks objectively fabulous. There are two coaxial outputs on the anode side, one is for audio, the other for a scope or whatever one might want to attach - they are identical. On the anode there are two 10nF caps, and two 10M resistors shunted to ground. These are so the caps don't stay charged, dumping 300V into the prob of an oscilloscope. The high pass filter formed by the resistors and capacitors equate to all frequencies above 1.59Hz being passed. 1.59Hz is negligible.

Thanks for Professor Adam Apostolos for helping me with the welds, they look amazing. 

![Unfinished_enclosure](/UnfinishedFab2.jpeg)

I think I'll be able to find the frequency and measure it, even if it's low amplitude. The thing is, there's basically a Langmuir probe built into the GSH-1, it's the anode, so even if the amplitude of the noise is too low to measure via induction, I can measure it directly via probe built into the tube. That would consist of just reading the noise coupled via capacitor. 

# Day 15 - 12/6 
Day 15, has more so been a week of work, finishing up the fabrication, I am finally done. It looks wonderful, if not a tad brutalist. 
![FabProgress](/Fab1.jpeg)
![FabProgress](/Fab2.jpeg)
![FabProgress](/Fab3.jpeg)
![FabProgress](/Fab4.jpeg)
![FabProgressCathode](/Fab5.jpeg)
![FabProgressCathode](/Fab6.jpeg)
![FabProgressCathode](/Fab7.jpeg)
![FabProgressCathode](/Fab8.jpeg)
The next step is to plug in a frequency analyzer, into one of the coaxial outputs and finally see the noise spectrum, now shielded from EMI by the steel enclosure. I still have to make a screen which will go over the top of the metal tube. 

# Day 16 - 12/7 
Now for the fun part, the noise characterization and actually starting the main purpose of this project and attempting to answer the research question at hand. I plugged in my 221A Tektronix Oscilloscope into the 10nF coaxial out. See below, the waveform starts sporadically, shifting from 1-6KHz, then stabilizing at 3KHz.

![Waveform](/Finished1.jpeg)
*Before wave-form stabilization*
![Waveform](/Finished2.jpeg)
![Waveform](/Finished3.jpeg)
![Waveform](/Finished4.jpeg)
![Waveform](/Finished5.jpeg)
![Waveform](/Finished6.jpeg)
![Waveform](/Finished7.jpeg)

So, relaxation-oscillation or plasma striations? It's time to prove either or, so I can move on to hunting the plasma frequencies. I will have a definitive test, using two photodiodes, set up on either end of the tube, plugged into channel 1, and 2 of a scope, I will then compare the wave forms to see, if they are in the same phase, it's most likely a standing wave instead of moving striations. If offset, for sure moving striations because that would indicate the ionization is occurring in waves from cathode to anode. 

I theorize that they are plasma striations for a few reasons. If it was a relaxation oscillation, that would require a resistor and capacitor. I have both; the ballast resistor is 1k. The coupling capacitors are 10nF, but I know these aren't involved in the theoretical interaction because the 3kHz saw tooth was seen before the coupling capacitors were added. If C, out of RC is the capacitance of wires, tube, or something throughout the system that's not an actual capacitor, the capacitance would be negligible, causing Tau in RC to be 330us, for 3kHz the stray capacitance would have to amount to .3uF, which is essentially impossible because stray capacitance typically amounts to somewhere in the picofarad. 

Additionally, the frequency is somewhat characteristic of plasma striations, they appear usually somewhere 1-10KHz. 

As seen previously, the DC power supply's switching noise is somewhere around 200KHz, which was tested with a dummy load, and even with the GSH-1 as the load, no noise was present because of the LC pi filter. 

The 3KHz saw tooth only appears farther down the signal chain, being the tube. Plasma striations are seemingly the answer. 

If they are proved to be plasma striations, the interesting question is about the discharge itself. Why do the peaks alternate in amplitude? Why is it a double sawtooth (it peaks , then dips, then peaks again). 
There are many questions to be answered. 

# Day 17 - 12/9 
I've been planning on how to sample the plasma frequencies, which Dr. Helio Takai speculates will be around 3.5GHz. In order to sample this, I'm going to have to mix the signal with one produced by a signal generator. I purchased a signal generator and am planning the signal chain currently. I want to generate a signal close to 3.5GHz, if this is indeed the plasma frequency. If it is, I will take the difference between them and filter out the sum. If the difference is small enough it can be in the audible range which would be really interesting.

# Day 18 - 12/17 
I made serious progress today in proving the existence of plasma striations in the GSH-1. I took a slow-motion video of the tube with my phone camera, I've done this before, and saw no striations, however this time I turned the exposure all the way down and saw bright beautiful striations. I would like to accredit the 3KHz saw tooth to these striations, by deductive reasoning they most likely are causing the waveform. 
I'm going to do more tests, it's impossible for the camera to film the full speed of striations if they are actually around 3kHZ. I'm including a slow-motion video of the striations below. 
A fascinating phenomenon now becomes evident in the natural discharge characteristics of the plasma, that little sphere of neon plasma near the hot cathode filament. Each ionization event seems to start at the cathode, there's a space with no ionization, (or so I initially thought) Now I wonder, if it merely seems to be a dark zone, but is actually moving in striations so fast we can't see.
See the pictures and videos below. The coolest thing I first noticed, is the frequency of striations, and ionization events seem to be a function of the frequency of the initial ionization event at the cathode (eg: the little plasma ball). The frequency of free electrons ionizing neon atoms at the cathode is offset from the frequency that striations are each coming into contact with the anode (speculative 3kHz) which is very interesting. 
<iframe width="100%" height="400" src="https://www.youtube.com/embed/jIh0OSo7tZE?start=198" frameborder="0" allowfullscreen></iframe>

# Day 19 - 12/18
I definitively proved the 3KHz saw tooth is from plasma striations by method of photodiode. I reverse biased a photodiode at 10Vdc from a linear power supply with a 150-ohm resistor in order to amplify the signal. I made sure the power supply had no residual noise, (it didn't of course because it's a linear old-fashioned supply) I strapped the reversed biased diode to the GSH-1 in the middle of the glass envelope. I connected it to channel one of my oscilloscopes, and the anode (3kHz signal) to the external trigger input of the scope. What I found was exciting and proved what I had been theorizing all along. The signal from the photodiode closely resembles the 3KHz anode signal. (see below)

**Signal from photodiode**
![Waveform](/IMG_0973.jpeg)
![Waveform](/IMG_0974.jpeg)
![Waveform](/IMG_0978.jpeg)

**Signal from anode**
![Waveform](/Finished7.jpeg)

I messed around with the level, and found that the signals were completely in sync, both at 3kHz. 

# Day 20 - 12/23

I put together another identical photodiode, with a 150k resistor, reversed biased. Now I have one photodiode on the cathode of the tube, and one on the anode. This is my methodology to figure out whether the striations are moving or standing waves. Because channel 2 on my scope is broken, I plug one photodiode into the external trigger input, and the other into channel 1, so I can see if they are matching in phase and frequency. 

I found they are indeed both 3khz, but with slightly different wave forms which is interesting.

![Waveform](/Anodesignal.jpeg)
**Photodiode on anode** 

![Waveform](/Cathodesignal.jpeg)
**Photodiode on cathode**

Even though my cheap handheld scope says frequencies other than 3kHz sometimes, we can see in actuality it is 3kHz. Each peak makes up around 3 divisions, in this case being 100us each. 

These 3kHz signals are also in sync; I plugged one photodiode into the external trigger input on my scope and discovered them to match up perfectly. 

This means the striations are standing waves instead of moving; If they were moving waves, they wouldn't be in sync, but the same frequency I speculate. 

Even though they are standing waves, the shape of the waveform does shift and change towards the anode interestingly enough as can be seen from the previous photos. 

I also 3D printed a janky spectrometer, in order to confirm the gas makeup being only neon, the spectral lines seemed to check out and match typical neon emissions. 
![Waveform](/Spectrometer.jpeg)

# Day 21 - 12/28

I've been reading research on striations in argon plasma. I've decided to create a model in python to simulate plasma striations in the GSH-1.
(Ref.1) https://arxiv.org/pdf/2111.10941 
The article mentions many phenomena, namely how in uniform electrical fields (such as mine) striations are still present in gas discharge tubes. The striations are irregular and change from cathode to anode, just as mine do in my instrument. I'm working on a python model, to try and model my tube striations. To my surprise, hot and cold cathode produce the same results, which is interesting. One would assume the extra electrons boiled of the filament via thermionic emission to affect striations, due to a larger number of initial electrons, effecting Townsend discharge. 

The article also revealed more current equates to a more consistent electric field, and lack of striations, this is because of higher electron density. One would therefore assume, the additional electrons from the hot cathode would decrease frequency of striations, although the current produced by thermionic emission is probably quite negligible, hence the lack of effect.  

# Day 22 - 13/29/26

The model came out well, I started out with three models, with all of the same parameters except for time frame. See the parameters I set for the three simulations below. 
Electrode gap: 14 cm

Voltage across electrodes: 207 V

Emission Current: 93 mA

Pressure: 1 Torr

Tube Radius: 1 cm

Starting Electron Density: 1.5e10

Time Frame: 1 ms (1000us)

Bins per excitation level: 20

Cells: 140 (default) 

![100us](/Striation_simulation100us2.jpg)


![500us](/Striation_simulation500us.jpg)


![1000us](/Striation_simulation1ms.jpg)

The data shows some striking similarities and differences between the GSH-1 experiment and the model shown - the double peaked sawtooth is present in both the model, and anode signal, and photodiode signals. It's been a constant through every experiment despite the difference in frequency. The anode and photodiode signal tells us the striations are a 3kHz signal; the model tells us it's a 38-40kHz signal. 
I theorize something is speeding up the striations in the model. 
At 1 Torr, I am merely guessing the pressure of the GSH-1, I will experiment with other pressures to see what changes. In the paper (Ref.1).

In the model, we can see the negative glow as well as where the striations start, around 3 cm past the cathode. The model shows the striations to be moving waves, moving towards the cathode from the anode with highest density of electrons at the anode. This is very interesting.

Looking at the last simulation, the waveform for 1ms of electron density looks identical to 1ms of the anode waveform on an oscilloscope. 

# Day 23 - 1/1/27

I read in the article (Ref.1) that once the existence of metastable argon atoms was added to the simulation, the frequency of striations decreased by 100x. I decided to try it for myself and altered the model to contain metastable neon atoms. The frequency dropped to 8kHz, which is substantial. I theorize the frequency to be still sped up due to me guessing on certain variables such as pressure. 

See the updated model below. 

![8kHz model of striations](/Striationsimulation2.jpg)

New year, new scope. I recently made a substantial and worthwhile investment in a new oscilloscope; this enabled me to make some substantial discoveries.

I continued with the photodiode experiments, diode 1 is on the anode, the position remains constant throughout the experiment's entirety. Diode 2 slides up from the cathode in segments. 

Bottom trace is the constant, diode 1 on the anode. 
The top trace is diode 2, the one being moved up the tube. 

![Traces](/Striationsimulation2.jpg)
**At cathode, "purest node"**

![Traces](/Striationsimulation2.jpg)
**14cm from cathode (middle of the tube)**

![Traces](/Striationsimulation2.jpg)
**22cm from cathode (closer to anode)**

Dr. Helio Takai mentioned the first "sphere" or "node" at the cathode, to be the first - or "pure node" of striations. Where the striations start. We speculate the waveform is changing overtime as its proximity to the anode decreases. 
I believe this data proves this to be true. 

Next, I plugged the anode photodiode into the scope, as well as the speculated striation signal - coupled directly from the anode (300vdc). 
The photodiode trace is on the top, and direct anode signal on the bottom.

![Traces](/Striationsimulation2.jpg)

This is substantial, the signals are almost directly inverted. The explanation I believe is as follows. 
The more current flowing through the tube, results in more ionization taking place, and more light as emission. 
Therefore, light in higher amplitude of emission = more current. 
more current = less voltage, explaining the inverted anode signal in proportion to the photodiode signal. 



## Links. 

- [Source and files on GitHub](https://github.com/MaxwellMrks/Plasma-Entropy-Source-V.2)
- [Video of the tube running](https://youtu.be/s_igyPxpAmQ)

# CX Card Modification


This is a cross-wiki maintained doc.


## YouTube Video


[![CX-Card-Modification-Guide](https://img.youtube.com/vi/O8pYwFwY9VY/0.jpg)](https://www.youtube.com/watch?v=O8pYwFwY9VY)


## The Why & What


CX Cards are very cheep and flexible ADC chips as they can be modified for more sampling ability, signal filtering and connectors can be replaced and so on not only do they use standard parts but standard footprints for connectors and are also low cost enough to the point of not a high loss if mods fail badly.


## Example 


CX White Card With `C31 Removal Mod` / `BNC Mod` / `Crystal Mod`

<img src="assets/images/CX-Cards/CX-White-Front-Sony-ILCE-7RM3-2023.05.14-01.01.12.jpg"  width="400" height="">


CX White Card With `Cooling Mod` / `C31 Removal Mod` / `BNC Mod` / `External Clock Mod`

<img src="assets/images/Hardware/External-Clock-CX-Card/CX-White-Card-Heatsync-Jig-Horisontal-SMA-Jitterbug.jpg"  width="400" height=""><img src="assets/images/Hardware/External-Clock-CX-Card/CX-White-Card-Jig-Horisontal-SMA-Jitterbug.jpg"  width="400" height="">


## Clockgen Mod - External Clock


- Software Defined Crystal Rate
- Improved Signal to Noise 
- Hardware Synchronised Multi-Card Capture
- Hardware Synchronised Linear/Baseband Audio Capture

The most advanced mod available today, using an external crystal timing source we can have drift free capture with 2-4 CX Cards and audio feeds.

This allows duel channel video formats such as Betacam to be captured, or Video FM + HiFi FM + Linear for many other formats like VHS or Betamax.

Possible thanks to [cxadc-clock-generator-audio-adc](https://gitlab.com/wolfre/cxadc-clock-generator-audio-adc) By Rene Wolf

External crystal timing via 2 additional PCB boards, a Jig with an SMA and Mainboard has allowed for under 50USD multi card sync, using 2 or more CX Cards alongside a extra input for synchronised Linear/Reference audio capture also has a extra input for headswiching timing signals.


- [Raspberry Pi Pico](https://www.raspberrypi.com/products/raspberry-pi-pico/) as the interface and control board.

- [Adafruit Si5351A](https://www.adafruit.com/product/2045) for generating the shared clock source with 5 potential inputs.

- [PCM1802](https://www.ti.com/product/PCM1802) ADC for L/R input Linear/HiFi audio capture.

<img src="assets/images/Hardware/External-Clock-CX-Card/CX-Clock-Mainboard-Top.jpg" width="400" height="">
<img src="assets/images/Hardware/External-Clock-CX-Card/CX-Clock-Si5351A-Bottom.jpg" width="400" height="">
<img src="assets/images/Hardware/External-Clock-CX-Card/CX-Clock-PCM1802-Bottom.jpg" width="400" height="">



<img src="assets/images/Hardware/External-Clock-CX-Card/cxadc-clock-generator-audio-adc-mainboard-assembled-fully-sma-marked.jpg" width="400" height="">
<img src="assets/images/Hardware/External-Clock-CX-Card/CX-White-Card-Jig-Horisontal-SMA-Jitterbug.jpg" width="442" height="">

<img src="assets/images/Hardware/External-Clock-CX-Card/CX-White-Card-Heatsync-Jig-Horisontal-SMA-Jitterbug.jpg" width="442" height="">

Audio Inputs and Head switch Input is on a dedicated bracket you can 3D print or modify a off shelf one.

<img src="assets/images/Hardware/External-Clock-CX-Card/cxadc-clock-generator-audio-adc-pc-connections.png" width="400" height="">


## Clock Speed & Audio is controlled by a CLI application 


USB Connection to Pi Pico provides control and audio feed.

<img src="assets/images/Hardware/External-Clock-CX-Card/device-cxclock-alsamixer-debugmute.png" width="600" height="">

<img src="assets/images/Hardware/External-Clock-CX-Card/device-cxclock-alsamixer.png" width="600" height="">



# External Amplification



The CX chips have an internal digital gain amplifier, which if used, can generate unwanted self noise. To mitigate this, you may use an external amplifier to increase the amplitude before it gets to the card, this can also compensate for longer cabling if unavoidable.

An amplifier is an affordable way to negate the issue and is a soft mod (via SMA cables soldered internally or soldered directly to bulkheads mounted on your VCR) to the capture chain in most setups for tape formats, and can even be powered by a VCRs internal 5V or 12V connections.

The ADA4857 board also provides a way to better match the impedance of the test point and put less load on it. The cx card by default is designed around capturing composite video signals with stronger signal levels which is not optimal and the extra load on the vcr amplifier caused by this can also potentially lead to some distortion on the output or other issues. (Analog video transmission is designed around 75 ohm impedance load).

| (Current) [ADA4857](https://gitlab.com/wolfre/vhs-rf-amp-ada4857) Dual Channel Amplifier   | (Old) [AD8367](https://www.analog.com/media/en/technical-documentation/data-sheets/AD8367.pdf) AGC Amplifier               |
| ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| <img src="https://github.com/oyvindln/vhs-decode/wiki/assets/images/Hardware/AD8367-Amplifyer-Breakdown-v1.png" width="400" height=""> | <img src="https://github.com/oyvindln/vhs-decode/wiki/assets/images/Hardware/Analog-Devices-ADV8367-RMS-Sony-ILCE-6000-2023.03.08-21.19.49.JPG" width="400" height=""> |


## ADA4857


The dual channel ADA4857 IC based amplifier board is has been designed to work well with the high impedance output from the VCR head amplifiers, ideal for CX Card based setups with stock 75ohm termination providing fixed gain amplification.


> [!TIP]
> Do not use PCBway for less then 5 unit orders, you will pay 3 times more then KoFi for a single built amplifyer. 

Order Links: [ADA4857 KoFi](https://ko-fi.com/s/757bc4adbd) & [ADA4857 PCBway](https://www.pcbway.com/project/shareproject/ADA4857_Amplifyer_08b179d9.html)


## AD8367


> [!NOTE]
> The AD8367 is no longer recommended as the input termination is internal to the IC, making it hard to modify to suit and match impedance for a VCR and the default 200ohm is often not optimal on all decks, if having issues please use the ADA4857 instead.


> [!CAUTION]  
> The AD8367 boards are 3-5v range only if voltage is 6-12v+ a buck boost converter or regulator to lower the voltage will be required.
> Jumper configuration in automatic gain mode "AGC" is both pairs with jumpers as shown in image.

[AD8367 with Pot AliExpress Link](https://s.click.aliexpress.com/e/_DkNkmkT) / [4.5v AA Battery Holder](https://s.click.aliexpress.com/e/_DdvAVK3)



# C31 Removal


- Improved Signal to Noise

<img src="assets/images/CX-Cards/CX-Card-White-C31-Removed-Sony-ILCE-7RM3-2023.05.13-13.23.54.jpg"  width="400" height="">

C31 is a capacitor that bridges the VUMX0 / VMUX1 inputs this causes more issues then anything else and so should be removed by soldering iron or plyers 


# Crystal Mod


- Faster Sampling Rate
- Improved Signal to Noise

<img src="assets/images/CX-Cards/CX-White-Crystal-Sony-ILCE-7RM3-2023.05.13-13.23.26.jpg"  width="500" height="">

This is the act of replacing the stock crystal with a faster rate crystal, note this crystal needs to be a fundamental type 3rd overtone will sometimes work but at lower rates.

At stock the CX Cards use a `28.63636 Mhz` Crystal, this can be replaced with `40 Mhz` fairly easily.

The max the CX chips support is `48Mhz` to `54Mhz` (according to the datasheet and testing) though this is rare to work outside the CX23881 version of the chip.

[Generic 40mhz Fundamental](https://s.click.aliexpress.com/e/_DCCvw4L)

`ABRACON ABLS2-40.000MHZ-D4YF-T` [Digikey](https://www.digikey.co.uk/en/products/detail/abracon-llc/ABLS2-40-000MHZ-D4YF-T/2001514) / [Farnell](https://uk.farnell.com/abracon/abls2-40-000mhz-d4yf-t/crystal-40mhz-18pf-smd/dp/1885232) (can be sourced from most vendors)



## Cooling Mod


> [!NOTE]  
> This mod helps improve stability and lifespan of any parts, the cooler something runs the better.

<img src="assets/images/CX-Cards/CX-White-Card-Heatsync-Fan-Mod-Sony-ILCE-7RM3-2023.05.14-01.29.09.jpg"  width="400" height="">

With higher sample rates or just long duration capture more cooling may be required to keep the CX chip at a stable temperature.

Installation: 

- Clean top of CX Chip with 99.9% IPA
- Apply thermal pad or thermal paste.
- Ensure conductive heatsinks does not contact with any electronic components it's best to capton tape the heatsinks and or surrounding components.

- [Soldering Iron with Bevel/Chisel Tip, Flux, 60/40 Solder](https://github.com/oyvindln/vhs-decode/wiki/Hardware-Installation-Guide#helpful-videos-for-absolute-beginners)
- [40x40mm heat sync & fan](https://s.click.aliexpress.com/e/_Dl2d1Aj) 
- [Thermal Pad](https://s.click.aliexpress.com/e/_DkM0oAn) / [Thermal Paste](https://s.click.aliexpress.com/e/_DFBt7GX)
- [Silicone Glue](https://s.click.aliexpress.com/e/_DeHcwj1)


# BNC Mod 


<img src="assets/images/CX-Cards/CX-White-BNC-Mod-Sony-ILCE-7RM3-2023.05.13-13.47.03.jpg"  width="500" height="">
<img src="assets/images/CX-Cards/CX-White-Bracket-Sony-ILCE-7RM3-2023.05.14-01.03.15.jpg"  width="200" height="">

Blue cards come with BNCs but are not the most optimal cards, white cards come with RCA (both have S-Video or Y/C as well) as there is drop-in replacements available.

This requires de-soldering wicking & flush cutters, 

The stock metal bracket will also need expanding by 1-2mm.

A Dremel with an small sanding bit or and a cutting wheel, or fine metal file is required for this.

[Drop-In BNC Replacement](https://www.aliexpress.com/item/32872810479.html?)


# Conformal Coating Mod 


Conformal coating is a layer of insulation this can provide light signal proofing and water/corrosion and debris protection.


# LPF (Low Pass Filter) Mod - LaserDisc Users


By adjusting low pass filtering you can, get a softer or sharper look to images, this mainly applies to LD or LaserDiscs for capture however so tape users can mostly ignore this segment.

[Tony's Hardware Mod Wiki](https://github.com/tandersn/cxadc-hw-mod/wiki)


# Page End 

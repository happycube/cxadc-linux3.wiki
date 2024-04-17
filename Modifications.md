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


## External Clock Mod 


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


<img src="https://github.com/oyvindln/vhs-decode/wiki/assets/images/Hardware/Analog-Devices-ADV8367-RMS-Sony-ILCE-6000-2023.03.08-21.19.49.JPG" width="400" height="">

The Analog Devices AD8367 is todays go-to option as its small and low power enough to run internally inside a VCR for example.

[AD8367 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/AD8367.pdf) / [AliExpress Link](https://www.aliexpress.com/item/32860308324.html) / [4.5v AA Battery Holder](https://www.aliexpress.com/item/4001194487990.html) / [Wiki Setup Link](https://github.com/tandersn/cxadc-hw-mod/wiki/AD8367-RMS-Setup)

This is primary a soft mod as your just connecting an external amplifier, however you can adjust the physical board components for better handling this is a tinker and see thing.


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

The 40Mhz Crystal: [Generic 40mhz Fundamental](https://www.aliexpress.com/item/1005004606214571.html?) or `ABRACON ABLS2-40.000MHZ-D4YF-T` [Digikey](https://www.digikey.co.uk/en/products/detail/abracon-llc/ABLS2-40-000MHZ-D4YF-T/2001514) / [Farnell](https://uk.farnell.com/abracon/abls2-40-000mhz-d4yf-t/crystal-40mhz-18pf-smd/dp/1885232) (can be sorced from most vendors)


## Cooling Mod


<img src="assets/images/CX-Cards/CX-White-Card-Heatsync-Fan-Mod-Sony-ILCE-7RM3-2023.05.14-01.29.09.jpg"  width="400" height="">

With higher sample rates or just long duration capture more cooling to keep the CX chip at a stable temperature is required in some cases but best practice in all cases for heat generating silicon hardware. 

Installation: Clean top of CX Chip with 99.9% IPA, then apply thermal pad or thermal paste, ensure the heatsinks does not contact with any electronic components its best to capton tape the heatsinks and or surrounding components.

Requirements: [40mm heat sync & fan](https://www.aliexpress.com/item/32370780805.html?) / [Thermal Pad](https://www.aliexpress.com/item/33040781767.html?) / [Thermal Paste](https://www.aliexpress.com/item/1005004187630054.html?) / [Silicone Glue](https://www.aliexpress.com/item/4000959632758.html?) / [Kapton Tape](https://www.aliexpress.com/item/33036160119.html?)


# BNC Mod 


<img src="assets/images/CX-Cards/CX-White-BNC-Mod-Sony-ILCE-7RM3-2023.05.13-13.47.03.jpg"  width="500" height="">
<img src="assets/images/CX-Cards/CX-White-Bracket-Sony-ILCE-7RM3-2023.05.14-01.03.15.jpg"  width="200" height="">

Blue cards come with BNCs but are not the most optimal cards, white cards come with RCA (both have S-Video or Y/C as well) as there is drop-in replacements available.

This requires de-soldering wicking & flush cutters, 

The stock metal bracket will also need expanding by 1-2mm.

A Dremel with an small sanding bit or and a cutting wheel, or fine metal file is required for this.

[Drop-In BNC Replacement](https://www.aliexpress.com/item/32872810479.html?)


# Conformal Coating Mod 


Conformal coating is a layer of insulation this can provide light signal proofing and water/corrision and debris protection.


# LPF (Low Pass Filter) Mod


By adjusting low pass filtering you can, get a softer or sharper look to images, this mainly applys to LD or LaserDiscs for capture however so tape users can mostly ignore this segment.

[Tony's Hardware Mod Wiki](https://github.com/tandersn/cxadc-hw-mod/wiki)


# Page End 

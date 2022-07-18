There are many companies that used the CX2388x line of chips over the 2000s however with the advent of better hardware but massive old Stock chips today have been re-flowed and or taken from old stock to make the wildly available variants we have today.

**Note!** cx23885 and cx23888 are incompatible chips.

# S-Video Y Adapters

As the RF capture input on S-Video is normally tied to the Luminance or Y Pin & Y GND it's recommended to get or make a breakout cable if you wish to use this input however be wary of cheep "for CCTV" sellers with badly wired cables.

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/S-Video-Wireing-Diagram-Wikipedia.PNG)

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/S-Video-Male-BNC-Female.png)

# Dupont Pin Cables

For RF capture of devices some have standard pins such as LD Players

https://www.amazon.com/dp/B09VB9TS89/ - Dupont to Female BNC

https://www.amazon.com/dp/B09VBC7611/ - Dupont Male BNC

<<<<<<< HEAD
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/Dupont-Female-BNC.png)

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/Dupont-Male-BNC.png)
=======
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/Dupont-Female-BNC)

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/Dupont-Male-BNC)
>>>>>>> 9604a3ec7a7fc647a645cc6a183fe5a08ef77343

# Current PCIe Cards:

## CX White Card (RCA, S-Video)

https://www.aliexpress.com/item/1005003461248897.html

Conexant Chip: CX23883-39
PCIe 1x Bridge: ITE IT8893E 1228-FXA SC008B

The first "new variant" card that was found to have the ITE IT8893E 1228-FXA SC008B bridge chips that allowed for greater compatibility with older hardware, however in testing it was also found this card has the CX23883-39 chips due to a said version of the chip having less ability its thought that this factor is what has allowed these chips to provide a cleaner capture of RF signals from less hardware = less electrical self noise.

Picture Frout:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/CX-Card-White-Frount-Low-Res-2022.04.27-16.50.54.jpg)

Picture Back:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/CX-Card-White-Back-Low-Res-2022.04.27-16.54.07.jpg)


Tony's Notes:
[DD86 Discord Post](https://discord.com/channels/665557267189334046/782578245408653313/972013849345679390)

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Mods-&-Notes/White-Card-Board-Use.png)

(thanks to ali1234 for the base part of this image).

The white card has VMUX0 and VMUX1 circuits tied together.  this is going to produce poorer results with the RCA jack input, that is why i said with white card, use vmux2 and svideo breakout cable (if you aren't modding).  It has both sets of capacitors and terminators involved in the circuit.  

Image on the right side,  follow the red arrows from the RCA input, when you get to C53 note that just before that, is a trace that goes up to C31. When C31 is absent, this is a dead end and doesn't do anything (like on this green card).  When C31 is present, it adds the flow for all those other arrows back into the vmux0 circuit.  The extra termination and filter caps will bleed some signal and can cause more reflections.

If nothing else, white card should always have C31 removed and use VMUX1 if you aren't going to use VMUX2 exclusively.  The reason C31 is there, is because some software that the cards are designed to work with (like an ultrasound machine controlling software) are hard coded to use VMUX0 so they did this to enable compatibility with all cases.  

I find it is odd that they installed C58/L11/R25 though?!?!?!
(i suppose i should have used "cx chip" when describing where the caps go)

## CX Blue Card (BNC, BNC, S-Video)
https://www.aliexpress.com/item/4001286595482.html

Conexant Chip: CX23880-1
PCIe 1x Bridge:

The typical CX Blue card uses the CX23880-19 chips with the Asmedia PCI to PCIe bridge chipset, first found to use RF standard BNC connections and was considered the de-facto user convenient card but on some newer purchases, ITE bridges have been discovered.

Picture Frout:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/CX-Blue-High-Res-Front-Sony-ILCE-7RM3-2022.05.20-23.10.32.png)

Picture Back:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/CX-Blue-Back-High-Res-Sony-ILCE-7RM3-2022.05.20-22.52.59.png)

## CX Green Card (RCA, RCA, S-Video)

https://www.aliexpress.com/item/1005003092946304.html

Conexant Chip: CX23880-19
PCIe 1x Bridge: ITE IT8892E 1222-FXA NCEAAB

Picture Frout:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/WEB-CX-Green-Top-Ali1234-High-Res-vt600-top.png)

Picture Back:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/WEB-CX-Green-Back-Ali1234-High-Res-vt600-bottom.png)

Image Credit: Ali1234

## CX CX23800 (Blue Board, RCA, S-Video)

An 2022 Discovered Verient, with more tested needed and costing 2x more then most CX cards at the 60-75USD range these cards also have raw capture modes and are being tested so far with good results.

Conexant Chip: CX23800-117
PCIe 1x Bridge: ITE IT8892E 1228-FXA SC00AB

Note: These cards use the small form factor SMD XTAL OSC2 crystal typ

Front:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/cx25800-Front-Medium-Res.png)

Back:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/cx25800-Back-Low-Res.png)

# The CX PCI Cards

These are more complicated due to mass obsolescence of PCI hardware however name brand ones are easy to document.

## BlackBird PCI

Conexant Chip: CX23880-19

Picture Frout:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/Blackbird-PCI-Front-Low-Res.png)

Picture Back:
![](assets/images/CX-Cards/)

## WinFast DVT2000 H

Conexant Chip: CX23881-39

Picture Frout:
![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/WinFast-DVT2000H-Low-Res.jpg)

Picture Back:
![](assets/images/CX-Cards/)

## PixelView PlayTV Pro Ultra

Picture's

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/PixelView-PlayTV-Pro-Ultra-Low-Res.jpg)

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/CX-Cards/PixelView-PlayTV-Pro-Ultra-Low-Res2.jpg)

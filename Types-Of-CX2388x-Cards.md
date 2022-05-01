There are many companies that used the CX2388x line of chips over the 2000s however with the advent of better hardware but massive old Stock chips today have been re-flowed and or taken from old stock to make the wildly available variants we have today.

**Note!** cx23885 and cx23888 are incompatible chips.

# S-Video Y Adapters

As the RF capture input on S-Video is normally tied to the Luminance or Y Pin & Y GND it's recommended to get or make a breakout cable if you wish to use this input however be wary of cheep "for CCTV" sellers with badly wired cables.

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/S-Video-Wireing-Diagram-Wikipedia.PNG)

![](https://github.com/happycube/cxadc-linux3/wiki/assets/images/Cables/S-Video-Male-BNC-Female.png)

# Current PCIe Cards:

## CX White Card (RCA, S-Video)
https://www.aliexpress.com/item/1005003461248897.html

Conexant Chip: CX23883-39
PCIe 1x Bridge: ITE IT8893E 1228-FXA SC008B

The first "new variant" card that was found to have the ITE IT8893E 1228-FXA SC008B bridge chips that allowed for greater compatibility with older hardware, however in testing it was also found this card has the CX23883-39 chips due to a said version of the chip having less ability its thought that this factor is what has allowed these chips to provide a cleaner capture of RF signals from less hardware = less electrical self noise.

Picture Frout:
![](assets/images/CX-Cards/CX-Card-White-Frount-Low-Res-2022.04.27-16.50.54.jpg)

Picture Back:
![](assets/images/CX-Cards/CX-Card-White-Back-Low-Res-2022.04.27-16.54.07.jpg)

## CX Blue Card (BNC, BNC, S-Video)
https://www.aliexpress.com/item/4001286595482.html

Conexant Chip: CX23880-1
PCIe 1x Bridge:

The typical CX Blue card uses the CX23880-19 chips with the Asmedia PCI to PCIe bridge chipset, first found to use RF standard BNC connections and was considered the de-facto user convenient card but on some newer purchases, ITE bridges have been discovered.

Picture Frout:
![](assets/images/CX-Cards/)

Picture Back:
![](assets/images/CX-Cards/)

## CX Green Card (RCA, RCA, S-Video)

https://www.aliexpress.com/item/1005003092946304.html

Conexant Chip: CX23880-19
PCIe 1x Bridge:

Picture Frout:
![](assets/images/CX-Cards/)

Picture Back:
![](assets/images/CX-Cards/)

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

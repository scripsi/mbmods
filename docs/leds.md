# LEDs

## Background

Moth traps have traditionally used various forms of high-power incandescent, vapour or fluorescent bulbs which usually emit broad-spectrum light in the visible and near-ultraviolet wavelengths. These prove very effective at attracting a wide range of moth species, but the high power usage of these bulbs means that they require a high-voltage continuous power supply or a substantial battery to run uninterrupted overnight.

Light emitting diodes (LEDs) offer energy-efficient, high-brightness light output in a small package, so they have the potential to improve on the traditional bulbs used in moth-trapping and monitoring. However, LEDs are available in a bewildering variety of powers, wavelengths and physical formats, so it is important to select the most effective part(s) for use as moth attractors.

## LepiLED

[LepiLED](https://www.gunnarbrehm.de/en/lepi-led) is a commercial product costing around 400 EUR which is designed specifically for use as a moth attractor, and which is described in a [paper](https://doi.org/10.3897/nl.40.11887) by its inventor, Dr Gunnar Brehm. It uses several carefully selected high-power LEDs in a waterproof, heat-dissipating enclosure and runs from a low-voltage DC power supply (eg USB powerbank). The LEDs in the LepiLED are configured as follows:

| Qty  | Colour      | Wavelength/colour temperature |
| ---- | ----------- | ----------------------------- |
| 4    | Ultraviolet | 360 nm                        |
| 2    | Blue        | 430 nm                        |
| 1    | Green       | 520 nm                        |
| 1    | Cool white  | ~6000 K                       |

The wavelengths of the single colour LEDs were chosen based primarily on a [study](https://journals.biologists.com/jeb/article/209/5/789/16683/Crepuscular-and-nocturnal-illumination-and-its) of the sensitivity of light receptors in a single hawkmoth species. The white LED was presumably added as a "catch-all", emitting a broad spectrum of visible light. Subsequent studies by Dr Brehm have shown that even though their eyes are sensitive to green light, moths are preferentially attracted to the ultraviolet and blue frequencies. The LepiLED has since been redesigned to be switchable to an ultraviolet-only mode if required.

## Mothbeam

Mothbeam has been developed as part of the [Mothbox](https://mothbox.org) project to be a low-cost attractor for use either in the Mothbox itself or standalone. The original design was developed in collaboration with [LabLab](https://lablab.eu/). It consists of a bare circuit board with three high-power surface mount 3535 LEDs, control components and a connector for a regulated 12V supply. The forward current through the LEDs is controlled by a linear constant current regulator circuit. Switches allow different forward currents to be selected, from a minimum of 10mA to a maximum of 450mA. 

### Mothbeam (visible light)

The current version (v5.0.3) of the visible light Mothbeam schematics use the following LEDs connected in series:

| Colour                 | LCSC part | Mfr Part                                                     | I _f_ (max) | V _f_ (350mA) | Viewing Angle |
| ---------------------- | --------- | ------------------------------------------------------------ | ----------- | ------------- | ------------- |
| **Blue** (450nm)       | C19185871 | [JNJ-LEJB0111W60](https://www.lcsc.com/datasheet/C19185871.pdf) | 500mA       | 2.8V          | 60 deg        |
| **Green** (520nm)      | C19185875 | [JNJ-LEHG0113W120](https://www.lcsc.com/datasheet/C19185875.pdf) | 1000mA      | 3.2V          | 120 deg       |
| **White** (5500-7000K) | C19185868 | [JNJ-LEJW0113W30](https://www.lcsc.com/datasheet/C19185868.pdf) | 700mA       | 3.0V          | 30 deg        |

Although all three LEDs are sourced from the same manufacturer (JNJ Optoelectronics) their specifications vary significantly in maximum allowable forward current [I _f_ (max)] and forward Voltage [V _f_]. This is due to differences in the electrical and light-emitting characteristics of the various compounds used in manufacturing the different colour LEDs, which can't easily be altered or standardised. The chosen parts also have very different viewing angles.

Mixing different types of LED connected in series is not generally recommended. When connected in series and driven with a given forward current, as they are on the Mothbeam, the three different LEDs will have different power draws and will vary significantly in light output. 

The datasheet for the white LED does not provide an emission spectrum, but similar cool white LEDs tend to have a high maximum emission peak in blue wavelengths (around 450nm). This effectively makes the blue LED on the Mothbeam redundant, while the green LED may be less important for attracting moths in any case.

A simpler design of visible light Mothbeam could just use three of the same white LEDs. This would eliminate the problems of mis-matched components and make the light output more consistent. In this case, it may be better to use a part with a wider view-angle [ C19185881 - [JNJ-LEJW0113W120](https://www.lcsc.com/datasheet/C19185881.pdf) ].

### Mothbeam (UV)

The current version (v5.0.3) of the UV light Mothbeam schematics use the following LEDs connected in series:

| Colour                 | LCSC part | Mfr Part                                                     | I _f_ (max) | V _f_ (350mA) | Viewing Angle |
| ---------------------- | --------- | ------------------------------------------------------------ | ----------- | ------------- | ------------- |
| **UV** (365nm)         | C2833504 | [M3535N1UVS8U12-365](https://www.lcsc.com/datasheet/C2833504.pdf) | 1000mA       | 3.2V          | 120 deg        |
| **UV** (395nm)      | C2833576 | [M3535N1UVS8U12-395](https://www.lcsc.com/datasheet/C2833576.pdf) | 1000mA      | 3.2V          | 120 deg       |
| **UV** (405nm) | C2833578 | [M3535N1UVS8U12-405](https://www.lcsc.com/datasheet/C2833578.pdf) | 1000mA       | 3.2V          | 120 deg        |

All three LEDs have the same forward voltage and maximum forward current, so there should be no problem with operating them in series. UV LEDs can have a relatively short lifespan when operated at full power, but the Mothbeam's maximum current of 450mA is well below the I _f_ (max) of 1000mA, so the LEDs should last well. The peak emission wavelengths of the 395nm and 405nm LEDs are very close together and their emission spectra will partly overlap, so it may be better to substitute the 395nm LED with a 385nm part [ C2833574 - [M3535N1UVS8U12-385nm](https://www.lcsc.com/datasheet/C2833574.pdf) ] to achieve a better spread of UV wavelengths.

### Mothbeam electrical design

The circuit for the Mothbeam uses three [BCR421UW6](https://www.lcsc.com/datasheet/C194382.pdf) linear constant current regulators. These take the 12V supplied by the Mothbox and reduce the voltage to a level where the three LEDs connected in series draw a fixed forward current. The regulators protect the LEDs from being damaged by excessive current, and allow the selection of different power usage/brightness levels. The forward current is set by resistors attached to the R(EXT) pin of each regulator, and switches on the Mothbeam allow selection of different currents by enabling one or more regulators in parallel.

The three regulators are the most expensive parts on the Mothbeam, when ordered through JLCPCB. The specified part in the current version (v5.0.3) of the Mothbeam is a BCR421UW6-7, LCSC part number [C194382](https://www.lcsc.com/product-detail/C194382.html) at a cost of $1.33 each. A cheaper alternative is the BCR421UW6Q-7 (note the extra "Q"), LCSC part number [C154739](https://www.lcsc.com/product-detail/C154739.html) at a cost of $0.90 each, saving more than $1 per Mothbeam at time of writing.

At a nominal 350mA forward current the visible light Mothbeam's three LEDs will have a combined forward voltage of 9V, while for the UV version it will be 9.6V. The regulators require a minimum of 1.4V supply remaining after the forward voltage drop across the LEDs. For the 12V supply from the Mothbox, that leaves a maximum 10.6V combined forward voltage across the three LEDs, which gives sufficient headroom while remaining reasonably efficient. If using the Mothbeam standalone, it will be important to ensure that the supply voltage doesn't drop below about 11V to maintain brightness.

------

## Changelog

- 20261119 - First version

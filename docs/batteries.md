# Notes on batteries

## Specified battery

The Mothbox design incorporates the battery into the case to make a self-contained unit with a runtime of about 18 hours with standard settings. The specified battery is a [TalentCell PB120B1](https://talentcell.com/lithium-ion-battery/12v/pb120b1.html) Li-ion unit which has the following features:

- 12 V Lithium-Ion battery capacity: 38400mAh at 3.7V, or 142.08Wh
- Input 12.6 V 2 A, using dedicated external charger
- Output 9-12.6 V (depending on charge level) 6 A Max
- Additional 5 V USB-A output 2.4 A Max
- On-Off switch
- Separate charging and output ports DC5521
- Dimensions: L 160mm x W 82mm x H 47.2 mm

In case this is unavailable, there is a recommend alternative: the [TalentCell PB240B1](https://talentcell.com/lithium-ion-battery/24v/pb240b1.html) with a 12/24V output and a capacity of 42980mAh at 3.63V, or 156Wh. Unfortunately, neither recommended model appears to be easily available in the UK. The nearest equivalent is the [TalentCell YB1208300-USB](https://talentcell.com/lithium-ion-battery/12v/yb1208300-usb.html), which is a 12V battery with a lower capacity of 8300mAh at 11.1V, or 99Wh , which is available through Amazon UK at a cost of £77 (June 2025). All these batteries offer a large capacity and useful outputs in very compact form factor, but given the supply issues in the UK, I'd like to consider alternatives.

## LiFePo4 battery alternative

There are [recent instructions](https://mothbox.org/docs/building/mothbox_pro/v5.0.6/battery/#experimental-dual-battery-setup) for using two Talentcell PC040102-60 LiFePo4 batteries - which **are** available in the UK - but connections and charging are more complicated, and the runtime is still lower. This option is currently listed as "experimental". 

My suggestion is to use an external battery instead. A possible option is an external **12 V 12 Ah LiFePo4 leisure battery**. There are several different makes and models of these available in the UK, but they are generally designed to be drop-in replacements for the sealed lead-acid batteries used in things like motorised golf-caddies, mobility scooters and powered ride-on toys. As such, they all tend to have approximately the same design and dimensions, which, for a 12 Ah version are:

- Dimensions: L 150mm x W 100mm x H 100mm approx.
- Capacity: 153.6 Wh
- Spade-type (F2) connectors
- Waterproof hard plastic shell
- Weight: 1.5 Kg

Examples models are:

- [TGHY 12 V 12 Ah LiFePo4 battery](https://www.amazon.co.uk/TGHY-LiFePO4-Battery-Replacement-Emergency/dp/B0F1CV7PKW)
- [DC House 12 V 12 Ah LiFePo4 battery](https://uk.dchousepower.com/products/12v-12ah-deep-cycle-lifepo4-lithium-battery)

Higher capacity options are also available.

### Understanding battery types and voltages

Batteries come in many different guises, but fundamentally they all convert the energy from a chemical reaction into electrical energy that flows round a circuit. The exact behaviour of a battery will depend on its chemistry. Among rechargeable batteries, common types include **Lead-Acid** (PbSO4), **Nickel-Cadmium** (NiCad), **Nickel-Metal-Hydride** (NiMH), **Lithium Polymer** (LiPo), **Lithium Ion** (Li-ion), and **Lithium Iron Phosphate** (LiFePo4).

I'm mainly interested in the last two, Li-ion and LiFePo4, for their easy availability and high energy density. Standard **Li-ion batteries can be dangerous** if they are physically damaged or incorrectly charged/discharged, with thermal runaway leading to serious fires or explosions. **LiFePo4 batteries are inherently safer** because their chemistry resists thermal runaway, making battery fires much less likely, and as an additional benefit can also manage many more full charge/discharge cycles, giving a longer lifespan. The only downsides of LiFePo4 batteries are a slightly lower energy density, and more limited available formats (size, shape, capacity).

Batteries are usually made up of multiple, standard **cells** that have a set voltage determined by their chemistry, and a capacity determined by their size. To get a battery with a higher voltage, you connect several cells together in series, while to get a higher capacity you connect cells in parallel. Combining many cells with parallel _and_ series connections gives a battery with higher voltage and capacity. A lot of Chinese battery suppliers refer to the number of **strings (S)**, which is the number of cells connected in series, so, for example, a "3S" battery has three cells connected in series to give three times the voltage of a single cell.

The **voltage** of battery cells varies according to how much a charge they contain. A fully-charged cell will have a higher voltage than a nearly empty one. Cells are usually specified with a **nominal voltage** that is an average over its normal range of charge. If a cell is discharged too far, then it can become permanently damaged, so a minimum safe discharge voltage is usually specified for the cell. When charging the cells, the voltage of the charging circuit must be higher than that of the cell, and there is usually a safe maximum **charging voltage** that can be applied. Better quality batteries will have a **battery management system (BMS)** that will protect the cells by automatically disconnecting them when they reach their minimum voltage, and by preventing overcharging. 

Put all this information together, and you will quickly realise that a battery with a specified voltage of, say, 12 Volts, will actually have a range of voltages that you need to be aware of! The following table shows these voltages for common versions of Li-ion and LiFePo4 "12V" batteries:

|                                             | Li-ion 12V battery | LiFePo4    |
| ------------------------------------------- | ------------------ | ---------- |
| **Battery nominal voltage**                 | **11.1 V**         | **12.8 V** |
| **Battery max charging voltage**            | **12.6 V**         | **14.6 V** |
| Cell nominal voltage                        | 3.7 V              | 3.2 V      |
| Number of cells in series                   | 3                  | 4          |
| Number of strings                           | 3S                 | 4S         |
| Battery voltage at different charge states: |                    |            |
| 100%                                        | 12.6 V             | 13.6 V     |
| 80%                                         | 11.7 V             | 13.3 V     |
| 50%                                         | 10.8 V             | 13.0 V     |
| 20%                                         | 9.6 V              | 12.8 V     |
| 0%                                          | 7.5 V              | 10 V       |

This is why the design of the Mothbox includes a fairly chunky voltage regulator, which takes that variable voltage from the battery and converts it to a steady 12V output for the electronics and LED lights.

### Understanding battery capacity measurements

Comparing batteries can be a nightmare because of all the different ways in which their capacity can be shown. **Battery capacity** is usually quoted in Amp hours (**Ah**) - literally the amount of current draw, in Amps, that will drain the battery from full to empty in exactly one hour. Manufacturers will often try to make the numbers look more impressive by quoting milliAmp hours (**mAh**) instead - just divide by 1000 to get the number of Amp hours.

However, this isn't the whole story. To calculate the total energy stored by the battery, you also need to know the voltage at which the Ah measurement was made. Multiply the Amp hours by the voltage and you get the number of Watt hours (**Wh**) - the continuous power output in Watts that will drain the battery from full to empty in exactly one hour, which is a much more useful measure.

Unfortunately, many manufacturers don't quote capacity in Wh and neither do they quote the voltage at which an Ah (or mAh) measurement was made. This is especially true of USB power banks, for example. If it is labelled as a Lithium Ion (Lion) or Lithium Polymer (LiPo) battery you should normally assume that the voltage is 3.7 V, which is the nominal voltage of a Lithium cell. The number of Wh will therefore be:

  **Capacity in Wh = battery capacity in Ah** (or mAh / 1000) **x 3.7** (or the battery voltage if quoted)

Once you know the capacity of the battery in Wh, you can easily estimate the number of hours it will last for a given power draw in Watts (which is probably what you really want to know):

  **Run time in hours = battery capacity in Wh / device power draw in W**

**When comparing batteries, always look for, or calculate, the capacity in Wh** and then you will know which battery will last longer!

### Why not USB power banks?

USB power banks are ubiquitous, available in a huge variety of capacities and, with USB C Power Delivery (PD) and Programmable Power Supply (PPS) protocols, they can supply a wide range of voltages at high powers. Power banks are easy to use, easy to charge, and cheap to buy, so why aren't they the best fit for this project?

1. USB power banks are usually Li-ion, not LiFePo4, so are inherently less safe.
1. Despite impressive-sounding mAh figures, they usually have fairly low capacities in terms of Wh.
1. On larger capacity models (sometimes called portable power stations), you are often paying for additional ports and features that you don't need.
1. They don't handle small power draws well.

The last point is really the killer. The Mothbox has a very low power sleep state, from which it wakes up occasionally to sample data. The vast majority of USB power banks will disconnect their charging ports once the power draw from the connected device falls below a certain level for a given (usually very short) time. Even ones which allow you to press a button to keep them awake (eg Anker) will then only supply a standard 5 V (no higher voltages using PD or PPS) and will _still_ turn themselves off after a few hours of low current draw.

------

## Changelog

- 20261208 - First version

Xiegu GSOC teardown
This device is marketed as a "Universal" controller and data terminal. Let's see how universal it is.

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Right_Endcap.jpg)
Fig 1: Outer shell, right endcap. Unless noted, all fasteners require a 2mm hex driver.

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Right_Endcap_Removed.jpg)
Fig 2: Peeking inside right endcap.

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Left_Endcap.jpg)
Fig 3: Outer shell, left endcap.

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Left_Endcap_Removed.jpg)
Fig 4: Peeking inside left endcap. Careful. With endcaps off, the entire back panel can easily come away.

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Back_Panel.jpg)
Fig 5: Back side. The entire back face hinges open (held only by the warranty sticker.)

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Back_Board.jpg)
Fig 6: Revealing the backside interface board.

The area around the rectangular yellow transformer, which seems to be a switching power supply, has markings and clips for an RF shield, though none present.

**IMPORTANT NOTE:** the indicated fastener (upper left) can NOT be removed from this side--there is an inaccessible nut holding it in place. In general, if a hex bolt seems too difficult to turn, look for another way in.

Visible silicon:
* Cirrus Logic [CS4272](https://www.cirrus.com/products/cs4272/) 28-pin SSOP - 24-Bit, 192 kHz Stereo Codec
* [5351](https://cdn-shop.adafruit.com/datasheets/Si5351.pdf) popular RF clock generator
* N5532 low noise op amp
* LM386 audio amplifier near speaker connector
* 4925D power mosfet
* LTGKR LT3999 DC/DC driver
* 4075-2 A#846 3288 ultra low noise amplifier
* 5066 J8657 maybe RF power module?

Topmost relay has visible burn marks? Maybe flux?

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Front_Panel_Removed.jpg)
Fig 7: Behind the front panel

Pull off both of the nested knobs on the front panel, and with 4 more 2mm hex screws removed from the top and bottom faces, the front panel will pull away. Disconnect the (extremely nice!) custom rotary encoder attached to the front panel, and put the whole panel aside.

Remove 3 2mm hex screws from nearby the rotary encoder, and 2 1.5mm hex screws on the opposite end of the board. I removed the front facing ones, leaving the back ones in tact. Note that along the bottom are two very fragile flat flex connectors for the LCD and touchscreen. Take care not to tear these.

The front and back boards are held together with a 2x25 connector, that requires a significant amount of force to separate. Carefully pull the two boards apart, being careful not to bend the pins.

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Front_Board.jpg)
Fig 8: Backside of the front board

There is a bodge on the smaller ribbon cable/flex PCB for the touchscreen.

Immediately visible silicon:
* STM32 F103C8T6 Cortex M3 microcontroller
* GT811 inside smaller Flex PCB - touch screen controller
* PCF8563 real time clock

The central castellated board is identified in boot messages as a Cubieboard2, perhaps an analogue to the Raspberry Pi "compute module". Note the unpopulated RF connectors. Even if this board supports wifi, there are no antennas to be seen. (Not that they'd work well inside a metal box.)

And wow, that's a CR1220 lithium battery buried all the way inside here.

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Cubieboard2.jpg)
Fig 9: Cubieboard2

In situ, the shield (with original fingerprints) was already partially off. If this is common outcome of the manufacturing process, it might help explain some of the RF spurs users have reported.

Visible silicon:
* Allwinner A20 dual core Cortex A7 + GPU
* 2x Skhyinx [H5TQ4G63CFR](https://www.skhynix.com/eolproducts.view.do?pronm=DDR3+SDRAM&srnm=H5TQ4G63CFR&rk=19&rc=consumer) (NWMGU501HN) SDRAM DDR3 each 4Gib (gigabit) for a total of 1GiB (gigabyte) RAM
* FORESEE [NCEMAM6G-08G](http://www.kindlehk.com/updatefile/file/20190411083442_47476.pdf) eMMC (basically flash) storage -- this appears to be 8GiB (gigabytes)
* AXP209 power management
* metal can AP6210 -- an apparently unused Wifi + Bluetooth module

![](https://raw.githubusercontent.com/mdubinko/gsoc-contrib/main/teardown/Back_Board_Opposite.jpg)
Fig 10: For completeness, the opposite side of the back board, freed from the metal chassis.

No idea what kind of trauma was inflicted on those solder connections for the DB9 connector...

Call to action: help me write new firmware for this project. Contact me!


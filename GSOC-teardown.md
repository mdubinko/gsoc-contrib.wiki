Xiegu GSOC teardown
This device is marketed as a "Universal" controller and data terminal. Let's see how universal it is.


Outer shell, right side. 2mm hex driver needed. Nearly all visible fasteners are 2mm.



Peeking inside right side.



Outer shell, left side.



Peeking inside left side. Careful. With endcaps off, the entire back panel can easily come away.



Back side. The entire back face hinges open (held only by the warranty sticker.)



Revealing the backside interface board. The area around the rectangular yellow transformer has markings and clips for an RF shield, though none present.
IMPORTANT NOTE: the indicated fastener can NOT be removed from this side--there is a nut holding it in place. 
Visible silicon:
* Cirrus Logic CS4272 28-pin - 24-Bit, 192 kHz Stereo Codec
* N5532 low noise op amp
* LM386 audio amplifier near speaker connector
* 4925D mosfet
* LTGKR LT3999 DC/DC driver
* 4075-2 A#846 3288 ultra low noise amplifier
* 5066 J8657 maybe RF power module?
Topmost relay has visible burn marks? Maybe flux?


Pull off both of the nested knobs on the front panel, and with 4 more 2mm allen screws removed from the top and bottom faces, the front panel will pull away. Disconnect the (extremely nice!) custom rotary encoder attached to the front panel, and put the whole panel aside.

Remove 3 2mm allen screws from nearby the rotary encoder, and 2 1.5mm allen screws on the opposite end of the board. I removed the front facing ones, leaving the back ones in tact. Note that along the bottom are two very fragile flat flex connectors for the LCD and touchscreen. Take care not to tear these.

The front and back boards are held together with a 2x25 connector, that requires a significant amount of force to separate. Carefully pull the two boards apart, being careful not to bend the pins.


The backside of the front board looks like this. There is a bodge on the smaller ribbon cable/flex PCB for the touchscreen.

Immediately visible silicon:
* STM32 F103C8T6 Cortex M3 microcontroller
* GT811 inside smaller Flex PCB - touch screen controller
* PCF8563 real time clock

The central castellated board is identified in boot messages as a Cubieboard2, perhaps an analogue to the Raspberry Pi "compute module". Note the unpopulated RF connectors. Even if this board supports wifi, there are no antennas to be seen. (Not that they'd work well inside a metal box.)
And wow, that's a CR1220 lithium battery buried all the way inside here.


In situ, the shield (with original fingerprints) was already partially off. If this is common, it might help explain some of the RF spurs users have reported. Anyway, the main mainboard looks like this.

Visible silicon:
* Allwinner A20 dual core Cortex A7 + GPU
* 2x Skyhinx H5TQ4G63CFR- (NWMGU501HN) SDRAM
* FORESEE NCEMAM6G-08G EMMC (basically flash) storage
* AXP209 power management
* metal can AP6210 -- an apparently unused Wifi + Bluetooth module

[TODO: check in images and link here]

Notes and observations for interacting with the GSOC UI. The [devicetree](https://github.com/mdubinko/gsoc-contrib/blob/main/hwspec/devicetree.dts) is a good guide to much of this.


Front panel buttons

Interfaced via LRADC (Low rate Analog/Digital converter)

https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/input/allwinner%2Csun4i-a10-lradc-keys.yaml

Buttons:

    button-191 {
        label = "Volume Up";
        linux,code = <0x73>;
        channel = <0x00>;
        voltage = <0x2eb2a>;
    };
    button-392 {
        label = "Volume Down";
        linux,code = <0x72>;
        channel = <0x00>;
        voltage = <0x5fdc4>;
    };
    button-601 {
        label = "Menu";
        linux,code = <0x8b>;
        channel = <0x00>;
        voltage = <0x92c3f>;
    };
    button-795 {
        label = "Search";
        linux,code = <0xd9>;
        channel = <0x00>;
        voltage = <0xc21d2>;
    };
    button-987 {
        label = "Home";
        linux,code = <0xac>;
        channel = <0x00>;
        voltage = <0xf10fb>;
    };
    button-1184 {
        label = "Esc";
        linux,code = <0x01>;
        channel = <0x00>;
        voltage = <0x1213a6>;
    };
    button-1398 {
        label = "Enter";
        linux,code = <0x1c>;
        channel = <0x00>;
        voltage = <0x155814>;
    };




Si5351 Clock generator

https://github.com/torvalds/linux/blob/master/Documentation/devicetree/bindings/clock/silabs%2Csi5351.txt


Cirrus sound card

TODO

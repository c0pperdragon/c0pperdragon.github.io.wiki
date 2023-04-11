# VIC-II-dizer
The VIC-II-dizer is a small modification board for the C64 home computer. It can be easily (without soldering) installed by putting it between the VIC-II and its socket and connecting the output to the existing RF jack. Using a compatible upscaler (the RGBtoHDMI for a start), you get pixel-perfect HDMI. 

![screenshot](https://user-images.githubusercontent.com/10912724/231163595-7745b6bf-0eb2-434b-89b9-dbd3c8b3a400.jpg)

## Compatibility
Starting with revision 2 of the board, the FPGA can auto-detect all variants of the VIC-II with the exception of the very early and rare 6567R56A. For this specific chip, a dedicated firmware needs to be flashed onto the mod board. Otherwise it should work out of the box, even for some exotic 50Hz NTSC variants.

## Installation
The mod kit contains the FPGA board and a cable to wire it to the RF output jack. 

![modkit](https://user-images.githubusercontent.com/10912724/230657831-5d7f3331-db95-483d-914a-78ca8bb88fc2.jpg)

## Wiring up the RGBtoHDMI
To further connect the RF output port to the RGBtoHDMI, you need the adapter cable that converts RCA to 6-pin female IDC necessary for the RGBtoHDMI analog input. Note that pre-existing RCA adapter cables will not work, as this new one has the input signal connected to both the G and the SYNC pins. This is needed to allow the RGBtoHDMI to distinguish between 4 luma levels. In contrast it is perfectly OK to use this new cable for other mono computers, as there the SYNC input is ignored anyway.

![lumacode_cable](https://user-images.githubusercontent.com/10912724/230657971-31974b34-f0a3-4be8-a695-9c606a44999f.jpg)

More details on the RGBtoHDMI project itself can be found at: https://github.com/hoglet67/RGBtoHDMI/wiki

## Theory of operation

The mod board passively listens to the digital data that is transfered between the VIC-II and the other components of the C64. From this digital information, an FPGA can reconstruct the exact pixel colors that the VIC-II is intended to display. The colors are then encoded in a specific form into a single signal on its output pin. This pin can be connected to the upscaler through suitable cabling. Ideally, you would re-purpose the largely obsolete RF jack for this.

## Details on color encoding

When connecting the new "lumacode" signal to a normal composite or mono video monitor or TV, you will get something like this picture:

![grayscale](https://user-images.githubusercontent.com/10912724/230583460-5b364f51-a6ea-40a4-9d19-10701750f75b.jpg)

Here you can see that for every C64 pixel, the lumacode signal contains two half-pixels each with one of 4 possible brightness levels. The combination of two pixels give 16 possibilities for all 16 possible colors of the C64. I have defined the mapping in a way that the total average brightness of both sub-pixels somehow approximates the brightness of the original C64 color. 

first half-pixel | second half-pixel | C64 color | color name | average luminance
-- | -- | -- | -- | --
0 | 0 | 0 | black | 0
0 | 1 | 6 | blue | 0,166666667
0 | 2 | 2 | red | 0,333333333
0 | 3 | 4 | purple | 0,5
1 | 0 | 9 | brown | 0,166666667
1 | 1 | 11 | dark gray | 0,333333333
1 | 2 | 12 | medium gray | 0,5
1 | 3 | 3 | cyan | 0,666666667
2 | 0 | 8 | orange | 0,333333333
2 | 1 | 14 | light blue | 0,5
2 | 2 | 15 | light gray | 0,666666667
2 | 3 | 7 | yellow | 0,833333333
3 | 0 | 5 | green | 0,5
3 | 1 | 10 | ligh red | 0,666666667
3 | 2 | 13 | light green | 0,833333333
3 | 3 | 1 | white | 1

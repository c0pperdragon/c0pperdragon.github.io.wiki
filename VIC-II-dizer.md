# VIC-II-dizer
The VIC-II-dizer is a small modification board for the C64 home computer. It can be easily installed by putting it between the VIC-II and its socket and connecting the output to the existing RF jack. Using a compatible upscaler (the RGBtoHDMI for a start), you get pixel-perfect HDMI out. 

![image](https://user-images.githubusercontent.com/10912724/230587986-72ddf378-52f6-41bf-8db1-cbdefe570ede.png)

## Theory of operation
The mod board passively listens to the digital data that is transfered between the VIC-II and the other components of the C64. From this digital information, an FPGA can reconstruct the exact pixel colors that the VIC-II is intended to display. The colors are then encoded in a specific form into a single signal on its output pin. This pin can be connected to the upscaler through suitable cabling. Ideally, you would re-purpose the largely obsolete RF jack for this.

## Compatibility
Starting with revision 2 of the board, the FPGA can auto-detect all variants of the VIC-II with the exception of the very early and rare 6567R56A. For this specific chip, a dedicated firmware needs to be flashed onto the mod board. Otherwise it should work out of the box, even for some exotic 50Hz NTSC variants.

## Installation
The mod kit contains the FPGA board and a cable to wire it to the RF output jack. 

![modkit](https://user-images.githubusercontent.com/10912724/230657831-5d7f3331-db95-483d-914a-78ca8bb88fc2.jpg)

## Wiring up the RGBtoHDMI
To further connect the RF output port to the RGBtoHDMI, you need the adapter cable that converts RCA to 6-pin female IDC necessary for the RGBtoHDMI analog input. Note that pre-existing RCA adapter cables will not work, as this new one has the input signal connected to both the G and the SYNC pins. This is needed to allow the RGBtoHDMI to distinguish between 4 luma levels. In contrast it is perfectly OK to use this new cable for other mono computers, as there the SYNC input is ignored anyway.

![lumacode_cable](https://user-images.githubusercontent.com/10912724/230657971-31974b34-f0a3-4be8-a695-9c606a44999f.jpg)

## Details on color encoding
When connecting the new "lumacode" signal to a normal composite or mono video monitor or TV, you will get something like this picture:

![grayscale](https://user-images.githubusercontent.com/10912724/230583460-5b364f51-a6ea-40a4-9d19-10701750f75b.jpg)

Here you can see that for every C64 pixel, the lumacode signal contains two half-pixels each with one of 4 possible brightness levels. The combination of two pixels give 16 possibilities for all 16 possible colors of the C64. I have defined the mapping in a way that the total average brightness of both sub-pixels somehow approximates the brightness of the original C64 color. 


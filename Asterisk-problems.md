## Problem
**chan_mobile.c:4332 mbl_load_adapter: Skipping adapter pabx. Voice setting must be 0x0060 - see 'man hciconfig' for details.**
**Solution**
* hciconfig hci0 voice 0x0060

_**Reference**_
`Hello Community,`

`I had a trouble to set sco-over-pcm properly and couldn't hear sound`
`properly through a connect bluetooth headset. With sco-over-hci, I`
`could just hear some noise.`

`I've got a htc m9 phone with bcm4356 as wifi/bt/fm chipset. Currently`
`I have enabled the hci0 for it with the the help of brcm_patchram_plus`
`program which has an "--scopcm" option to setup the hardware pcm`
`interface and the pcm frame format with the following sub-parameters:`

`#1 sco_routing`
    `0 for PCM, 1 for Transport, 2 for Codec and 3 for I2S`

`#2 pcm_interface_rate`
    `0 for 128k, 1 for 256k, 2 for 512k, 3 for 1034k, 4 for 2048k`

`#3 frame_type`
    `0 for short, 1 for long`

`#4 sync_mode`
    `0 for slave, 1 for master`

`#5 clock_mode`
    `0 for slave and 1 for master`

`#6 lsb_first`
    `0 for false and 1 for true`

`#7 fill_bits`
    `the value in decimal for unused bits`

`#8 fill_method`
    `0 for 0's, 1 for 1's, 2 for signed and 3 for programmable`

`#9 fill_num`
    `the number or bits to be filled`

`#10 right_justify`
    `0 for false and 1 for true`


`Broadcom's libbt-vendor.so implementation for bluedroid set it up as`
`"0,4,0,0,0,0,0,3,0,0", since the first sco_routing == 0，the pcm data`
`is routed into the pcm interface instead of through HCI-UART`
`interface. I have enabled SCORouting = PCM in audio.conf, however, I`
`can't hear anything at all through my connected bluetooth headset`
`using the HSP/HFP profiles.`

`However, if I change the sco_routing byte to 1 and SCORouting = HCI,`
`that is, to route pcm data from the HCI-UART interface instead of the`
`hardware pcm interface, I could hear some noise from my connected`
`bluetooth headset. I also tried with different sample rate but failed`
`to have them played properly.`



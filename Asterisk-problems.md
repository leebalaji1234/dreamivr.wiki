## Problem
**chan_mobile.c:4332 mbl_load_adapter: Skipping adapter pabx. Voice setting must be 0x0060 - see 'man hciconfig' for details.**
**Solution**
hciconfig hci0 voice 0x0060

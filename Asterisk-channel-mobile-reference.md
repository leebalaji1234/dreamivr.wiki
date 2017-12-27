`Connecting mobile phone to Asterisk via bluetooth by chan_mobile`

`chan_mobile is an addon, so it needs to be enabled before Asterisk is compiled. On Debian, it’s pretty simple, just add a few packages:`
`# apt-get install bluez-utils bluez-hcidump libbluetooth-dev`
`1`
	
`# apt-get install bluez-utils bluez-hcidump libbluetooth-dev`

`then, go to your Asterisk source directory and use make menuselect to enable chan_mobile. It’s in Add-ons -> chan_mobile:`
`# cd /usr/src/asterisk-1.8.11.0`
`# ./configure && make menuselect`
`1`
`2`
	
`# cd /usr/src/asterisk-1.8.11.0`
`# ./configure && make menuselect`

`Whilst it compiled and installed OK, I had to make a modification to the chan_mobile source before it would recognize my phone:`
`# vi /usr/src/asterisk-1.8.11.0/addons/chan_mobile.c`

`Find this:`
 `addr.rc_channel = (uint8_t) 1;`

`Replace with:`
 `addr.rc_channel = (uint8_t) 0;`
`1`
`2`
`3`
`4`
`5`
`6`
`7`
	
`# vi /usr/src/asterisk-1.8.11.0/addons/chan_mobile.c`
 
`Find this:`
 `addr.rc_channel = (uint8_t) 1;`
 
`Replace with:`
 `addr.rc_channel = (uint8_t) 0;`

`Build Asterisk and (re)install:`
`# make && make install`
`1`
	
`# make && make install`

`In order to use a bluetooth-connected phone as a GSM gateway, it’s necessary to pair the phone with the Asterisk server. In Debian, this can be accomplished painlessly through the CLI. First, make your phone discoverable and then scan for it:`
`# hcitool scan`
`Scanning ...`
	`E0:1A:55:64:A2:52	k530i`
`1`
`2`
`3`
	
`# hcitool scan`
`Scanning ...`
	`E0:1A:55:64:A2:52	k530i`

`Make a note of the MAC address. In order to pair, a helper is required to handle the PIN. Run the helper in the background and begin the pairing process:`
`# bluetooth-agent 1111 &`
`# rfcomm connect hci0 E0:1A:55:64:A2:52`
`1`
`2`
	
`# bluetooth-agent 1111 &`
`# rfcomm connect hci0 E0:1A:55:64:A2:52`

`Once the pairing has succeeded, make sure your phone is configured to automatically accept connections for this paring in future. You can verify that the paring is working at any time by running:`
`# hcitool con`
`Connections:`
	`< ACL E0:1A:55:64:A2:52 handle 41 state 1 lm MASTER AUTH ENCRYPT`
`1`
`2`
`3`
	
`# hcitool con`
`Connections:`
	`< ACL E0:1A:55:64:A2:52 handle 41 state 1 lm MASTER AUTH ENCRYPT`

`Now, Asterisk needs to be configured to use the paired phone. We need to know which rfcomm channel offers the voice service. The easiest way is to use chan_mobile:`
`# rasterisk`
`*CLI> module load chan_mobile.so`
`1`
`2`
	
`# rasterisk`
`*CLI> module load chan_mobile.so`

`Don’t worry about any errors loading the module, it’ll do for now:`
`*CLI> mobile search `
`E0:1A:55:64:A2:52 k530i                     Yes    Phone   2`
`1`
`2`
	
`*CLI> mobile search `
`E0:1A:55:64:A2:52 k530i                     Yes    Phone   2`

`In this case it is rfcomm channel 2. In addition, we need to know the MAC address of the bluetooth dongle installed in the Asterisk server. Exit the Asterisk CLI and use hcitool:`
`# hcitool dev`
`Devices:`
	`hci0	00:81:C5:33:25:A4`
`1`
`2`
`3`
	
`# hcitool dev`
`Devices:`
	`hci0	00:81:C5:33:25:A4`

`At last we have all the information needed. Edit or create the chan_mobile configuration file:`
`# vi /etc/asterisk/chan_mobile.conf`

`[Adapter]`
`address = 00:81:C5:33:25:A4`
`id = pabx`

`[k530i]`
`address = E0:1A:55:64:A2:52`
`port = 2`
`context = from-k530i`
`adapter = pabx`
`1`
`2`
`3`
`4`
`5`
`6`
`7`
`8`
`9`
`10`
`11`
	
`# vi /etc/asterisk/chan_mobile.conf`
 
`[Adapter]`
`address = 00:81:C5:33:25:A4`
`id = pabx`
 
`[k530i]`
`address = E0:1A:55:64:A2:52`
`port = 2`
`context = from-k530i`
`adapter = pabx`

`You will need something in the dialplan to handle this, at minimum something like:`
`# vi /etc/asterisk/extensions.conf`

`[from-k530i]`
`exten => s,1,Dial(SIP/100)`

`[my-phones]`
`exten => *12,1,Dial(MOBILE/k530i/5433)`
`1`
`2`
`3`
`4`
`5`
`6`
`7`
	
`# vi /etc/asterisk/extensions.conf`
 
`[from-k530i]`
`exten => s,1,Dial(SIP/100)`
 
`[my-phones]`
`exten => *12,1,Dial(MOBILE/k530i/5433)`

`When the mobile rings, you should get a call on SIP extension 100. Dialing *12 will cause the phone to dial 5433, which in my case gives me life:)’s customer services. I’m sure you get the idea.`
`Sending SMS with Asterisk and chan_mobile`

`Trickier, but there is a solution. None of the phones I had spare were supported by chan_mobile’s SMS capabilities. According to the chan_mobile wiki page, only three phones are known to support SMS: the Nokia models E51, 6021 and 6230i..`

`Once the phone is paired in the normal way, it will send any incoming SMS messages to Asterisk over the bluetooth connection. Asterisk looks for an ‘sms’ extension in the context you specified in chan_mobile.conf. I suggest something like this in your dialplan:`
`[from-k530i]`
`exten => sms,1,Verbose(Incoming SMS from ${SMSSRC} ${SMSTXT})`
`exten => sms,n,System(echo "To: itgalaxyz@itgala.xyz" > /tmp/smsmail)`
`exten => sms,n,System(echo "Subject: SMS from ${SMSSRC}" >> /tmp/smsmail)`
`exten => sms,n,System(echo "${SMSTXT}" >> /tmp/smsmail)`
`exten => sms,n,System(sendmail -t -f ${SMSSRC}@itgala.xyz < /tmp/smsmail) exten => sms,n,Hangup()`
`1`
`2`
`3`
`4`
`5`
`6`
	
`[from-k530i]`
`exten => sms,1,Verbose(Incoming SMS from ${SMSSRC} ${SMSTXT})`
`exten => sms,n,System(echo "To: itgalaxyz@itgala.xyz" > /tmp/smsmail)`
`exten => sms,n,System(echo "Subject: SMS from ${SMSSRC}" >> /tmp/smsmail)`
`exten => sms,n,System(echo "${SMSTXT}" >> /tmp/smsmail)`
`exten => sms,n,System(sendmail -t -f ${SMSSRC}@itgala.xyz < /tmp/smsmail) exten => sms,n,Hangup()`

`At first, incoming messages were all arriving with a blank ${SMSSRC}, the easy solution was to apply a patch and re-compile:`
`# cd /usr/src/asterisk-1.8*`
`# wget --no-check-certificate https://issues.asterisk.org/jira/secure/attachment/42026/sms-sender-fix.diff`
`# patch -p0 < sms-sender-fix.diff`
`# ./configure && make && make install`
`1`
`2`
`3`
`4`
	
`# cd /usr/src/asterisk-1.8*`
`# wget --no-check-certificate https://issues.asterisk.org/jira/secure/attachment/42026/sms-sender-fix.diff`
`# patch -p0 < sms-sender-fix.diff`
`# ./configure && make && make install`

`In the latest version of chan_mobile this has to be fixed already!`
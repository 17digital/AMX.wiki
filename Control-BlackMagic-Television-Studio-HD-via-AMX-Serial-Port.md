## See Sample code and details from AMX Repo...
[BlackMagic AXS File](https://github.com/17digital/AMX/blob/master/BlackMagic_TV_Studio.axs)


The ATEM does support serial control via a limited implementation of the GVG100 protocol via RS422. 
Please note, implementation of the GVG100 protocol is non-trivial. You may be able to find a 3rd party product that already supports ATEM/AMX integration.

The GVG100 protocol is not owned by Blackmagic (it belongs to Grass Valley) so, unfortunately, we aren't able to distribute any resources for it. However, you may be able to find the specifications online.

Hopefully, the following information will be enough to get you operational:
 
**1. CONNECTION DETAILS**
You can find the DB9 pinouts on the wiring diagram on P.219 of the "ATEM Production Studio Switchers Manual".
This manual can be downloaded here: 
https://documents.blackmagicdesign.com/UserManuals/ATEM_Production_Studio_Switchers_Manual.pdf?_v=1561359611000

Even though this document refers to PTZ, the pinout diagram applies to the ATEM series for the RS422 protocol in general.
Please be aware that your controller may have a different pinout so your cable will need to map the correct pinouts from your controller to the corresponding pinouts on the ATEM.
 
**2. COMMUNICATIONS PARAMETERS**
•	Baud Rate: 38,400
•	Data Bits: 8
•	Parity: ODD
•	Stop Bits: 1
•	Select Address: 0x30
 
**3. ATEM SETTINGS** 
In the ATEM Software Control Application, you need to enable Remote and set it to “External Control via GVG 100":
•	Open ATEM Software Control
•	Go to Settings (cog icon on the bottom left of screen) -> Remote and select “External Control via GVG 100” Click Done.
 
**4. SENDING COMMANDS**
When using the GVG100 protocol, the listener interface (the ATEM) must be transitioned from idle to active prior to your message being sent.
Sending a serial break and then the address byte does this.

For example, to switch "Program BACKGROUND Bus" to Input 2:
<SERIAL BREAK> 0x30 0x03 0x02 0xC1 0x02 (ie. Byte Count Byte, Effects Address Byte, Command Code Byte,  message 
[0 is black, 9 is bkgd, 1-8 are inputs]) 
The ATEM should always return a response, even if the message/command is invalid.

Again...See BlackMagic Television Studio.axs file link above on how to implement <Break>

Sample Video Commands...
Set Program to Input 1
`"0,3,1,$C1,1"`

Set Program to Input 2
"$30,$03,$01,$C1,$02"

Set Preview to Input 1
"$30,$03,$01,$C2,$01"

Set Preview to Input 2
"$30,$03,$01,$C2,$02"

Read current Program source: 0x30 0x02 0x01 0x41



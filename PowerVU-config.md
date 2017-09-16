Syntax for ECM Keys in SoftCam.Key:
	
	P <groupid><srvid> <key number> <key>

Where:  

	groupid   (2 bytes) :  Any 4 hex digits of your choice. Groups must be unique.
	                       Leading zeros are optional.
	srvid     (2 bytes) :  Service ID of channel in hex with leading zeros
	                       to make 4 hex digits.
	key number (string) :  '00' for even or '01' for odd CW.
	key       (7 bytes) :  ECM key.

Example:  

	groupid    :  1
	sid        :  25CA
	key number :  00 and 01
	key        :  11223344556677 and 8899AABBCCDDEE
	
	P 0125CA 00 11223344556677
	P 000125CA 01 8899AABBCCDDEE

Example  

	groupid    :  2
	sid        :  0034
	key number :  00 and 01
	key        :  00112233445566 and FF22334455AADD
	
	P 00020034 00 00112233445566
	P 0020034 01 FF22334455AADD

For channels with the same srvid the correct key will be detected automatically, but each key needs a unique groupid.  

	P 009E0234 01 11223344556677
	P 00040234 01 22334455667788
	P 013E0234 01 33445566778899
	
WARNING: duplicate _<groupid><srvid>_ are not allowed anymore - only the last instance will be used!

Syntax for AU keys:

	P <groupid> <UA> <key>

Example:

	P 009E 11223344 11223344556677
	P 009E 44332211 22334455667788
	P 0004 22334455 33445566778899
	P 013E 00112233 00112233445566

Multiple UA keys are allowed for each group and each UA will update ALL ecm keys in the group.

NOTE: in order to work, the ecm keys must be "seeded" in the file for each SID you want to update since the UA has no information about sids. So to add a key that is unknown, enter a dummy key to get updated, for example:

	P 00010004 00 00000000000000000
	P 00010004 01 00000000000000000

Also note: Duplicate powervu keys are no longer allowed (unnecessary since duplicate SIDs should now have a unique group ID.) So, if there are any duplicates, only the last key in the file will be used. This also means that as new keys are found and appended to the file, they will automatically replace earlier keys.

***

On compatible Dreambox STBs:

1) Disable the Stream Relay (on by default):

	Webif -> Config -> Stream Relay -> Mode
		0 - disabled
		
		or in oscam.conf:	
			
		[streamrelay]
		stream_relay_enabled = 0
		
2) Select the correct DVB-Api extended CW API:

	Webif -> Config -> DVB-Api -> API for extended CWs
		1 - OE 2.2
		2 - OE 2.0
			
	or in oscam.conf:
		
		[dvbapi]
		extended_cw_api = 2


On other devices the Stream Relay must be used:

IMPORTANT:

	The stream relay needs a fast CPU. Not every STB is fast enough.
	If you cannot fix stuttering with the following guide, likely your CPU is 
	too slow.

	For best performance, the "Include ECM in http streams" setting must be enabled.
	If your image supports it (openpli, openatv), you can find it here:
	OpenWebif -> Settings -> Customize
	
	If the setting is not available, you may need to adjust the "ECM fix delay"
	setting in oscam webif (Config -> Stream Relay).
	Increase/Lower it until there is no stuttering.

	When using VU+ devices, make sure to use the latest drivers (June 2015), if 
	you encounter any problems.

Channel Config:

1. Go to the OpenWebif and click on the "Stream" button for the channel you want to add.
2. Download and save the .m3u file.
3. Open the .m3u file with a text editor and get the stream link. It looks like this:
	http://stb:8001/1:0:19:0123:3EF:1:C00000:0:0:0:
4. Replace the port (8001) with the relay port (default: 17999) and the host name ("stb") with 127.0.0.1
	http://127.0.0.1:17999/1:0:19:0123:3EF:1:C00000:0:0:0:
5. Add the new stream link to your channel list (for example with DreamBoxEdit)

IMPORTANT:

	Do NOT use the correct Transponder ID/Network ID/Namespace for the stream link.
	Use Transponder ID: "11", Network ID: "22" and Namespace: "33".
	Set Service Type to "1", and enter the correct Service ID for the channel.

Note: 

	When using DreamBoxEdit:
	
	A. Go to the list in the middle "Bouquet details".
	B. Right click on a channel, select "IPTV and other streaming services", select "Add".
	C. Select "DVB/TS".
	D. Chosse a name and use the new stream link as URL.
	E. Use the "Service ID" of the original channel. You can find it in the left list ("Services")
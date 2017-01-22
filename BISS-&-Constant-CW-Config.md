Syntax for keys in SoftCam.Key:  

	F <sid><ecm pid> <key number> <key>

where  

	sid       (2 bytes) :  the service id of the channel
	ecm pid   (2 bytes) :  the ecm pid of the channel
	key number (string) :  specifies whether the CW is even (00) or odd (01) - for BISS both CWs are the same
	
Example:

	sid: 2222
	ecm pid: 1111
	key number: 00
	key: 0102030405060708

	F 22221111 00 1122334455667788
	
### Important Note:  
The correct ecm pid is only available when using _oscam dvbapi_. For example:

	oscam (dvbapi) <-> OSEmu
	oscam (dvbapi) <-> oscam <-> OSEmu
			
When using another client like _cccam_, the ecm pid seen by OSEmu will always be '1FFF'. For example:

	cccam <-> oscam <-> OSEmu
	cccam <-> OSEmu

In this case the above example key line needs to be changed to:

	F 22221FFF 00 0102030405060708
## October 2017 update

As of October 2017 the BISS code has been greatly improved.

The old code distinguished channels only by using the service id (sid) and any one of the ecm pid (which for 99.99% of the channels is the same) or the channel's video and audio pids. As a result there were too many key collisions in the SoftCam.Key file.

The revised code creates a crc32 hash which is designed to be UNIQUE for each channel. The hash is made not only from the channel's pids (sid, vpid, pmtpid, etc), but also from the _enigma namespace_ (orbital position, frequency, polarization). Using this method we get a unique identifier for each channel, which makes OSCam-Emu ideal for descrambling not only a huge amount of regular channels, but occasional transmitions (feeds) as well.

The formal methods of channel identification remain in the new code as well for backwards compatibility and for those users that have a small number of keys in their SoftCam.Key and don't experience collisions. This way no editing is needed for the SoftCam.Key to work with the revised BISS code.

***

## Syntax for keys in SoftCam.Key

The emulator now supports 4 different key formats in SoftCam.Key. The search for a matching key is done from the highest priority (tightest test) to the lowest priority (loosest test).

### 1 - Match key by crc32 hash (highest priority - new method)

	F <crc32 hash> 00 <key>
	
where  

	crc32 hash (4 bytes) :  the crc32 hash (unique id) of the channel (created automatically by the emulator)
	key        (8 bytes) :  the key (Control Word - CW) with or without valid checksum bytes set
	
Example:

	crc32 hash :  CE466C4E
	key        :  1122334455667788

	F CE466C4E 00 1122334455667788

### 2 - Match key by faulty ecm pid

	F <sid><ecm pid> 00 <key>

where  

	sid     (2 bytes) :  the service id of the channel
	ecm pid (2 bytes) :  the ecm pid of the channel only if it's different than '1FFF' (faulty, per BISS specs)
	key     (8 bytes) :  the key (Control Word - CW) with or without the checksum bytes set
	
Example:

	sid     :  0002
	ecm pid :  FEFE
	key     :  1122334455667788

	F 0002FEFE 00 1122334455667788

### 3 - Match key by pmt pid or video pid or audio pids

	F <sid><pid> 00 <key>

where  

	sid (2 bytes) :  the service id of the channel
	pid (2 bytes) :  any other pid of the channel (except the ecm pid) like pmt pid, video pid, audio pids.
	key (8 bytes) :  the key (Control Word - CW) with or without the checksum bytes set
	
Example:

	sid :  0001
	pid :  1020
	key :  1122334455667788

	F 00011020 00 1122334455667788
	
### 4 - Match key by service id alone

	F <sid>1FFF 00 <key>

where  

	sid (2 bytes) :  the service id of the channel
	1FFF          :  the default ecmpid for all BISS channels
	key (8 bytes) :  the key (Control Word - CW) with or without the checksum bytes set
	
Example:

	sid:  0100
	key:  1122334455667788

	F 01001FFF 00 1122334455667788
	
### 5 - Default "All Feeds" key (lowest priority)

If no matching key is found for a channel, the default key is used (if present). This is useful for events with many feeds that all use the same key. In this case, instead of having one key entry for each feed, you can use the default "All Feeds" key.

	F A11FEED5 00 <key>

where  

	A11FEED5      :  Magical default key identifier for All Feeds
	key (8 bytes) :  the key (Control Word - CW) with or without the checksum bytes set
	
Example:

	key: 1122334455667788

	F A11FEED5 00 1122334455667788

***

### Note 1:
In the old BISS code, both "00" and "01" key types were used. The updated code only uses keys of type "00", as it was absolutely no point in having the same key twice. **Support for "01" keys will be dropped at some point in the future**, to give time to users migrate all their keys into the "00" format.

### Note 2:
OSCam-Emu informs the user about all possible key formats for a given channel.  
The 1st and 2nd lines is the crc32 hash for the channel and an example key to copy and paste in your SoftCam.Key file.  
Lines 3-6 are the alternative hashes that are available for this channel and correspond to small frequency shifts (+/- 1MHz and +/-2MHz) to allow universality of the hashes among users with different setups.
Lines 7-11 correspond to the old key matching methods based on the channel pids.
Last line is the default All Feeds key.

	(emu) Key not found: F 30520A13 00
	(emu) Example key: F 30520A13 00 XXXXXXXXXXXXXXXX ;  10.0E 11483V pmt:03E9 sid:0001 added: 2017-10-07 @ 06:41
	(emu) Key not found: F 47553A85 00
	(emu) Key not found: F AE369FB0 00
	(emu) Key not found: F DE5C6B3F 00
	(emu) Key not found: F D931AF26 00
	(emu) Key not found: F 000103E9 00
	(emu) Key not found: F 000107D1 00
	(emu) Key not found: F 00010BB9 00
	(emu) Key not found: F 00010FA1 00
	(emu) Key not found: F 00011FFF 00
	(emu) Key not found: F A11FEED5 00
	(emu) ECM failed: Key not found

### Note 3:
Under certain circumstances the enigma2 namespace misses the frequency and contains only the position information. If so, the stripped namespace is injected with the onid and tsid of the transponder. This should make a good substitute of the frequency. The printed example key informs about this "transponder identifier" instead of the frequency. 

	(emu) Key not found: F D3C4672E 00
	(emu) Example key: F D3C4672E 00 XXXXXXXXXXXXXXXX ;   3.0E t:212E pmt:0102 sid:0028 added: 2017-10-07 @ 07:13
	(emu) Key not found: F 00280102 00
	(emu) Key not found: F 0028008D 00
	(emu) Key not found: F 002802A8 00
	(emu) Key not found: F 002802B2 00
	(emu) Key not found: F 00280BBB 00
	(emu) Key not found: F 00281FFF 00
	(emu) Key not found: F A11FEED5 00
	(emu) ECM failed: Key not found

### Note 4:
On platforms other than enigma2, the namespace variable might not be present at all (or being zeroed). In these cases, the emulator skips the hash key matching method and tries to find keys based on channel's ecmpid and other pids (methods 2-5).

### Note 5:  
The correct ecm pid is only available when using _oscam dvbapi_. For example:

	oscam (dvbapi) <-> Emu
	oscam (dvbapi) <-> oscam <-> Emu
			
When using another client like _cccam_, the ecm pid seen by the Emulator will always be '1FFF'. For example:

	cccam <-> oscam <-> Emu
	cccam <-> Emu

Thus, for those rare cases where the channel's ecm pid is 'faulty' (other than 1FFF), the second priority search (method 2 above) will not work. Use one of the other matching patterns instead, for example matching by sid alone (method 4).
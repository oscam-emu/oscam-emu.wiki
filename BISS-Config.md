## October 2017 update (revised)

As of October 2017 the BISS code has been greatly improved.

The old code distinguished channels only by using the service id (sid) and any one of the ecm pid (which for 99.99% of the channels is the same) or the channel's video and audio pids. As a result there were too many key clashes in the SoftCam.Key file. These formal (legacy) methods of channel identification remain in the new code as well for backwards compatibility and for those users that have a small number of keys in their SoftCam.Key and don't experience collisions. This way no editing is needed for the SoftCam.Key to work with the revised BISS code.

The revised code makes key searches based on crc32 hashes. There are two different hashes available:  
The **namespace hash**, which is calculated by the _enigma2 namespace_ (orbital position, frequency, polarization) and the service id of the channel. These two alone are enough to create a **unique** channel identifier.  
There's also a **universal hash**, which is calculated using every pid of the channel (service id, pmt, video and audio pids). This universal hash, while not being unique as the namespace hash, is available on every box (enigma and non-enigma) and is a better alternative than oscam's constant cw protocol, since it takes audio pids into account, as well.  
Using hashes to match keys, we get a distinct (unique in the case of namespace hash) identifier for each channel, which makes OSCam-Emu ideal for descrambling not only a huge amount of regular channels, but also for occasional transmitions (feeds).

***

## Syntax for keys in SoftCam.Key

The emulator now supports 6 different key formats in SoftCam.Key. The search for a matching key is done from the highest priority (tightest test) to the lowest priority (loosest test).

### 1 - Match key by namespace hash (highest priority) (new method - enigma2 only)

	F <namespace hash> 00 <key>
	
where  

	namespace hash (4 bytes) :  the namespace hash (unique id) of the channel (created automatically by the emulator)
	key            (8 bytes) :  the key (Control Word - CW) with or without valid checksum bytes set
	
Example:

	namespace hash :  CE466C4E
	key            :  1122334455667788

	F CE466C4E 00 1122334455667788

### 2 - Match key by universal hash (new method)

	F <universal hash> 00 <key>
	
where  

	universal hash (4 bytes) :  the universal hash (distinct id) of the channel (created automatically by the emulator)
	key            (8 bytes) :  the key (Control Word - CW) with or without valid checksum bytes set
	
Example:

	universal hash :  A41FC067
	key            :  1122334455667788

	F A41FC067 00 1122334455667788


### 3 - Match key by faulty ecm pid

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

### 4 - Match key by audio pid, or video pid, or pmt pid

	F <sid><pid> 00 <key>

where  

	sid (2 bytes) :  the service id of the channel
	pid (2 bytes) :  any other pid of the channel (except the ecm pid) like audio pids, video pid or pmt pid.
	key (8 bytes) :  the key (Control Word - CW) with or without the checksum bytes set
	
Example:

	sid :  0001
	pid :  1020
	key :  1122334455667788

	F 00011020 00 1122334455667788
	
### 5 - Match key by service id alone

	F <sid>1FFF 00 <key>

where  

	sid (2 bytes) :  the service id of the channel
	1FFF          :  the default ecmpid for all BISS channels
	key (8 bytes) :  the key (Control Word - CW) with or without the checksum bytes set
	
Example:

	sid:  0100
	key:  1122334455667788

	F 01001FFF 00 1122334455667788
	
### 6 - Default "All Feeds" key (lowest priority)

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
In the old BISS code, both "00" and "01" key types were used. The updated code only uses keys of type "00", as it was absolutely no point in having the same key twice. **Support for "01" keys will be dropped at some point in the future**, allowing users migrate their keys into the "00" format.

### Note 2:
OSCam-Emu informs the user about all possible key formats for a given channel.  
Lines 1-2 correspond to the namespace hash. An example key (with orbital position, frequency and service id information) is printed to copy and paste in your SoftCam.Key file.  
Lines 3-4 correspond to the universal hash. An example key (with audio/video pid count, pmt pid and service id information) is printed to copy and paste in your SoftCam.Key file.  
Lines 5-8 correspond to the old key matching methods based on the channel pids. Notice that the pid search is done in reverse order (which usually is audio pids first, then video pid, then pmt pid) to better identifier channels where they share identical video pid but have variable counts of audio pids.  
Line 9 correspond to the service id alone pid search.  
Line 10 correspond to the default _"All Feeds"_ key.

	(emu) Key not found: F D325D0F7 00
	(emu) Example key based on namespace hash: F D325D0F7 00 XXXXXXXXXXXXXXXX ;  10.0E 11483V sid:0001 added: 2017-10-21 @ 12:04
	(emu) Key not found: F 8FFAC845 00
	(emu) Example key based on universal hash: F 8FFAC845 00 XXXXXXXXXXXXXXXX ; av:3 pmt:03E9 sid:0001 added: 2017-10-21 @ 12:04
	(emu) Key not found: F 00010FA1 00
	(emu) Key not found: F 00010BB9 00
	(emu) Key not found: F 000107D1 00
	(emu) Key not found: F 000103E9 00
	(emu) Key not found: F 00011FFF 00
	(emu) Key not found: F A11FEED5 00
	(emu) ECM failed: Key not found

### Note 3:
Under certain circumstances the enigma2 namespace misses the frequency and contains only the position information. If so, the tsid (transport stream id) and the onid (original network id) are used together with service id and the stripped namespace to calculate the namespace hash. This way, the namespace hash remains unique for every channel. The printed example key contains the tsid and onid (among with orbital position and service id information) instead of the frequency. 

	(emu) Key not found: F 2FC52124 00
	(emu) Example key based on namespace hash: F 2FC52124 00 XXXXXXXXXXXXXXXX ;   3.0E  212C:0002:0028 added: 2017-10-21 @ 12:23
	(emu) Key not found: F DF5D0185 00
	(emu) Example key based on universal hash: F DF5D0185 00 XXXXXXXXXXXXXXXX ; av:4 pmt:0102 sid:0028 added: 2017-10-21 @ 12:23
	(emu) Key not found: F 00280BBB 00
	(emu) Key not found: F 002802B2 00
	(emu) Key not found: F 002802A8 00
	(emu) Key not found: F 0028008D 00
	(emu) Key not found: F 00280102 00
	(emu) Key not found: F 00281FFF 00
	(emu) Key not found: F A11FEED5 00
	(emu) ECM failed: Key not found


### Note 4:
For namespace hash, when frequency information is available, the emulator also calculates hashes that correspond to small frequency shifts (+/- 1MHz and +/-2MHz) to allow universality of the namespace hashes among users with different setups (e.g network ecms). These hashes are not shown, but if such a key is found, the user will be informed.

### Note 5:
On platforms other than enigma2, the namespace variable might not be available (zeroed or filled with garbage). In this case, the emulator skips the namespace hash key matching method and tries to find keys based on the universal hash or the other legacy methods (methods 2-6).

### Note 6:  
The correct ecm pid for a channel is only available when using _oscam dvbapi_ and local ecm requests. For example:

	OSCam (dvbapi) <-> Emu
			
When using another client like _cccam_, the ecm pid seen by the emulator will always be '1FFF'. For example:

	cccam <-> OSCam <-> Emu

Thus, for those rare cases where the channel's ecm pid is 'faulty' (other than 1FFF), the third priority search (method 3 above) will not work. Use one of the other matching patterns instead, for example matching by sid alone (method 5).

On network ecm requests (between 2 boxes connected via network protocols like cs357x or cs378x) the ecm pid will always  be '0', even if dvbapi is used. For example:

	OSCam (box1) <-> (network connection through cs378x) <-> OSCam (box2) <-> Emu

For this case, both the 'faulty ecm pid' and the 'All Feeds' matching patterns (methods 3 and 6) won't be available.

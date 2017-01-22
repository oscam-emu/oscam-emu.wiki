* Keys from ee.bin files:

  Put "ee36.bin" and "ee56.bin" into the config folder (where SoftCam.Key is) or set a custom path for these files with the "extee36" and "extee56" reader settings.

* Keys in SoftCam.Key:

  Overcrypt keys (16 keys):  
	D 0 <number> <key>
  example:
	D 0 0 1122334455667788
	...
	D 0 F 1122334455667788

AU keys:
D <caid><provider> MK<key type><key index> <key>
example:
D 4AE1FF MKAA01 112233445566778899AABBCCDDEEFF0011223344556677889900AABBCCDDEEFF
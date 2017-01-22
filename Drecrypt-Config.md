Keys from ee.bin files:

	Put "ee36.bin" and "ee56.bin" into the config folder (where SoftCam.Key is)
	or set a custom path for these files with the "extee36" and "extee56" reader settings.

Syntax for Overcrypt keys (16 keys) in SoftCam.Key:  

	D 0 <number> <key>

Example:  

	D 0 0 1122334455667788
	D 0 1 1122334455667788
	D 0 2 1122334455667788
	.
	.
	.
	D 0 E 1122334455667788
	D 0 F 1122334455667788

Syntax for AU keys in SoftCam.Key: 

	D <caid><provider> MK<key type><key index> <key>

Example:  

	caid: 4AE1
	provide: FF
	key type: AA
	key index: 01
	key:112233445566778899AABBCCDDEEFF0011223344556677889900AABBCCDDEEFF
	
	D 4AE1FF MKAA01 112233445566778899AABBCCDDEEFF0011223344556677889900AABBCCDDEEFF
### Syntax for ECM Keys:  

	T <entitlement> 01 <key>
	
	entitlement (4 bytes) :  8 hex characters - leading zeros can be omitted
	key         (8 bytes) :  16 hex characters

Example:  

	entitlement = 00001234
	key: 1122334455667788
	
	T 1234 01 1122334455667788


### Syntax for AU keys:

There are two AU sets of 64 keys each. To distinguish each set a different identifier is used.

	T <key index (hex)> MK <key>
or  

	T <key index (hex)> MK01 <key>

where:  

	key index  (1 byte) :  64 hex numbers from 40 to 7F - all must be present
	identifier (string) :  MK for key set 00 (old) or MK01 for 01 key set (new)
	key       (8 bytes) :  16 hex characters

Example for MK set:  

	T 40 MK 1122334455667788
	T 41 MK 1122334455667788
	.
	.
	.
	T 7F MK 1122334455667788
	
Example for MK01 set:

	T 40 MK01 1122334455667788
	T 41 MK01 1122334455667788
	.
	.
	.
	T 7F MK01 1122334455667788


Welcome to the pehash wiki!

From my side some thinks have to be discussed:

_Anyway, as far as there is no public databases with correct pehash hashes, it is time to define that. :)_

1. From author info here it is not clear about sections part - even if bits range looks like 3 bytes for SizeOfRawData and VirtualAddress
`shash[0]:=virtaddress[9..31]`
`shash[2]:=rawsize[8..31]` 
index of bytes for hash parts in pseudo-code looks like for 2 bytes. Skip high order byte? Do we have make some XOR  for 8 bytes (PE32+) to prevent affecting collected in the near future hashes?

2. Big or Little Endian byte order to use for storing binary data into hash parts before SHA1? 

3. SHA1 or SHA256 at the end of processing?


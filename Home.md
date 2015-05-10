Welcome to the pehash wiki!

From my side some thinks have to be discussed:

_Anyway, as far as there is no public databases with correct pehash hashes, it is time to define that. :)_

1. From author info here it is not clear about sections part - even if bits range looks like 3 bytes for SizeOfRawData and VirtualAddress  index of bytes for hash parts in pseudo-code looks like for 2 bytes.   
`shash[0]:=virtaddress[9..31]`  
`shash[2]:=rawsize[8..31]`   
Skip high order byte? Do we have make some XOR  for 8 bytes (PE32+) to prevent affecting collected in the near future hashes?  
Proposed using of  6 bytes (skip 1-st and last) and make byte XOR like this (2,3,4)^(5,6,7). In this case both PE32 and PE32+ will be handled. Any ideas?

2. Big or Little Endian byte order to use for storing binary data into hash parts before SHA1? 

3. SHA1 or SHA256 at the end of processing? I prefer SHA256 :)


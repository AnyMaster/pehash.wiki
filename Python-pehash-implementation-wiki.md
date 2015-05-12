Welcome to the pehash wiki!

From my side some thinks have to be discussed:

_Anyway, as far as there is no public databases with correct pehash hashes, it is time to define that. :)_

1. From author info here it is not clear about sections part - even if bits range looks like 3 bytes for SizeOfRawData and VirtualAddress,  index of bytes for hash parts in pseudo-code looks like for 2 bytes.   
`shash[0]:=virtaddress[9..31]`  
`shash[2]:=rawsize[8..31]`   
Skip high order byte? Now all 3 bytes are stored in hash.

2. XORing of SizeOfHeapCommit and SizeOfStackCommit are expanded to 8 bytes (really XORed 7, as far as we skip low order byte) for handling PE32+. This does not affect hash for PE32.

3. Big or Little Endian byte order to use for storing binary data into hash parts before SHA1? Now it is Big Endian. 

4. SHA1 or SHA256 at the end of processing? I prefer SHA256 :)


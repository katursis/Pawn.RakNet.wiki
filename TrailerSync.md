# TrailerSync (packetid: 210)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called every time a player updates the position of a trailer.

**Related SA-MP callbacks:**
* OnTrailerUpdate

**Example (as incoming packet):**
```
const TRAILER_SYNC = 210;

IPacket:TRAILER_SYNC(playerid, BitStream:bs)
{
    new trailerData[PR_TrailerSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadTrailerSync(bs, trailerData);

    //Anything you want to see here

    return 1;
}
```
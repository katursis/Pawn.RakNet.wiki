# MarkersSync (packetid: 208)

**Destination:**  
Outgoing

**Description:** 

TODO

**Parameters:**

TODO

**Example:**
```pawn
const MARKERS_SYNC = 208;

IPacket:MARKERS_SYNC(playerid, BitStream:bs)
{
    new markersSync[PR_MarkersSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadMarkersSync(bs, markersSync);

    //Anything you want to see here

    return 1;
}
```
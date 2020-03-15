# UnoccupiedSync (packetid: 209)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called every time a player updates the position of a vehicle he's not driving.

**Related SA-MP callbacks:**
* OnUnoccupiedVehicleUpdate

**Example (as incoming packet):**
```
const UNOCCUPIED_SYNC = 209;

IPacket:UNOCCUPIED_SYNC(playerid, BitStream:bs)
{
    new unoccupiedData[PR_UnoccupiedSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadUnoccupiedSync(bs, unoccupiedData);

    //Anything you want to see here

    return 1;
}
```
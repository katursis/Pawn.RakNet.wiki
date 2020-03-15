# PassengerSync (packetid: 211)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called every time a player updates his state in vehicle as a passenger.

**Related SA-MP callbacks:**
* OnPlayerUpdate (when player state is PLAYER_STATE_PASSENGER)

**Example (as incoming packet):**
```pawn
const PASSENGER_SYNC = 211;

IPacket:PASSENGER_SYNC(playerid, BitStream:bs)
{
    new passengerData[PR_PassengerSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadPassengerSync(bs, passengerData);

    //Anything you want to see here

    return 1;
}
```
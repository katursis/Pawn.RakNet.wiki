# SpectatingSync (packetid: 212)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called every time a player updates his state as a spectator.

**Related SA-MP callbacks:**
* OnPlayerUpdate (when player state is PLAYER_STATE_SPECTATING)

**Example (as incoming packet):**
```pawn
const SPECTATING_SYNC = 212;

IPacket:SPECTATING_SYNC(playerid, BitStream:bs)
{
    new spectatingData[PR_SpectatingSync];
    
    BS_IgnoreBits(bs, 8);
    BS_ReadSpectatingSync(bs, spectatingData);

    //Anything you want to see here

    return 1;
}
```
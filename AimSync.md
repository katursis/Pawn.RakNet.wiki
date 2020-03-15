# AimSync (packetid: 203)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called when a player is aiming or about once per second if not.

**Related SA-MP callbacks:**
* None (but some data can be received indefinitely using GetPlayerCameraMode, GetPlayerCameraFrontVector, GetPlayerCameraPos etc.)

**Example (as incoming packet):**
```pawn
const AIM_SYNC = 203;

IPacket:AIM_SYNC(playerid, BitStream:bs)
{
    new aimData[PR_AimSync];
    
    BS_IgnoreBits(bs, 8);
    BS_ReadAimSync(bs, aimData);

    //Anything you want to see here

    return 1;
}
```
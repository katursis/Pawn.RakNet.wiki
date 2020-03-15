# WeaponsUpdate (packetid: 204)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called only when a player actually updates his weapon/ammo in any of the slots.

**Related SA-MP callbacks:**
* None (but this data can be received indefinitely through GetPlayerWeaponData)

**Example (as incoming packet):**
```pawn
const WEAPONS_UPDATE_SYNC = 204;

IPacket:WEAPONS_UPDATE_SYNC(playerid, BitStream:bs)
{
    new weaponsUpdate[PR_WeaponsUpdate];
    
    BS_IgnoreBits(bs, 8);
    BS_ReadWeaponsUpdate(bs, weaponsUpdate);

    //Anything you want to see here

    return 1;
}
```
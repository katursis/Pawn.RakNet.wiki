# WeaponsUpdate (packetid: 204)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called only when a player actually updates his weapon/ammo in any of the slots.

**Parameters (for incoming packet):**
| Value type | Parameter | Short description |
|----------|----------|----------|
| `PR_UINT8` | packetId | The ID of the packet |
| `PR_UINT16` | targetId | The ID of a player which is aimed by the player |
| `PR_UINT16` | targetActorId | The ID of an actor which is aimed by the player |
| `PR_UINT8` | slotId | The weapon slot to get data for (0) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (0) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (0) |
| `PR_UINT8` | slotId | The weapon slot to get data for (1) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (1) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (1) |
| `PR_UINT8` | slotId | The weapon slot to get data for (2) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (2) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (2) |
| `PR_UINT8` | slotId | The weapon slot to get data for (3) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (3) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (3) |
| `PR_UINT8` | slotId | The weapon slot to get data for (4) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (4) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (4) |
| `PR_UINT8` | slotId | The weapon slot to get data for (5) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (5) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (5) |
| `PR_UINT8` | slotId | The weapon slot to get data for (6) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (6) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (6) |
| `PR_UINT8` | slotId | The weapon slot to get data for (7) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (7) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (7) |
| `PR_UINT8` | slotId | The weapon slot to get data for (8) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (8) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (8) |
| `PR_UINT8` | slotId | The weapon slot to get data for (9) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (9) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (9) |
| `PR_UINT8` | slotId | The weapon slot to get data for (10) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (10) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (10) |
| `PR_UINT8` | slotId | The weapon slot to get data for (11) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (11) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (11) |
| `PR_UINT8` | slotId | The weapon slot to get data for (12) |
| `PR_UINT8` | slotWeaponId | The weapon ID in the specified slot (12) |
| `PR_UINT16` | slotWeaponAmmo | The ammo in the specified slot (12) |

**Related SA-MP callbacks:**
* None (but this data can be received indefinitely using GetPlayerWeaponData)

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
# BulletSync (packetid: 206)

**Destination:**  
Incoming/Outcoming

**Description:**  
Called every time a player fires a shot from a weapon (only bullet weapons are supported).

**Important note:**  
It won't be called if you fired in vehicle as driver or if you are looking behind with the aim enabled (shooting in air).

**Related SA-MP callbacks:**
* OnPlayerWeaponShot (some missed parameters can be obtained using GetPlayerLastShotVectors)

**Example (as incoming packet):**
```
const BULLET_SYNC = 206;

IPacket:BULLET_SYNC(playerid, BitStream:bs)
{
    new bulletData[PR_BulletSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadBulletSync(bs, bulletData);

    //Anything you want to see here

    return 1;
}
```
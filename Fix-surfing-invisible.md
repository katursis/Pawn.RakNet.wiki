#### by [povargek](https://github.com/povargek)

## Variant 1: ignoring bad packet
```pawn
const PLAYER_SYNC = 207;

public OnIncomingPacket(playerid, packetid, BitStream:bs)
{
    if (packetid == PLAYER_SYNC)
    {
        new onFootData[PR_OnFootSync];

        BS_IgnoreBits(bs, 8); // ignore packetid (byte)
        BS_ReadOnFootSync(bs, onFootData);

        if (onFootData[PR_surfingVehicleId] != 0 &&
            onFootData[PR_surfingVehicleId] != INVALID_VEHICLE_ID
        ) {
            if ((floatabs(onFootData[PR_surfingOffsets][0]) >= 10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][1]) >= 10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][2]) >= 10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][0]) <= -10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][1]) <= -10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][2]) <= -10.0)
            ) {
                return 0; // ignore bad packet
            } 
        }
    }

    return 1;
}
```
## Variant 2: rewrite and continue packet processing
```pawn
const PLAYER_SYNC = 207;

public OnIncomingPacket(playerid, packetid, BitStream:bs)
{
    if (packetid == PLAYER_SYNC)
    {
        new onFootData[PR_OnFootSync];

        BS_IgnoreBits(bs, 8); // ignore packetid (byte)
        BS_ReadOnFootSync(bs, onFootData);

        if (onFootData[PR_surfingVehicleId] != 0 &&
            onFootData[PR_surfingVehicleId] != INVALID_VEHICLE_ID
        ) {
            if ((floatabs(onFootData[PR_surfingOffsets][0]) >= 10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][1]) >= 10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][2]) >= 10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][0]) <= -10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][1]) <= -10.0) ||
                (floatabs(onFootData[PR_surfingOffsets][2]) <= -10.0)
            ) {
                onFootData[PR_surfingOffsets][0] = onFootData[PR_surfingOffsets][1] = onFootData[PR_surfingOffsets][2] = 0.0;

                BS_SetWriteOffset(bs, 8);
                BS_WriteOnFootSync(bs, onFootData); // rewrite
            } 
        }
    }

    return 1;
}
```
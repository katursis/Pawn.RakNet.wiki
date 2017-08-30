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
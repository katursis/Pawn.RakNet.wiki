#### by [Михаил Иванович](https://vk.com/franzesco) & [Альберт Миронов](https://vk.com/dataflex)

```pawn
const UNOCCUPIED_SYNC = 209;

IPacket:UNOCCUPIED_SYNC(playerid, BitStream:bs)
{
    new unoccupiedData[PR_UnoccupiedSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadUnoccupiedSync(bs, unoccupiedData);
    
    if(!(-1.0 <= unoccupiedData[PR_roll][0] <= 1.0)
        || !(-1.0 <= unoccupiedData[PR_roll][1] <= 1.0)
        || !(-1.0 <= unoccupiedData[PR_roll][2] <= 1.0)
        || !(-1.0 <= unoccupiedData[PR_direction][0] <= 1.0)
        || !(-1.0 <= unoccupiedData[PR_direction][1] <= 1.0)
        || !(-1.0 <= unoccupiedData[PR_direction][2] <= 1.0)
        || !(-15000.0 <= unoccupiedData[PR_position][0] <= 15000.0)
        || !(-15000.0 <= unoccupiedData[PR_position][1] <= 15000.0)
        || !(-15000.0 <= unoccupiedData[PR_position][2] <= 15000.0)
    ) {
        return false;
    }

    return true;
}
```
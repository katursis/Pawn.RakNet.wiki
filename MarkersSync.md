# MarkersSync (packetid: 208)

**Destination:**  
Outgoing

**Description:** 

TODO

**Parameters:**
| Value type | Parameter | Short description |
|----------|----------|----------|
| `PR_UINT8` | packetId | The ID of the packet |
| `PR_INT32` | numberOfPlayers | TODO |
| `PR_UINT16` | playerId | TODO |
| `PR_CBOOL` | isActive | TODO |
| `PR_INT16` | playerPositionX | TODO |
| `PR_INT16` | playerPositionY | TODO |
| `PR_INT16` | playerPositionZ | TODO |

**Note:**  
`playerId`, `isActive`, `playerPositionX`, `playerPositionY` and `playerPositionZ` are duplicated a few times according to the value in `numberOfPlayers`.

**Example:**
```pawn
const MARKERS_SYNC = 208;

IPacket:MARKERS_SYNC(playerid, BitStream:bs)
{
    new markersSync[PR_MarkersSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadMarkersSync(bs, markersSync);

    //Anything you want to see here

    return 1;
}
```
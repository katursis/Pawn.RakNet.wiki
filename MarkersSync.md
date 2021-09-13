# MarkersSync (packetid: 208)

**Destination:**  
Outgoing

**Description:** 
Called when one of the players in the stream zone updates their position, otherwise about once every three seconds.

**Parameters:**
| Value type | Parameter | Short description |
|----------|----------|----------|
| `PR_UINT8` | packetId | The ID of the packet |
| `PR_INT32` | numberOfPlayers | TODO |
| `PR_UINT16` | playerId | TODO |
| `PR_CBOOL` | isActive | TODO |
| `PR_INT16` | playerPositionX | Only makes sense if `isActive` is true |
| `PR_INT16` | playerPositionY | Only makes sense if `isActive` is true |
| `PR_INT16` | playerPositionZ | Only makes sense if `isActive` is true |

**Note:**  
`playerId`, `isActive`, `playerPositionX`, `playerPositionY` and `playerPositionZ` are duplicated a few times according to the value in `numberOfPlayers`.

**Example:**
```pawn
const MARKERS_SYNC = 208;

OPacket:MARKERS_SYNC(playerid, BitStream:bs)
{
    new markersSync[PR_MarkersSync];

    BS_IgnoreBits(bs, 8);
    BS_ReadMarkersSync(bs, markersSync);

    //Anything you want to see here

    return 1;
}
```
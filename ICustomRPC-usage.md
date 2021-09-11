### Example
```pawn
ICustomRPC:255(playerid, BitStream:bs)
{
    printf("custom rpc 255 from playerid %d", playerid);

    return 1;
}
```
```pawn    
forward OnIncomingPacket(playerid, packetid, BitStream:bs);
forward OnIncomingRPC(playerid, rpcid, BitStream:bs);
```
**playerid == -1 => broadcast**
```pawn  
forward OnOutcomingPacket(playerid, packetid, BitStream:bs); 
forward OnOutcomingRPC(playerid, rpcid, BitStream:bs);
```
**Also available zcmd-style handlers**
* IRPC (IncomingRPC alias)
* ORPC (OutcomingRPC alias)
* IPacket (IncomingPacket alias)
* OPacket (OutcomingPacket alias)

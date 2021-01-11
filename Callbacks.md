```pawn    
forward OnIncomingPacket(playerid, packetid, BitStream:bs);
forward OnIncomingRPC(playerid, rpcid, BitStream:bs);
```
**playerid == -1 => broadcast**
```pawn  
forward OnOutcomingPacket(playerid, packetid, BitStream:bs); 
forward OnOutcomingRPC(playerid, rpcid, BitStream:bs);
```
```pawn    
forward OnIncomingRawPacket(playerid, packetid, BitStream:bs);
```
**Also available zcmd-style handlers**
* IPacket (IncomingPacket alias)
* IRPC (IncomingRPC alias)
* OPacket (OutcomingPacket alias)
* ORPC (OutcomingRPC alias)
* IRawPacket (IncomingRawPacket alias)

Handlers are called after the general publics (e.g. any IPacket handlers will be called after OnIncomingPacket etc.)
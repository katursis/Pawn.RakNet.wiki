```pawn    
forward OnIncomingPacket(playerid, packetid, BitStream:bs);
forward OnIncomingRPC(playerid, rpcid, BitStream:bs);
```
```pawn    
forward OnIncomingRawPacket(playerid, packetid, BitStream:bs);
```
```pawn
forward OnIncomingInternalPacket(playerid, packetid, BitStream:bs);
```
**playerid == -1 => broadcast**
```pawn  
forward OnOutgoingPacket(playerid, packetid, BitStream:bs); 
forward OnOutgoingRPC(playerid, rpcid, BitStream:bs);
```
```pawn 
forward OnOutgoingInternalPacket(playerid, packetid, BitStream:bs);
```
**Also available zcmd-style handlers**
* IPacket (IncomingPacket alias)
* IRPC (IncomingRPC alias)
* OPacket (OutgoingPacket alias)
* ORPC (OutgoingRPC alias)
* IRawPacket (IncomingRawPacket alias)
* IInternalPacket (IncomingInternalPacket alias)
* OInternalPacket (OutgoingInternalPacket alias)
* ICustomRPC (IncomingCustomRPC alias)

Handlers are called after the general publics (e.g. any IPacket handlers will be called after OnIncomingPacket etc.)
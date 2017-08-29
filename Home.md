# Pawn.RakNet
Plugin for **SA:MP 0.3.7 Server** that allows you to work with RakNet in Pawn
## Main features
* Intercept and reprocess incoming/outcoming RPCs, incoming/outcoming packets
* Sending RPC and packets to player
## Reference
* [Callbacks](https://github.com/urShadow/Pawn.RakNet/wiki/Callbacks)
* [Natives](https://github.com/urShadow/Pawn.RakNet/wiki/Natives)
* [Macroses](https://github.com/urShadow/Pawn.RakNet/wiki/Macroses)
* [Enums](https://github.com/urShadow/Pawn.RakNet/wiki/Enums)
* [Synchronization structures](https://github.com/urShadow/Pawn.RakNet/wiki/Synchronization-structures)
## Download
* [Pawn.RakNet 1.0](https://github.com/urShadow/Pawn.RakNet/releases/tag/1.0)
## Installing
* Place pawnraknet.dll/pawnraknet.so and pawnraknet.cfg inside **plugins** folder
* Place Pawn.RakNet.inc inside **pawno\include** folder (Windows)
* Append to **server.cfg**
    * plugins pawnraknet.dll (Windows)
    * plugins pawnraknet.so (Linux)
* Include header to your script
    ```pawn
    #include <Pawn.RakNet>
    ```
## Configuration (pawnraknet.cfg)
**The values in parentheses are default values**
* InterceptIncomingRPC (**true**)
* InterceptIncomingPacket (**true**)
* InterceptOutcomingRPC (**true**)
* InterceptOutcomingPacket (**true**)
* UseCaching (**false**)

## Compilation
* Coming soon...
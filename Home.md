Language: **English** | [Русский](https://github.com/urShadow/Pawn.RakNet/wiki/Home_RU)
# Pawn.RakNet
Plugin for **SA:MP 0.3.7 Server** that allows you to work with RakNet in Pawn
## Main features
* Intercept and reprocess incoming/outcoming RPCs, incoming/outcoming packets
* Sending RPC and packets to player
## Download
* [Pawn.RakNet 1.0](https://github.com/urShadow/Pawn.RakNet/releases/tag/1.0)
* [Pawn.RakNet 1.0.1](https://github.com/urShadow/Pawn.RakNet/releases/tag/1.0.1)
## Installing
* Place **pawnraknet.dll/pawnraknet.so** and **pawnraknet.cfg** inside **plugins** folder
* Place **Pawn.RakNet.inc** inside **pawno/include** folder (Windows)
* Append to **server.cfg**
    * plugins pawnraknet.dll (Windows)
    * plugins pawnraknet.so (Linux)
* Include header to your script
    ```pawn
    #include <Pawn.RakNet>
    ```
* If you want to use Pawn.RakNet in a filterscript, put this define before including
    ```pawn
    #define FILTERSCRIPT
    ```
## Configuration (pawnraknet.cfg)
**The values in parentheses are default values**
* InterceptIncomingRPC (**true**)
* InterceptIncomingPacket (**true**)
* InterceptOutcomingRPC (**true**)
* InterceptOutcomingPacket (**true**)
* UseCaching (**false**)

## Compilation
* Windows
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * Open Pawn.RakNet/pawnraknet.sln
    * Build -> Build Solution
* Linux
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * cd Pawn.RakNet
    * make

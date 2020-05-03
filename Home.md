Language: **English** | [Русский](https://github.com/urShadow/Pawn.RakNet/wiki/Home_RU)
# Pawn.RakNet
Plugin for **SA:MP** server that allows you to analyze RakNet traffic
## Main features
* Capture, modify, and stop processing incoming/outcoming packets and RPCs
* Send packets and RPCs to player
* Emulate packets and RPCs from player
## Download
* [Pawn.RakNet](https://github.com/urShadow/Pawn.RakNet/releases)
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
* InterceptIncomingPacket (**true**)
* InterceptIncomingRPC (**true**)
* InterceptOutcomingPacket (**true**)
* InterceptOutcomingRPC (**true**)
* InterceptIncomingRawPacket (**true**)
* UseCaching (**false**) **[incompatible with YSI includes]**

## Compilation
* Windows
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * Open Pawn.RakNet/pawnraknet.sln
    * Build -> Build Solution
* Linux
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * cd Pawn.RakNet
    * make

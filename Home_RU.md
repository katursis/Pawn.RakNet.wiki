Язык: [English](https://github.com/urShadow/Pawn.RakNet/wiki/Home) | **Русский**
# Pawn.RakNet
Плагин для сервера **SA:MP 0.3.7**, который позволяет вам работать с RakNet в Pawn
## Основные возможности
* Перехват и обработка входящих/исходящих RPC, входящих/исходящих пакетов
* Отправка RPC и пакетов игроку
## Скачать
* [Pawn.RakNet 1.0](https://github.com/urShadow/Pawn.RakNet/releases/tag/1.0)
* [Pawn.RakNet 1.0.1](https://github.com/urShadow/Pawn.RakNet/releases/tag/1.0.1)
## Установка
* Расположите **pawnraknet.dll/pawnraknet.so** и **pawnraknet.cfg** в папке **plugins**
* Расположите **Pawn.RakNet.inc** в папке **pawno/include** (Windows)
* Добавьте в **server.cfg**
    * plugins pawnraknet.dll (Windows)
    * plugins pawnraknet.so (Linux)
* Подключите заголовочный файл в ваш скрипт
    ```pawn
    #include <Pawn.RakNet>
    ```
* Если вы хотите использовать Pawn.RakNet в filterscript, определите этот define перед подключением
    ```pawn
    #define FILTERSCRIPT
    ```
## Конфигурация (pawnraknet.cfg)
**Значения в круглых скобках являются значениями по умолчанию**
* InterceptIncomingRPC (**true**)
* InterceptIncomingPacket (**true**)
* InterceptOutcomingRPC (**true**)
* InterceptOutcomingPacket (**true**)
* UseCaching (**false**)

## Компиляция
* Windows
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * Откройте Pawn.RakNet/pawnraknet.sln
    * Сборка -> Собрать решение
* Linux
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * cd Pawn.RakNet
    * make

Язык: [English](https://github.com/urShadow/Pawn.RakNet/wiki/Home) | **Русский**
# Pawn.RakNet
Плагин для сервера **SA:MP**, который позволяет вам анализировать трафик RakNet
## Основные возможности
* Перехват, изменение и остановка обработки входящих/исходящих пакетов и RPC
* Отправка пакетов и RPC игроку
* Эмуляция пакетов и RPC от игрока
## Скачать
* [Pawn.RakNet](https://github.com/urShadow/Pawn.RakNet/releases)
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
* InterceptIncomingPacket (**true**)
* InterceptIncomingRPC (**true**)
* InterceptOutcomingPacket (**true**)
* InterceptOutcomingRPC (**true**)
* InterceptIncomingRawPacket (**true**)
* UseCaching (**false**) **[несовместимо с YSI]**

## Компиляция
* Windows
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * Откройте Pawn.RakNet/pawnraknet.sln
    * Сборка -> Собрать решение
* Linux
    * git clone --recursive https://github.com/urShadow/Pawn.RakNet.git
    * cd Pawn.RakNet
    * make

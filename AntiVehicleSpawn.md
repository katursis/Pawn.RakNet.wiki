#### Original: [https://github.com/povargek/AntiVehicleSpawn](https://github.com/povargek/AntiVehicleSpawn)
#### Also recommend to use ColAndreas to check that a vehicle in water. [Example](http://forum.sa-mp.com/showpost.php?p=3930515&postcount=44)
```pawn
new VehicleDestroyed = 136;

IRPC:VehicleDestroyed(playerid, BitStream:bs)
{
    new vehicleid;

    BS_ReadUint16(bs, vehicleid);

    if (GetVehicleModel(vehicleid) < 400)
    {
        return 0;
    }

    return OnVehicleDeathRequest(vehicleid, playerid);
}

forward OnVehicleDeathRequest(vehicleid, killerid);
public OnVehicleDeathRequest(vehicleid, killerid)
{
    new Float:health;

    GetVehicleHealth(vehicleid, health);

    if (health >= 250.0)
    {
        return 0;
    }

    return 1;
}
```
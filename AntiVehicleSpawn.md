#### Original: [https://github.com/povargek/AntiVehicleSpawn](https://github.com/povargek/AntiVehicleSpawn)

## Variant 1: base check
```pawn
const VehicleDestroyed = 136;

IRPC:VehicleDestroyed(playerid, BitStream:bs)
{
    new vehicleid;

    BS_ReadUint16(bs, vehicleid);

    if (GetVehicleModel(vehicleid) < 400)
    {
        return 0;
    }

    return OnVehicleRequestDeath(vehicleid, playerid);
}

forward OnVehicleRequestDeath(vehicleid, killerid);
public OnVehicleRequestDeath(vehicleid, killerid)
{
    new Float:health;

    GetVehicleHealth(vehicleid, health);

    if (health >= 250.0) {
        return 0;
    }

    return 1;
}
```

## Variant 2: check if vehicle is not in water (ColAndreas required)
```pawn
const VehicleDestroyed = 136;

IRPC:VehicleDestroyed(playerid, BitStream:bs)
{
    new vehicleid;

    BS_ReadUint16(bs, vehicleid);

    if (GetVehicleModel(vehicleid) < 400)
    {
        return 0;
    }

    return OnVehicleRequestDeath(vehicleid, playerid);
}

forward OnVehicleRequestDeath(vehicleid, killerid);
public OnVehicleRequestDeath(vehicleid, killerid)
{
    new Float:health, Float:depth, Float:vehicledepth;

    GetVehicleHealth(vehicleid, health);

    if (health >= 250.0 &&
        !CA_IsVehicleInWater(vehicleid, depth, vehicledepth)
    ) {
        return 0;
    }

    return 1;
}
```
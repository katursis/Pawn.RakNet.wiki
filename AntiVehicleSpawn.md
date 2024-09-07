#### Original: [https://github.com/povargek/AntiVehicleSpawn](https://github.com/povargek/AntiVehicleSpawn)

## Variant 1: base check
```pawn
const VehicleDestroyed = 136;

stock IsVehicleUpsideDown(vehicleid)
{
    new Float:quat_w, Float:quat_x, Float:quat_y, Float:quat_z;

    if (GetVehicleRotationQuat(vehicleid, quat_w, quat_x, quat_y, quat_z))
    {
        return (
            floatabs(
                atan2((quat_y * quat_z + quat_w * quat_x) * 2.0,
                    quat_w * quat_w - quat_x * quat_x - quat_y * quat_y + quat_z * quat_z
                )
            ) > 90.0
        );
    }

    return 0;
}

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

    if (health >= 250.0 &&
        !IsVehicleUpsideDown(vehicleid)
    ) {
        return 0;
    }

    return 1;
}
```

## Variant 2: check if vehicle is not in water (MapAndreas required)
```pawn
const VehicleDestroyed = 136;

stock IsVehicleUpsideDown(vehicleid)
{
    new Float:quat_w, Float:quat_x, Float:quat_y, Float:quat_z;

    if (GetVehicleRotationQuat(vehicleid, quat_w, quat_x, quat_y, quat_z))
    {
        return (
            floatabs(
                atan2((quat_y * quat_z + quat_w * quat_x) * 2.0,
                    quat_w * quat_w - quat_x * quat_x - quat_y * quat_y + quat_z * quat_z
                )
            ) > 90.0
        );
    }

    return 0;
}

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
    new Float:X, Float:Y, Float:Z, Float:health;

    GetVehiclePos(vehicleid, X, Y, Z);
    MapAndreas_FindZ_For2DCoord(X, Y, Z);
    GetVehicleHealth(vehicleid, health);

    // If car above the water MapAndreas return a height 0.0
    if (health >= 250.0 &&
        !IsVehicleUpsideDown(vehicleid) &&
        Z != 0.0
    ) {
        return 0;
    }

    return 1;
}
```

## Variant 3: check if vehicle is not in water (ColAndreas required)
```pawn
const VehicleDestroyed = 136;

stock IsVehicleUpsideDown(vehicleid)
{
    new Float:quat_w, Float:quat_x, Float:quat_y, Float:quat_z;

    if (GetVehicleRotationQuat(vehicleid, quat_w, quat_x, quat_y, quat_z))
    {
        return (
            floatabs(
                atan2((quat_y * quat_z + quat_w * quat_x) * 2.0,
                    quat_w * quat_w - quat_x * quat_x - quat_y * quat_y + quat_z * quat_z
                )
            ) > 90.0
        );
    }

    return 0;
}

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
        !CA_IsVehicleInWater(vehicleid, depth, vehicledepth) &&
        !IsVehicleUpsideDown(vehicleid)
    ) {
        return 0;
    }

    return 1;
}
```
Hay dos protocolos: LAN y WAN. Cada uno usa un formato diferente para enviar y recibir los datos.

* LAN: `machine\ntype,value\ntype,value\ntype,value``
    * Machine: El ID del sensor
    * Type: El tipo de dato (Temperatura, humedad, etc)
    * Value: El valor numérico del dato

* WAN: 
```
{
   "timestamp": "Timestamp in the format 'Y-m-dTH:M:S.f'",
   "machine": int ID of "sensor" chip, (ID derived from local IP)
   "shard": int ID of point server,
   "type": "sensor name",
   "value": value of the data,
   "net": wifi, bluetooth, etc
}
```
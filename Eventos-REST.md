# Interfaz REST
La interfaz se usa para ingresar un nuevo evento de un sensor en el sistema.

## URL de API REST
Se require haber iniciado sesión y tener permisos para registrar eventos.  
En particular se puede logear como:  
usuario: sensor1  
clave: sensor1  

### Lista de sensores
`https://[host]/api/sensors/`

### POST nuevo evento
`https://[host]/api/sensors/[id_sensor]/`

## Ejemplo de un POST para agregar un evento:

### Headers
```javascript
{
    'Content-Type': 'application/json'
}
```

### Cuerpo de la solicitud
```javascript
{
    "sensor": 30, //ID del sensor que genera el evento
    "pos_x": null, //Nueva posición en eje X
    "pos_y": null, //Nueva posición en eje Y
    "status": null //Nuevo estado del sensor
}
```

## Interpretación del estado
- Cuando es un sensor con valores discretos: `Event.value == SensorStatus.value`
- Cuando es un sensor continuo `SensorStatus.min_value <= Sensor.current_value <= SensorStatus.max_value`
# Interfaz REST
La interfaz se usa para ingresar un nuevo evento de un sensor en el sistema.

## URL de API REST
Se require haber iniciado sesión y tener permisos para registrar eventos.  
En particular se puede logear como:  
usuario: sensor1  
clave: sensor1  

### Lista de sensores
`https://[host]/api/sensors/`

### PUT nuevo evento
`https://[host]/api/sensors/[id_sensor]/`

## Ejemplo de un PUT para agregar un evento:

### Headers
```javascript
{
    'Content-Type': 'application/json'
}
```

### Cuerpo de la solicitud
```javascript
{
    "current_value": 0, 
    "current_pos_x": 7, 
    "current_pos_y": 75
}
```

## Interpretación del estado
Al llegar un nuevo evento el sensor se actualiza para reflejar el nuevo estado
- Cuando es un sensor con valores discretos: `Sensor.value == SensorStatus.value`
- Cuando es un sensor continuo `SensorStatus.min_value <= Sensor.current_value <= SensorStatus.max_value`
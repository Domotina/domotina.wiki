# Interfaz REST

La interfaz se usa para ingresar un nuevo evento de un sensor en el sistema.

### Direccion (se necesita estar "logged in"):

http://[host]/api/events/

### Ejemplo de un POST para agregar un evento:

Media Type:
application/json

Content:
{
    "sensor": 30, 
    "pos_x": null, 
    "pos_y": null, 
    "status": null
}

### Argumentos
* sensor: models.ForeignKey(Sensor), id del sensor  
* pos_x: models.IntegerField('x position', blank=True, null=True)  
* pos_y: models.IntegerField('y position', blank=True, null=True)  
* status: Representa el nuevo estado del sensor (se cumple que: Sensor.type == SensorStatus.type):  
          Cuando es un sensor con valores discretos:  
Event.value == Sensor.current_value == SensorStatus.value               
Mirar: [Código de Referencia para estados del sensor](https://github.com/Domotina/domotina/wiki/Administrador-de-Django#c%C3%B3digo-de-referencia-para-estados-del-sensor)  
Cuando es un sensor continuo:
Event.value == Sensor.current_value  
El SensorStatus asociado cumple que:  
SensorStatus.min_value <= Sensor.current_value <= SensorStatus.max_value  
	


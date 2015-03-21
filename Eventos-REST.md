# Interfaz REST

La interfaz se usa para ingresar un nuevo evento de un sensor en el sistema.

### Direccion (se necesita estar "logged in"):

http://[host]/api/events/

### POST de un evento:

Media Type:
application/json

Content:
{
    "type": 1, 
    "sensor": 30, 
    "pos_x": null, 
    "pos_y": null, 
    "status": null
}

### Argumentos
type: models.ForeignKey(EventType), id del tipo de evento  
sensor: models.ForeignKey(Sensor), id del sensor  
pos_x: models.IntegerField('x position', blank=True, null=True)  
pos_y: models.IntegerField('y position', blank=True, null=True)  

PRECAUCION!!!!!  
status: Cuando llega un nuevo evento:  
	 Event.status = Sensor.current_status_id = SensorStatus.ref_code  
	 PERO SOLO CUANDO Sensor.type == SensorStatus.type  
         Mirar tabla de 


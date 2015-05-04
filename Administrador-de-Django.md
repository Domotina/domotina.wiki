#Tabla de contenido
- [Módulos](#m%C3%B3dulos)
  - [Auth](#auth)
    - [Users](#users)
  - [Map](#map)
    - [Neighborhoods](#neighborhoods)
    - [Places](#places)
    - [Floors](#floors)
    - [Sensor types](#sensor-types)
    - [Sensor status](#sensor-status)
    - [Sensors](#sensors)
  - [Rule Engine](#rule-engine)

# Módulos
## Auth
Este módulo es proporcionado por el framework de Django.
En este módulo se usará solamente Users.

### Users
En esta parte se crearan los usuarios con la opción +**Add**, Aparecerán _Username_ y _Password_, para finalmente dar clic en Save para guardar. (Esta opción es para datos básicos)
**Opcional**:
Se puede hacer la carga masiva de usuarios a través de _Fixtures_.
![user](http://sim1.subirimagenes.net/img/2015/04/08/150408020439464517.png)

## Map
El módulo Map es uno de los más importantes ya que permite administrar los barrios, sensores, sitios etc. Los cuales veremos a continuación:
(Nota: Siga la siguiente secuencia para crear)

### Neighborhoods
Los barrios se pueden crear ingresando en nombre solamente.
![nei](http://sim1.subirimagenes.net/img/2015/04/08/150408020434464511.png)

### Places
Los sitios pueden ser una apartamento, casa u oficina. Contiene información del propietario _Owner_, previamente creado; el barrio, el nombre del sitio y la url del mapa del sitio.
Notación: para oficinas es: Office y el número de la oficina: 201. Ejemplo: Office 201
Para apartamentos: La letra T con el número de la torre (T10) mas la palabra (AP) mas el numero del apartamento 602. Ejemplo: T10 AP602.
Para casa se escribe la dirección. Ejemplo: Kr 69D St 25-04
![places](http://sim1.subirimagenes.net/img/2015/04/08/150408020435464512.png)

### Floors
Son los pisos que tiene asociado un Place con su respectivo mapa.
![floor](http://sim1.subirimagenes.net/img/2015/04/08/150408020433464510.png)

### Sensor types
Tipos de sensores, esta parte van los tipos de sensor que pueden ser por ejemplo, de movimiento, de luz, de poder etc. ademas de activarlos con _Enable_?. **Precaución**: Al desactivar un tipo de sensor desactiva a todos los sensores que corresponden a ese tipo de sensor.
![types](http://sim1.subirimagenes.net/img/2015/04/08/150408020438464516.png)

### Sensor status
El estado del sensor depende del tipo de sensor se selecciona uno pre-existente,el campo _Icon _se coloca la URL del icono que representa ese estado, _Enable_? se chulea y el campo _Status_ toma solamente **UN ESTADO**, ejemplo si el sensor es de tipo _Luz_ entonces solo va a tener 2 estados: encendido y apagado. Entonces lo que se tendría que hacer es colocar en _Type_: Light en _Status_: On, en _Icon_: la URL que represente una imagen de algo encendido, el _Enabled_?: chuleado y el _Ref code_: para este caso seria 1.(Ver más de [Ref code](https://github.com/Domotina/domotina/wiki/Administrador-de-Django#c%C3%B3digo-de-referencia-para-estados-del-sensor))
![status](http://sim1.subirimagenes.net/img/2015/04/08/150408020438464515.png)

### Sensores continuos
En el Administrador se crea una nuevo tipo de sensor, con un nombre disiente y se chequea la variable **IsContinuos?**, y se guarda.
![secon](http://sia1.subirimagenes.net/img/2015/04/11/150411014216160928.png)
Ahora se crea un nuevo sensor se le selecciona el tipo de sensor y en **Current value** se coloca un valor positivo mayor a 0.
![ser](http://sia1.subirimagenes.net/img/2015/04/11/150411014216500071.png)
En la pagina principal podemos ver el listado de sensores y podemos comparar Current value entre un sensor continuo y uno de 2 estados.
![sers](http://sia1.subirimagenes.net/img/2015/04/11/150411014216970306.png)

### Sensors
El sensor depende del bien (_Assets_) creado con anterioridad y un tipo de sensor (_Sensor type_) pre-existente, se asigna un _Current status id_ con un numero entero, por default es 0, aquí viene la parte de la ubicación del sensor por coordenadas x,y. en el campo _Current X position in map_ y _Current Y position in map_ se digita las coordenadas que van muy de la mano con el mapa como referencia la posición (0,0) es la esquina superior izquierda.
En _Current date_ es la fecha y hora que más actual que el sensor reportó algo, si es la primera vez que se pone en funcionamiento se puede colocar la fecha del día.
![sensors](http://sim1.subirimagenes.net/img/2015/04/08/150408020437464514.png)

## Rule Engine
El motor de reglas se puede configurara para un Sensor y para un cambio de estado dentro de un horario.
![rule](http://sim1.subirimagenes.net/img/2015/04/08/150408020436464513.png)

## Delegate
En este modulo se pude asignar un inmueble a un delegado, este debe estar en el Grupo de Delegados.

![deleadmin](http://sim1.subirimagenes.net/img/2015/05/02/150502111102478314.png)
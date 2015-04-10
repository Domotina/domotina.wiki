# Login
Esta funcionalidad se pude acceder desde las siguientes URLs
* <https://domotina-test.herokuapp.com/> En la parte superior derechas
* <https://domotina-test.herokuapp.com/accounts/login/>
![login1](http://sia1.subirimagenes.net/img/2015/04/01/150401042439665685.png)

Login para el administrador:
* <https://domotina-test.herokuapp.com/admin/>


Con esto separamos los usuarios (Propietarios de los inmuebles) y los administradores de la plataforma, para que accedan a las demás funcionalidades. Se debe llenar las casillas _Username_ y _Password_ con datos validos en caso de tener datos erróneos pasará a una nueva pagina con un mensaje:
> "Please enter a correct username and password. Note that both fields may be case-sensitive.".

# Mosaico de inmuebles*(Places) 
Una vez logueado aparecen los sitios registrados del usuario ya sea apartamento, casa u oficina.
![place](http://sia1.subirimagenes.net/img/2015/04/01/150401044029506059.png)

# Mapa del inmueble con eventos y alarmas 
Cuando se cliquea el en sitio se muestra el mapa del sitio 
![map](http://sim1.subirimagenes.net/img/2015/04/08/150408012426464473.png)

Al cliquear la opción de **All sensors**, dando clic muestra los tipos de sensor para filtrar.
![map2filtro](http://sia1.subirimagenes.net/img/2015/04/11/150411123815261673.png)

## PopUp sensor
Cuando se cliquea un sensor en el mapa este muestra la información que lo contiene.
![pop](http://sia1.subirimagenes.net/img/2015/04/08/150408030344144249.png)

## Pisos
Cuando un inmueble tenga pisos por ejemplo una casa o un apartamento duplex, aparecerá unos botones en la parte inferior del mapa que le indican el piso en el que está y cual es el siguiente o anterior.
![piso](http://sia1.subirimagenes.net/img/2015/04/08/150408030940683000.png)
*Aplica solo para apartamento, casa u oficina.

# Ingreso de eventos (REST)
Clic [aquí](https://github.com/Domotina/domotina/wiki/Eventos-REST).

# Usuario de la Central
En esta pagina el usuario de la central puede manejar opciones de administración.
![central](http://sim1.subirimagenes.net/img/2015/04/08/150408022255464520.png)

## Mosaico de opciones
* Creación masiva de inmuebles

Esta opción el usuario de la central puede crear inmuebles de manera masiva ejemplo la creación de todo un edificio de apartamentos con solo llenar un formulario.
![mas](http://sim1.subirimagenes.net/img/2015/04/09/150409052400465085.png)
* Administración de propietarios 
  * **Create Owners**: 
Creación de nuevos propietarios. ![crea](http://sim1.subirimagenes.net/img/2015/04/09/150409052403465087.png)
  * **File upload**: 
Cargue masivo de nuevos propietarios por medio de un archivo cvs. ![masive](http://sim1.subirimagenes.net/img/2015/04/09/150409052402465086.png)



# Gestión de Sensores

Domotina desde la administración del inmueble cuenta con la opción de configurar los sensores que se encuentran en las zonas de la oficina u hogar. En el menú superior se encuentra la opción **Sensors**:
![sen](http://sia1.subirimagenes.net/img/2015/04/10/150410070901887688.png)

Se listan los sensores que estén asociados al inmueble:
![list](http://sia1.subirimagenes.net/img/2015/04/10/150410070859510056.png)

Para crear un sensor clic en **Create Sensors**, se despliega una nueva ventana con un formulario para la creación:
![create](http://sia1.subirimagenes.net/img/2015/04/10/150410070900620214.png)

# Motor de reglas

El motor de reglas de Domotina esta diseñado para la definición y control de evento emitidos por lo sensores registrado en la central. Tiene como enfoques la delimitación de los lugar y tiempos en los cuales un sensor puede o no estar, y de igual forma las acciones a tomar por parte del sistema cuando algún evento señala que se ha roto una reglas.

Actualmente, el motor de reglas solo esta limitado para hacer el seguimiento a evento de sensor de valores discretos en un periodos específicos de tiempo. Pero se espero al finalizar el desarrollo, hacer configuración por lugares y pisos del inmuebles, cronogramas por día, semana, mes y fecha especificas y de ser posibles, reglas globales para todo el inmueble.
![re](http://sim1.subirimagenes.net/img/2015/04/09/150409052358465084.png)

###Funciones actuales:
* Programación diaria con única acción.
![ew](http://sim1.subirimagenes.net/img/2015/04/09/150409052357465083.png)
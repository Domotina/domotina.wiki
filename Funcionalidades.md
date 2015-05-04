# Contenido
* [Login](#login)
* [Mosaico de inmuebles](#mosaico-de-inmuebles)
* [Mapa de inmueble](#mapa-del-inmueble)
  * [PopUps](#popups)
  * [Pisos](#pisos)
* [Ingreso de eventos (REST)](Eventos-REST)
* [Gestión de Sensores](https://github.com/Domotina/domotina/wiki/Funcionalidades#gesti%C3%B3n-de-sensores)
* [Motor de reglas](https://github.com/Domotina/domotina/wiki/Funcionalidades#motor-de-reglas)
* [Reportes](https://github.com/Domotina/domotina/wiki/Funcionalidades#reportes)
* [Históricos](https://github.com/Domotina/domotina/wiki/Funcionalidades#hist%C3%B3ricos)
* [Delegados](https://github.com/Domotina/domotina/wiki/Funcionalidades#delegados)
* [Segmentar el mapa](https://github.com/Domotina/domotina/wiki/Funcionalidades#segmentaci%C3%B3n-del-mapa)
* [Usuario de la Central](https://github.com/Domotina/domotina/wiki/Funcionalidades#usuario-de-la-central)
* [Creación masiva de inmuebles](https://github.com/Domotina/domotina/wiki/Funcionalidades#creaci%C3%B3n-masiva-de-inmuebles)
* [Administración de propietarios](https://github.com/Domotina/domotina/wiki/Funcionalidades#administraci%C3%B3n-de-propietarios)
* [Generador de Reportes](https://github.com/Domotina/domotina/wiki/Funcionalidades#generador-de-reportes)
* [Administration Delegate Owners](https://github.com/Domotina/domotina/wiki/Funcionalidades#buildingsurbanizations)

# Login
Esta funcionalidad se pude acceder desde las siguientes URLs
* <https://domotina.herokuapp.com/> En la parte superior derechas
* <https://domotina.herokuapp.com/accounts/login/>
* <https://domotina.herokuapp.com/api-auth/login/>
![login1](http://sia1.subirimagenes.net/img/2015/04/01/150401042439665685.png)

## Usuario y contraseñas
Usuario: domotina pass: domotina tiene un delegado asignado

Otros usuarios:

Usuario: user pass: user 

Usuario delegado: buildersmart pass: buildersmart

Usuario: djimenez pass: domotina

Usuario: kaos pass: DOMOTINA123 (Tiene un inmueble de 2 pisos)

##Login para el administrador:
* <https://domotina-test.herokuapp.com/admin/>

Con esto separamos los usuarios (Propietarios de los inmuebles) y los administradores de la plataforma, para que accedan a las demás funcionalidades. Se debe llenar las casillas _Username_ y _Password_ con datos validos en caso de tener datos erróneos pasará a una nueva pagina con un mensaje:
> "Please enter a correct username and password. Note that both fields may be case-sensitive.".

# Mosaico de inmuebles
Una vez logueado aparecen los sitios registrados del usuario ya sea apartamento, casa u oficina.
![place](http://sia1.subirimagenes.net/img/2015/04/01/150401044029506059.png)

# Mapa del inmueble
Cuando se cliquea el en sitio se muestra el mapa del sitio se muestra el mapa del inmueble. En caso de que el inmueble cuente con más de un piso, se puede usar el paginador abajo del mapa para navegarlos. Adicionalmente, se muestra un listado de alarmas y eventos correspondientes al piso seleccionado.
![map](http://sim1.subirimagenes.net/img/2015/05/02/150502105358478295.png)

Al cliquear la opción de **All sensors**, dando clic muestra los tipos de sensor para filtrar.
![map2filtro](http://sim1.subirimagenes.net/img/2015/05/02/150502105608478297.png)

## PopUps
Cuando se cliquea un sensor en el mapa este muestra la información que lo contiene.
![pop](http://sim1.subirimagenes.net/img/2015/05/02/150502110402478303.png)

## Pisos
Cuando un inmueble tenga pisos por ejemplo una casa o un apartamento duplex, aparecerá unos botones en la parte inferior del mapa que le indican el piso en el que está y cual es el siguiente o anterior.
![piso](http://sim1.subirimagenes.net/img/2015/05/02/150502110519478305.png)
*Aplica solo para apartamento, casa u oficina.

# Registro de eventos
Clic [aquí](https://github.com/Domotina/domotina/wiki/Eventos-REST).

# Gestión de Sensores

Domotina desde la administración del inmueble cuenta con la opción de configurar los sensores que se encuentran en las zonas de la oficina u hogar. En el menú lateral se encuentra la opción **Sensors**:
![sen](http://sim1.subirimagenes.net/img/2015/05/02/150502104838478289.png)

Se listan los sensores que estén asociados al inmueble:
![list](http://sia1.subirimagenes.net/img/2015/04/10/150410070859510056.png)

Para crear un sensor clic en **Create Sensors**, se despliega una nueva ventana con un formulario para la creación:
![create](http://sia1.subirimagenes.net/img/2015/04/10/150410070900620214.png)

# Motor de reglas

El motor de reglas de Domotina esta diseñado para la definición y control de evento emitidos por lo sensores registrado en la central. Tiene como enfoques la delimitación de los lugar y tiempos en los cuales un sensor puede o no estar, y de igual forma las acciones a tomar por parte del sistema cuando algún evento señala que se ha roto una reglas.

Actualmente, el motor de reglas esta limitado para hacer el seguimiento a eventos en un periodo específico de tiempo. Pero se espera al finalizar el desarrollo, hacer configuración por lugares y pisos del inmuebles, cronogramas por día, semana, mes y fecha especificas y de ser posibles, reglas globales para todo el inmueble.
![re](http://sim1.subirimagenes.net/img/2015/04/09/150409052358465084.png)

* Programación diaria con única acción.
![ew](http://sim1.subirimagenes.net/img/2015/04/09/150409052357465083.png)

## Reportes
Como propietario, en el menú lateral izquierdo se selecciona **Reports**. En esta pagina se pude seleccionar un rango de fechas y seleccionar un tipo de salida ya sea pdf o por pantalla.
![re](http://sia1.subirimagenes.net/img/2015/04/23/150423065014798685.png)


## Históricos
En el menú lateral izquierdo se selecciona **History**. Esta pagina maneja los eventos históricos del inmueble se pude filtrar por pisos, fecha y hora.
![hist](http://sim1.subirimagenes.net/img/2015/05/02/150502104006478280.png)

## Delegados
En el menú lateral izquierdo se selecciona **Delegate**. En esta pagina aparece el listado de Delegados que tiene asignado a ese inmueble y una acción posible que es **EDITAR PERMISOS**.
![de1](http://sim1.subirimagenes.net/img/2015/05/02/150502103959478279.png)
Al Acceder a Editar se muestra la lista de permisos que tiene actualmente, puede habilitar o deshabilitar los permisos que desee. (Advertencia: algunos permisos restringuen accesos por encima de otros.)
![de](http://sim1.subirimagenes.net/img/2015/05/02/150502103957478278.png)

## Segmentación del mapa
Esta herramienta es disponible desde que se inicia el mapa en el inmueble, aparece una lupa sobre el mapa en el cual se puede hacer clic o pasa por encima el puntero de Mouse para que acerque la imagen.
![seg](http://oi62.tinypic.com/1z3wewx.jpg)

# Usuario de la Central
En esta pagina el usuario de la central puede manejar opciones de administración.
![central](http://sia1.subirimagenes.net/img/2015/04/20/150420055536268553.png)

## Creación masiva de inmuebles
Esta opción el usuario de la central puede crear inmuebles de manera masiva ejemplo la creación de todo un edificio de apartamentos con solo llenar un formulario.
![mas](http://sia1.subirimagenes.net/img/2015/04/20/150420055535389525.png)
## Administración de propietarios 
### Crear usuario por formulario
Creación de nuevos propietarios. ![crea](http://sim1.subirimagenes.net/img/2015/04/09/150409052403465087.png)
### Cargar archivo CSV de usuarios
Cargue masivo de nuevos propietarios por medio de un archivo cvs.
El archivo CSV debe estar conformado por los siguientes campos **SIN ENCABEZADOS**:
```
username,firstname,lastname,email
```

Ejemplo de un archivo CSV:
```
afesguerra,andres,esguerra,af.esguerra10@uniandes.edu.co
cvhernandez,cindy,hernandez,cv.hernandez10@uniandes.edu.co
lfmendivelso,felipe,mendivelso,lf.mendivelso10@uniandes.edu.co
jjalarcon,jhonatan,alarcon,jj.alarcon10@uniandes.edu.co
```
![masive](http://sim1.subirimagenes.net/img/2015/04/09/150409052402465086.png)

## Generador de reportes
Como usuario de la central, en la ventana principal selecciono **Month Report**, para generar reportes mensuales. seleccione el año, mes y edificio para generar el reporte.
![month](http://sia1.subirimagenes.net/img/2015/04/23/150423070437868141.png)

## Buildings/Urbanizations
Administra los Edificios y Urbanizaciones, se pueden editar los campos nombre, Dirección y Tipo.
![buil](http://oi61.tinypic.com/avsy8i.jpg)
Para la creación de una urbanización/edificio se cliquea Create Buildings/Urbanizations y se despliega un formulario, solo se llena el nombre y el tipo de barrio.
![bui](http://oi59.tinypic.com/5ciwz8.jpg)

## Administration Delegate Owners
En este modulo se contempla la creación de los Delegados, con sus respectivos datos y asignación de permisos por propietario e inmueble, por defecto solo tiene marcado el permiso _**View property**_, ya que sin este permiso por más que tenga los otros permisos activos no podrá entrar a la vista principal.
![delegate](http://sim1.subirimagenes.net/img/2015/05/02/150502103949478276.png)

Debe seleccionarse un propietario para que se despliegue un menú con sus inmuebles.
![dele2](http://sim1.subirimagenes.net/img/2015/05/02/150502103947478275.png)
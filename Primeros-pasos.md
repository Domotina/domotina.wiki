## Como Administrador
Antes que nada se deben verifique que existen datos creados en la base de datos, sino debe crear los usuario y asignarle su apartamento/casa/oficina, bienes, tipos de sensores y sensores. Ver en [Map el orden de configuración](https://github.com/Domotina/domotina/wiki/Administrador-de-Django#map).
![admin](http://sim1.subirimagenes.net/img/2015/04/08/150408012829464474.png)

## Como usuario (Propietario del inmueble)
Ingrese a la pagina principal y de clic en el boton Login de la parte superior derecha.
![Login](http://sia1.subirimagenes.net/img/2015/04/01/150401042431661663.png)

Debe loguearse con el usuario y contraseña que el administrador le creó. 
![login1](http://sia1.subirimagenes.net/img/2015/04/01/150401042439665685.png)

Una vez se se autentique correctamente, puede verificar sus sitios en el Mosaico de inmuebles (Place), si no ve ningún sitio, por favor comuníquese con el administrador.

![login2](http://sia1.subirimagenes.net/img/2015/04/01/15040104354918531.png)


**Selección de un sitio**:


Una vez seleccionado se mostrará en una nueva página el mapa del sitio que escogió y los diferentes sensores que tiene activo, también en la parte derecha encontrará el top de las últimas Alarmas y en la parte inferior del mapa el top de los últimos eventos de sus bienes. En caso de generarse una alarma se le notificará vía Email.
![place](https://camo.githubusercontent.com/a39425b8d978872f4acae23c0eaa1bf2b46e5026/687474703a2f2f73696d312e7375626972696d6167656e65732e6e65742f696d672f323031352f30352f30322f3135303530323130353335383437383239352e706e67)


**Nota**:

Si ve algún dato erróneo o tiene dudas por favor comuníquese con el administrador.

## Reglas
Puede crear reglas para la administración de sus pertenencias, haciendo clic en **Rules**, se desplegará una nueva pagina donde le mostrará el listado de las reglas.
![rule1](http://sim1.subirimagenes.net/img/2015/04/08/150408023650464521.png)

Para crear una nueva regla haga clic en **Create Rule** y se desplegará un formulario donde le pedirá llenar unos datos para esa regla.
![rule2](http://sim1.subirimagenes.net/img/2015/04/08/150408023651464522.png)

## Como Usuario de la Central
Puede utilizar el login del inicio, una vez que se valide las credenciales aparecerá una nueva pagina donde le mostrara la opción de crear usuario propietarios, carga masiva de propietarios y creación masiva de inmuebles.
![central](http://sia1.subirimagenes.net/img/2015/04/20/150420055536268553.png)

Ver más [opciones](https://github.com/Domotina/domotina/wiki/Funcionalidades#mosaico-de-opciones).

## Como reportar Issues (Bugs)
Para reportar Issues (Bugs) de Domotina puedes entrar a https://github.com/Domotina/domotina/issues?q=is%3Aopen+is%3Aissue el único requisito es tener una cuenta de GitHub.
### Pasos:
1. Una vez ingresado a la página de [reporte](https://github.com/Domotina/domotina/issues?q=is%3Aopen+is%3Aissue) se da clic en el botón New Issues.
2. En la ventana aparece el avatar de la persona logueada, un **titulo** y la **descripción**.

2.1. Como recomendación en el titulo, colocar la Historia de usuario relacionada con el bug, Ej. HU001 Error de Login. (Para ver las HU clic [aquí](http://kunagi-domotina.rhcloud.com/kunagi/#project=fcc91018-a807-4a7b-b49b-1448ffc2f831-1|page=Whiteboard)) La resolución del bug puede tomar unas horas hasta unos cuantos días dependiendo del nivel de complejidad. 

2.2. En la Descripción: Un breve resumen de lo que sucedió y colocar los pasos para replicar el bug, con el usuario que usó.

**Consejo**: 
1. Si lo que va a reportar **no es un error** de funcionamiento sino que una observación de mejora, por favor en la descripción aclararlo y en el titulo colocar Oportunidad de Mejora. Ejemplo HU001 Oportunidad de mejora de Login, En la Descripción: Cambiar el color de la letra del titulo.
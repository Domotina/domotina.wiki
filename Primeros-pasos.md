## Como Administrador
Antes que nada se deben verifique que existen datos creados en la base de datos, sino debe crear los usuario y asignarle su apartamento/casa/oficina, bienes, tipos de sensores y sensores. Ver en [Map el orden de configuración](https://github.com/Domotina/domotina/wiki/Administrador-de-Django#map).

## Como usuario (Propietario del inmueble)
Debe loguearse con el usuario y contraseña que el administrador le creó, una vez se se autentique correctamente, puede verificar sus sitios en el Mosaico de inmuebles (Place), si no ve ningún sitio, por favor comuníquese con el administrador. 


**Selección de un sitio**:


Una vez seleccionado, se mostrará en una nueva página el mapa del sitio que escogió y los diferentes sensores que tiene activo, también en la parte derecha encontrará el top de las últimas Alarmas y en la parte inferior del mapa el top de los últimos eventos de sus bienes. En caso de generarse una alarma se le notificará vía Email.


**Nota**:

Si ve algún dato erróneo o tiene dudas por favor comuníquese con el administrador.


## Como reportar Issues (Bugs)
Para reportar Issues (Bugs) de Domotina puedes entrar a https://github.com/Domotina/domotina/issues?q=is%3Aopen+is%3Aissue el único requisito es tener una cuenta de GitHub.
### Pasos:
1. Una vez ingresado a la página de [reporte](https://github.com/Domotina/domotina/issues?q=is%3Aopen+is%3Aissue) se da clic en el botón New Issues.
2. En la ventana aparece el avatar de la persona logueada, un **titulo** y la **descripción**.

2.1. Como recomendación en el titulo, colocar la Historia de usuario relacionada con el bug, Ej. HU001 Error de Login. (Para ver las HU clic [aquí](http://kunagi-domotina.rhcloud.com/kunagi/#project=fcc91018-a807-4a7b-b49b-1448ffc2f831-1|page=Whiteboard)) La resolución del bug puede tomar unas horas hasta unos cuantos días dependiendo del nivel de complejidad. 

2.2. En la Descripción: Un breve resumen de lo que sucedió y colocar los pasos para replicar el bug, con el usuario que usó.

**Consejo**: 
1. Si lo que va a reportar **no es un error** de funcionamiento sino que una observación de mejora, por favor en la descripción aclararlo y en el titulo colocar Oportunidad de Mejora. Ejemplo HU001 Oportunidad de mejora de Login, En la Descripción: Cambiar el color de la letra del titulo.
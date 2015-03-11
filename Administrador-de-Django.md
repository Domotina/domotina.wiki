# Módulos

## Auth
Este módulo es proporcionado por el framework de Django.
En este módulo se usará solamente Users.

## Users
En esta parte se crearan los usuarios con la opción +**Add**, Aparecerán _Username_ y _Password_, para finalmente dar clic en Save para guardar. (Esta opción es para datos básicos)
**Opcional**:
Se puede hacer el cargue masivo de usuario a través de un Fixtures.

## Event_Manager
Este modulo controla los eventos generados por los sensores.
En el administrador podemos crear un tipo de evento, por ejemplo de tipo movimiento o de poder.
Se le pude asignar un _Name_, _Description_ y una opción de _Is critical_.

## Map
El módulo Map es uno de los más importantes ya que permite administrar los barrios, sensores, sitios etc. Los cuales veremos a continuación:
(Nota: Siga la siguiente secuencia para crear)
### Neighborhoods
Los barrios se pueden crear ingresando en nombre solamente.

### Places
Los sitios pueden ser una apartamento, casa u oficina. Contiene información del propietario _Owner_, previamente creado; el barrio, el nombre del sitio y la url del mapa del sitio.
### Assets


### Sensor status

### Sensor types

### Sensors

# Manual de instalación del módulo de almacenamiento de datos
En esta sección se explicarán los pasos necesarios para construir el módulo de la base de datos de manera exacta a la que existe en el estado actual del proyecto.


## Instalación del sistema operativo
La instalación de elasticsearch se ha realizado en una Raspberry Pi 3 con [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/) como sistema operativo.
Raspbian Lite es una versión mucho más ligera (y sin interfaz) de Raspbian. Se decidió usar este sistema operativo para que la mayor parte de los recursos de la Raspberry se centrasen en elasticsearch.

## Instalación de elasticsearch
Hay varias maneras de instalar elasticsearch. La que se llevo a cabo fue mediante un [paquete Debian](https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html). Una vez seguidos los pasos del tutorial de instalacion, para comprobar si se ha instalado correctamente, se ejecuta en la terminal el siguiente comando:

`curl -XGET "http://localhost:9200"`
 
y la salida debería ser como en la siguiente imagen



## Settings y Mapping

## Instalación de la API para acceder a elasticsearch 


# Manual de instalación del módulo de almacenamiento de datos
En esta sección se explicarán los pasos necesarios para construir el módulo de la base de datos de manera exacta a la que existe en el estado actual del proyecto.


## Instalación del sistema operativo
La instalación de elasticsearch se ha realizado en una Raspberry Pi 3 con [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/) como sistema operativo.
Raspbian Lite es una versión mucho más ligera (y sin interfaz) de Raspbian. Se decidió usar este sistema operativo para que la mayor parte de los recursos de la Raspberry se centrasen en elasticsearch.

## Instalación de elasticsearch
Hay varias maneras de instalar elasticsearch. La que se llevo a cabo fue mediante un [paquete Debian](https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html). Una vez seguidos los pasos del tutorial de instalacion, para comprobar si se ha instalado correctamente, se ejecuta en la terminal el siguiente comando:

`curl -XGET "http://localhost:9200"`
 
y la salida debería ser como en la siguiente imagen:

![image](https://user-images.githubusercontent.com/22151181/57478737-040df900-729c-11e9-81a8-2cba54bf54ac.png)

En caso de que salga un mensaje de error, ejecutar `sudo service elasticsearch status` para comprobar si esta todo correcto. Proporcionará una salida con un punto que depende del estado tendrá un color u otro. Las posibilidades son las siguientes:
* Rojo: Ha habido un error
* Verde: Elasticsearch está funcionando
* Gris: Es necesario iniciar el servicio. Ejecuta 'sudo service elasticsearch start'

Si el color es rojo y se está utilizando una Raspberry, el error puede darse debido a que la memoria RAM aplicada por defecto a elasticsearch es superior a la que contiene la Raspberry. Para asignarle menos es necesario configurar el archivo '/etc/elasticsearch/jvm.options' y cambiar/añadir los siguientes valores:

![image](https://user-images.githubusercontent.com/22151181/57478786-23a52180-729c-11e9-8d8d-966cf5af07fb.png)

## Settings y Mapping
Una vez elasticsearch esté perfectamente instalado, es necesario definir los índices (que son el equivalente a una base de datos relacional) para los datos que necesitamos almacenar. En este caso necesitaremos 2 indices: _users_ y _words_ para almaccenar los usuarios registrados y las palabras a las que se podrá acceder desde la aplicación. Esta información, que es la que forma la arquitectura de esta base de datos, se almacena en lo que se conoce como _mapping_. Este debe tener la siguiente estructura:

```
{
  "words" : {
    "mappings" : {
      "_doc" : {
        "properties" : {
          "difficulty" : {
            "type" : "long"
          },
          "lang" : {
            "type" : "text",
            "fields" : {
              "keyword" : {
                "type" : "keyword",
                "ignore_above" : 256
              }
            }
          },
          "word" : {
            "type" : "text",
            "fields" : {
              "keyword" : {
                "type" : "keyword",
                "ignore_above" : 256
              }
            }
          }
        }
      }
    }
  }
}
```

## Lista de palabras

## Instalación de la API para acceder a elasticsearch 


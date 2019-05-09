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

Si el color es rojo y se está utilizando una Raspberry, el error puede darse debido a que la memoria RAM aplicada por defecto a elasticsearch es superior a la que contiene la Raspberry. Para asignarle menos es necesario configurar el archivo `/etc/elasticsearch/jvm.options` y cambiar/añadir los siguientes valores:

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
            "type" : "text"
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
          "successful_users" : {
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
  },
  "users" : {
    "mappings" : {
      "_doc" : {
        "properties" : {
          "difficulty" : {
            "type" : "long"
          },
          "easy_level_words" : {
            "type" : "long"
          },
          "hard_level_words" : {
            "type" : "long"
          },
          "language" : {
            "type" : "text",
            "fields" : {
              "keyword" : {
                "type" : "keyword",
                "ignore_above" : 256
              }
            }
          },
          "medium_level_words" : {
            "type" : "long"
          },
          "name" : {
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
Para crear índices con el _mapping_ deseado, seguir el siguiente [tutorial](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-put-mapping.html) 

Además, a nivel de recursos, cada índice tiene unos _settings_. En estos se pueden añadir diferentes analizadores semánticos que pueden ser útiles. Los _settings_ de la base de datos está por defecto. Tiene la siguiente estructura:

```
{
  "words" : {
    "settings" : {
      "index" : {
        "creation_date" : "1552755154130",
        "number_of_shards" : "5",
        "number_of_replicas" : "1",
        "uuid" : "dn8CqbfAT1agwFKTivO90Q",
        "version" : {
          "created" : "6060299"
        },
        "provided_name" : "words"
      }
    }
  },
  "users" : {
    "settings" : {
      "index" : {
        "creation_date" : "1554409805547",
        "number_of_shards" : "5",
        "number_of_replicas" : "1",
        "uuid" : "pX7b0LTHQC6UgJrsKUYSng",
        "version" : {
          "created" : "6060299"
        },
        "provided_name" : "users"
      }
    }
  }
}
```
Para modificarl los _settings_, seguir los pasos del siguiente [tutorial](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-update-settings.html)

## Lista de palabras
Las listas de palabras que se utilizan actualmente en la aplicación son las que se encuentran en el directorio `words/`, dentro del directorio del proyecto, previamente mostrado, excepto las palabras holandesas. La carpeta contiene los siguientes ficheros:

![image](https://user-images.githubusercontent.com/22151181/57481767-3111da00-72a3-11e9-8db5-bb41e03fdad8.png)

La carpeta también contiene un script (cleaning_words.py) con varias funciones que son útiles para poder añadir nuevas listas de palabras a elasticsearch. Para importar las palabras en elasticsearch, se recomienda seguir el siguiente [tutorial](https://towardsdatascience.com/elasticsearch-tutorial-for-beginners-using-python-b9cb48edcedc) básico sobre elasticsearch en python, que contiene información sobre como realizar inserciones a elasticsearch de manera sencilla.

## Instalación de la API para acceder a elasticsearch 

En este apartado se mostrara el directorio con el código que ejecuta la API y la base de datos elasticsearch, además de cómo dar acceso externo a la misma y como lanzar la API. La estructura del directorio es el siguiente:

![image](https://user-images.githubusercontent.com/22151181/57482471-ff017780-72a4-11e9-8eb8-dae97d8ea1f3.png)

La API está realizada con un microframework de python llamado [Flask](http://flask.pocoo.org/). Para su ejecución solo es necesario ejecutarla como un fichero python normal (python3 base.py). Aun así, como se requiere que cada vez que se reinicie la Raspberry, la API se esté ejecutando, se activará una cron (esto hace que un script se ejecute periodicamente). Para ello, es necesario seguir los siguientes pasos:

1. `sudo crontab -e` para acceder al archivo crontab
2. Añadir la siguiente linea `@reboot /usr/bin/python3 /path/to/project/Salk/api-database/base.py`

Otra manera de lanzarlo manualmente y que se esté ejecutando hasta que la Raspberry se apague o reinicie, aunque lo lancemos desde remoto, es utilizando el comando nohut de la siguiente manera: 

`nohup sudo python3 /path/to/project/Salk/api-database/base.py &`

Por último, será necesario configurar el router al que esté conectada la Raspberry (se recomienda conexión por cable) para que se pueda acceder externamente, indicando la ip de la Raspberry y el puerto por el que se quiere realizar la conexión. 


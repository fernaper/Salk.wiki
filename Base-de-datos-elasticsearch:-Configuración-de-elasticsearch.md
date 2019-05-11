# Configuración de elasticsearch
En esta sección se aborda cómo configurar elasticsearch, con su correspondiente arquitectura y sus índices.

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
Para modificar los _settings_, seguir los pasos del siguiente [tutorial](https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-update-settings.html)

Por último, todas las consultas a elasticsearch se realizan mediante las diferentes funciones escritas en _model.py_

## Lista de palabras
Las listas de palabras que se utilizan actualmente en la aplicación son las que se encuentran en el directorio `words/`, dentro del directorio del proyecto, previamente mostrado, excepto las palabras holandesas. La carpeta contiene los siguientes ficheros:

![image](https://user-images.githubusercontent.com/22151181/57481767-3111da00-72a3-11e9-8db5-bb41e03fdad8.png)

La carpeta también contiene un script (cleaning_words.py) con varias funciones que son útiles para poder añadir nuevas listas de palabras a elasticsearch. Para importar las palabras en elasticsearch, se recomienda seguir el siguiente [tutorial](https://towardsdatascience.com/elasticsearch-tutorial-for-beginners-using-python-b9cb48edcedc) básico sobre elasticsearch en python, que contiene información sobre como realizar inserciones a elasticsearch de manera sencilla.

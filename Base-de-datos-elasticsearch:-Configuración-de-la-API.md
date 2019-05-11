# Configuración de la API
En esta sección se explica cómo convertir el sistema creado en la Raspberry Pi 3 en una API que conecte con la App de Android, además de explicar el funcionamiento de manera específica, de las posibles llamadas que se pueden realizar.

## Instalación de la API para acceder a elasticsearch 

En este apartado se mostrara el directorio con el código que ejecuta la API y la base de datos elasticsearch, además de cómo dar acceso externo a la misma y como lanzar la API. La estructura del directorio es el siguiente:

![image](https://user-images.githubusercontent.com/22151181/57482471-ff017780-72a4-11e9-8eb8-dae97d8ea1f3.png)

La API está realizada con un microframework de python llamado [Flask](http://flask.pocoo.org/). Para su ejecución solo es necesario ejecutarla como un fichero python normal (python3 base.py). Aun así, como se requiere que cada vez que se reinicie la Raspberry, la API se esté ejecutando, se activará una cron (esto hace que un script se ejecute periodicamente). Para ello, es necesario seguir los siguientes pasos:

1. `sudo crontab -e` para acceder al archivo crontab
2. Añadir la siguiente linea `@reboot /usr/bin/python3 /path/to/project/Salk/api-database/base.py`

Otra manera de lanzarlo manualmente y que se esté ejecutando hasta que la Raspberry se apague o reinicie, aunque lo lancemos desde remoto, es utilizando el comando nohut de la siguiente manera: 

`nohup sudo python3 /path/to/project/Salk/api-database/base.py &`

Por último, será necesario configurar el router al que esté conectada la Raspberry (se recomienda conexión por cable) para que se pueda acceder externamente, indicando la ip de la Raspberry y el puerto por el que se quiere realizar la conexión.

## Funciones actuales de la API

Las funciones que se pueden ejecutar son las siguientes (con sus respectivas url:

* **/** -> Devuelve la ip pública del dispositivo. Su utildad principal es ver que la API esta lanzada correctamente y funciona.
* **/connection** -> Devuelve el estado de elasticsearch. Sirve para comprobar que el servicio de elasticsearch está lanzado correctamente.
* **/set_language** -> Cambia el idioma de uso de un usuario. Se le pasa por parámetro el identificador de usuario y el idioma a aplicar.
* **/set_difficulty** -> Cambia el nivel de dificultad que utiliza un usuario. Se le pasa por parámetro el identificador de usuario y el nivel de dificultad a aplicar.
* **/create_user** -> Esta función comprueba si un usuario existe en la base de datos. Si existe, se realiza el acceso con la cuenta de dicho usuario, en caso contrario se crea un nuevo usuario con los datos pasados por parámetro. Se pasa por parámetro el identificador de usuario y el idioma (de forma opcional).
* **/get_user** -> Devuelve la información sobre nivel de dificultad e idioma de un usuario. Se pasa por parámetro el identificador de usuario.
* **/get_word** -> Devuelve una lista de palabras separadas por espacios, de un idioma y con una dificultad. Aunque solo se necesite una palabra, se devuelve una lista para que las llamadas a la API se realicen cada menos tiempo. Se pasa por parámetro el identificador de usuario y la dificultad de las palabras (medida en función de su longitud).
* **/get_phrase** -> Se devuelve una lista de palabras para utilizar en una frase. La cantidad de palabras (i.e: longitud de la frase) depende del nivel de dificultad del usuario. La dificultad de las palabras se calcula aleatoriamente. Se pasan como parámetros el identificador de usuario y el nivel de dificultad.

Es importante mencionar que en estas últimas dos funciones, nunca se va a devolver una palabra ya acertada por un usuario (se da por hecho que si la ha acertado la ha aprendido.

* **/get_score** -> Devuelve el número de palabras acertadas por el usuario, en todos los niveles y también el total de las mismas, independientemente del idioma. Se pasa por parámetro el identificador de usuario.
* **/record_success** -> Se llama a esta función cuando un usuario acierta una palabra. Se almacena en un atributo de la palabra el identificador del usuario que ha acertado la palabra para que no le vuelva a salir en otras consultas. También aumenta la cuenta de palabras acertadas por el usuario. Se le pasa por parámetro el identificador de usuario, la palabra acertada y el nivel de dificultad en el que ha acertado la palabra.



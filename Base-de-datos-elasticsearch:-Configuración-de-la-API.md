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

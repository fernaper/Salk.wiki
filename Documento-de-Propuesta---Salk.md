# SALK

<br><img src="https://i.ibb.co/HV3N0nf/Salk.png" width="300" alt="Salk"/><br>

# Integrantes
Grupo 4
* Antonio Barral Gago
* Enrique Campos Martínez
* Juan Mas Aguilar
* Fernando Pérez Gutiérrez

# Motivación

Existen aplicaciones para aprender diversos idiomas como Duolingo<sup>1</sup> o Babbel<sup>2</sup>. No obstante, en una sociedad en la que todo el mundo rema hacia la inclusión social de las personas, es un hecho que el conocimiento de lenguaje de signos está limitado a una minoría preocupante. Si salimos al mercado, existen pocas soluciones para este problema, y la mayoría de ellas presentan únicamente cursos online o físicos que no son cómodos y asequibles para la gente de a pie. Es por eso que el objetivo es hacer del aprendizaje de la lengua de signos algo que cualquiera pueda hacer en cualquier sitio y en cualquier momento.


# Descripción

El objetivo de este proyecto es crear una aplicación móvil para aprender, escalonadamente, el lenguaje de signos alfabético. En un principio sólo contemplará esta modalidad de lenguaje de signos ya que es la más universal, dado que la mayoría de los países tienen su propia variante vinculada al idioma hablado.

La forma en la que se llevará a cabo consiste en un sistema de niveles y dificultades asociadas a los mismos. De esta forma el usuario empezará teniendo que aprender de manera guiada únicamente las letras por separado, para posteriormente pasar a construir palabras y frases más elaboradas.

El usuario utilizará la cámara de su dispositivo móvil para interactuar diréctamente con la aplicación. De este modo, la aplicación es capaz de dar un feedback en tiempo real al usuario de cómo de bien se está comunicando en lenguaje de signos alfabético.


## Funcionalidades:

* Aprendizaje incremental. Basado en niveles que irán desde lo más sencillo, hasta lo más complejo tomando como referencia aspectos como la longitud de la frase, la dificultad de representar cada letra, el tiempo para gesticular, así como las ayudas visuales que pueden estar o no presentes.
* Identificación y procesamiento de los signos alfabéticos en tiempo real. El usuario obtendrá una respuesta instantánea una vez ha reproducido el signo delante de la cámara. La aplicación proveerá al usuario feedback sobre su desempeño.
* Seguimiento del progreso de cada usuario. De esta forma, se recomendarán palabras o frases acorde a su nivel.
* Compartir resultados y logros en redes sociales.
* Traductor a lenguaje de signos integrado.
* Realización de cursos oficiales con certificados reconocidos.


## Tecnologías:

* **Elasticsearch**<sup>3</sup>: Se utilizará Elasticsearch como base de datos dada su rapidez para realizar las búsquedas. Es un tipo de base de datos no SQL orientada a sistemas distribuidos que utiliza índices Lucene como motor de búsqueda (gracias a ello elastic busca más rápido). Su utilización es para asegurar una fácil escalabilidad a la hora de integrar más idiomas u otras mejoras a la aplicación. Por último, si en un futuro se quisiera extender la funcionalidad de la aplicación y tener en cuenta el análisis léxico, elastic proporciona muchas herramientas para dicha tarea.

* **Python**<sup>4</sup>: Se utilizará Python para el desarrollo del Backend correspondiente al sistema de detección de signos. A su vez se hará uso de librerías existentes que facilitan dicha tarea, por ejemplo, SLR Alphabet Recognizer, la cual ofrece la posibilidad de entrenar modelos exclusivamente pensados para la tarea de reconocimiento de signos.
Además, se tendrá acceso a estas funcionalidades por medio de una API Rest diseñada mediante Flask.

* **Android (Java)**<sup>5</sup>: Se implementará la aplicación sobre Android haciendo uso de Android Studio para la realización de la aplicación móvil. Será necesaria la utilización de AsyncTask para realizar la conexión con la API mencionada previamente.

* **Heroku**<sup>6</sup>: Se espera utilizar esta plataforma para montar de manera completamente gratuita la API Rest y la red neuronal programadas en Python.

* **Moqups**<sup>7</sup>: Se utilizará esta plataforma para realizar mockups acerca del diseño de la aplicación.

* **GitHub**<sup>8</sup>: Se utilizará GitHub como sistema de control de versiones, así como los “Projects” del mismo para llevar un control específico de cada tarea. También se hará uso de las “Issues” (asociado al panel de “Projects”).
Por último, se llevará un mejor control realizando múltiples ramas en la plataforma. Todo esto con el fin de poder programar y diseñar la aplicación de la forma más eficiente, estable y evitando conflictos.

* **RaspBerry Pi**<sup>9</sup>: Se utilizará para almacenar la base de datos del sistema.


# Planificación

Se describirá la planificación del proyecto, separando hitos y análisis de riesgo en dos secciones diferentes.

## Tareas por hitos
### Hito 1:

En primer lugar, se establece como primer hito la realización de la propuesta del proyecto, así como la presentación de la misma. Para ello se proponen varias tareas:
* Investigación sobre posibles proyectos a llevar a cabo
* Investigación sobre tecnologías apropiadas para el proyecto
* Elaboración de la propuesta inicial de desarrollo
* Creación de mockups para el diseño de la interfaz de una aplicación
* Realización de una presentación para exponer el proyecto


### Hito 2:

Este segundo hito concluirá con la entrega de un prototipo de la aplicación. Se dividirá en las siguientes tareas:

#### Configuración de un servidor

Se utilizará Heroku y/o una Raspberry Pi o computador personal para la configuración del servidor. A partir de aquí se implementarán todas las configuraciones necesarias para la utilización del sistema en el servidor. Las subtareas serán:
* Configuración del servidor e instalación de las dependencias necesarias.
* Configurar el router para poder establecer conexión

#### Implementación de la base de datos Elasticsearch en un servidor

Se realizará una instalación de Elasticsearch en el servidor y se implementarán las consultas necesarias para obtener los datos siempre que sea necesario. Las subtareas son las siguientes:
* Instalación de Elasticsearch en el servidor
* Configuración de Elasticsearch
* Creación de las consultas que sean necesarias

#### Implementación de una red neuronal para el reconocimiento de signos

Se implementará y entrenará una red neuronal para reconocer los signos de una imagen sacada por la cámara de un dispositivo móvil. Para ello se realizarán las siguientes subtareas:
* Instalación de librerías necesarias para ejecutar la red neuronal
* Entrenamiento de la red neuronal
* Testeo de la red neuronal

Cabe mencionar que tanto en entrenamiento como el testeo son tareas que es posible que se tengan que repetir en varias ocasiones.

#### Creación de las API Rest para comunicar servidores con la aplicación

Se implementarán 2 API's. Una de ellas se encargará de recibir las llamadas a la base de datos. La otra se encargará de comunicar la aplicación Android con la red neuronal. Además, si es necesario hacer alguna llamada a la API de la base de datos, se realizará mediante esta API con el fin de reducir la carga de trabajo del dispositivo móvil. Para ello se realizarán las siguientes subtareas
* Implementación de la API de la red neuronal
* Implementación de la API de la base de datos
 

#### Creación de una aplicación Android para la interacción del usuario con el sistema

Se implementará una aplicación en Android encargada de proponer palabras al usuario y capturar los signos realizados para comprobar, mediante la red neuronal, si acierta.
* Diseño base de la aplicación, según los mockups
* Mostrar palabras obtenidas de la base de datos mediante una API Rest
* Capturar las imágenes en tiempo real
* Enviar las imágenes a la red neuronal mediante una API Rest
* Realizar la comprobación de si una palabra se escribe correctamente o no


## Análisis básico de riesgos

Se han detectado posibles riesgos a la hora del desarrollo y seguimiento del proyecto, para cada riesgo se le asigna una estimación de la probabilidad de aparición (así como el impacto del mismo) y posibles soluciones. Los riesgos son diferenciados en tres apartados:

### Riesgos de planificación:

* **Algún miembro del grupo abandona el proyecto**. Se prevé que tenga una baja posibilidad de aparición, aunque con un impacto muy alto. En caso de que suceda, se requeriría que el resto de integrantes realicen las tareas de dicho miembro, para que esta acción no sea tan complicada, al menos dos miembros tendrán conocimiento de como se ha realizado cada tarea. Esto incluye la posibilidad de retrasos en los hitos.
* **Retrasos o problemas con el desarrollo**. Se estima una probabilidad de aparición media, con un impacto medio/alto. En este caso, se priorizarían aquellas características fundamentales para la aplicación, de modo que funcione bien aunque posea menos funcionalidades.

### Riesgos de desarrollo:

* **Red neuronal no detecte correctamente los signos**. Se intuye una probabilidad de aparición media, con un impacto medio/alto. Para afrontar este riesgo, en primera instancia se reemplazaría o aumentaría el dataset de entrenamiento y se volvería a entrenar. Otras soluciones pasan por la investigación de otras librerías que proporcionen funcionalidades parecidas.

* **Incapacidad para enviar vídeos en streaming a la API**. Se estima una probabilidad de aparición media/alta, con un impacto medio/bajo. En este caso se procederá al envío de fotogramas sueltos en lugar del vídeo completo, dando así la sensación de que la comunicación sigue siendo fluida aunque reduciendo de este modo su precisión y a su vez la carga de trabajo y consumo de datos tanto del servidor como de la aplicación móvil.

### Riesgo de prestaciones:

* **Servidor Heroku insuficiente**. Se prevé una alta probabilidad de aparición, con un impacto medio/bajo. Se cree que el servidor cloud Heroku no satisface los requisitos necesarios para trabajar con la red neuronal de reconocimiento de signos, por tanto, en caso afirmativo se utilizará un ordenador propio como servidor para almacenar dicha red neuronal y se realizarán todas las configuraciones necesarias para poder acceder a ella públicamente.
* **RaspBerry Pi insuficiente**. Se estima baja probabilidad de aparición con un impacto medio. En caso de que la RaspBerry Pi no sea capaz de soportar la base de datos en Elasticsearch y sus correspondientes llamadas, se plantean dos opciones, por un lado utilizar el mismo servidor propuesto en el riesgo anterior, y, si el ordenador no soporta ambos servicios, hacer uso de los servicios gratuitos de AWS<sup>10</sup> o un segundo ordenador.


# Referencias

[1] Duolingo. (2019). Aprende un idioma completamente gratis. [online] Available at: https://es.duolingo.com/ [Accessed 21 Feb. 2019].

[2] Es.babbel.com. (2019). Learn Spanish, French or Other Languages Online - Babbel.com. [online] Available at: https://es.babbel.com/ [Accessed 21 Feb. 2019].

[3] Elastic.co. (2019). Open Source Search & Analytics · Elasticsearch | Elastic. [online] Available at: 
    https://www.elastic.co/ [Accessed 21 Feb. 2019].

[4] Python.org. (2019). Welcome to Python.org. [online] Available at: https://www.python.org/ [Accessed 21 Feb. 2019].

[5] Android Developers. (2019). Android Developers. [online] Available at: https://developer.android.com/ [Accessed 21 Feb. 2019].

[6] Heroku.com. (2019). Cloud Application Platform | Heroku. [online] Available at: https://www.heroku.com/ [Accessed 21 Feb. 2019].

[7] Moqups.com. (2019). Online Mockup, Wireframe & UI Prototyping Tool · Moqups. [online] Available at: https://moqups.com/ [Accessed 21 Feb. 2019].

[8] GitHub. (2019). Build software better, together. [online] Available at: https://github.com/ [Accessed 21 Feb. 2019].

[9] Raspberry Pi Foundation (2019). Raspberry Pi - Teach, Learn, and Make with Rapsberry Pi. [online] Available at: https://www.raspberrypi.org/ [Accessed 23 Feb. 2019].

[10] Amazon Web Services (2019). AWS | Cloud computing - Servicios de informática en la nube Available at: https://aws.amazon.com/es/ [Accessed 22 Feb. 2019]
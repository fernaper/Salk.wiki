# Índice de contenidos:

* Documento de Propuesta Salk
* Arquitectura
* Instalación del sistema
* Desarrollo

# [Documento de Propuesta Salk](https://github.com/fernaper/Salk/wiki/Documento-de-Propuesta---Salk)

El objetivo de este proyecto es crear una aplicación móvil para aprender, escalonadamente, el lenguaje de signos alfabético. En un principio sólo contemplará esta modalidad de lenguaje de signos ya que es la más universal, dado que la mayoría de los países tienen su propia variante vinculada al idioma hablado.

# [Arquitectura](https://github.com/fernaper/Salk/wiki/Android-App)

<br><img src="https://i.ibb.co/1ZzkdtF/Salk.png" alt="Arquitectura Salk"/><br>

# Instalación del sistema
En esta sección se realiza un recorrido sobre los procesos de instalación de los diversos módulos del sistema.

El primer paso sera clonar este repositorio en cada componente del sistema (App, API reconocimiento de señas y API base de datos elasticsearch) y usar sus correspondientes archivos.

Para clonar el proyecto es necesario ejecutar: `git clone https://github.com/fernaper/Salk`

En los siguientes apartados se explicará que hacer en cada componente.

## [Reconocimiento de señas](https://github.com/fernaper/Salk/wiki/Reconocimiento-de-señas:-Instalación)

Módulo de reconocimiento de señas basado en el proyecto de código abierto [SLR Alphabet Recognizer](https://github.com/loicmarie/sign-language-alphabet-recognizer) realizado por [loicmarie](https://github.com/loicmarie).
Utiliza redes neuronales diseñadas en tensorflow y cuenta con un dataset de entrenamiento de más de 5400 imágenes por símbolo.

El entrenamiento y adaptación al proyecto de la red neuronal ha sido realizado por el equipo Salk.

## [Base de datos elasticsearch](https://github.com/fernaper/Salk/wiki/Instalación-y-configuración-del-sistema-operativo-y-componentes)

Módulo de base de datos en el que se utiliza [elasticsearch](https://www.elastic.co) como base de datos NoSQL debido a su velocidad en consultas de búsqueda y capacidad de procesamiento en análisis de lenguajes.

# Desarrollo

## Primer prototipo
En primer lugar, es necesario descargar e instalar el apk del prototipo, (puede encontrarlo [aquí](https://drive.google.com/open?id=109COja3_laEq40FynYKP3f_ftRx39qHi))
En este primer prototipo, solo está implementada la llamada a la API que comprueba si el símbolo realizado tomado por la cámara es el que se desea.
Por lo tanto, una vez en la página principal habría que ir a "Continuar Nivel", una vez ahí darle a "start" e ir mostrando a cámara el símbolo de la letra correspondiente mientras se le da al botón de "Check".
En un futuro, donde se visualiza la imagen de la cabra irá una imagen con el símbolo a realizar.
Una vez acertadas todas se podrá continuar con otra palabra. 

<br><img src="https://i.ibb.co/frDMVvM/inicio.jpg" width="300" alt="inicio"/><br>
<br><img src="https://i.ibb.co/T1KbL3W/palabra.jpg" width="300" alt="empecemos"/><br>
<br><img src="https://i.ibb.co/rQVZvTR/empecemos.jpg" width="300" alt="Palabra"/><br>

### Demo del primer prototipo:

[![Prototipo API Salk](https://img.youtube.com/vi/eHqM2beLbJ0/0.jpg)](https://www.youtube.com/watch?v=eHqM2beLbJ0)

[Ver vídeo](https://www.youtube.com/watch?v=eHqM2beLbJ0).


## Aplicación final

Al igual que en el prototipo, es necesario descargar e instalar el apk ([aquí](https://drive.google.com/file/d/1cSkhPoHkN17FVSneIGIgptwexLDZZpLd/view)). A esta versión se le ha añadido varias funcionalidades extra:
* Una ventana de login con google para acceder con tu cuenta de usuario a la aplicación. 
* Un gráfico que muestra las estadísticas del jugador.
* Traductor de letras a signos. 
* Ventana de settings en la que se puede cambiar el idioma y la dificultad.
* Ahora se muestra el pictograma de la letra que se debe decir en la ventana de aprendizaje, excepto en el nivel más difícil.

Pero no solo ha cambiado la aplicación de Android, también se han realizado algunos ajustes en otras capas para facilitar su uso, como por ejemplo un mejor entrenamiento en la red neuronal y nuevas llamadas a la base de datos de Elasticsearch para obtener palabras aleatorias de la dificultad e idioma deseado y para guardar las palabras acertadas por el usuario.

| | | |
|:-------------------------:|:-------------------------:|:-------------------------:|
|<br><img src="https://user-images.githubusercontent.com/22660019/57467953-d5842400-7283-11e9-8576-a683a29fb078.png" width="300" alt="main_page"/><br>  Main Page|<br><img src="https://user-images.githubusercontent.com/22660019/57584034-25a6f480-74d7-11e9-922a-9db52b5c2ebf.png" width="250" alt="main_page"/><br> Translator |

### Demo de la aplicación final

[![Aplicación Final Salk](https://img.youtube.com/vi/cKEHPaF7qVk/0.jpg)](https://www.youtube.com/watch?v=cKEHPaF7qVk&feature=youtu.be)

[Ver vídeo](https://www.youtube.com/watch?v=cKEHPaF7qVk&feature=youtu.be).
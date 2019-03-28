¡Bienvenidos a la wiki de Salk!

A continuación se encuentra el índice de los contenidos del proyecto:

* Documento de Propuesta Salk
* Arquitectura
* Reconocimiento de señas
* Desarrollo
* Uso
* Instalación

# [Documento de Propuesta Salk](https://github.com/fernaper/Salk/wiki/Documento-de-Propuesta---Salk)

El objetivo de este proyecto es crear una aplicación móvil para aprender, escalonadamente, el lenguaje de signos alfabético. En un principio sólo contemplará esta modalidad de lenguaje de signos ya que es la más universal, dado que la mayoría de los países tienen su propia variante vinculada al idioma hablado.

# Arquitectura

<br><img src="https://i.ibb.co/1ZzkdtF/Salk.png" alt="Arquitectura Salk"/><br>

# [Reconocimiento de señas](https://github.com/fernaper/Salk/wiki/Reconocimiento-de-se%C3%B1as)

Módulo de reconocimiento de señas basado en el proyecto de código abierto [SLR Alphabet Recognizer](https://github.com/loicmarie/sign-language-alphabet-recognizer) realizado por [loicmarie](https://github.com/loicmarie).
Utiliza redes neuronales diseñadas en tensorflow y cuenta con un dataset de entrenamiento de más de 1000 imágenes por símbolo.

El entrenamiento y adaptación al proyecto de la red neuronal ha sido realizado por el equipo Salk.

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

# Uso

Actualmente en desarrollo.

# Instalación

Actualmente en desarrollo.
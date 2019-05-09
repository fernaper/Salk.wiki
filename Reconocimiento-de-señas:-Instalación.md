# Instalación y entrenamiento

El módulo de reconocimiento de señas parte del proyecto [SLR Alphabet Recognizer](https://github.com/loicmarie/sign-language-alphabet-recognizer) desarrollado por [loicmarie](https://github.com/loicmarie).

Para instalar este módulo:

- **Descargar**: `git clone https://github.com/fernaper/Salk`
- **Instalar pre-requisitos**: 
```
tensorflow==1.2.1
matplotlib==2.0.2
numpy==1.13.0
opencv-python==3.2.0.8
```
- **Crea las carpetas que falten siguiendo esta estructura:**

![image](https://user-images.githubusercontent.com/18369529/57466667-63aadb00-7281-11e9-961d-08469864dd82.png)

En la carpeta `dataset` introduce tu dataset organizando cada categoría en una carpeta.
Puedes descargar el dataset inicial [Aquí](https://github.com/loicmarie/sign-language-alphabet-recognizer/tree/master/dataset).

Este no es el dataset completo que hemos utilizado para entrenar la red neuronal. Por las leyes de protección de datos, estos imágenes no pueden ser subidas a internet.
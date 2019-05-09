# Reconocimiento de señas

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

- **Entrenar el modelo** (este paso dura alrededor de unas 3 horas con el dataset por defecto) **o descargar el modelo preentrenado**:

```
# Desde la carpeta raíz del proyecto
cd api-neural-network
cd utils

python3 train.py \
  --bottleneck_dir=logs/bottlenecks \
  --how_many_training_steps=2000 \
  --model_dir=inception \
  --summaries_dir=logs/training_summaries/basic \
  --output_graph=logs/trained_graph.pb \
  --output_labels=logs/trained_labels.txt \
  --image_dir=./dataset
```

# Ejecutar API Reconocimiento de señas

Las pruebas se han realizado en el sistema operativo `Windows` si bien, en teoría debe ser completamente compatible con `Linux`.

Para hacerlo funcionar:

1. **Sitúate en el directorio del proyecto `Salk`**
2. **Ejecuta:**
```
cd api-neural-network/models/
cp config.default.py config.py
nano config.py
```
3. **Edita el contenido mostrado a continuación:**
```
QUEUE_PASS=b'<tu contraseña>'
TRAINED_LABELS = '<path_fichero_categorias>'
TRAINED_GRAPH = '<path_modelo_entrenado>'
```
4. **Ejecuta:**
```
cd ../views/
ln -s ../models/config.py config.py
ln -s ../models/config.default.py config.default.py
cd ..
```
5. **Ahora lanzaremos los dos procesos de la API (abre otra terminal y sitúate también en `<directorio-salk>/api-neural-network/`:**
```
# Es necesario ejecutar con la versión 3 de Python
# TERMINAL 1
python models/core.py
# TERMINAL 2
python views/base.py
```
6. **Para testear la API:**
    * Conéctate al navegador y ve al link: http://localhost:5500
    * Abre el programa **Postman** o similares enviando un mensaje `POST` a la dirección http://localhost:5500/check_frame con _key_ `frame` y _value_ una imagen.

## Ejemplo de funcionamiento:

[![Demo API Salk](https://img.youtube.com/vi/I0eSLMq7078/0.jpg)](https://www.youtube.com/watch?v=I0eSLMq7078)

[Ver vídeo](https://www.youtube.com/watch?v=I0eSLMq7078).
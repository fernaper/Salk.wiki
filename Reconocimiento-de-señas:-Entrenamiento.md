# Entrenamiento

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


***


# Generación de dataset

Generar el dataset es una tarea larga y tediosa, es por esto, que para poder generar un dataset de más de 150.000 imágenes, se ha hecho uso de dos scripts Python que nos ayudan a resolver esta tarea.

## Fichero: generate_images.py

Permite generar imágenes a través de un vídeo.

**Parámetros obligatorios:**

* `input_path`: Vídeo de entrada.
* `output_path`: Fichero de salida.
* `char`: Letra a procesar.

**Parámetros extra opcionales:**

* `right_handed`: Booleano, para indicar si la foto es de un diestro o zurdo (por defecto, diestro).
* `skip_frames`: Número de fotogramas que se salta antes de coger una foto nuevamente (por defecto, 10).

## Fichero: crop_trained_images.py

Permite recortar la parte relevante de la imagen.

**Parámetros obligatorios:**

* `input_folder`: Carpeta con imágenes a recortar.
* `output_folder`: Carpeta donde guardar las imágenes de salida.

**Parámetros opcionales:**

* `SCALE`: Escala aplicada a la salida de la imagen. Permite ampliarla o reducirla, (por defecto, 0.15).
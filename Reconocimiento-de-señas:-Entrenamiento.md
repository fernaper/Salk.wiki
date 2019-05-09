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
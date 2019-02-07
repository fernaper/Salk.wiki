# Reconocimiento de señas

El módulo de reconocimiento de señas hace uso de [SLR Alphabet Recognizer](https://github.com/loicmarie/sign-language-alphabet-recognizer), este es un proyecto existente desarrollado por [loicmarie](https://github.com/loicmarie).

- **Descargarlo**: `git clone https://github.com/loicmarie/sign-language-alphabet-recognizer`
- **Instalar pre-requisitos**: `pip3 install -r requirements.txt`
- **Entrenar el modelo** (este paso dura alrededor de unas 3 horas con el dataset por defecto) **o descargar el modelo preentrenado**:

```
python3 train.py \
  --bottleneck_dir=logs/bottlenecks \
  --how_many_training_steps=2000 \
  --model_dir=inception \
  --summaries_dir=logs/training_summaries/basic \
  --output_graph=logs/trained_graph.pb \
  --output_labels=logs/trained_labels.txt \
  --image_dir=./dataset
```
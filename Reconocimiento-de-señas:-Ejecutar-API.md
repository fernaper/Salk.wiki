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
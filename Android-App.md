# Descripción de la Aplicación

Salk se presenta al usuario en forma de aplicación móvil para Android. En esta sección, detallaremos la estructura interna de la aplicación y explicaremos algunas de las decisiones de diseño que se han tomado en su desarrollo.

# Estructura de la Aplicación

Salk utiliza las actividades de Android como base para estructurar la aplicación. Se definen las siguientes actividades:

* **LoginActivity**: Esta actividad realiza el proceso de LogIn con la API de SignIn de Google. Optamos por realizar un login con Google por la comodidad que supondría para el usuario.
* **MainActivity**: Una vez realizado correctamente el login con Google, obtenemos los datos del usuario y realizamos las comprobaciones necesarias para mostrarle al usuario su pantalla principal con todos sus datos (nombre, correo, foto de perfil, configuraciones de la app, estadísticas, etc).
* **SettingsActivity**: En esta actividad, mostramos un menú al usuario para que pueda modificar las opciones de la aplicación como el lenguaje preferido para las palabras del traductor y el nivel de dificultad para las actividades.
* **Camera2Activity**: Es la actividad que se encarga de gestionar la cámara cuando el usuario realiza los ejercicios.
* **TranslateActivity**: Esta actividad se encarga de gestionar el traductor, realizando las llamadas a la base de datos y mostrando los pictogramas correspondientes.
* **SplashScreen**: Muestra una Splash Screen de bienvenida.
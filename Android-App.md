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

# Flujo de ejecución

A continuación se describe un flujo habitual de uso de la aplicación. Durante el mismo, explicaremos detalladamente los elementos que se ejecutan y sus funcionalidades.

## Inicio de la Aplicación
En primer lugar, el usuario abre la aplicación utilizando la APK disponible en este enlace. Lo primero que se muestra es la Splash Screen con el logo de la aplicación. Esta pantalla nos permite cargar los componentes mientras que el usuario recibe un feedback visual atractivo. Una vez finalizadas las inicializaciones, se le pedirá al usuario que realice el proceso de login con Google. Para ello, es suficiente con que haga click en el botón que se le muestra a tal efecto. Como hemos mencionado anteriormente con este proceso se inicia el LoginActivity que establece los parámetros necesarios para comunicarse con la API de Google SignIn. De cara a futuros desarrollos, es importante mencionar dos cosas sobre el SignIn de Google:

* El tokenId que se utiliza en el objeto GoogleSignInOptions debe ser generado desde la consola de Google y para un proyecto en específico. 
* Para generarlo, es fundamental generar una firma de la APK en modo release (un SHA-1) o utilizar la firma de debug que Android Studio genera automáticamente (solo válida para un ordenador). Para más información, utilizad este [enlace]((https://developers.google.com/identity/sign-in/android/start-integrating)) .

Automáticamente se le mostrará la lista de cuentas de Google que el usuario tiene configuradas en el dispositivo para que elija la que más le guste para hacer el login. Una vez el usuario elige, se lanza la MainActivity. En este momento se realizan muchas operaciones para personalizar la página principal con la información del usuario.

1. Verificamos el usuario en la base de datos de la aplicación. Realiza una llamada a la API de ElasticSearch (método POST, "/create_user"). Si existe, nos devolverá el lenguaje preferido por el usuario. Si no existiera, asigna el lenguaje por defecto del dispositivo. Ante cualquier fallo en esta fase, el sistema hace logOut.
2. Obtenemos el nivel que el usuario ha predispuesto anteriormente (una nueva llamada método POST, "/get_user")
3. Obtenemos las estadísticas del usuario (método POST, "/get_score")
4. Obtenemos los datos de Google (imagen, email, nombre de usuario). Los fijamos en la cabecera del menú lateral.
5. Mostramos las estadísticas del usuario mediante un PieChart.
6. Inicializamos los listener y los métodos del menú lateral

En este punto el usuario verá su propio perfil con un gráfico que muestra sus estadísticas y sus datos fijados en la cabecera del menú lateral.

**INSERTAR IMAGEN DE LA PAGINA PRINCIPAL AQUI**


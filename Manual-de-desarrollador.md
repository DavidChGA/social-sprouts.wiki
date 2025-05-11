

**Manual de desarrollador**  
**![][image1]**

**Índice**

[**Adición de nuevos módulos de minijuego	3**](#adición-de-nuevos-módulos-de-minijuego)

[**Módulos de minijuego	7**](#módulos-de-minijuego)

[Configuración de minijuegos	7](#configuración-de-minijuegos)

[Módulo de Vocabulario	7](#módulo-de-vocabulario)

[Módulo de Secuencia	9](#módulo-de-secuencia)

[Módulo de Emociones	12](#módulo-de-emociones)

[**Gestión de usuarios	15**](#gestión-de-usuarios)

[**Modo Partida \- Empleo de secuenciación de módulos para crear sesiones	15**](#modo-partida---empleo-de-secuenciación-de-módulos-para-crear-sesiones)

[**Recopilación de Logs y posterior extracción para su análisis	17**](#recopilación-de-logs-y-posterior-extracción-para-su-análisis)

[**Formateo de logs y análisis de resultados de evaluación	21**](#formateo-de-logs-y-análisis-de-resultados-de-evaluación)

[**Descarga de recursos y generación de archivos de configuración para minijuego Vocabulario	21**](#descarga-de-recursos-y-generación-de-archivos-de-configuración-para-minijuego-vocabulario)

## 

## Adición de nuevos módulos de minijuego {#adición-de-nuevos-módulos-de-minijuego}

La aplicación cuenta con tres módulos de minijuego: Vocabulario, Emociones y Secuencia. El siguiente apartado describe cuáles serían los ficheros y bloques de código necesarios a modificar y los pasos a seguir para poder agregar nuevos módulos si se deseara.

Primero, deberemos añadir una nueva ruta a RootStackParams (en él se encuentran definidas todas las rutas de la aplicación y sus parámetros) y añadir la pantalla al navegador en el archivo StackNavigator.tsx del directorio routes:

export type RootStackParams \= {  
  // Rutas existentes...  
  NewMinigame: {  
    // Parámetros específicos que necesite el juego  
  };  
};

const Stack \= createStackNavigator\<RootStackParams\>();

export const StackNavigator \= () \=\> {

  return (  
    \<Stack.Navigator\>  
      {/\* Otras pantallas... \*/}  
      \<Stack.Screen name\="NewMinigame" component\={NewMinigameScreen} /\>  
    \</Stack.Navigator\>  
  );  
};

A continuación, en el directorio screens crearemos el fichero en el que implementaremos la lógica de nuestro minijuego. Por un lado, en en este archivo añadiremos la definición de un tipo específico para la ruta de nuestro componente (garantizando que la componente solo acceda a los parámetros que están definidos para esa pantalla específica y logrando que TypeScript nos alerte si se intentara acceder a un parámetro inexistente o usar un tipo incorrecto.):

type NewMinigameRouteProp \= RouteProp\<RootStackParams, 'NewMinigame'\>;

Por otro lado, añadiremos el tipo a la componente de la pantalla del minijuego además de los bloques de código relacionados con la navegación:

export const NewMinigame \= () \=\> {

    const navigation \= useNavigation\<StackNavigationProp\<RootStackParams\>\>();

    const route \= useRoute\<NewMinigameRouteProp\>();

    const { … } \= route.params; //Parámetros definidos en RootStackParams

Finalmente, quedaría ya definir el comportamiento e interfaz del minijuego. Los siguientes bloques de código serían algunos ejemplos a implementar adicionalmente para ello:

- Un sistema de estado de juego con el que gestionar lo que va aconteciendo; y permitiendo tener una referencia tanto de el progreso (la ronda en la que nos encontramos y si esta ha finalizado) como si las respuestas dadas hasta el momento han sido correctas o incorrectas.

const \[currentRound, setCurrentRound\] \= useState(1);

const \[roundCompleted, setRoundCompleted\] \= useState(false);

const \[correctAnswers, setCorrectAnswers\] \= useState(0);

const \[wrongAnswers, setWrongAnswers\] \= useState(0);

// Otros estados específicos del juego

- Funciones de inicialización del juego, carga de la ronda y progresión de ronda en los que se vaya dando valor a los parámetros empleados por el juego y se determine el avance del juego.

useEffect(() \=\> {

    initializeGame();

}, \[\]);

const initializeGame \= () \=\> {

    // Configuración inicial y registro de log

    // Preparación de rondas

    // Carga de la primera ronda

};

const loadNextRound \= (round: any) \=\> {

    // Cargar datos de la ronda

    // Resetear estados para la nueva ronda

    // Registrar logs de inicio de ronda

};

const handleNextRound \= () \=\> {

    if (currentRound \< rounds) {

        setCurrentRound((prevRound) \=\> prevRound \+ 1);

        loadNextRound(roundsData\[currentRound\]);

    } else {

        // Registro de fin del juego

        // Navegación a pantalla de resultados o siguiente módulo

    }

};

- Registro de eventos de la partida para posterior análisis estadístico.

const logInicio \= { /\* datos de inicio \*/ };

logger.log(logInicio);

const logTry \= { /\* datos de intento \*/ };

logger.log(logTry);

Como anexo quedan ciertos elementos que forman parte del minijuego pero poseen lógica propia:

- Los minijuegos existente son accesibles a través de GameModeSelectionScreen de modo que habría que añadir algún elemento (un botón por ejemplo) que nos navegara a la pantalla de nuestro minijuego.  
    
- Los recursos (imágenes, sonidos, ficheros de configuración) empleados por los módulos se encuentran almacenados en la carpeta assets. En caso de emplear recursos ya existentes o añadir nuevos lo recomendable sería emplear este mismo directorio y en su defecto los subdirectorios images y sounds en el caso de que los recursos fuesen imágenes o sonidos respectivamente.  
    
- En el caso de requerir de alguna nueva componente personalizada, puede añadirse en la carpeta components. Allí el patrón a seguir esencialmente será crear una interfaz Props con las propiedades que usará la componente y luego implementar la propia componente funcional: 

interface Props {  
    //Propiedades que vaya a recibir la componente (datos a mostrar,   
opciones de estilo, funciones de manejo de eventos…)  
    prop: any   
}

export const Component \= ({ prop }: Props) \=\> {  
    return (  
        //Implementación de la componente  
    );  
};

- Si se desea poder integrar el nuevo módulo a las sesiones se podría añadir un nuevo botón que redirigiera a un menú de configuración del minijuego creado. Para más detalle puede leerse la documentación de la integración de los módulos ya existentes en la sesión en el apartado relativo al Modo Partida.

## 

## 

## Módulos de minijuego {#módulos-de-minijuego}

### Configuración de minijuegos {#configuración-de-minijuegos}

Cada minijuego tendrá su propia configuración y se tendrán en cuenta dos cosas: la pantalla de configuración propia de cada módulo y actualizar las variables correspondientes en useGlobalStoreSetup en el que quedan guardadas las configuraciones de cada minijuego (esta actualización la haremos desde la pantalla que creemos para la configuración del módulo en cuestión). Habrá solo una configuración activa, la cual se cargará al comenzar a jugar, y diferentes alias almacenados que contienen configuraciones predefinidas por el usuario.

La configuración viene definida por diferentes parámetros según el minijuego y que son declarados en una interfaz específica en useGlobalStoreSetup.tsx		

A continuación en la interfaz SetupState tendremos arrays para almacenar las diferentes configuraciones por minijuego además de una variable para la configuración seleccionada en ese momento y la por defecto. Por otro lado tendremos acciones, siendo los métodos para modificar las diferentes variables que contiene el estado global de cada minijuego (añadir, actualizar o eliminar una configuración ya existente).

Para modificar el estado global, se utiliza la pantalla de configuración concreta del minijuego que hayamos creado. En esta pantalla se añaden las variables que nos serán necesarias, y la carga de los alias que ya haya previamente creados además de importar los métodos para gestionar el listado de configuraciones.

Los parámetros de juego cuentan con un array de opciones que indica los posibles valores que podrán tener cada una de ellas y son cargadas  para rellenar los desplegables que se muestran en la pantalla.

Posteriormente tenemos el método encargado de guardar la configuración en el estado global previamente explicado, se realizan las diferentes comprobaciones pertinentes (que todos los campos estén seleccionados, que no exista ya un alias con esa configuración, y en caso de existir la actualize, y en caso de ser nuevo lo crea). Si estuviésemos añadiendo la configuración a una sesión, lo sabríamos por el booleano addInSession y lo que haríamos sería añadir el módulo a la lista de la sesión del usuario que haya activo en ese momento.

Y lo último sería la implementación visual de la componente de la pantalla y que dependerá de la cantidad de valores de configuración que tenga el módulo para el que estemos creando la pantalla de configuración.

### Módulo de Vocabulario {#módulo-de-vocabulario}

Los recursos empleados por este módulo pueden ser obtenidos de manera automatizada a través de un script de Python cuyo funcionamiento es explicado en el apartado ‘Descarga de recursos y generación de archivos de configuración para minijuego Vocabulario’.

Para iniciar el minijuego, la navegación a la pantalla de juego (GameVocabulary) requiere de los siguientes parámetros que son definidos en StackNavigator.tsx dentro del tipo RootStackParams:

\-             category: categoría de vocabulario a trabajar.

\-             imagesPerRound: número de imágenes mostradas por ronda.

\-             rounds: número total de rondas.

export type RootStackParams \= {

  //Rutas existentes

  GameVocabulary: {

    category: string;

    imagesPerRound: number;

    rounds: number;

  };

}

Estos parámetros dependiendo del nivel al que accedamos podrán tener unos valores u otros (a excepción de la categoría que sí dependerá de lo establecido en la configuración actualmente activa de modo que ya queramos jugar un nivel personalizado o uno ya por defecto trabajemos siempre con la misma categoría sin tener que realizar demasiadas gestiones).

Si accedemos a uno de los niveles preestablecidos disponibles en la pantalla de selección de minijuegos (GameModeSelectionScreen.tsx) estarán ya demarcados los valores de modo que se puedan distinguir varios niveles de dificultad. Por otro lado en el nivel personalizado ‘Vocabulario Extra’ estos parámetros son definidos en tiempo de ejecución a través de la pantalla de configuración ‘SetupVocabulary’. La configuración activa puede ser creada en el momento en esta misma pantalla de configuración seleccionando un valor para cada campo de los distintos posibles o bien seleccionando una configuración previamente guardada en esta misma pantalla:

La componente de la pantalla cuenta con un gran número de variables que irán siendo empleadas tanto para la gestión de los elementos y estado del juego como para su posible integración dentro de una sesión. Para inicializar el juego se realiza en primer lugar un barajeo de las posibles imágenes y palabras a mostrar de la categoría.

Se genera el log de inicialización del juego con los parámetros pasados por la ruta de navegación además de algún dato más como el timestamp o el propio minijuego para posterior análisis. 

Finalmente se designan las imágenes necesarias para cada una de las rondas de las que vaya a estar compuesto el juego y se inicia la ronda mediante la función loadNextRound. A la hora de iniciar la ronda se cargan las imágenes pertenecientes a esa ronda, se registra el evento de inicio de ronda y se resetean los textos con las respuestas a qué palabra corresponde cada pictograma.

A la hora de gestionar el pulsar una imagen u otra lo que hacemos es determinar si el nombre del pictograma corresponde con el nombre de la imagen correcta. Se genera un log que muestra que se ha realizado una acción como es la de seleccionar una de las opciones y un log de progresión de la ronda cuyo contenido dependerá si la opción seleccionada era correcta y por ende se pasa a la siguiente ronda o por el contrario era incorrecta y deberá realizar un nuevo intento. Además aparecerá la palabra que corresponda a ese pictograma justo debajo de él y dependiendo de si la opción era correcta o no sonará un sonido diferente, aparecerá un marco rojo o verde alrededor de la imagen y un modal con un mensaje indicándonos si hemos acertado o no durante un par de segundos.Para manejar el avance de ronda se determina cuantas rondas quedan de modo que una vez terminadas todas se dé comienzo al fin de juego. Se generará un log de fin de juego y dependiendo de si nos encontramos dentro de una sesión o no, navegaremos hacia la pantalla de fin de juego o hacia el siguiente módulo configurado en la sesión del usuario. De cualquier manera, son guardados los valores de respuestas correctas e incorrectas así como el número de rondas jugadas.

### Módulo de Secuencia {#módulo-de-secuencia}

Desde el punto de vista del desarrollo está implementado como dos pantallas que se presentan en base a una temática previamente seleccionada. Tenemos una primera pantalla que muestra la secuencia en el orden correcto, en esta pantalla el usuario solo podrá mirar la secuencia de pictogramas y leer su significado asociado, que se encuentra bajo el pictograma; una vez se haya aprendido la secuencia, se pulsará un botón que lleva al usuario a la siguiente pantalla, en la que aparece la secuencia descolocada de forma aleatoria, cuyos pictogramas deben ser pulsados en el orden previamente aprendido. En caso de que se seleccione un pictograma en el orden incorrecto, se le hará saber al usuario, y si por el contrario se selecciona en el correcto, también será notificado y se creará un marco verde alrededor del pictograma, que quedará bloqueado para que no se pueda pulsar más.

Los recursos empleados son gestionados a través de dos archivos de configuración: sequence-config.json e imageMapSequence.ts. El archivo *sequence-config.json* presenta cada conjunto de imágenes según la secuencia asignándoles un *id* que se autoincrementa dentro de la misma; además de tener cada imagen una clave *name* e *imgName* que permitirá distinguir entre imágenes de la misma secuencia y servirá para el manejo de las respuestas correctas de manera adecuada. 

{  
    "secuencias": {  
        "Lavado de manos": \[  
            {  
                "id": 1,  
                "name": "ABRIR EL GRIFO",  
                "imgName": "ABRIR EL GRIFO"  
            },  
            {  
                "id": 2,  
                "name": "ECHAR EL JABÓN",  
                "imgName": "ECHAR EL JABÓN"  
            },  
            {  
                "id": 3,  
                "name": "ENJABONAR LAS MANOS",  
                "imgName": "ENJABONAR LAS MANOS"  
            },  
            {  
                "id": 4,  
                "name": "LAVAR LAS MANOS",  
                "imgName": "LAVAR LAS MANOS"  
            },  
            {  
                "id": 5,  
                "name": "SECAR LAS MANOS",  
                "imgName": "SECAR LAS MANOS"  
            }  
        \],  
//Otras secuencias…

Por otro lado el archivo imageMapSequence.ts contiene una estructura imageMapSequences de tipo Record\<string, any\> en el que las claves (string) son los nombres individuales de las imágenes (clave imgName en el fichero JSON) en mayúsculas y los valores (any) son las rutas de las imágenes importadas dinámicamente mediante la función require() que es la encargada en React Native de importar archivos estáticos. 

const imageMapSequences: Record\<string, any\> \= {  
    // LAVADO DE MANOS  
    "ABRIR EL GRIFO": require("../assets/img/secuencias/lavadoManos/lavadoManos1.png"),  
    "ECHAR EL JABÓN": require("../assets/img/secuencias/lavadoManos/lavadoManos2.png"),  
    "ENJABONAR LAS MANOS": require("../assets/img/secuencias/lavadoManos/lavadoManos3.png"),  
    //Resto de imágenes

Para iniciar el minijuego navegaremos a GameSequencePreview, cuyo parámetro (definido en RootStackParams en StackNavigator.tsx) será la secuencia, que luego se utilizará para llamar a GameSequence.

export type RootStackParams \= {

  //Rutas existentes…

  GameSequence: {

    sequence: string;

  };

  GameSequencePreview: {

    sequence: string;

  };

};

La navegación de GameSequencePreview nos lleva a una pantalla cuyo código podemos encontrar en GameScreenSequencePreview.tsx. Primero encontramos las variables de las que se hace uso en esta pantalla, entre las que se encuentra un único estado, el cual se encarga de contener las imágenes que se mostrarán por pantalla.

El funcionamiento de initializeGame() (función de inicio del juego) consiste en cargar las imágenes desde el archivo de gameConfig según se haya llamado a la pantalla con una secuencia u otra. Una vez hemos obtenido todas las imágenes se cambia el estado global previamente nombrado. Estas imágenes estarán en el orden correcto de la secuencia.

La siguiente pantalla que se carga es GameScreenSequence.tsx, con los mismos parámetros que tenía la previsualización. Esta pantalla tiene funcionalidades similares a Vocabulario, excepto las rondas, ya que para este minijuego únicamente habrá una, y una vez jugada se mandará al usuario a la pantalla de fin de juego.

Lo primero que vemos en esta pantalla son las variables necesarias para que funcione, entre ellas podemos encontrar diferentes estados para controlar cuál será el siguiente pictograma que se debe presionar (se controla a través de un id que se genera al cargar las imágenes), las imágenes que deben aparecer en los botones, control para el modal de fallo y error y los bordes de las imágenes (es decir, que se ponga verde el borde cuando se seleccione correctamente el pictograma).

Primero al inicializar el juego cargamos las imágenes que corresponden a la secuencia, se hace un log anunciado el comienzo de juego de esté módulo, se llama al mapa con las imágenes a las que se les asigna un id (el cual estará en orden ascendente según vayan ordenadas), y tras esto se hace un barajeo de las imágenes, se cambia el estado global con las imágenes que se van a usar, se recorre el mapa y se crea una estado global para la visibilidad de los textos bajo los pictogramas (esto se hizo por si en algún momento se decidía que se ocultase antes de seleccionar correctamente el pictograma, pero ahora está en desuso).

La gestión de presión de imagen funciona similar a la de Vocabulario, pero en vez de usar el nombre de la imagen, se comprueba que el id presionado es el que toca en ese momento, en caso de serlo se avanza el id en el estado y se continúa jugando hasta que no queden más imágenes. Añadir que este método devuelve un booleano *isCorrect*, para que el botón se bloquee y no sea posible pulsarlo de nuevo.

Por último, y al igual que en la previsualización tenemos la parte visual de la pantalla. Se colocan las imágenes en el orden que está en el array currentImages, se pone un borde negro (que cambiaremos a verde cuando se acierte) y se coloca el texto bajo los pictogramas con el nombre de la imagen, que es la acción que representa el pictograma.

### Módulo de Emociones {#módulo-de-emociones}

Los recursos empleados son gestionados a través de dos archivos de configuración: emotions-config.json e imageMapEmotions.ts. El archivo *emotions-config.json* presenta cada conjunto de imágenes según emoción asignándoles un *id* que se autoincrementa dentro de la misma; además de tener cada imagen una clave *name* que será con la que se identifique la emoción a la que corresponden y se empleará para mostrarla asociada a esa imagen durante el juego y una clave imgName que permitirá distinguir entre imágenes de la misma emoción y servirá para el manejo de las respuestas correctas múltiples de manera adecuada. 

{  
    "emociones": {  
        "Felicidad": \[  
            {  
                "id": 1,  
                "name": "FELICIDAD",  
                "imgName": "FELICIDAD1"  
            },  
            {  
                "id": 2,  
                "name": "FELICIDAD",  
                "imgName": "FELICIDAD2"  
            },  
            {  
                "id": 3,  
                "name": "FELICIDAD",  
                "imgName": "FELICIDAD3"  
            },  
		//Resto de imágenes

Por otro lado el archivo imageMapEmotions.ts contiene una estructura imageMapEmotions de tipo Record\<string, any\> en el que las claves (string) son los nombres individuales de las imágenes (clave imgName en el fichero JSON) en mayúsculas y los valores (any) son las rutas de las imágenes importadas dinámicamente mediante la función require() que es la encargada en React Native de importar archivos estáticos. 

const imageMapEmotions: Record\<string, any\> \= {  
    //FELICIDAD  
    'FELICIDAD1': require('../assets/img/emociones/felicidad/felicidad1.jpg'),  
    'FELICIDAD2': require('../assets/img/emociones/felicidad/felicidad2.jpg'),  
    'FELICIDAD3': require('../assets/img/emociones/felicidad/felicidad3.jpg'),  
    //Resto de imágenes

Para iniciar el minijuego, la navegación a la pantalla de juego ’GameEmotions’ requiere  
de los siguientes parámetros (definidos en RootStackParams en StackNavigator.tsx):

- emotion: Emoción a trabajar (Felicidad, Tristeza, Enfado, Sorpresa, Confusión y Miedo)  
- imagesPerRound: Número de imágenes mostradas por ronda.  
- correctsPerRound: Número de imágenes correctas por ronda.  
- rounds: Número total de rondas.

export type RootStackParams \= {

  //Rutas existentes

  GameEmotions: {

    emotion: string;

    imagesPerRound: number;

    correctsPerRound: number;

    rounds: number;

  };

Estos parámetros dependiendo del nivel al que accedamos podrán tener unos valores u otros (a excepción de la emoción que si dependerá de lo establecido en la configuración actualmente activa de modo que ya queramos jugar un nivel personalizado o uno ya por defecto trabajemos siempre con la misma emoción sin tener que realizar demasiadas gestiones). Si accedemos a uno de los niveles preestablecidos disponibles en la pantalla de selección de minijuegos estarán ya demarcados los valores de modo que se puedan distinguir varios niveles de dificultad. Por otro lado en el nivel personalizado ‘Vocabulario Extra’ estos parámetros son definidos en tiempo de ejecución a través de la pantalla de configuración ‘SetupEmotions’. La configuración activa puede ser creada en el momento en esta misma pantalla de configuración seleccionando un valor para cada campo de los distintos posibles o bien seleccionando una configuración previamente guardada en esta misma pantalla.

La componente de la pantalla cuenta con un gran número de variables que irán siendo empleadas tanto para la gestión de los elementos y estado del juego como para su posible integración dentro de una sesión.

Para inicializar el juego se genera el registro de inicialización del juego con los parámetros pasados por la ruta de navegación además de algún dato más como el timestamp o el propio minijuego para posterior análisis. Se realiza un barajeo por un lado de las posibles imágenes y la emoción correcta a mostrar y por otro del resto de imágenes. Finalmente ambos conjuntos son fusionados, mezclados y distribuidos para cada ronda para obtener lo que conformará la partida y se da comienzo a la primera ronda. A la hora de iniciar la ronda se cargan las imágenes pertenecientes a esa ronda, se registra el evento de inicio de ronda y se resetean los textos y los bordes con las respuestas a qué emoción corresponde cada imagen.

A la hora de gestionar el pulsar una imagen u otra lo que hacemos es determinar si la emoción de la imagen aún no había sido seleccionada y corresponde con la emoción de la imagen correcta. Se genera un registro que muestre que se ha realizado una acción como es la de seleccionar una de las opciones y un registro de progresión de la ronda cuyo contenido dependerá si la opción seleccionada era correcta o no. Además aparecerá la palabra que corresponda a ese pictograma y dependiendo de si la opción era correcta o no sonará un sonido diferente, aparecerá un marco rojo o verde alrededor de la imagen y un modal con un mensaje indicándonos si hemos acertado o no que se mostrará durante un par de segundos. Adicionalmente para determinar si la ronda ha finalizado, en el caso de la imagen seleccionada haber sido correcta se actualizará el conteo de imágenes correctas restantes.

Para manejar el avance de ronda se determina cuantas rondas quedan de modo que una vez terminadas todas se dé comienzo al fin de juego. Se generará un log de fin de juego y dependiendo de si nos encontramos dentro de una sesión o no, navegaremos hacia la pantalla de fin de juego o hacia el siguiente módulo configurado en la sesión del usuario. De cualquier manera, son guardados los valores de respuestas correctas e incorrectas así como el número de rondas jugadas.

## Gestión de usuarios {#gestión-de-usuarios}

La gestión de usuarios en la aplicación se implementa mediante un estado global utilizando la librería Zustand, con persistencia local usando AsyncStorage. Esta lógica se encuentra centralizada en el archivo useGlobalStoreUser.ts, ubicado en la carpeta globalState.

El estado global contiene dos propiedades claves:  
\-users: una lista de configuraciones de usuarios registrados localmente en el dispositivo.  
\-selectedUser: el usuario actualmente activo. Es sobre este usuario que se realizan todas las operaciones durante la ejecución de la aplicación.

Aunque pueden registrarse múltiples usuarios (por ejemplo, para distintos usuarios que usan el mismo dispositivo), la aplicación siempre trabaja con un solo usuario a la vez, a través del campo selectedUser.

Para crear un usuario, la aplicación ofrece una pantalla para introducir su nombre, edad, género, nivel TEA y preferencias de sonido. Además, la aplicación dispone de otra pantalla donde se configura el modo partida, que es un conjunto de minijuegos organizados en un listado. Las configuraciones de los minijuegos son compartidas por todos los usuarios registrados, y cada usuario puede personalizar su propia partida añadiendo y ordenando los módulos de minijuegos según sus preferencias.

## Modo Partida \- Empleo de secuenciación de módulos para crear sesiones {#modo-partida---empleo-de-secuenciación-de-módulos-para-crear-sesiones}

El ‘Modo Partida’ nos permite además de configurar sesiones de trabajo ya preestablecidas para cada jugador de manera individual, el encadenar partidas de módulos de minijuego; bien del mismo minijuego con distintos contenidos o ampliando el área de trabajo con la combinación de distintos módulos.

La sesión del usuario se encuentra implementada como una interfaz en useGlobalStoreUser.tsx, en un array de configuraciones de módulos a ejecutar los cuales corresponden a los minijuegos existentes.

interface Session {

  modules: (VocabularyConfig | SequenceConfig | EmotionsConfig)\[\];

}

export interface User {

  //Resto de parámetros del usuario

  session: Session;

}

Para la gestión de la sesión en la interfaz de estado del usuario se emplea un booleano que es el que determina si el usuario en ese momento está jugando en modo Partida o modo Minijuego, además del índice que indicará la posición del módulo en el array de la sesión que en ese momento corresponda ejecutar y los datos de la pantalla de fin de juego (respuestas correctas e incorrectas totales y rondas jugadas). La función nextModule() será la que permite el paso de un módulo a otro de la sesión. Finalmente contaremos con métodos para añadir, eliminar y modificar el orden de los módulos; así como resetear los parámetros cuando se termine la sesión.

interface UserState {

  //…

  isInSession: boolean,

  currentModuleIndex: number;

  correctAnswersSession: number;

  wrongAnswersSession: number;

  roundsPlayedSession: number;

  nextModule: (navigation: StackNavigationProp\<RootStackParams\>, routeName: string) \=\> void;

   //…

  addModuleToSession: (module: VocabularyConfig | SequenceConfig | EmotionsConfig) \=\> void;

  removeModuleFromSession: (module: VocabularyConfig | SequenceConfig | EmotionsConfig) \=\> void;

  updateSessionModules: (modules: (VocabularyConfig | SequenceConfig | EmotionsConfig)\[\]) \=\> void;

  resetSession: () \=\> void;

}

En la pantalla de configuración de la sesión (SetupSessionScreen.tsx) se importa el usuario y el listado de sus módulos además de los métodos necesarios para poder añadir, eliminar y modificar el orden de los módulos del listado.

export const SetupSessionScreen \= () \=\> {

    const navigation \= useNavigation\<NavigationProp\<RootStackParams\>\>();

    const { selectedUser, removeModuleFromSession, updateSessionModules } \= useGlobalStoreUser();

    const \[modules, setModules\] \= useState(selectedUser.session.modules);

Para añadir un nuevo módulo a la sesión en la pantalla se muestra un botón por minijuego que nos llevará a cada una de las pantallas de configuración de los minijuegos. Al guardar la configuración si el booleano addInSession es true entonces se añadirá esa configuración al listado de módulos de la sesión y se volverá a navegar a la pantalla anterior (la de configuración de la sesión).

const saveConfig \= () \=\> {

    //…

    if (addInSession) {

      addModuleToSession({

        //Parámetros del módulo

      });

    }

    navigation.goBack();

  };

Para mostrar los elementos de la lista se parsea la estructura de parámetros que tiene la configuración. Si tiene ‘category’ se mostrará ‘Vocabulario:’ seguido de la categoría a trabajar, el número de imágenes y el número de rondas. Si tiene ‘emotion’ se mostrará ‘Emociones:’ seguido de la emoción a trabajar, el número de rondas, el número de imágenes por ronda y el número de imágenes correctas por ronda. Y finalmente si tiene ‘sequence’ se mostrará ‘Secuencia:’ seguido del nombre de la secuencia a trabajar. El listado además cada elemento contará con un botón para poder eliminarlo y si se pulsa durante un par de segundos puede ser desplazado arriba o abajo para modificar su orden dentro del listado.

## Recopilación de Logs y posterior extracción para su análisis {#recopilación-de-logs-y-posterior-extracción-para-su-análisis}

La aplicación permite crear Logs (registros) tanto para los módulos que se añadan, los existentes, como para cualquier acción que se lleve a cabo en la aplicación. Los registros hacen uso de tres archivos, el Logger que en sí se encarga de gestionar los registros que se lancen imprimiéndolos por consola y escribiéndolos en un archivo el cual tendrá como nombre: ‘DD-MM-YYYY.log’ siendo DD-MM-YYYY el día, mes y año en que se genera el registro y se guardará en los directorios de la aplicación. El formato de un .log es el siguiente:

{  
  "playerId": "ABCD",  
  "action": "SELECTED",  
  "object": "ROUND",  
  "timestamp": "2025-04-07T11:53:22.075Z",  
  "correctOption": "CABALLO",  
  "result": false,  
  "selectedOption": "JIRAFA",  
  "otherInfo": "",  
  "gameType": "VOCABULARY"  
}  
{  
  "playerId": "ABCD",  
  "action": "PROGRESSED",  
  "object": "GAME",  
  "timestamp": "2025-04-07T11:53:22.075Z",  
  "otherInfo": "retry round",  
  "gameType": "VOCABULARY"  
}

Aquí podemos ver como un usuario cuyo id es “esto no es un id” hace dos acciones en el minijuego de vocabulario, la primera es seleccionar una opción. Y la segunda es un acción de progreso, en este caso no avanza, porque ha seleccionado una opción incorrecta y debe repetir la ronda.

En Logger.tsx, en principio no hay que hacer ningún cambio, exceptuando que se quiera cambiar el nombre de los archivos .logs o como se procesan los Logs que se van enviando desde las diferentes pantallas. 

- Para decidir nuevos formatos de nombre habría que modificar el método changePath(), el cual modifica el path. Este método se llama cada vez que se procesa un Log, por lo que podemos hacer que se genere en base a la fecha, como está ahora mismo (generando un .log por día), o podríamos hacer que genere uno por hora, etc. Al abrirse el archivo en ‘appendFile’, continuará el archivo por donde se quedó, si ya existía, o lo creará para empezar a escribir de cero.

  private changePath(): void {  
    //Creación del nombre que queremos que tenga el log  
    this.logFilesPath \= \`${RNFS.ExternalDirectoryPath}/NOMBRE-CREADO.log\`;  
  }

LogEnums.tsx, contiene los enumerados que se utilizan en las interfaces de los Logs que se creen de forma general, es decir, aquí están los enumerados con los nombres de los módulos que ya existen (gameTypes), los objetos a los que puede hacer referencia un log (objectTypes), donde tendríamos una ronda, una sesión, el propio usuario, etc.; y por último los estados o tipos de registros (logTypes), es decir, si se está comenzando algo, o finalizando, si hay una elección en ese momento, etc. Si queremos crear un nuevo módulo deberá ser añadido a gameTypes, un nuevo objeto a objectTypes y un nuevo estado o situación a logTypes. El string en mayúsculas será lo que luego se podrá leer en el log.

 enum logTypes {  
    Initialized \= "INITIALIZED",  
    Completed \= "COMPLETED",  
    Progressed \= "PROGRESSED",  
    Selected \= "SELECTED",  
    Creation \= "CREATION",  
    //NUEVO AQUÍ  
  }  
  enum objectTypes {  
    Game \= "GAME",  
    Round \= "ROUND",  
    Player \= "PLAYER",  
    Session \= "SESSION",  
   //NUEVO AQUÍ  
  }

  enum gameTypes {  
    Vocabulary \= "VOCABULARY",  
    Sequence \= "SEQUENCE",  
    Emotions \= "EMOTIONS",  
   //NUEVO AQUÍ  
  }

En LogInterface.tsx se crean las interfaces que luego son reconvertidas a JSONs y que conforman la estructura de los Logs que luego tendremos en los archivos y por tanto vamos a gestionar. Hay algunos que se pueden aprovechar para módulos que funcionen por rondas como ‘LogInitializedRound’ y otros que se pueden extender para crear los que sean necesarios. Todos deben de extender, al menos, a Log, que tiene los cuatro datos básicos que esperamos en un registro.

interface Log {  
  action: logTypes;  
  object: objectTypes;  
  timestamp: string;  
  otherInfo: string;  
}

También se puede extender a LogGame, que a su vez extiende a Log si el log que estamos haciendo es para un módulo nuevo y no para otra funcionalidad de la aplicación ya que se nos añade el id del jugador, y el tipo de juego. Otra opción es ‘LogInitializedGame’ que extiende a LogGame y añade una categoría en caso de que el minijuego funcione por categorías.

interface LogGame extends Log {  
  playerId: string;  
  gameType: gameTypes;  
}

interface LogInitializedGame extends LogGame {  
  category: string;  
}

Los estados también suelen tener un log como selected o progressed; habría que crear una interfaz con el nombre que se deseara y extender a Log sin demasiada dificultad. Para qué interfaces propias sean utilizables solo hay que exportarlas debajo y ya se podrían usar los Logs que hayas creado.

En cuanto al uso de Log, la clase Logger es un singleton, así que con importarla ya se pueden usar sus métodos directamente, siendo el más interesante log(). Un ejemplo de uso sería el siguiente:

        const logInicio: LogInitializedContrareloj \= {  
            playerId: selectedUser.userId,  
            action: logTypes.Initialized,  
            object: objectTypes.Game,  
            timestamp: new Date().toISOString(),  
            otherInfo: "",  
            //LOS CAMPOS QUE HAYAS AÑADIDO  
        };

        logger.log(logInicio);

Se crea el log con la interfaz que hayamos creado previamente y se lo pasamos como parámetro a log(). Esto lo mostrará por consola y lo guardará en el archivo .log.

En cuanto a la extracción de los registros, hay que acceder a la carpeta ‘/storage/emulated/0/Android/data/es.ucm.fdi.socialsprouts/files’ una vez la aplicación se encuentre en formato APK (en modo debug el proceso sería diferente). Ahí tendremos los .logs que se han ido creando. Cómo acceder a esta carpeta es decisión del desarrollador, pudiendo hacerse mediante adb si existe la posibilidad de tener el dispositivo conectado con usb.

## Formateo de logs y análisis de resultados de evaluación {#formateo-de-logs-y-análisis-de-resultados-de-evaluación}

Dentro de la carpeta scripts se encuentra el fichero LogAnalysis.ipynb, en el cual se formatean los logs a un formato sencillo de leer y posteriormente se realiza el análisis de los datos obtenidos. Para ejecutarlo es tan sencillo como abrirlo mediante la herramienta Google Colab (empleada por comodidad de acceso a los documentos),  u otro aplicativo como Jupyter Notebook o Visual Studio Code en el que tras tener las configuraciones pertinentes de Python puedan ejecutarse cada una de las celdas. 

Para poder analizar correctamente los logs y así obtener la información necesaria para poder generar gráficas que nos mostraran los resultados obtenidos tras la experimentación fue necesario reconvertir los archivos .log en .json, adaptando además levemente su formato. Debido a que durante la partida la aplicación no puede saber cuándo será su fin el sistema de registros va añadiendo un evento tras otro, no teniendo además una estructura fija en el tipo de bloque que continua. Por ende la conversión requirió de parsear por completo cada archivo y añadir los característicos corchetes inicial y final de JSON y separar cada bloque con comas. Una vez obtenidos nuestros registros en formato JSON se procedió a leer cada uno de ellos buscando patrones como podía ser la creación de un usuario, el comienzo y final de una sesión o la composición de partidas y desempeño de cada uno de los jugadores. 

En el caso de obtener la información demográfica de los jugadores se buscaron las entradas con objeto ‘player’ siendo estas de creación o modificación de la información de los jugadores y adquiriendo así su nombre, id, edad, género y grado de TEA.

Para el análisis de tiempo jugado se buscaron las entradas con el objeto ‘GAME’ y se calculó en base al id del jugador y los timestamp de las entradas cuándo había sido iniciado su primer módulo y cuando había finalizado el último. 

La composición de las partidas de los jugadores pudo ser adquirida así mismo mediante las entradas con objeto ‘GAME’ y acción ‘INITIALIZED’ y calculando sus respuestas correctas e incorrectas en base al parámetro result en las que la acción era ‘SELECTED’. Finalmente tras encontrar el fin de juego mediante la acción ‘COMPLETED’ la información era almacenada en un diccionario para luego ser mostrada por pantalla.

Para generar las gráficas se hizo uso de las librerías pandas, matplotlib y seaborn.

## Descarga de recursos y generación de archivos de configuración para minijuego Vocabulario {#descarga-de-recursos-y-generación-de-archivos-de-configuración-para-minijuego-vocabulario}

El proyecto cuenta con un script en Python que permite descargar pictogramas desde la API de ARASAAC en función de palabras clave proporcionadas por el usuario. Los pictogramas se guardarán en una carpeta (la cual a su vez tras la ejecución contendrá en directorios separadas cada conjunto de imágenes por palabra clave) y se generan archivos JSON y TypeScript con información estructurada.

De igual manera se descargarán los audios correspondientes a cada imagen obtenida, a través de la API de VoiceRSS (servicio Text-to-Speech); y se generará la misma estructura   
de archivo TypeScript que la empleada para las imágenes.

El archivo *vocabulary-config.json* presenta cada conjunto de imágenes según categoría asignándoles un *id* que se autoincrementa dentro de la misma; además de tener cada imagen una clave *name* que será con la que se le identifique y además se empleará para mostrar el nombre o texto asociado a esa imagen. 

{  
    "categorias": {  
        "Comida": \[  
            {  
                "id": 1,  
                "name": "BOCADILLO"  
            },  
            {  
                "id": 2,  
                "name": "CEREALES"  
            },  
            {  
                "id": 3,  
                "name": "CEREZAS"  
            },  
            {  
                "id": 4,  
                "name": "CROISSANT"  
            },  
            {  
                "id": 5,  
                "name": "FRESA"  
            },  
}

Por otro lado los archivos imageMap.ts y soundMap.ts contienen una estructura, imageMap y soundMap respectivamente, de tipo Record\<string, any\> en el que las claves (string) son los nombres de los pictogramas en mayúsculas y los valores (any) son las imágenes o sonidos importadas dinámicamente mediante la función require() que es la encargada en React Native de importar archivos estáticos (cómo son los recursos almacenados en local). A estos archivos tras la ejecución del script se le pueden añadir recursos adicionales añadiendo nuevas entradas (cómo es el caso de los sonidos de correcto e incorrecto).

const imageMap: Record\<string, any\> \= {  
  // COMIDA  
  'BOCADILLO': require('../assets/img/vocabulario/comida/bocadillo.png'),  
  'CEREALES': require('../assets/img/vocabulario/comida/cereales.png'),  
  'CEREZAS': require('../assets/img/vocabulario/comida/cerezas.png'),  
  'CROISSANT': require('../assets/img/vocabulario/comida/croissant.png'),  
  'FRESA': require('../assets/img/vocabulario/comida/fresa.png'),  
  //Resto de imágenes  
}

const soundMap: Record\<string, any\> \= {  
  // MISCELANIA  
  'CORRECTO': require('../assets/sounds/answer/correct.mp3'),  
  'INCORRECTO': require('../assets/sounds/answer/incorrect.mp3'),  
  // COMIDA  
  'BOCADILLO': require('../assets/sounds/comida/bocadillo.mp3'),  
  'CEREALES': require('../assets/sounds/comida/cereales.mp3'),  
  'CEREZAS': require('../assets/sounds/comida/cerezas.mp3'),  
  'CROISSANT': require('../assets/sounds/comida/croissant.mp3'),  
  'FRESA': require('../assets/sounds/comida/fresa.mp3'),  
  //Resto de sonidos  
}

Para ejecutar el script se deberá ejecutar el siguiente comando estando ubicados en el directorio en el que está almacenado el script (src/scripts):

python config-Vocabulary.py palabra1 palabra2 palabraX \--language xx

Siendo palabra1, palabra2 y sucesivos todas las palabras claves que se deseen solicitar, y el argumento language siendo opcional y teniendo por valor 2 carácteres para el idioma (ES para español).

[image1]: <data:image/png;base64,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>
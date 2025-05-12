<p align="center">
  <img src="https://github.com/DavidChGA/social-sprouts/wiki/img/LogoSP-color.png" alt="Logo Social Sprouts" width="500"/>
</p>

<h1 align="center">
  Manual de desarrollador - Social Sprouts
</h1>

## **Índice**

[Adición de nuevos módulos de minijuego](#adición-de-nuevos-módulos-de-minijuego)

[Módulos de minijuego](#módulos-de-minijuego)

[Configuración de minijuegos](#configuración-de-minijuegos)

[Módulo de Vocabulario](#módulo-de-vocabulario)

[Módulo de Secuencia](#módulo-de-secuencia)

[Módulo de Emociones](#módulo-de-emociones)

[Gestión de usuarios](#gestión-de-usuarios)

[Modo Partida - Empleo de secuenciación de módulos para crear sesiones](#modo-partida---empleo-de-secuenciación-de-módulos-para-crear-sesiones)

[Recopilación de Logs y posterior extracción para su análisis	17**](#recopilación-de-logs-y-posterior-extracción-para-su-análisis)

[Formateo de logs y análisis de resultados de evaluación](#formateo-de-logs-y-análisis-de-resultados-de-evaluación)

[Descarga de recursos y generación de archivos de configuración para minijuego Vocabulario](#descarga-de-recursos-y-generación-de-archivos-de-configuración-para-minijuego-vocabulario)

***

## Adición de nuevos módulos de minijuego

La aplicación cuenta con tres módulos de minijuego: Vocabulario, Emociones y Secuencia. El siguiente apartado describe cuáles serían los ficheros y bloques de código necesarios a modificar y los pasos a seguir para poder agregar nuevos módulos si se deseara.

Primero, deberemos añadir una nueva ruta a RootStackParams (en él se encuentran definidas todas las rutas de la aplicación y sus parámetros) y añadir la pantalla al navegador en el archivo StackNavigator.tsx del directorio routes:

```
export type RootStackParams = {  
  // Rutas existentes...  
  NewMinigame: {  
    // Parámetros específicos que necesite el juego  
  };  
};

const Stack = createStackNavigator<RootStackParams>();

export const StackNavigator = () => {

  return (  
    <Stack.Navigator>  
      {/* Otras pantallas... */}  
      <Stack.Screen name="NewMinigame" component={NewMinigameScreen} />  
    </Stack.Navigator>  
  );  
};
```

A continuación, en el directorio screens crearemos el fichero en el que implementaremos la lógica de nuestro minijuego. Por un lado, en en este archivo añadiremos la definición de un tipo específico para la ruta de nuestro componente (garantizando que la componente solo acceda a los parámetros que están definidos para esa pantalla específica y logrando que TypeScript nos alerte si se intentara acceder a un parámetro inexistente o usar un tipo incorrecto.):
```
type NewMinigameRouteProp = RouteProp<RootStackParams, 'NewMinigame'>;
```
Por otro lado, añadiremos el tipo a la componente de la pantalla del minijuego además de los bloques de código relacionados con la navegación:
```
export const NewMinigame = () => {

    const navigation = useNavigation<StackNavigationProp<RootStackParams>>();

    const route = useRoute<NewMinigameRouteProp>();

    const { … } = route.params; //Parámetros definidos en RootStackParams
```
Finalmente, quedaría ya definir el comportamiento e interfaz del minijuego. Los siguientes bloques de código serían algunos ejemplos a implementar adicionalmente para ello:

- Un sistema de estado de juego con el que gestionar lo que va aconteciendo; y permitiendo tener una referencia tanto de el progreso (la ronda en la que nos encontramos y si esta ha finalizado) como si las respuestas dadas hasta el momento han sido correctas o incorrectas.
```
const [currentRound, setCurrentRound] = useState(1);

const [roundCompleted, setRoundCompleted] = useState(false);

const [correctAnswers, setCorrectAnswers] = useState(0);

const [wrongAnswers, setWrongAnswers] = useState(0);

// Otros estados específicos del juego
```
- Funciones de inicialización del juego, carga de la ronda y progresión de ronda en los que se vaya dando valor a los parámetros empleados por el juego y se determine el avance del juego.
```
useEffect(() => {

    initializeGame();

}, []);

const initializeGame = () => {

    // Configuración inicial y registro de log

    // Preparación de rondas

    // Carga de la primera ronda

};

const loadNextRound = (round: any) => {

    // Cargar datos de la ronda

    // Resetear estados para la nueva ronda

    // Registrar logs de inicio de ronda

};

const handleNextRound = () => {

    if (currentRound < rounds) {

        setCurrentRound((prevRound) => prevRound + 1);

        loadNextRound(roundsData[currentRound]);

    } else {

        // Registro de fin del juego

        // Navegación a pantalla de resultados o siguiente módulo

    }

};
```
- Registro de eventos de la partida para posterior análisis estadístico.
```
const logInicio = { /* datos de inicio */ };

logger.log(logInicio);

const logTry = { /* datos de intento */ };

logger.log(logTry);
```
Como anexo quedan ciertos elementos que forman parte del minijuego pero poseen lógica propia:

- Los minijuegos existente son accesibles a través de GameModeSelectionScreen de modo que habría que añadir algún elemento (un botón por ejemplo) que nos navegara a la pantalla de nuestro minijuego.  
    
- Los recursos (imágenes, sonidos, ficheros de configuración) empleados por los módulos se encuentran almacenados en la carpeta assets. En caso de emplear recursos ya existentes o añadir nuevos lo recomendable sería emplear este mismo directorio y en su defecto los subdirectorios images y sounds en el caso de que los recursos fuesen imágenes o sonidos respectivamente.  
    
- En el caso de requerir de alguna nueva componente personalizada, puede añadirse en la carpeta components. Allí el patrón a seguir esencialmente será crear una interfaz Props con las propiedades que usará la componente y luego implementar la propia componente funcional: 
```
interface Props {  
    //Propiedades que vaya a recibir la componente (datos a mostrar,   
opciones de estilo, funciones de manejo de eventos…)  
    prop: any   
}

export const Component = ({ prop }: Props) => {  
    return (  
        //Implementación de la componente  
    );  
};
```
- Si se desea poder integrar el nuevo módulo a las sesiones se podría añadir un nuevo botón que redirigiera a un menú de configuración del minijuego creado. Para más detalle puede leerse la documentación de la integración de los módulos ya existentes en la sesión en el apartado relativo al Modo Partida.

## Módulos de minijuego

### Configuración de minijuegos

Cada minijuego tendrá su propia configuración y se tendrán en cuenta dos cosas: la pantalla de configuración propia de cada módulo y actualizar las variables correspondientes en useGlobalStoreSetup en el que quedan guardadas las configuraciones de cada minijuego (esta actualización la haremos desde la pantalla que creemos para la configuración del módulo en cuestión). Habrá solo una configuración activa, la cual se cargará al comenzar a jugar, y diferentes alias almacenados que contienen configuraciones predefinidas por el usuario.

La configuración viene definida por diferentes parámetros según el minijuego y que son declarados en una interfaz específica en useGlobalStoreSetup.tsx		

A continuación en la interfaz SetupState tendremos arrays para almacenar las diferentes configuraciones por minijuego además de una variable para la configuración seleccionada en ese momento y la por defecto. Por otro lado tendremos acciones, siendo los métodos para modificar las diferentes variables que contiene el estado global de cada minijuego (añadir, actualizar o eliminar una configuración ya existente).

Para modificar el estado global, se utiliza la pantalla de configuración concreta del minijuego que hayamos creado. En esta pantalla se añaden las variables que nos serán necesarias, y la carga de los alias que ya haya previamente creados además de importar los métodos para gestionar el listado de configuraciones.

Los parámetros de juego cuentan con un array de opciones que indica los posibles valores que podrán tener cada una de ellas y son cargadas  para rellenar los desplegables que se muestran en la pantalla.

Posteriormente tenemos el método encargado de guardar la configuración en el estado global previamente explicado, se realizan las diferentes comprobaciones pertinentes (que todos los campos estén seleccionados, que no exista ya un alias con esa configuración, y en caso de existir la actualize, y en caso de ser nuevo lo crea). Si estuviésemos añadiendo la configuración a una sesión, lo sabríamos por el booleano addInSession y lo que haríamos sería añadir el módulo a la lista de la sesión del usuario que haya activo en ese momento.

Y lo último sería la implementación visual de la componente de la pantalla y que dependerá de la cantidad de valores de configuración que tenga el módulo para el que estemos creando la pantalla de configuración.

### Módulo de Vocabulario

Los recursos empleados por este módulo pueden ser obtenidos de manera automatizada a través de un script de Python cuyo funcionamiento es explicado en el apartado ‘Descarga de recursos y generación de archivos de configuración para minijuego Vocabulario’.

Para iniciar el minijuego, la navegación a la pantalla de juego (GameVocabulary) requiere de los siguientes parámetros que son definidos en StackNavigator.tsx dentro del tipo RootStackParams:

- category: categoría de vocabulario a trabajar.

- imagesPerRound: número de imágenes mostradas por ronda.

- rounds: número total de rondas.
```
export type RootStackParams = {

  //Rutas existentes

  GameVocabulary: {

    category: string;

    imagesPerRound: number;

    rounds: number;

  };
}
```
Estos parámetros dependiendo del nivel al que accedamos podrán tener unos valores u otros (a excepción de la categoría que sí dependerá de lo establecido en la configuración actualmente activa de modo que ya queramos jugar un nivel personalizado o uno ya por defecto trabajemos siempre con la misma categoría sin tener que realizar demasiadas gestiones).

Si accedemos a uno de los niveles preestablecidos disponibles en la pantalla de selección de minijuegos (GameModeSelectionScreen.tsx) estarán ya demarcados los valores de modo que se puedan distinguir varios niveles de dificultad. Por otro lado en el nivel personalizado ‘Vocabulario Extra’ estos parámetros son definidos en tiempo de ejecución a través de la pantalla de configuración ‘SetupVocabulary’. La configuración activa puede ser creada en el momento en esta misma pantalla de configuración seleccionando un valor para cada campo de los distintos posibles o bien seleccionando una configuración previamente guardada en esta misma pantalla:

La componente de la pantalla cuenta con un gran número de variables que irán siendo empleadas tanto para la gestión de los elementos y estado del juego como para su posible integración dentro de una sesión. Para inicializar el juego se realiza en primer lugar un barajeo de las posibles imágenes y palabras a mostrar de la categoría.

Se genera el log de inicialización del juego con los parámetros pasados por la ruta de navegación además de algún dato más como el timestamp o el propio minijuego para posterior análisis. 

Finalmente se designan las imágenes necesarias para cada una de las rondas de las que vaya a estar compuesto el juego y se inicia la ronda mediante la función loadNextRound. A la hora de iniciar la ronda se cargan las imágenes pertenecientes a esa ronda, se registra el evento de inicio de ronda y se resetean los textos con las respuestas a qué palabra corresponde cada pictograma.

A la hora de gestionar el pulsar una imagen u otra lo que hacemos es determinar si el nombre del pictograma corresponde con el nombre de la imagen correcta. Se genera un log que muestra que se ha realizado una acción como es la de seleccionar una de las opciones y un log de progresión de la ronda cuyo contenido dependerá si la opción seleccionada era correcta y por ende se pasa a la siguiente ronda o por el contrario era incorrecta y deberá realizar un nuevo intento. Además aparecerá la palabra que corresponda a ese pictograma justo debajo de él y dependiendo de si la opción era correcta o no sonará un sonido diferente, aparecerá un marco rojo o verde alrededor de la imagen y un modal con un mensaje indicándonos si hemos acertado o no durante un par de segundos.Para manejar el avance de ronda se determina cuantas rondas quedan de modo que una vez terminadas todas se dé comienzo al fin de juego. Se generará un log de fin de juego y dependiendo de si nos encontramos dentro de una sesión o no, navegaremos hacia la pantalla de fin de juego o hacia el siguiente módulo configurado en la sesión del usuario. De cualquier manera, son guardados los valores de respuestas correctas e incorrectas así como el número de rondas jugadas.

### Módulo de Secuencia

Desde el punto de vista del desarrollo está implementado como dos pantallas que se presentan en base a una temática previamente seleccionada. Tenemos una primera pantalla que muestra la secuencia en el orden correcto, en esta pantalla el usuario solo podrá mirar la secuencia de pictogramas y leer su significado asociado, que se encuentra bajo el pictograma; una vez se haya aprendido la secuencia, se pulsará un botón que lleva al usuario a la siguiente pantalla, en la que aparece la secuencia descolocada de forma aleatoria, cuyos pictogramas deben ser pulsados en el orden previamente aprendido. En caso de que se seleccione un pictograma en el orden incorrecto, se le hará saber al usuario, y si por el contrario se selecciona en el correcto, también será notificado y se creará un marco verde alrededor del pictograma, que quedará bloqueado para que no se pueda pulsar más.

Los recursos empleados son gestionados a través de dos archivos de configuración: sequence-config.json e imageMapSequence.ts. El archivo *sequence-config.json* presenta cada conjunto de imágenes según la secuencia asignándoles un *id* que se autoincrementa dentro de la misma; además de tener cada imagen una clave *name* e *imgName* que permitirá distinguir entre imágenes de la misma secuencia y servirá para el manejo de las respuestas correctas de manera adecuada. 
```
{  
    "secuencias": {  
        "Lavado de manos": [  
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
        ],  
//Otras secuencias…
```
Por otro lado el archivo imageMapSequence.ts contiene una estructura imageMapSequences de tipo Record<string, any> en el que las claves (string) son los nombres individuales de las imágenes (clave imgName en el fichero JSON) en mayúsculas y los valores (any) son las rutas de las imágenes importadas dinámicamente mediante la función require() que es la encargada en React Native de importar archivos estáticos. 
```
const imageMapSequences: Record<string, any> = {  
    // LAVADO DE MANOS  
    "ABRIR EL GRIFO": require("../assets/img/secuencias/lavadoManos/lavadoManos1.png"),  
    "ECHAR EL JABÓN": require("../assets/img/secuencias/lavadoManos/lavadoManos2.png"),  
    "ENJABONAR LAS MANOS": require("../assets/img/secuencias/lavadoManos/lavadoManos3.png"),  
    //Resto de imágenes
```
Para iniciar el minijuego navegaremos a GameSequencePreview, cuyo parámetro (definido en RootStackParams en StackNavigator.tsx) será la secuencia, que luego se utilizará para llamar a GameSequence.
```
export type RootStackParams = {

  //Rutas existentes…

  GameSequence: {

    sequence: string;

  };

  GameSequencePreview: {

    sequence: string;

  };

};
```
La navegación de GameSequencePreview nos lleva a una pantalla cuyo código podemos encontrar en GameScreenSequencePreview.tsx. Primero encontramos las variables de las que se hace uso en esta pantalla, entre las que se encuentra un único estado, el cual se encarga de contener las imágenes que se mostrarán por pantalla.

El funcionamiento de initializeGame() (función de inicio del juego) consiste en cargar las imágenes desde el archivo de gameConfig según se haya llamado a la pantalla con una secuencia u otra. Una vez hemos obtenido todas las imágenes se cambia el estado global previamente nombrado. Estas imágenes estarán en el orden correcto de la secuencia.

La siguiente pantalla que se carga es GameScreenSequence.tsx, con los mismos parámetros que tenía la previsualización. Esta pantalla tiene funcionalidades similares a Vocabulario, excepto las rondas, ya que para este minijuego únicamente habrá una, y una vez jugada se mandará al usuario a la pantalla de fin de juego.

Lo primero que vemos en esta pantalla son las variables necesarias para que funcione, entre ellas podemos encontrar diferentes estados para controlar cuál será el siguiente pictograma que se debe presionar (se controla a través de un id que se genera al cargar las imágenes), las imágenes que deben aparecer en los botones, control para el modal de fallo y error y los bordes de las imágenes (es decir, que se ponga verde el borde cuando se seleccione correctamente el pictograma).

Primero al inicializar el juego cargamos las imágenes que corresponden a la secuencia, se hace un log anunciado el comienzo de juego de esté módulo, se llama al mapa con las imágenes a las que se les asigna un id (el cual estará en orden ascendente según vayan ordenadas), y tras esto se hace un barajeo de las imágenes, se cambia el estado global con las imágenes que se van a usar, se recorre el mapa y se crea una estado global para la visibilidad de los textos bajo los pictogramas (esto se hizo por si en algún momento se decidía que se ocultase antes de seleccionar correctamente el pictograma, pero ahora está en desuso).

La gestión de presión de imagen funciona similar a la de Vocabulario, pero en vez de usar el nombre de la imagen, se comprueba que el id presionado es el que toca en ese momento, en caso de serlo se avanza el id en el estado y se continúa jugando hasta que no queden más imágenes. Añadir que este método devuelve un booleano *isCorrect*, para que el botón se bloquee y no sea posible pulsarlo de nuevo.

Por último, y al igual que en la previsualización tenemos la parte visual de la pantalla. Se colocan las imágenes en el orden que está en el array currentImages, se pone un borde negro (que cambiaremos a verde cuando se acierte) y se coloca el texto bajo los pictogramas con el nombre de la imagen, que es la acción que representa el pictograma.

### Módulo de Emociones

Los recursos empleados son gestionados a través de dos archivos de configuración: emotions-config.json e imageMapEmotions.ts. El archivo *emotions-config.json* presenta cada conjunto de imágenes según emoción asignándoles un *id* que se autoincrementa dentro de la misma; además de tener cada imagen una clave *name* que será con la que se identifique la emoción a la que corresponden y se empleará para mostrarla asociada a esa imagen durante el juego y una clave imgName que permitirá distinguir entre imágenes de la misma emoción y servirá para el manejo de las respuestas correctas múltiples de manera adecuada. 
```
{  
    "emociones": {  
        "Felicidad": [  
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
```
Por otro lado el archivo imageMapEmotions.ts contiene una estructura imageMapEmotions de tipo Record<string, any> en el que las claves (string) son los nombres individuales de las imágenes (clave imgName en el fichero JSON) en mayúsculas y los valores (any) son las rutas de las imágenes importadas dinámicamente mediante la función require() que es la encargada en React Native de importar archivos estáticos. 
```
const imageMapEmotions: Record<string, any> = {  
    //FELICIDAD  
    'FELICIDAD1': require('../assets/img/emociones/felicidad/felicidad1.jpg'),  
    'FELICIDAD2': require('../assets/img/emociones/felicidad/felicidad2.jpg'),  
    'FELICIDAD3': require('../assets/img/emociones/felicidad/felicidad3.jpg'),  
    //Resto de imágenes
```
Para iniciar el minijuego, la navegación a la pantalla de juego ’GameEmotions’ requiere  
de los siguientes parámetros (definidos en RootStackParams en StackNavigator.tsx):

- emotion: Emoción a trabajar (Felicidad, Tristeza, Enfado, Sorpresa, Confusión y Miedo)  
- imagesPerRound: Número de imágenes mostradas por ronda.  
- correctsPerRound: Número de imágenes correctas por ronda.  
- rounds: Número total de rondas.
```
export type RootStackParams = {

  //Rutas existentes

  GameEmotions: {

    emotion: string;

    imagesPerRound: number;

    correctsPerRound: number;

    rounds: number;

  };
```
Estos parámetros dependiendo del nivel al que accedamos podrán tener unos valores u otros (a excepción de la emoción que si dependerá de lo establecido en la configuración actualmente activa de modo que ya queramos jugar un nivel personalizado o uno ya por defecto trabajemos siempre con la misma emoción sin tener que realizar demasiadas gestiones). Si accedemos a uno de los niveles preestablecidos disponibles en la pantalla de selección de minijuegos estarán ya demarcados los valores de modo que se puedan distinguir varios niveles de dificultad. Por otro lado en el nivel personalizado ‘Vocabulario Extra’ estos parámetros son definidos en tiempo de ejecución a través de la pantalla de configuración ‘SetupEmotions’. La configuración activa puede ser creada en el momento en esta misma pantalla de configuración seleccionando un valor para cada campo de los distintos posibles o bien seleccionando una configuración previamente guardada en esta misma pantalla.

La componente de la pantalla cuenta con un gran número de variables que irán siendo empleadas tanto para la gestión de los elementos y estado del juego como para su posible integración dentro de una sesión.

Para inicializar el juego se genera el registro de inicialización del juego con los parámetros pasados por la ruta de navegación además de algún dato más como el timestamp o el propio minijuego para posterior análisis. Se realiza un barajeo por un lado de las posibles imágenes y la emoción correcta a mostrar y por otro del resto de imágenes. Finalmente ambos conjuntos son fusionados, mezclados y distribuidos para cada ronda para obtener lo que conformará la partida y se da comienzo a la primera ronda. A la hora de iniciar la ronda se cargan las imágenes pertenecientes a esa ronda, se registra el evento de inicio de ronda y se resetean los textos y los bordes con las respuestas a qué emoción corresponde cada imagen.

A la hora de gestionar el pulsar una imagen u otra lo que hacemos es determinar si la emoción de la imagen aún no había sido seleccionada y corresponde con la emoción de la imagen correcta. Se genera un registro que muestre que se ha realizado una acción como es la de seleccionar una de las opciones y un registro de progresión de la ronda cuyo contenido dependerá si la opción seleccionada era correcta o no. Además aparecerá la palabra que corresponda a ese pictograma y dependiendo de si la opción era correcta o no sonará un sonido diferente, aparecerá un marco rojo o verde alrededor de la imagen y un modal con un mensaje indicándonos si hemos acertado o no que se mostrará durante un par de segundos. Adicionalmente para determinar si la ronda ha finalizado, en el caso de la imagen seleccionada haber sido correcta se actualizará el conteo de imágenes correctas restantes.

Para manejar el avance de ronda se determina cuantas rondas quedan de modo que una vez terminadas todas se dé comienzo al fin de juego. Se generará un log de fin de juego y dependiendo de si nos encontramos dentro de una sesión o no, navegaremos hacia la pantalla de fin de juego o hacia el siguiente módulo configurado en la sesión del usuario. De cualquier manera, son guardados los valores de respuestas correctas e incorrectas así como el número de rondas jugadas.

## Gestión de usuarios

La gestión de usuarios en la aplicación se implementa mediante un estado global utilizando la librería Zustand, con persistencia local usando AsyncStorage. Esta lógica se encuentra centralizada en el archivo useGlobalStoreUser.ts, ubicado en la carpeta globalState.

El estado global contiene dos propiedades claves:  
-users: una lista de configuraciones de usuarios registrados localmente en el dispositivo.  
-selectedUser: el usuario actualmente activo. Es sobre este usuario que se realizan todas las operaciones durante la ejecución de la aplicación.

Aunque pueden registrarse múltiples usuarios (por ejemplo, para distintos usuarios que usan el mismo dispositivo), la aplicación siempre trabaja con un solo usuario a la vez, a través del campo selectedUser.

Para crear un usuario, la aplicación ofrece una pantalla para introducir su nombre, edad, género, nivel TEA y preferencias de sonido. Además, la aplicación dispone de otra pantalla donde se configura el modo partida, que es un conjunto de minijuegos organizados en un listado. Las configuraciones de los minijuegos son compartidas por todos los usuarios registrados, y cada usuario puede personalizar su propia partida añadiendo y ordenando los módulos de minijuegos según sus preferencias.

## Modo Partida - Empleo de secuenciación de módulos para crear sesiones

El ‘Modo Partida’ nos permite además de configurar sesiones de trabajo ya preestablecidas para cada jugador de manera individual, el encadenar partidas de módulos de minijuego; bien del mismo minijuego con distintos contenidos o ampliando el área de trabajo con la combinación de distintos módulos.

La sesión del usuario se encuentra implementada como una interfaz en useGlobalStoreUser.tsx, en un array de configuraciones de módulos a ejecutar los cuales corresponden a los minijuegos existentes.
```
interface Session {

  modules: (VocabularyConfig | SequenceConfig | EmotionsConfig)[];

}

export interface User {

  //Resto de parámetros del usuario

  session: Session;

}
```
Para la gestión de la sesión en la interfaz de estado del usuario se emplea un booleano que es el que determina si el usuario en ese momento está jugando en modo Partida o modo Minijuego, además del índice que indicará la posición del módulo en el array de la sesión que en ese momento corresponda ejecutar y los datos de la pantalla de fin de juego (respuestas correctas e incorrectas totales y rondas jugadas). La función nextModule() será la que permite el paso de un módulo a otro de la sesión. Finalmente contaremos con métodos para añadir, eliminar y modificar el orden de los módulos; así como resetear los parámetros cuando se termine la sesión.
```
interface UserState {

  //…

  isInSession: boolean,

  currentModuleIndex: number;

  correctAnswersSession: number;

  wrongAnswersSession: number;

  roundsPlayedSession: number;

  nextModule: (navigation: StackNavigationProp<RootStackParams>, routeName: string) => void;

   //…

  addModuleToSession: (module: VocabularyConfig | SequenceConfig | EmotionsConfig) => void;

  removeModuleFromSession: (module: VocabularyConfig | SequenceConfig | EmotionsConfig) => void;

  updateSessionModules: (modules: (VocabularyConfig | SequenceConfig | EmotionsConfig)[]) => void;

  resetSession: () => void;

}
```
En la pantalla de configuración de la sesión (SetupSessionScreen.tsx) se importa el usuario y el listado de sus módulos además de los métodos necesarios para poder añadir, eliminar y modificar el orden de los módulos del listado.
```
export const SetupSessionScreen = () => {

    const navigation = useNavigation<NavigationProp<RootStackParams>>();

    const { selectedUser, removeModuleFromSession, updateSessionModules } = useGlobalStoreUser();

    const [modules, setModules] = useState(selectedUser.session.modules);
```
Para añadir un nuevo módulo a la sesión en la pantalla se muestra un botón por minijuego que nos llevará a cada una de las pantallas de configuración de los minijuegos. Al guardar la configuración si el booleano addInSession es true entonces se añadirá esa configuración al listado de módulos de la sesión y se volverá a navegar a la pantalla anterior (la de configuración de la sesión).
```
const saveConfig = () => {

    //…

    if (addInSession) {

      addModuleToSession({

        //Parámetros del módulo

      });

    }

    navigation.goBack();

  };
```
Para mostrar los elementos de la lista se parsea la estructura de parámetros que tiene la configuración. Si tiene ‘category’ se mostrará ‘Vocabulario:’ seguido de la categoría a trabajar, el número de imágenes y el número de rondas. Si tiene ‘emotion’ se mostrará ‘Emociones:’ seguido de la emoción a trabajar, el número de rondas, el número de imágenes por ronda y el número de imágenes correctas por ronda. Y finalmente si tiene ‘sequence’ se mostrará ‘Secuencia:’ seguido del nombre de la secuencia a trabajar. El listado además cada elemento contará con un botón para poder eliminarlo y si se pulsa durante un par de segundos puede ser desplazado arriba o abajo para modificar su orden dentro del listado.

## Recopilación de Logs y posterior extracción para su análisis

La aplicación permite crear Logs (registros) tanto para los módulos que se añadan, los existentes, como para cualquier acción que se lleve a cabo en la aplicación. Los registros hacen uso de tres archivos, el Logger que en sí se encarga de gestionar los registros que se lancen imprimiéndolos por consola y escribiéndolos en un archivo el cual tendrá como nombre: ‘DD-MM-YYYY.log’ siendo DD-MM-YYYY el día, mes y año en que se genera el registro y se guardará en los directorios de la aplicación. El formato de un .log es el siguiente:
```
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
```
Aquí podemos ver como un usuario cuyo id es “esto no es un id” hace dos acciones en el minijuego de vocabulario, la primera es seleccionar una opción. Y la segunda es un acción de progreso, en este caso no avanza, porque ha seleccionado una opción incorrecta y debe repetir la ronda.

En Logger.tsx, en principio no hay que hacer ningún cambio, exceptuando que se quiera cambiar el nombre de los archivos .logs o como se procesan los Logs que se van enviando desde las diferentes pantallas. 

- Para decidir nuevos formatos de nombre habría que modificar el método changePath(), el cual modifica el path. Este método se llama cada vez que se procesa un Log, por lo que podemos hacer que se genere en base a la fecha, como está ahora mismo (generando un .log por día), o podríamos hacer que genere uno por hora, etc. Al abrirse el archivo en ‘appendFile’, continuará el archivo por donde se quedó, si ya existía, o lo creará para empezar a escribir de cero.
```
  private changePath(): void {  
    //Creación del nombre que queremos que tenga el log  
    this.logFilesPath = `${RNFS.ExternalDirectoryPath}/NOMBRE-CREADO.log`;  
  }
```
LogEnums.tsx, contiene los enumerados que se utilizan en las interfaces de los Logs que se creen de forma general, es decir, aquí están los enumerados con los nombres de los módulos que ya existen (gameTypes), los objetos a los que puede hacer referencia un log (objectTypes), donde tendríamos una ronda, una sesión, el propio usuario, etc.; y por último los estados o tipos de registros (logTypes), es decir, si se está comenzando algo, o finalizando, si hay una elección en ese momento, etc. Si queremos crear un nuevo módulo deberá ser añadido a gameTypes, un nuevo objeto a objectTypes y un nuevo estado o situación a logTypes. El string en mayúsculas será lo que luego se podrá leer en el log.
```
 enum logTypes {  
    Initialized = "INITIALIZED",  
    Completed = "COMPLETED",  
    Progressed = "PROGRESSED",  
    Selected = "SELECTED",  
    Creation = "CREATION",  
    //NUEVO AQUÍ  
  }  
  enum objectTypes {  
    Game = "GAME",  
    Round = "ROUND",  
    Player = "PLAYER",  
    Session = "SESSION",  
   //NUEVO AQUÍ  
  }

  enum gameTypes {  
    Vocabulary = "VOCABULARY",  
    Sequence = "SEQUENCE",  
    Emotions = "EMOTIONS",  
   //NUEVO AQUÍ  
  }
```
En LogInterface.tsx se crean las interfaces que luego son reconvertidas a JSONs y que conforman la estructura de los Logs que luego tendremos en los archivos y por tanto vamos a gestionar. Hay algunos que se pueden aprovechar para módulos que funcionen por rondas como ‘LogInitializedRound’ y otros que se pueden extender para crear los que sean necesarios. Todos deben de extender, al menos, a Log, que tiene los cuatro datos básicos que esperamos en un registro.
```
interface Log {  
  action: logTypes;  
  object: objectTypes;  
  timestamp: string;  
  otherInfo: string;  
}
```
También se puede extender a LogGame, que a su vez extiende a Log si el log que estamos haciendo es para un módulo nuevo y no para otra funcionalidad de la aplicación ya que se nos añade el id del jugador, y el tipo de juego. Otra opción es ‘LogInitializedGame’ que extiende a LogGame y añade una categoría en caso de que el minijuego funcione por categorías.
```
interface LogGame extends Log {  
  playerId: string;  
  gameType: gameTypes;  
}

interface LogInitializedGame extends LogGame {  
  category: string;  
}
```
Los estados también suelen tener un log como selected o progressed; habría que crear una interfaz con el nombre que se deseara y extender a Log sin demasiada dificultad. Para qué interfaces propias sean utilizables solo hay que exportarlas debajo y ya se podrían usar los Logs que hayas creado.

En cuanto al uso de Log, la clase Logger es un singleton, así que con importarla ya se pueden usar sus métodos directamente, siendo el más interesante log(). Un ejemplo de uso sería el siguiente:
```
        const logInicio: LogInitializedContrareloj = {  
            playerId: selectedUser.userId,  
            action: logTypes.Initialized,  
            object: objectTypes.Game,  
            timestamp: new Date().toISOString(),  
            otherInfo: "",  
            //LOS CAMPOS QUE HAYAS AÑADIDO  
        };

        logger.log(logInicio);
```
Se crea el log con la interfaz que hayamos creado previamente y se lo pasamos como parámetro a log(). Esto lo mostrará por consola y lo guardará en el archivo .log.

En cuanto a la extracción de los registros, hay que acceder a la carpeta ‘/storage/emulated/0/Android/data/es.ucm.fdi.socialsprouts/files’ una vez la aplicación se encuentre en formato APK (en modo debug el proceso sería diferente). Ahí tendremos los .logs que se han ido creando. Cómo acceder a esta carpeta es decisión del desarrollador, pudiendo hacerse mediante adb si existe la posibilidad de tener el dispositivo conectado con usb.

## Formateo de logs y análisis de resultados de evaluación

Dentro de la carpeta scripts se encuentra el fichero LogAnalysis.ipynb, en el cual se formatean los logs a un formato sencillo de leer y posteriormente se realiza el análisis de los datos obtenidos. Para ejecutarlo es tan sencillo como abrirlo mediante la herramienta Google Colab (empleada por comodidad de acceso a los documentos),  u otro aplicativo como Jupyter Notebook o Visual Studio Code en el que tras tener las configuraciones pertinentes de Python puedan ejecutarse cada una de las celdas. 

Para poder analizar correctamente los logs y así obtener la información necesaria para poder generar gráficas que nos mostraran los resultados obtenidos tras la experimentación fue necesario reconvertir los archivos .log en .json, adaptando además levemente su formato. Debido a que durante la partida la aplicación no puede saber cuándo será su fin el sistema de registros va añadiendo un evento tras otro, no teniendo además una estructura fija en el tipo de bloque que continua. Por ende la conversión requirió de parsear por completo cada archivo y añadir los característicos corchetes inicial y final de JSON y separar cada bloque con comas. Una vez obtenidos nuestros registros en formato JSON se procedió a leer cada uno de ellos buscando patrones como podía ser la creación de un usuario, el comienzo y final de una sesión o la composición de partidas y desempeño de cada uno de los jugadores. 

En el caso de obtener la información demográfica de los jugadores se buscaron las entradas con objeto ‘player’ siendo estas de creación o modificación de la información de los jugadores y adquiriendo así su nombre, id, edad, género y grado de TEA.

Para el análisis de tiempo jugado se buscaron las entradas con el objeto ‘GAME’ y se calculó en base al id del jugador y los timestamp de las entradas cuándo había sido iniciado su primer módulo y cuando había finalizado el último. 

La composición de las partidas de los jugadores pudo ser adquirida así mismo mediante las entradas con objeto ‘GAME’ y acción ‘INITIALIZED’ y calculando sus respuestas correctas e incorrectas en base al parámetro result en las que la acción era ‘SELECTED’. Finalmente tras encontrar el fin de juego mediante la acción ‘COMPLETED’ la información era almacenada en un diccionario para luego ser mostrada por pantalla.

Para generar las gráficas se hizo uso de las librerías pandas, matplotlib y seaborn.

## Descarga de recursos y generación de archivos de configuración para minijuego Vocabulario

El proyecto cuenta con un script en Python que permite descargar pictogramas desde la API de ARASAAC en función de palabras clave proporcionadas por el usuario. Los pictogramas se guardarán en una carpeta (la cual a su vez tras la ejecución contendrá en directorios separadas cada conjunto de imágenes por palabra clave) y se generan archivos JSON y TypeScript con información estructurada.

De igual manera se descargarán los audios correspondientes a cada imagen obtenida, a través de la API de VoiceRSS (servicio Text-to-Speech); y se generará la misma estructura   
de archivo TypeScript que la empleada para las imágenes.

El archivo *vocabulary-config.json* presenta cada conjunto de imágenes según categoría asignándoles un *id* que se autoincrementa dentro de la misma; además de tener cada imagen una clave *name* que será con la que se le identifique y además se empleará para mostrar el nombre o texto asociado a esa imagen. 
```
{  
    "categorias": {  
        "Comida": [  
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
```
Por otro lado los archivos imageMap.ts y soundMap.ts contienen una estructura, imageMap y soundMap respectivamente, de tipo Record<string, any> en el que las claves (string) son los nombres de los pictogramas en mayúsculas y los valores (any) son las imágenes o sonidos importadas dinámicamente mediante la función require() que es la encargada en React Native de importar archivos estáticos (cómo son los recursos almacenados en local). A estos archivos tras la ejecución del script se le pueden añadir recursos adicionales añadiendo nuevas entradas (cómo es el caso de los sonidos de correcto e incorrecto).
```
const imageMap: Record<string, any> = {  
  // COMIDA  
  'BOCADILLO': require('../assets/img/vocabulario/comida/bocadillo.png'),  
  'CEREALES': require('../assets/img/vocabulario/comida/cereales.png'),  
  'CEREZAS': require('../assets/img/vocabulario/comida/cerezas.png'),  
  'CROISSANT': require('../assets/img/vocabulario/comida/croissant.png'),  
  'FRESA': require('../assets/img/vocabulario/comida/fresa.png'),  
  //Resto de imágenes  
}

const soundMap: Record<string, any> = {  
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
```
Para ejecutar el script se deberá ejecutar el siguiente comando estando ubicados en el directorio en el que está almacenado el script (src/scripts):
```
python config-Vocabulary.py palabra1 palabra2 palabraX --language xx
```
Siendo palabra1, palabra2 y sucesivos todas las palabras claves que se deseen solicitar, y el argumento language siendo opcional y teniendo por valor 2 carácteres para el idioma (ES para español).
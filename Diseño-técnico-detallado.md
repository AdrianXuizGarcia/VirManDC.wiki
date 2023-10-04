# Diseño técnico

<span class="lettrine">E</span><span class="smallcaps">n</span> este
capítulo se expone el diseño final de la aplicación, específicamente
desde el punto de vista técnico.
Para un mayor detalle, consultar la memoria que se encuentra en la raíz del repositorio.

## Introducción

Una vez se ha descrito el funcionamiento de la aplicación y cuál es su
diseño funcional final, se procede a describir los detalles en cuanto al
diseño técnico del mismo.

## Metodología de la implementación

Se considera de importancia dejar constancia de la metodología seguida a
la hora de implementar el código de la aplicación, para poder seguir con
claridad los pasos explicados en este capítulo. Se explica la
organización de las carpetas del proyecto, la estructuración de la
jerarquía de los objetos en Unity y los estándares y convenciones
seguidos para el código.

### Organización del proyecto de Unity

Es importante conocer la organización de las carpetas dentro del
proyecto Unity para ser capaz de introducir nuevos modelos 3D o
frontales, además de explorar el código y las interfaces implementadas.
Siguiendo las recomendaciones oficiales de Unity , se han estructurado
las carpetas del proyecto de la siguiente manera:

La carpeta raíz de los recursos de la aplicación (llamada *Assets*) tiene varias carpetas,
entre las cuales las de mayor importancia son:

-   **Resources**: Carpeta especial de Unity desde la que se cargan
    dinámicamente los recursos instanciados en tiempo de ejecución,
    como son los modelos 3D o los frontales de los servidores.

-   **VirManDC**: La propia carpeta del proyecto, organizada de acuerdo
    con los estándares de Unity.

El resto de carpetas son autogeneradas por las librerías empleadas por
el proyecto, como Json.Net o MRTK.

El contenido de la carpeta **Resources** es el siguiente:

-   **Materials**: Los materiales empleados por los recursos de la
    carpeta principal.

-   **OtherModels**: Los modelos 3D de los elementos del entorno.

-   **RacksModels**: Los modelos 3D de los racks.

-   **SlotModels**: Los modelos 3D de los servidores.

-   **SlotSprites**: Los gráficos de los frontales de servidores.

-   **Sprites**: Elementos gráficos de elementos de UI dinámicos (como
    los indicadores de las interfaces).

-   **UI**: Elementos de interfaces de usuario.

El contenido de la carpeta **VirManDC** es el siguiente:

-   **Art**: Incluye todos los recursos gráficos que no se cargan de
    forma dinámica. Contiene las siguientes subcarpetas:

    -   Animations: Incluye las diferentes animaciones de los modelos y
        las interfaces.

    -   Materials: Los materiales de los elementos gráficos.

    -   Models: Los recursos gráficos de los modelos 3D.

    -   Sounds: Los recursos de sonido del proyecto.

    -   UI: Los recursos gráficos de elementos de la interfaz, como los
        botones.

    -   VisitaCITIC: Incluye los recursos gráficos cedidos por la
        investigadora Aida Vidal Balea.

-   **Docs**: Incluye la documentación del proyecto, como la guía de
    Usuario.

-   **Items**: Incluye recursos itemizables.

-   **Level**: Incluye modelos 3D instanciados estáticamente y las
    escenas del proyecto.

-   **Scripts**: Incluye el código del proyecto, con organización
    propia.

El contenido de la carpeta **Scripts** es el siguiente:

-   **Architecture**: Contiene los scripts encargados de la carga
    dinámica de los modelos 3D que conforman la arquitectura del
    CPD.

-   **AuxiliarFunctions**: Controladores asociados a las funciones
    auxiliares de la herramienta.

-   **AuxiliarLibraries**: Contiene los scripts de librerías empleadas
    en el proyecto importadas de manera directa, como la encargada del
    cifrado de las credenciales.

-   **Deprecated**: Contiene los scripts descartados o en desuso, que se
    conservan como histórico si son de importancia suficiente.

-   **GameObjectsScripts**: Contiene los scripts asociados al
    comportamiento de los objetos de la escena, como los modelos 3D, la
    base sobre la que se sitúan, etc.

-   **GlobalScripts**: Contiene los controladores accesibles desde
    cualquier escena.

-   **JsonConfiguration**: Contiene los scripts referidos a la carga de
    la configuración mediante JSONs.

-   **SceneManagers**: Contiene los scripts que controlan el
    comportamiento de las escenas y las transiciones entre ellas.

-   **Tests**: Contiene los controladores que permiten realizar acciones
    de depuración en el proyecto.

-   **UI**: Contiene los scripts que controlan los comportamientos de
    las diferentes interfaces del proyecto, y de elementos relacionados
    como los paneles de inicio de sesión o cambios de configuración.

-   **VMDC_API**: Contiene los scripts relacionados con el
    establecimiento de la conexión con la API de Zabbix, conformando lo
    llamado API de VMDC.

Aunque no forme parte de la carpeta del proyecto, es importante la
carpeta *ConfigurationFiles*, encargada de contener los archivos XML y
Json necesarios para la correcta ejecución de la aplicación.
Esta carpeta
deberá ir en la ruta de *Persistent Data Folder*, que varía
dependiendo del dispositivo en el que se ejecuta la aplicación.

### Jerarquía de objetos de Unity

En Unity, los objetos se agrupan de forma jerárquica, tal y como se hace
en la mayoría de herramientas de modelado 3D. Esto otorga facilidad de
comprensión a la hora de interpretar la estructura de un objeto
complejo; sin embargo, al tener diferentes componentes de comportamiento
(*scripts*), la dificultad del entendimiento del funcionamiento de los
objetos puede aumentar.

Por ello, en este proyecto se ha trabajado con la siguiente convención,
que asegura una facilidad de entendimiento del comportamiento de los
objetos: En todo objeto complejo, los componentes que otorgan un
comportamiento específico estarán agrupados bajo un único objeto padre
llamado *Controllers*. A su vez, cada componente estará unido a un único
objeto hijo, que tendrá el mismo nombre que el componente.

De ser necesario, un objeto complejo puede tener a su vez como hijos de
jerarquía a otros objetos complejos, con comportamientos asociados, para
los que se seguirá la misma convención. Esto sucede, por ejemplo, en las
diferentes interfaces contenidas dentro de la interfaz principal de un
servidor.

Es posible que existan excepciones, como por ejemplo el botón de
reinicio de posición del servidor, debido al funcionamiento intrínseco
de los componentes del MRTK.

### Estándares de codificación y convenciones de nomenclatura del código

La codificación de los comportamientos de los objetos del proyecto se ha
realizado completamente en C#, usando como lenguajes de apoyo XML y
JSON, siguiendo las convenciones oficiales para este lenguaje de
programación. Algunas de dichas convenciones son las de Microsoft .Net y
las internas de Google para C# . Algunos ejemplos ampliamente utilizados
a lo largo de todo el proyecto son los siguientes:

-   Utilización de tipos específicos de excepciones para proporcionar
    mensajes de error significativos.

-   Uso de declaraciones try-catch y using en el manejo de excepciones.

-   Alineación del código de manera consistente para mejorar la
    legibilidad.

-   Utilización de comentarios de una sola línea (//) para explicaciones
    breves.

-   Nombres de clases, métodos, enumeraciones, campos públicos,
    propiedades públicas y espacios de nombres: PascalCase.

-   Nombres de variables locales y parámetros: camelCase.

-   Nombres de archivos y directorios son PascalCase, por ejemplo,
    MiArchivo.cs.

También se han empleado diversos **patrones de diseño** . Entre ellos
encontramos el *Fachada* (la clase *SlotDataFromAPI_Manager*), el
*Observer* (la clase *ArchitectureObjectsManager* mediante el uso de
*actions*), el *Singleton* (los scripts de acceso global) o el *State*
(el controlador *PanelsLocalManager*). Se utilizan en aquellas clases
donde son necesarios, respetando siempre el sistema de componentes sobre
el que está creado Unity. Es decir, el patrón *Componente* es intrínseco
al proyecto y algunas posibilidades de diseño se ven mermadas, como las
basadas en herencias (Unity obliga a heredar de la clase MonoBehavior en
la mayoría de scripts).

En esta memoria se hace referencia a las clases encargadas de ejecutar
cada comportamiento definido, para consultar el código específico de
cada clase consulte el repositorio oficial del proyecto . Las clases se
podrán encontrar en la carpeta **Scripts** del proyecto. Dichas
clases se mostrarán con el formato *NombreDeClase*, para facilitar su
búsqueda.

## Pantalla de inicio

La pantalla de inicio cuenta con varios controladores asociados:

-   *StartController_WelcomeScene*: Este script contiene referencias a
    las interfaces de la escena e inicializa la misma, realizando
    comprobaciones de errores de configuración.

-   *LogInUIElementsController*: Se encarga de controlar los elementos
    de la pantalla de inicio de sesión, como el texto que indica la IP
    del servidor de Zabbix al que se intenta conectar el usuario.

-   *Tester*: Determinados procesos de depuración de la escena.

-   *LoadingSceneController*: Comportamientos relacionados con la carga
    de la escena principal.

-   *ErrorManagerGUI*: Indica a qué interfaz se referencian los errores
    detectados.

-   *ZabbixPetitions*: Clase encargada de realizar las peticiones a la
    API de Zabbix.

-   *SlotDataFromAPI_Manager*: Clase que sirve como puente entre las
    peticiones a la API de Zabbix y los elementos de la escena.

-   *ChangeAppMode*: Permite cambiar el modo de visualización del
    programa (sólo arquitectura / mostrando datos).

-   *IndicatorPanelManager*: Manager que realiza cargas de
    configuraciones a utilizar por los indicadores de los modelos.

-   *ChooseArchitectureController*: Muestra al usuario qué modo de
    visualización está activo.

-   *SettingsMenuController*: Esta clase se encarga del comportamiento
    de los elementos de UI en la interfaz de configuración.

### Lectura y escritura del fichero de configuración

Desde la clase *StartController_WelcomeScene* se realizan comprobaciones
de ficheros de configuración (empleando la clase
*ExtraClassesAndMethods_VirManDC*).  
Si se atraviesa ese filtro, se procede a realizar la carga del fichero
de configuración desde la clase *VMDC_AuxiliarConfiguration*. Esta
última controla la generación de ficheros, su acceso y edición, y el uso
del fichero de valores por defecto.

### Conexión con Zabbix

Si el proceso de lectura del fichero de configuración finaliza con éxito,
el programa tratará de establecer una conexión con la API de Zabbix
configurada según los parámetros del fichero, manteniendo la integridad
de las credenciales mediante el uso de cifrado.

En el caso de que la conexión se haya producido satisfactoriamente, se
guarda la clave de autorización proporcionada por la API de Zabbix, para
su posterior uso en la petición de datos específicos.

Si surge algún problema, el usuario es informado, y el programa
inhabilita el acceso al entorno que muestra información de Zabbix. Sin
embargo, el usuario mantiene la posibilidad de comprobar la arquitectura
definida en los ficheros XML, pues para la representación gráfica no es
necesario tener establecida una conexión.

### Cifrado de credenciales

La implementación de un sistema de cifrado de las credenciales otorga
una capa de seguridad extra a la aplicación, previniendo así ataques
malintencionados que puedan intentar establecer una conexión ilícita con
el servidor de Zabbix.

Si bien es un ámbito de gran extensión que podría aplicarse en un
desarrollo completo aparte, se ha optado por utilizar un modelo básico
de cifrado que, aunque no sea a prueba de los últimos mecanismos de
descifrado de contraseñas, sí otorga una protección básica ante una
posible brecha de los datos (por ejemplo, obtención del fichero de
configuración para fines ilícitos).

Se ha utilizado una implementación básica de un algoritmo de cifrado
basado en el AES, concretamente mediante Rijndael
, cuya fuente original se encuentra en *StackOverflow* .

Se aplica una codificación en base64 que incluye bytes Salt[2] y IV[3]
generados al azar, otorgando así a la codificación de un sencillo pero
eficaz sistema de cifrado. Desde la llamada a la función, bastará con
otorgar el texto a cifrar y la frase de cifrado, que estará embebida en
el código del programa para evitar su robo de manera externa (la
compilación del programa no permite la lectura del código fuente).

Aquí se muestra el código
principal empleado para el cifrado:

<figure id="fig:ejemplocodigo">
<pre class="c" data-language="c"><code>public static string Encrypt(string plainText, string passPhrase)
{
// Salt and IV is randomly generated each time, but is preprended to encrypted cipher text
// so that the same Salt and IV values can be used when decrypting.  
var saltStringBytes = Generate256BitsOfRandomEntropy();
var ivStringBytes = Generate256BitsOfRandomEntropy();
var plainTextBytes = Encoding.UTF8.GetBytes(plainText);
using (var password = new Rfc2898DeriveBytes(passPhrase, saltStringBytes, DerivationIterations))
{
var keyBytes = password.GetBytes(Keysize / 8);
using (var symmetricKey = new RijndaelManaged())
{
symmetricKey.BlockSize = 256;
symmetricKey.Mode = CipherMode.CBC;
symmetricKey.Padding = PaddingMode.PKCS7;
using (var encryptor = symmetricKey.CreateEncryptor(keyBytes, ivStringBytes))
{
using (var memoryStream = new MemoryStream())
{
using (var cryptoStream = new CryptoStream(memoryStream, encryptor, CryptoStreamMode.Write))
{
cryptoStream.Write(plainTextBytes, 0, plainTextBytes.Length);
cryptoStream.FlushFinalBlock();
// Create the final bytes as a concatenation of the random salt bytes, the random iv bytes and the cipher bytes.
var cipherTextBytes = saltStringBytes;
cipherTextBytes = cipherTextBytes.Concat(ivStringBytes).ToArray();
cipherTextBytes = cipherTextBytes.Concat(memoryStream.ToArray()).ToArray();
memoryStream.Close();
cryptoStream.Close();
return Convert.ToBase64String(cipherTextBytes);
}
}
}
}
}
}</code></pre>
<figcaption>Código encargado de la encriptación de las
credenciales</figcaption>
</figure>

## Importación de los gráficos

Para poder mostrar los componentes gráficos de los equipos del CPD, se
deben obtener sus modelos y ser importados a Unity.

### Modelos 3D

Dentro de los diversos modelos 3D que se emplean en la aplicación, los
principales son los siguientes:

-   **APC NetShelter SX 42U 600x1070** : Amario rack en el que se
    encuentran la mayoría de servidores.

-   **Unidad de agua fría InRow RC, 200-240 V 50/60 Hz, IEC 309-16** :
    Unidad de refrigeración de armarios rack.


La obtención de los modelos más detallados, que se encuentran
alojados en
[SketchFab](https://sketchfab.com/3d-models/netshelter-sx-enclosures-878320f26b7c4327ab1f4e056f523f7f),
son de pago. Además, la versión de prueba muestra que son modelos 3D muy
complejos, con un gran número de polígonos, adecuados para renderizados
en alta calidad de imágenes estáticas, pero muy poco eficientes para su
uso en una aplicación gráfica de renderizado continuo. De hecho, la
optimización de los modelos 3D es una de las características básicas
recomendadas en la documentación oficial de MRTK.

Tras comprobar que su uso ralentiza demasiado la aplicación, y la
descomposición y simplificación del modelo conlleva un extenso proceso,
se ha preferido crear un modelo propio que imite en los aspectos
principales al modelo original.

Para ello, se ha creado una réplica mediante el programa Blender, que ya
incluye facilidades para exportar los modelos directamente a Unity. Si
bien este modelo es de una complejidad mucho menor, y se ha utilizado
durante varios sprints del proyecto, aunque
 es muy básico y
visualmente no muy atractivo.

Gracias a la investigadora del GTEC Aida Vidal Balea, se ha podido
reutilizar un modelo 3D intermedio de un proyecto del CITIC, y es este
modelo el finalmente empleado en la aplicación, pues es lo
suficientemente sencillo para no ralentizar la herramienta pero otorga
detalles visuales al usuario como las puertas de los armarios o un
diseño más estilizado.

### Frontales de los servidores

De los servidores, la parte que se muestra es la llamada frontal, que es
la que se encuentra de cara al armario Rack, fácilmente observable desde
el exterior del propio armario. El resto del servidor no consideramos
que sea de importancia, pues los laterales y las partes superior e
inferior están ocultas dentro del armario. La parte posterior, donde se
suelen encontrar los cables de conexión y alimentación, no suele
apreciarse una vez está el servidor activo.

Para ser lo más fieles posible, primeramente se han definido los modelos
de servidores que se hayan en el CPD del CITIC. Tras preguntar al
responsable, se ha obtenido la siguiente lista:

-   Dell EMC PowerEdge R740

-   Dell EMC Unity 450F

-   Chasis Lenovo n1200

-   Lenovo NeXtScale nx360 M5

-   Lenovo System x3650 M5

-   Switch Lenovo G7028

En Internet se encuentra la página VisioCafe , que se define como *"Un
sitio web independiente y sin ánimo de lucro que reúne colecciones de
Visio de la industria de tecnologías de la información"*. El formato
Visio es un tipo de fichero vectorial usado por Microsoft para guardar
esquemas y gráficos en alta resolución . Puesto que no podemos importar
directamente el archivo Visio a Unity, los extraeremos mediante la
aplicación de Visio, y los exportamos como PNG, un formato sencillo que es
leído por casi todas las herramientas actuales, y que mantiene las
propiedades del esquema original.

Sin embargo, la mayor parte de los recursos están preparados para ser
abiertos desde Visio 2003, una aplicación de 20 años de antigüedad que
se encuentra en desuso, por lo que se ha optado por importar los
archivos desde la aplicación online de Drawio , y desde ahí realizar la
exportación a PNG.

Una vez se obtienen los esquemas en PNG, se incluyen en la carpeta de
**Resources** llamada *SlotSprites*, para ser
empleados en los frontales de cada servidor según su configuración.

### Controladores de los modelos 3D

Cada modelo 3D principal tiene comportamientos asociados, que se
detallan a continuación:

#### Rack

El
modelo 3D emplea los siguientes componentes:

-   *RackNameController*: Encargado de otorgar a la etiqueta del modelo
    el nombre correcto.

-   *AnimationController*: Proporciona las animaciones al modelo, como
    abrir la puerta.

Los botones poseen cierta lógica al ser elementos MRTK.

#### Servidor

El
modelo 3D emplea los siguientes componentes:

-   *SlotData* y *SlotControl*: Funcionan como clases contenedores que
    almacenan la información del servidor, tanto la que proviene de la
    arquitectura como la de Zabbix.

-   *FrontControllers*: Se encarga de controlar las interacciones con el
    frontal del servidor.

-   *BehaviourController*: Se encarga de manejar los flujos de los datos
    entre las diferentes clases según el comportamiento del servidor.

-   *ResetPositionController*: Proporciona la función auxiliar de
    reiniciar la posición del servidor.

-   *DrawAuxiliarLinesController*: Proporciona la función auxiliar de
    líneas de unión.

-   *DeactivatedSlotFrontController*: Proporciona la función auxiliar de
    informar si el servidor no está monitorizado.

-   *ServerMenuBehaviourController*: Controla el comportamiento de la
    interfaz principal del servidor.


Adicionalmente cuenta con el controlador *SlotComponentsReferences* en
el objeto raíz, para poder ser accedido por elementos de la interfaz; y
el objeto *WarningSlotIcon* tiene un comportamiento básico con un
controlador asociado a ese objeto.

El botón de reinicio de posición posee cierta lógica al ser elemento
MRTK.

## Carga de los gráficos mediante fichero XML

Una vez obtenidos los modelos 3D es necesario
encontrar la forma de poder mostrarlos dinámicamente según la
configuración deseada. Para ello, se empleará como base un fichero XML
que contenga toda la información necesaria para la correcta muestra de
los modelos.

Esta carga del fichero se realiza en memoria y se emplea al inicio de la
escena principal, donde es llamado desde la clase
*StartController_MainScene*. Desde esta clase se llama a
*ArchitectureGeneralManager*, que actúa como coordinador entre las
clases *ArchitectureXmlManager* (encargada de la lectura directa de los
ficheros y la traducción a DTOs[4]) y *ArchitectureObjectsManager*
(encargada de la instanciación de los modelos a partir de los DTOs).

## Conexión de monitorización

La versión de Zabbix que monitoriza el CPD empleado como base para este
proyecto tiene la versión **5.0.1**, la cual es estable
(LTS) y
relativamente moderna (la última versión estable disponible es la
**6.4.0**) por lo que se tiene acceso a la mayor parte de las funciones
que ofrece su API, pero no a todas. Consideramos que esto es
conveniente, pues en un entorno real no siempre es posible tener
disponible la última versión de un software y si esta aplicación es
capaz de funcionar correctamente con las funciones más básicas, no se
obliga al usuario final a tener su servicio de monitorización
constantemente actualizado.

### Conceptos de funcionamiento

Los elementos básicos en los que se descompone la conexión a la API de
Zabbix son los siguientes:

-   VPN: Utilizada para establecer conexión con el servidor de Zabbix,
    aunque en este proyecto finalmente no fue necesaria.

-   VMDC API: Clases propias de la herramienta que se encargan de
    establecer la conexión directa con la API de Zabbix.

-   Zabbix API: Interfaz de programación de aplicaciones ofrecida por
    Zabbix que permite consultar su información monitorizada previa
    autorización.

### VPN

La conexión a la API de Zabbix se realiza hacia la entrada definida por
el sistema, que suele ser una carpeta del servidor host del mánager de
Zabbix. En este caso, ese servidor se encuentra en una red privada del
CITIC, por lo que su acceso directo desde Internet no es posible.

En esta prueba de uso, y que suele ser equivalente a un caso de uso
común en un entorno profesional, se empleó el software Pulse Secure
(cambiado en 2023 a Ivanti Secure Access Client) otorgado por la UDC,
entidad de la que forma parte el CITIC, para establecer una VPN[5].
Adicionalmente se solicitó el acceso a la red privada y a la IP del
servidor host de Zabbix, contactando con los servicios técnicos de la
UDC.

En las primeras pruebas que se realizaron de esta aplicación, el
software Pulse Secure estaba disponible también para las Hololens 2. Sin
embargo, a mitad de proyecto las medidas de seguridad informática de la
UDC cambiaron, y no se actualizó la aplicación en este entorno, por lo
que la conexión por VPN quedó obsoleta.

Debido a esto, se tuvo que buscar una alternativa para la conexión: en
lugar de conectar las gafas a una red wifi y luego emplear un software
para establecer la conexión VPN, se utilizó un equipo adicional (el
mismo que ya se utilizaba para desarrollar la aplicación y monitorizar
las gafas) para servir de puente entre la VPN y las Hololens. Para ello,
se probaron diferentes aplicaciones, pero finalmente se decidió emplear
*Connectify Hotspot* por su facilidad de uso y gratuidad.

De esta manera, la VPN se establecía desde el computador con la
aplicación Pulse Secure actualizada, y a su vez este equipo ofrecía un
"hotspot" (punto de acceso wifi temporal) al que se conectaban las
gafas, creando así un túnel entre las conexiones.

Sin embargo, esta solución no tardó en ser descartada pues el software
no era muy fiable y fallaba con frecuencia, con lo que se contactó con
el responsable del CITIC encargado de las conexiones y, finalmente, se
abrió la URL del servidor Zabbix al dominio público. Por lo tanto, la
conexión podía establecer independientemente de la red a la que
estuviesen conectadas las gafas (con el único requisito de tener acceso
a Internet), pero eso conllevaba la necesidad de una seguridad extra en
el programa que se solventó con la inclusión del cifrado de las
credenciales.

### VirManDC API

El conjunto de clases implementadas para establecer la conexión con
Zabbix se agrupan en la carpeta *VMDC_API*, siendo éstas las siguientes:

-   *ResponseAPIClasses*: Agrupa las clases básicas que se emplean para
    serializar y deserializar los mensajes entre Zabbix y la
    herramienta, concretamente las respuestas.

-   *SlotDataFromAPI_Manager*: Clase que se encarga de ocultar la
    implementación de la API de Zabbix a las demás clases del proyecto.
    Es un patrón Fachada (Facade).

-   *VMDC_JsonDTOs*: Agrupa las clases básicas que se emplean para
    serializar y deserializar los mensajes entre Zabbix y la
    herramienta, concretamente las peticiones.

-   *ZabbixPetitions*: Agrupa todas las peticiones que se realizan a la
    API de Zabbix, incluyendo peticiones de acceso, de alertas, de
    máquinas virtuales de un hipervisor, etc.

Todas ellas conforman el subsistema de VirManDC API, que se conecta y
transmite la información de Zabbix a la aplicación.

### Zabbix API

Si bien el formato y estructura de la API de Zabbix está detalladamente
explicado en la documentación oficial , en este apartado se realiza una
descripción básica.

El API de Zabbix permite modificar la configuración de Zabbix y obtener
acceso a los datos históricos. Es esto último lo que aplicaremos en esta
herramienta.

Esta API está basada en HTTP, y forma parte del frontend de la
aplicación web de Zabbix. Emplea el protocolo JSON-RPC 2.0, por lo que
se usará el formato JSON para las peticiones y las
respuestas, y la API estará conformada por diferentes métodos.

En esta aplicación se emplea la clase de Unity *UnityWebRequest* para el
envío de peticiones, tal y como se aprecia en la clase
*ZabbixPetitions*.

Dentro de esta clase se encuentran todos los métodos de las peticiones a
la API que emplea la herramienta, siendo los siguientes:

-   *apiinfo.version*: Este método devuelve la versión de API que
    utiliza el servidor Zabbix, no es necesario estar autenticado.

-   *user.login*: Método inicial que permite autenticar al usuario,
    devuelve una clave de sesión para poder realizar la mayoría de
    operaciones.

-   *item.get*: Método básico para obtener información sobre un item de
    Zabbix. Se utiliza para obtener la información detallada del
    servidor
    y para conocer si las máquinas virtuales detectadas están activas o
    no.

-   *host.get*: Método que devuelve una lista de hosts. Se emplea para
    la obtención de datos básicos de los servidores,
    y para la obtención de máquinas virtuales.

-   *script.execute*: Método que ejecuta y devuelve la salida de los
    scripts predefinidos en Zabbix.

-   *hostgroup.get*: Este método devuelve el grupo de Hosts al que
    pertenece determinado host. Se utiliza para la obtención de máquinas
    virtuales.

-   *trigger.get*: Método que devuelve la lista de alertas asociadas a
    un determinado servidor.

### JSONs de respuesta

Los objetos devueltos
por la API de Zabbix están en formato JSON, un tipo de fichero
semiestructurado que permite la transmisión de información entre
aplicaciones de forma cómoda y eficiente. Para ser utilizados
correctamente, la aplicación debe ser capaz de serializar y deserializar
(transformar objetos en cadenas de texto y viceversa) los JSON.

Este aspecto técnico se puede apreciar en la implementación de las
conexiones con la API de Zabbix, pues las consultas son serializadas
(transformadas en cadenas de texto a partir de los objetos empleados
para la conexión, como son los diccionarios o las listas), tal y como se
aprecia en la clase *ZabbixPetitions*.

A su vez, las respuestas de la API son deserializadas (transformadas en
objetos empleados por la aplicación a partir de la cadena de texto
recibida como respuesta).

Para ello, se emplea la librería *Newtonsoft.Json*, pues aunque el
propio Unity posee un serializador interno, éste es muy básico y no
tiene la capacidad de transformar correctamente los objetos necesarios
para realizar consultas avanzadas. Existen otras librerías disponibles,
integradas en la Store de Unity, pero son formatos de prueba o no son
permitidos por el compilador de .Net de Visual Studio, y se detectan sus
referencias como errores.

Por lo tanto, aunque el uso de la librería Newtonsoft.Json implica
buscar una versión más antigua que la última disponible, es actualmente
la única forma de obtener una correcta serialización de los objetos
JSON.

## Representación de la información de Zabbix

A partir de los objetos obtenidos como respuesta a la API de Zabbix, podremos representar
fielmente la información obtenida, repartido según su tipo en diferentes
paneles.
Los paneles se encuentran dentro del Gameobject prefabricado (Prefab)[6]
llamado *AdvancedServerMenu_Pivot*, que se encuentra en la subcarpeta
*UI* de *Resources*. Además de los controladores que manejan el
comportamiento global de las interfaces (conexiones con la fuente de
datos almacenados en otro Gameobject, apertura y cierre de los paneles,
seguimiento del usuario para facilitar su manejo…), cada panel tendrá su
propio controlador que recibirá la información del API, y la
representará en su apartado visual correspondiente.

### Información desde el modelo gráfico

Previamente a la interacción por parte del usuario sobre el servidor,
para activar la interfaz principal de muestra de datos, la aplicación
muestra una información valiosa sobre el estado del servidor.

Para ello se ejecutan las clases *WarningController*, que realiza una
petición de refresco de los datos de alertas a la clase intermediaria
*BehaviourSlotController*. Ésta, a través de la clase
*SlotDataFromAPI_Manager*, ejecuta la función *WarningsPetition* de la
clase *ZabbixPetitions*.

Estas alertas son detectadas al inicio de la escena, tras la carga de
los gráficos, y se puede enviar una nueva petición mediante el comando
auxiliar correspondiente.

### Elementos empleados de MRTK

Para la confección de las interfaces, se han utilizado diversos objetos
auxiliares de la librería MRTK. En concreto, finalmente se ha empleado
la versión 2.8, pues es un desarrollo en progreso y cada pocos meses se
publica una nueva versión.

#### Botones

Los botones son los elementos básicos más
empleados de las interfaces en este proyecto. Otorgan muchas ventajas,
como son el aspecto visual mejorado, la mejora de la interacción del
usuario con respecto a los botones por defecto de Unity, o la fácil
configuración dentro de unos determinados parámetros.

Sin embargo, también posee algunas dificultades, como una elevada curva
de aprendizaje inicial para su correcto uso (está conformado por
diversos componentes propios de MRTK) o la poca personalización más allá
de determinados parámetros (como los iconos de los botones). Por
ejemplo, no existe una solución fácil para cambiar el color de los
mismos, o representar gráficamente su estado desactivado, algo que sí
permiten los botones más básicos de Unity.

Para un mayor detalle, consultar la documentación oficial .

#### Menú cercano


El menú cercano proporciona una
colección de botones con un comportamiento flotante sobre el usuario. En
este proyecto se emplea en el menú auxiliar.

Para un mayor detalle, consultar la documentación oficial .

#### Menú de mano

El menú de mano proporciona una
colección de botones con un comportamiento flotante sobre el usuario. En
este proyecto se emplea en el menú auxiliar de mano.

Para un mayor detalle, consultar la documentación oficial .

#### Controles deslizantes

El control deslizante proporciona
un comportamiento de cambio de valor al mover un control deslizante. En
este proyecto se emplea en el menú auxiliar.

Para un mayor detalle, consultar la documentación oficial .

#### Información sobre herramientas

El componente de información sobre herramientas proporciona
información al usuario al interactuar con un objeto del entorno. En este
proyecto se emplea en la información de los racks.

Para un mayor detalle, consultar la documentación oficial .

#### Interfaces MRTK y modificaciones

El conjunto de todas las interfaces de la primera escena, las interfaces
de error e información de la escena principal y la interfaz principal de
servidor están basadas en un prototipo de interfaz definido en uno de
los proyectos de ejemplo de MRTK. Sobre este prototipo se han realizado
modificaciones para adaptar su comportamiento al deseado para este
proyecto; por ejemplo, el comportamiento de seguimiento de la interfaz
al usuario ha sido cambiado por uno propio, llamado
*CustomFollowMeController*, que emplea a su vez las clases
*KeepRelativePositionToCamera* y *KeepPositionAndRotationController*.

Adicionalmente, se emplea el componente *System Keyboard* para la
entrada del usuario y los controladores de manipulación para las
operaciones espaciales de los modelos 3D.

En definitiva, MRTK aporta diversos elementos que requieren de un
aprendizaje previo de la librería, pero cuyo valor final suele ser
superior a intentar replicar el comportamiento con elementos propios de
Unity.

### Interfaz principal

La interfaz principal está implementada a partir de un objeto de la
librería MRTK, con los elementos y controladores propios del mismo.

Por otro lado, cuenta con los componentes:

-   *PanelsLocalManager*: Controla el comportamiento básico de las
    diferentes subinterfaces.

-   *WarningController*: Empleado para realizar peticiones de
    actualización de alertas.

-   *ServerDataPanelController*: Controla la subinterfaz de datos del
    servidor.

-   *IndicatorPanelController*: Controla el comportamiento de los
    indicadores de la interfaz.

-   *VMsListPanelController*: Controla la subinterfaz de máquinas
    virtuales.

-   *ZabbixDataPanelController*: Controla la subinterfaz de datos de
    Zabbix.

-   *ScriptListPanelController*: Controla la subinterfaz de ejecución de
    comandos.

-   *MainDataController*: Empleado para realizar peticiones de
    actualización de información de Zabbix.

-   *ListOfComponentsGUI*: Empleado para cambiar el nombre del servidor
    según esté definido.

Adicionalmente a los mencionados, existen componentes de control de
interfaces.

#### Indicadores

Cada uno de los indicadores tiene un comportamiento definido en el
propio objeto, pues es relativamente complejo y funciona como un entorno
separado. Se puede consultar en detalle en el prefab
*Indicator_space_v2*, incluído en la carpeta *UI* de *Resources*. Este
prefab incluye el componente *IndicatorController*, encargado de la
lógica específica del indicador.

#### Botones de interfaces

El comportamiento de cada botón es trasladado al componente
*PanelsLocalManager* de la interfaz principal. Cada botón cuenta con su
propia lógica al ser un botón MRTK.

#### Botón de refresco

Este botón emplea los componentes *MainDataController* y
*WarningController* de la interfaz principal para ejecutar tareas de
actualización de datos. Al ser necesario un cambio en el formato visual,
se empleó un botón propio de Unity.

### Subinterfaces del servidor

La lógica de cada una de las subinterfaces se encuentran en los
componentes de la interfaz principal.
Como detalle importante, estas subinterfaces se implementaron mediante
elementos de Unity, no tiene ningún componente asociado de MRTK pues su
excesiva complejidad no permite realizar ciertos ajustes necesarios para
el correcto planteamiento de cada subinterfaz.

## User eXperience (UX)

### Menús auxiliares secundarios

Para ofrecer una experiencia agradable al usuario y coordinar
correctamente la representación gráfica y de información de Zabbix,
existen una serie de componentes que realizan determinados
comportamientos destinados a mejorar la experiencia de usuario. La
implementación de estos componentes se agrupan bajo dos tipos de menús
auxiliares:

#### Menú auxiliar de mano

Este menú está basado en
un componente MRTK, por lo que cuenta con lógica propia. Se han
modificado ciertas características para adaptarlo al proyecto, como la
eliminación de ciertos botones. El comportamiento asociado al botón se
encuentra en el componente *KeepPositionAndRotationController* del menú
auxiliar principal.

#### Menú auxiliar principal

Este menú está basado en
un componente MRTK, por lo que cuenta con lógica propia. Se han
modificado ciertas características para adaptarlo al proyecto, como la
inclusión de un control deslizante o un incremento de los botones. Se
encuentra como hijo del objeto raíz *BaseObject* de la escena principal.

Los comportamientos asociados a los botones están definidos en los
componentes que se encuentran en el objeto *Controllers* de la escena
principal. Cada uno de estos componentes se asocia a una función
auxiliar.

### Funciones auxiliares

#### Info

Este comportamiento viene dado por el elemento *VisualsMenuController*,
que se encuentra en el objeto *Controllers* de la escena principal.

#### Change Scale

Este comportamiento viene dado por el elemento *ScaleBaseController*,
que se encuentra en el objeto *BaseObject* de la escena principal.

#### Show Labels

Este comportamiento viene dado por el elemento *RackManagers*, que se
encuentra en el objeto *Controllers* de la escena principal.

#### Update Warnings

Este comportamiento viene dado por el elemento *AllWarningManager*, que
se encuentra en el objeto *Controllers* de la escena principal.

#### Reload App

Este comportamiento viene dado por el elemento *SceneManager*, que se
encuentra en el objeto *Controllers* de la escena principal.

#### Reset Position

Este comportamiento viene dado por el elemento
*ResetAllSlotsPositionManager*, que se encuentra en el objeto
*Controllers* de la escena principal.

#### Show Guidelines

Este comportamiento viene dado por el elemento *GuideLinesManager*, que
se encuentra en el objeto *Controllers* de la escena principal.

#### Show Inactives

Este comportamiento viene dado por el elemento
*ShowDeactivatedSlotsManager*, que se encuentra en el objeto
*Controllers* de la escena principal.

#### Rotate

Este comportamiento viene dado por el elemento *RotationBaseController*,
que se encuentra en el objeto *BaseObject* de la escena principal.

### Detección y muestra de errores

Cada posible salida de error detectada durante la implementación de este
proyecto, ya sea por fallos en la configuración por parte del usuario
(conexiones, ficheros) o por la propia implementación de la herramienta,
es controlada mediante la clase global *ErrorManager*. A partir de un
sistema de eventos propio de C#, cada vez que se detecta un error esta
clase envía el contenido del mensaje de error a la clase
*ErrorManagerGUI*, que cuenta con las referencias necesarias para enviar
este error directamente a una interfaz de usuario. Así, cualquier error
detectado estará disponible para el usuario en la plataforma, sin tener
que depender de ficheros de registros adicionales o depuración de la
aplicación desde los entornos de desarrollo.

[1] La Carpeta de Datos Persistentes es el directorio en el que se
almacena para cada aplicación los archivos que se quieren conservar al
acabar la ejecución de la aplicación. Varía según el dispositivo en el
que se ejecute.

[2] En criptografía, salt es un conjunto de bits aleatorios que se usan
como una de las entradas en una función derivadora de claves, que
complican los ataques de diccionario que cifran cada una de las entradas
del mismo: cada bit de salt duplica la cantidad de almacenamiento y
computación requeridas

[3] En criptografía, el Vector de Inicialización (IV en inglés), se
emplea para que un texto encriptado varias veces con la misma clave no
siempre resulte en la misma cadena de texto

[4] Un DTO, o "Data Transfer Object", es una estructura de datos
utilizada para representar información de manera simple y eficiente
cuando se comunican sistemas o capas de una aplicación, transfiriendo
datos entre diferentes partes de un programa sin exponer la estructura
interna de los objetos subyacentes.

[5] VPN, o "Virtual Private Network", es una tecnología que crea una
conexión segura y cifrada entre dispositivos o redes a través de
Internet, ocultando la dirección IP real y encriptando los datos

[6] Prefabricados, instancias de objetos o elementos predefinidos y
reutilizables que pueden contener componentes, scripts y configuraciones
específicas
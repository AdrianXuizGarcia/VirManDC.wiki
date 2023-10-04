# Guía de usuario

<span class="lettrine">E</span><span class="smallcaps">n</span> este
apartado se incluye como anexo una guía de configuración básica de la
herramienta, destinada al usuario de la misma. Además de explicar los
procesos de compilación del programa, es de utilidad para todo aquel
usuario que necesite modificar los ajustes de representación gráfica de
la herramienta o de las credenciales de Zabbix.

## Instalación del programa

El proceso de instalación es necesario la primera vez que se quiera usar
la aplicación en las HoloLens, y cada vez que se modifique el proyecto
en Unity (al añadir gráficos o cambiar el código, por ejemplo). Este
proceso no es necesario para guardar los ajustes que se hacen en los
archivos de configuración.

Para poder realizar la instalación es necesario tener acceso al
repositorio del código del programa, tener instalado** Unity versión mínima 2018.4 LTS** y tener instalado **Visual Studio 2019/2020**. Para una
guía más detallada, consulte la documentación oficial .

Tras descargar el código de la aplicación, se deberá abrir como proyecto
de Unity desde el menú del Unity Hub.

Una vez abierto el proyecto, se realizará la primera compilación (o
Build[1]). Es posible que falten
librerías de Unity si no están preinstaladas, por lo que se deberán
seguir los pasos definidos en la documentación oficial anteriormente
mencionada.

Tras compilar, se abrirá la Build desde Visual Studio 2020 (Importante:
no abrir el proyecto como tal, sino el resultado de la compilación, que
estará en una carpeta aparte).

Tras conectar las gafas HoloLens al PC, se compilará el proyecto desde
Visual Studio.

Una vez termine la compilación, el dispositivo HoloLens debería abrir
directamente la aplicación. Ya se puede retirar el cable conectado al PC
o cerrar la aplicación, pues ésta ya estará instalada en las HoloLens.

## Configuración inicial

Una vez se haya instalado la aplicación, se deberá crear una carpeta que
contenga los ficheros de configuración necesarios para conectar a un
servidor Zabbix y mostrar los modelos 3D. Se puede encontrar una muestra
de dichos ficheros junto con el código del programa, preparada para
mostrar el CPD del CITIC. Sin embargo, si no se poseen las credenciales,
no se podrá conectar al servidor Zabbix del mismo.

La carpeta debe contener lo siguiente:

-   Archivo VMDCConfiguration.config

-   Archivo VMDCConfigurationDefault.config

-   Carpeta ConfigurationFiles, con el contenido:

    -   Architecture_CITIC_CPD.xml

    -   Architecture_CITIC_CPD_little.xml

    -   IndicatorInterfacesModels.xml

    -   KeyValueModels.xml

    -   IndicatorsPanelModels.xml

    -   RackDataModels.xml

    -   ZabbixScripts.xml

Esta carpeta deberá ser copiada en la siguiente ruta
(<a href="#fig:hololens_ruta" data-reference-type="ref"
data-reference="fig:hololens_ruta"></a>) dentro de las HoloLens:

<figure id="fig:hololens_ruta">
<pre class="c" data-language="c"><code>Users Folders \ LocalAppData \ VirManDC App Name \ LocalState</code></pre>
<figcaption>Ruta del sistema de archivos de HoloLens en la que copiar la
carpeta de configuración</figcaption>
</figure>

## Configuración ficheros XML

Estos ficheros serán los encargados de representar correctamente tanto
los modelos gráficos como las interfaces de los datos de Zabbix. Es
recomendable dejar los ficheros por defecto si no se van a utilizar,
para evitar errores debido a una incorrecta interpretación de los XML.
En la pantalla inicial, en la interfaz de error, se muestra el tipo de
error encontrado si la carga de los ficheros XML no es la correcta.

### Fichero Architecture_CITIC_CPD.xml

Este fichero será la fuente principal de la carga de los modelos 3D.
Se comienza definiendo el
atributo *PlaceDescription*. En estos campos se define la posición
inicial y la escala en los dos ejes horizontales de la plataforma sobre
la que situarán los modelos 3D. Es necesario ajustarlos si se modifica
la localización de dichos modelos.


En el siguiente atributo, *RacksDefinition*, se situarán de forma
anidada los racks, rodeados por las etiquetas *Rack*. Dichas etiquetas
tendrán los siguientes atributos:

-   *rackID*: ID único que puede ser de utilidad para identificar a cada
    modelo desde la interfaz de Unity (no necesario, conveniente para
    debuggear la aplicación).

-   *name*: el nombre con el que aparecerá el modelo en la aplicación
    (visible en las etiquetas).

-   *model*: el nombre del archivo del modelo 3D. Prefijo que junto con
    el atributo name conforman el nombre del modelo que se cargará desde
    la carpeta correspondiente.

-   *graphicsModel*: el tipo de modelo 3D. Sufijo que junto con el
    atributo name conforman el nombre del modelo que se cargará desde la
    carpeta correspondiente.

A su vez, dentro de cada rack se situarán dos etiquetas anidadas, una
llamada *Transform* que contendrá la información necesaria para situar
el modelo en el espacio (posición y rotación), y otra llamada
*SlotsRack* que contendrán de forma anidada los servidores físicos (en
forma de Slot).

Cada etiqueta *Slot* contiene
los siguientes atributos:

-   *slotNum*: ID único que puede ser de utilidad para identificar a
    cada modelo desde la interfaz de Unity (no necesario, conveniente
    para debuggear la aplicación).

-   *name*: el nombre con el que aparecerá el modelo en la aplicación
    (visible en el título de la interfaz principal del servidor).

-   *size*: tamaño vertical que ocupará el frontal del slot. El frontal
    se autoajusta, pero es necesario comprobar que no se solapa con
    otros slots en posiciones cercanas.

-   *model*: el nombre dela imagen frontal que se cargará desde la
    carpeta correspondiente.

-   *type*: el tipo de interfaz que se cargará..

-   *isHypervisor*: define si el slot contiene un servidor hypervisor de
    Zabbix (lo que conlleva llamadas a la API para consultar las
    máquinas virtuales que hostea).

Además, tendrá en su interior las etiquetas *slotID*, que define el
identificador de Zabbix empleado (se puede utilizar el HostID de Zabbix
o su IP, pero esta última debe ser única. El slotID debe ser 0 si no se
desea monitorizar); y *posY*, que definirá la altura o slot en el que se
situará el servidor dentro del armario.

Por último, el archivo contendrá bajo la etiqueta *Other* los modelos 3D
que no contengan información, es decir, los elementos gráficos
auxiliares sin comportamiento asociado. Se configura de manera similar a
los Racks.

### Fichero Architecture_CITIC_CPD_little.xml

Versión limitada del fichero Architecture_CITIC_CPD.xml, con un
contenido menor. Sigue exactamente la misma estructura que el anterior
fichero, se utiliza para demostrar las capacidades de la aplicación para
cargar diferentes arquitecturas de forma dinámica sin necesidad de
reinstalar el programa.

### Fichero IndicatorInterfacesModels.xml

En este fichero se definen los modelos del panel principal que se
mostrará al interactuar con los servidores monitorizados. Bajo la
etiqueta *IndicatorInterfacesModels* se agrupan de forma anidada los
modelos, a partir de la etiqueta *panelData*, que contiene un atributo
llamado *id* para identificar de forma única cada uno de ellos. En el
interior de la etiqueta encontramos los siguientes atributos en forma de
etiquetas individuales:

-   *indicatorX*: cada uno de los indicadores que se mostrarán en la
    interfaz principal (esta etiqueta se repite hasta 4 veces). En caso
    de necesitar menos indicadores, se debe dejar su valor a 0.

### Fichero IndicatorsPanelModels.xml

En este fichero se definen los modelos de indicadores que se mostrarán
en las interfaces principales de los servidores. Bajo la etiqueta
*IndicatorsPanelModels* se agrupan de forma anidada los modelos de
indicadores, a partir de la etiqueta *IndicatorPanel*, que contiene un
atributo llamado *id* para identificar de forma única cada uno de ellos.
En el interior de la etiqueta encontramos los siguientes atributos en
forma de etiquetas individuales:

-   *name*: el nombre con el que aparecerá el indicador (se muestra en
    el título de la interfaz de datos de Zabbix).

-   *application*: apartado de Zabbix a partir del cual se extraen los
    datos del indicador.
    También se utiliza para mostrar en el título de la interfaz de datos
    de Zabbix.

-   *key*: indentificador del componente a partir del cual se extrae la
    información.

-   *imageName*: nombre de la imagen que representa el indicador, que
    debe ir en la sección correspondiente.

### Fichero KeyValueModels.xml

En este fichero se definen los modelos de los valores clave que se
mostrarán en los indicadores de las interfaces principales de los
servidores. Bajo la etiqueta *KeyValueModels* se agrupan de forma
anidada los modelos de claves, a partir de la etiqueta *KeyValueModel*,
que contiene un atributo llamado *id* para identificar de forma única
cada uno de ellos. En el interior de la etiqueta encontramos los
siguientes atributos en forma de etiquetas individuales:

-   *key*: valor de la clave que se utiliza, junto con el nombre de la
    aplicación, para extraer datos de Zabbix

-   *topLimit*: valor máximo utilizado para el cálculo del porcentaje
    del indicador

### Fichero RackDataModels.xml

En este fichero se definen las características de los modelos 3D
utilizados en la aplicación. Bajo la etiqueta *RackModels* se agrupan de
forma anidada los modelos 3D, a partir de la etiqueta *RackModel*, que
contiene un atributo llamado *model* para identificar de forma única
cada uno de ellos. En el interior de la etiqueta encontramos los
siguientes atributos en forma de etiquetas individuales:

-   *spaceInitServers1u*: espacio inicial para instanciar los servidores
    físicos (slots), ya que la altura a la que se empiezan a colocar los
    servidores no es justo 0.

-   *space1uY*: longitud de espacio entre dos slots, para instanciar
    correctamente los servidores (evitar que se solapen).

-   *spaceRackX*: valor por el que se multiplica la posición del modelo
    en el eje X definida en la Arquitectura para un ajuste más preciso.

-   *spaceRackZ*: valor por el que se multiplica la posición del modelo
    en el eje Z definida en la Arquitectura para un ajuste más preciso.

-   *slotsCount*: número de slots que posee el armario para contener
    servidores.

### Fichero ZabbixScripts.xml

En este fichero se definen las referencias a los scripts de Zabbix
utilizados en la aplicación. Bajo la etiqueta *ZabbixScriptList* se
agrupan de forma anidada las referencias a los scripts, a partir de la
etiqueta *ZabbixScript*, que contiene un atributo llamado *id* para
identificar de forma única cada uno de ellos. Este ID se corresponde al
ID interno de los scripts que se encuentran en la interfaz del servidor
de Zabbix. En el interior de la etiqueta se encuentra el atributo
*ShowName* en forma de etiqueta individual, que será el nombre mostrado
en la interfaz de ejecución de scripts de Zabbix.

## Configuración ficheros JSON

Estos ficheros serán los encargados de establecer la conexión con el
servidor de Zabbix.

### Fichero Configuration.json

Este fichero es modificable también por las propias HoloLens, por lo que
su contenido puede perderse tras editar los ajustes directamente desde
la aplicación.

Se ha activado el permiso de escritura al usuario en caso de que no sea
posible desde la aplicación.

Contiene los siguientes campos:

-   *ipServer*: IP del servidor de Zabbix.

-   *urlZabbixAPI*: URL dentro del servidor Zabbix al que apunta la API.

-   *urlConfigurationFiles*: URL de configuración de ficheros,
    actualmente sin uso.

-   *encryptedUser* y *encryptedPass*: credenciales de usuaro de Zabbix
    encriptadas.

### Fichero DefaultConfiguration.json

Este fichero no es editable desde la aplicación, y contiene los valores
por defecto que carga la aplicación. Se deberían ajustar según sea
necesario, para en caso de modificación intencional desde la aplicación
de los parámetros de configuración, poder volver cómodamente a unos
ajustes funcionales. Es importante destacar que las credenciales no se
guardan. Contiene los siguientes campos:

-   *ipServer*: IP del servidor de Zabbix.

-   *urlZabbixAPI*: URL dentro del servidor Zabbix al que apunta la API.

-   *urlConfigurationFiles*: URL de configuración de ficheros,
    actualmente sin uso.

[1] En Unity, el proceso de Build es la compilación del programa en un
ejecutable listo para ser lanzado por la plataforma elegida como
destino. En el caso de las HoloLens, es necesario un proceso de dos
compilaciones, una desde Unity y otras desde Visual Studio
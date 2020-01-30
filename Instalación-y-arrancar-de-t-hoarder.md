
1. [Instalar t-hoarder](#1-instalar-t-hoarder-entorno-linux)
2. [Arrancar t-hoarder](#2-arrancar-t-hoarder)
3. [Uso](#3-uso)

## 1. Instalar t-hoarder (entorno Linux)

### 1.1 SW necesario

Python 2.7.12 o superior  siempre que sea 2.7. No se garantiza el funcionamiento en 3.x

Escribe en tu línea de comandos:
`python`
para ver si lo tienes instalado.
Si está instalado te dirá qué versión es.



### 1.2 Instalar t-hoarder

T-hoarder se puede instalar debajo de cualquier directorio. Desde ese punto se creará una estructura de directorios prefijada para facilitar la organización de los datos. 

Situarse en el directorio desde el que se quiere instalar t-hoarder. En el ejemplo se crea desde la home del usuario 

`~/$ `

Clonar t-hoarder con  `git clone https://github.com/congosto/t-hoarder.git`

Situarse en la raíz de t-hoarder

`~/$ cd t-hoarder`

`~/t-hoarder$`

Ejecutar el script que crea el entorno  

`~/t-hoarder$ bash ./scripts/setup_env`  

Al ejecutar el script setup_env se creará el entorno de trabajo (directorios keys, store y web) y se incluirá el path de los scripts en la variable de entorno $PATH en esta sesión y en las siguientes (se añade también al $HOME/.bashrc)

Al hacer 

`~/t-hoarder$ ls`

Deberíamos tener los siguientes directorios:

`keys  LICENSE  README.md resources  scripts  store  templates web`


Comprobar el contenido de la variable de entorno $PATH

`echo $PATH`

Comprobar que el `$PATH` incluye `/home/usuario/t-hoarder/scripts`


### 1.2 Instalar dependencias

t-hoarder utiliza la librería tweepy https://github.com/tweepy/tweepy

A su vez tweepy tiene dependencias con otras librerías 

Lo más sencillo es instalarlas con pip, si estuviera instalado 

`apt-get install python-pip`

Para instalar la librerías Tweepy (instala también las dependencias)

`pip install tweepy`

`pip install simplejson`

## 2 Arrancar t-hoarder


`~/t-hoarder$ bash t-hoarder.sh`

Nos pedirá que le indiquemos en qué directorio raíz hemos instalado t-hoarder
   
    ----------------------------------------
    ------>Welcome to t-hoarder      <------
    ----------------------------------------
    Type the root directory where you installed t-hoarder: 

Introduciremos el path del directorio sin incluir t-hoarder. Por ejemplo si hemos instalado t-hoarder en la raíz de nuestro directorios pondremos
`/home/my_usuario/`

Comprueba que está instalado allí t-hoarder y aparecerá el siguiente menú

    ------------------------------
    Options:
    ------------------------------
    1.Create credentials to access the API
    2.Create a new experiment
    3.Start an experiment
    4.Stop an experiment 
    5.Experiment status (not implemented yet)
    6.Modify an experiment (not implemented yet)
    7.Delete an experiment (not implemented yet)
    8.T-hoarder status (not implemented yet)
    9.Exit
 
    --> Type the option number: 

Por ahora solo están implementadas las cuatro primeras opciones 

### Opción 1. Create credentials to access the API

    Para la generación del token app-user es necesario que exista entorno gráfico
    en el servidor y que esté instalado algún navegador
    
    Se necesita una app de Twitter y al menos un usuario Twitter. Cada streaming de t-hoarder
    necesita un usuario diferente.  Por ese motivo será necesario crear tantos usuarios como
    streamings tengamos en paralelo.

    En el momento de crear las credenciales deben estar cerradas las sesiones de Twitter para 
    no establecer el token con una sesión ya abierta

Más información -> [Crear credenciales para acceder a la API](Crear-credenciales-para-acceder-a-la-API)

Al teclear la opción aparecerá

    Before creating the credentials you must:
    1. Create a Twitter app (https://apps.twitter.com) see instructions on the wiki 
       https://github.com/congosto/t-hoarder/wiki/Create-credits-to-access-a- The-API\
    2. Save Consumer Key & Consumer Secret (one key per line without leaving spaces or tabs)
       in a file with the name of the app and the extension 'key' in the directory keys:
    3. Create a Twitter profile for each experiment
    If you have completed steps 1, 2 and 3 you can now create credentials for a Twitter 
    profile with the app  
 
    -----Attention! Make sure all sessions are closed on Twitter----

Enter the file name with the application 

`myapp.key`

enter the twitter profile

`myuser`

`Verification pin number from twitter.com:

    Aparecerá una ventana del navegador por defecto pidiendo que autoricemos a la app.
    Al autorizar la app aparecerá un pin que copiaremos y pegaremos en 
    Verification pin number from twitter.com:


Esta operación solo hay que realizarla una vez. El token quedará guardado en un fichero llamado `myuser.key` en el directorio keys y se podrá usar para el resto de las operaciones.

### opción 2. Create a new experiment

Enter the name of the experiment:  

`myexperiment`  

Enter the auhor's name:

`myname`

Enter the file name with the application keys:

`myapp.key`

Enter the twitter profile (with token): 

`myuser`

Enter type filter (users | words | locations): 

`words`

A comma-separated list of phrases. Take a look to API documentation -Track- (https://dev.twitter.com/streaming/overview/request-parameters#track):

`word1, word2, word3 word4,word5`

Se crearán en el directorio del experimento estos ficheros:

* command_start con el comando para arracar el streaming
* command_process con el comando para procesar los tweets 
* myexperiment.cfg con los datos del experimento

### opción 3. Start an experiment

Enter the name of the experiment:

`myexperiment`

    Esta opción ejecuta el comando command_start que arranca el streaming. 
    
    La ejecución será en segundo plano y la salida estándar se desvía al fichero
    nohup del directorio del experimento.   

    Si cerramos el terminal la ejecución se mantendrá indefinidamente hasta que 
    se pare con la opción 4 o mediante el comando kill


### opción 4. Stop an experiment

Enter the name of the experiment:

`myexperiment`

   Esta opción para el streaming del experimento

### Instala cron para que no reinicie los streamin una vez al día



Como los streaming se puede quedar colgados con el tiempo, por esto es muy sano hacer un reset preventivo poniendo esta línea en el crontab (`crontab -e`). Ejecuta el comando `crontab -e` ([más información sobre crontab](https://voragine.net/linux/crontab-usuarios-sistema-tareas-periodicas-cron-linux)).

![](https://cloud.githubusercontent.com/assets/306173/20834662/ce362c7e-b896-11e6-81ea-c66510bb2663.png)
(en modo imagen porque el wiki quita las comillas simples).

Esta línea mata todos los streamings arrancados a la 7 de la mañana. Como los streaming se arrancan con el script persiatente tras 10 segundos se vuelven a rearracar.



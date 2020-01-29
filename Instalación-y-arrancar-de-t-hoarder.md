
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

`~/t-hoarder$ ./scripts/setup_env`  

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

## 2 Arrancar t-hoarder


`~/t-hoarder$ t-hoarder.sh`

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

### Opcion 1. Create credentials to access the API

    Para la generación del token app-user es necesario que exista entorno gráfico
    en el servidor y que esté instalado algún navegador
    
    Se necesita una app de Twitter y al menos un usuario Twitter. Cada streaming de t-hoarder
    necesita un usuario diferente.  Por ese motivo será necesario crear tantos usuarios como
    streamings tengamos en paralelo.

    En el momento de crear las credenciales deben estar cerradas las sesiones de Twitter para 
    no establecer el token con una sesión ya abierta

Más información -> [Create credenciales to access to API](https://github.com/congosto/t-hoarder/wiki/Create-credits-to-access-a- The-API\)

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


Esta operación solo hay que real izarla una vez. El token quedará guardado en un fichero llamado `myuser.key` en el directorios keys y se podrá usar para el resto de las operaciones.



#### 2.1.1 Crear una app

Crear una  app para Twitter en  https://apps.twitter.com/ (Previamente tenemos que haber sido aceptados como desarrolladores)

Podemos crear las aplicaciones que queramos, pero con una será suficiente para t-hoarder. El nombre de la aplicación es de libre elección pero para los ejemplos usaremos my_app.

[Incluir imagen].

Buscar las claves de la app

[Incluir imagen].

Situarse en el directorio t-hoarder/keys
Abrir un fichero que se llame como la app y que tenga la extensión key (para los ejemplos usaremos  `my_app.key`)

`~/t-hoarder$ cd keys`

`~/t-hoarder/keys$ vi my_app.key`

Copiar en la primera línea Consumer Key (API Key)

Dar salto de línea

Copiar en la segunda línea  Consumer Secret (API Secret)

Dar salto de línea

Cerrar fichero

    Advertencia:
    El salto de línea debe ser el de Linux (por si se edita desde Windows habrá que pasarlo a formato linux).

Para salir de vi, teclea "esc" y para salvar los cambios que has hecho en el archivo teclea `:wq`.

### 2.1.2 Crear claves de usuario

    Advertencia: ¡Cerrar todas las sesiones de twitter! 
 
Crearemos tantos usuarios como posibles streamings tengamos en paralelo y para cada uno de ellos tenemos que crear un token de acceso con la app que hemos creado.

Los tokenes se crean con la opción 1


Seguimos situados en el directorio` ~/t-hoarder/keys `

Ejecutar el comando para cada uno de los usuarios creados

`~/t-hoarder/keys$ tweet_auth.py my_app.key screen_name_usuario`

Nota: para que esto funcione el paso anterior de PATH tiene que haber funcionado. Sin twepy no está instalado como módulo tampocofuncionará.

Este comando se queda esperando por un pin a la vez que despliega una página web de Twitter en la que pide autorización al usuario para que la aplicación my_app acceda con sus credenciales.

Nota: al ser un servidor sin entorno gráfico no se abre ninguna página web ¿qué hay que hacer?

> /usr/local/lib/python2.7/dist-packages/requests/packages/urllib3/util/ssl_.py:334: SNIMissingWarning: An HTTPS request has been made, but the SNI (Subject Name Indication) extension to TLS is not available on this platform. This may cause the server to present an incorrect TLS certificate, which can cause validation failures. You can upgrade to a newer version of Python to solve this. For more information, see https://urllib3.readthedocs.io/en/latest/advanced-usage.html#ssl-warnings

>   SNIMissingWarning

> /usr/local/lib/python2.7/dist-packages/requests/packages/urllib3/util/ssl_.py:132: InsecurePlatformWarning: A true SSLContext object is not available. This prevents urllib3 from configuring SSL appropriately and may cause certain SSL connections to fail. You can upgrade to a newer version of Python to solve this. For more information, see https://urllib3.readthedocs.io/en/latest/advanced-usage.html#ssl-warnings

>   InsecurePlatformWarning

> Traceback (most recent call last):

>   File "/root/t-hoarder/scripts/tweet_auth.py", line 71, in <module>

>     main()

>   File "/root/t-hoarder/scripts/tweet_auth.py", line 67, in main

>     get_access_key(keys_app_file, username)

>   File "/root/t-hoarder/scripts/tweet_auth.py", line 38, in get_access_key

>     webbrowser.open(auth.get_authorization_url())

>   File "/usr/local/lib/python2.7/dist-packages/tweepy/auth.py", line 88, in get_authorization_url

>     raise TweepError(e)

> tweepy.error.TweepError: Token request failed with code 401, response was '{"errors":[{"code":32,"message":"Could not authenticate you."}]}'.

Instala un navegador web, por ejemplo chromium, para poder hacer este paso.
Para acceder a un servidor co ninterfaz gráfica tienes que usar "-X":

`ssh -X usuario@servidor`

Si hubiese alguna sesión de Twitter abierta no nos pediría que nos autentificásemos solo la autorización. En ese caso es mejor cerrar la sesión de Twitter y cancelar el comando para volver a empezar.  

[imagen]

Cuando se autoriza, se suministra un pin 

[imagen]

Introducir este número en el comando tweet_auth.py que está esperando por él.
¡Cerrar las sesiones de Twitter!

Las claves se irán guardando en el directorio ~/t-hoarder/keys

### 2.2 Crear un nuevo experimento

Los datos de las capturas de Ttwitter se guardan en la carpeta store, desde este punto se creará una carpeta por cada uno de los experimentos. Estas carpetas empezarán siempre por “datos_” e irán seguidas del nombre del experimento. 

Cada experimento se recoge por separado mediante un streaming

Los streamings se arrancar con el comando `tweet_streaming.py`

usage: tweet_streaming.py [-h] [--users USERS] [--words WORDS]
                          [--locations LOCATIONS]
                          app_keys user_keys dir_out file_dest

Este comando tiene cuatro parámetros obligatorios posicionales app_keys user_keys dir_out file_dest y cuatro parámetros opcionales [-h] [--users USERS] [--words WORDS] [--locations LOCATIONS]
[--users USERS] [--words WORDS] [--locations LOCATIONS]  son parámetros excluyentes

Nota de @congosto: (me acabo de dar cuenta que [--users USERS] [--words WORDS] [--locations LOCATIONS]son parámetros excluyentes y no lo he reflejado en el script. Tendré que cambiarlo)

### 2.2.1 Monitorizar keywords

Situarse en el directorio `~/t-hoarder/store` y crear el directorio para el nuevo experimento y situarnos en él. En el ejemplo le llamaremos prueba_1

`~/t-hoarder/store$ mkdir datos_prueba1`

`~/t-hoarder/store$ cd datos_prueba1`

Crear un fichero con las palabras keywords, separadas por comas

`~/t-hoarder/store/datos_prueba1$ echo 'paro,desempleo,trabajo,minijobs' >words.txt`

Invocar al comando

~~`tweet_streaming.py $HOME/t-hoarder/keys/tweetdekc.key $HOME/t-hoarder/keys/streaming_001.key $HOME/t-hoarder/store/ prueba1.txt --words $HOME/t-hoarder/store/datos_prueba1/words.txt &`~~

Con la última actualizacón el comando sería:

`tweet_streaming.py $HOME prueba1 my_app.key screen_name_usuario.key --words words.txt `

TODO: debería simplificarse la invocación asumiendo el contexto de t-hoarder en el comando. Solo se debería dar el directorio raíz de t-hoarder y asumir el resto de la estructura de directorios algo así:
`tweet_streaming.py $HOME/t-hoarder prueba1 my_app.key streaming_001.key --words words.txt &` )

En el directorio `store` se almacenaran tres ficheros

`prueba1_0.txt` -> el contenido de los tuits

`prueba1.log` -> fichero log de arranques y errores

`prueba1.number` -> número del paquete de datos del experimento

### 2.2.2 Monitorizar usuarios

Situarse en el directorio `~/t-hoarder/store` y crear el directorio para el nuevo experimento y situarnos en él. En el ejemplo le llamaremos prueba_1

`~/t-hoarder/store$ mkdir datos_prueba2`

`~/t-hoarder/store$ cd datos_prueba2`

Crear un fichero con los ids de los usuarios, separados por comas

`~/t-hoarder/store/datos_prueba2$ echo '49447769,48015638,40266370,18149474,14436317,14396748,11053752,8075962,7109432,6367162,2454351,2330551,2280391,1400271,949041,819676,792646,620553,80003' > id_users.txt`

Invocar al comando

`tweet_streaming.py $HOME/t-hoarder/keys/tweetdekc.key $HOME/t-hoarder/keys/streaming_002.key $HOME/t-hoarder/store/ prueba2.txt --users $HOME/t-hoarder/store/datos_prueba2/id_users.txt &`

En el directorio `store` se almacenaran tres ficheros

`Prueba2_0.txt`-> el contenido de los tuits

`Prueba2.log` -> fichero log de arranques y errores

`Prueba2.number` -> número del paquete de datos del experimento


## 3. Uso

### ¿Cómo saber si ya hay otros tweet_streaming corriendo en la misma máquina?
`ps -e -o pid,args |grep streaming`
Para matar streamings de más `kill -9` (el id del proceso, el primer número que aparece) 

### ¿Cuántos tweet_streaming puede correr un mismo servidor?

-

### Cómo arrancar un streaming de forma permanente

[Actualización 4 abril 2018: ya no hace falta hacer este paso, el streaming que se lanza es permanente. A confirmar por @congosto].

Para arrancar un streaming de forma permanente utilizo esta shell script que lo que hace es arrancar un streaming y si se muere, lo  rearranca:


`#!/bin/bash`
`# shell script para llamar indefinidamente al streaming api y que espere 10 segundos despues de una caída`

`if [ $# -ne 7 ]`

`then`

`  echo "uso: streaming_persistente   script + parametros"`

`   exit 1`

`fi`

`while true`

`  do`

`    echo ejecuto comando $1 $2 $3 $4 $5 $6 $7`

`    $1 $2 $3 $4 $5 $6 $7`

`    sleep 10`

`done`

#### ¿Cómo y dónde se ejecuta este script?


Cuando se ejecuta un comando terminando con el símbolo `&`, se ejecuta en backgound, es decir, se ejecuta y te devuelve control al teclado. Puede cerrarse la conexión y el comando sigue ejecutándose. Esto es muy importante para arrancar los streamings en servidores remotos. Información relacionada: http://www.alvarolara.com/2013/05/24/ejecutar-comandos-en-segundo-plano-en-linux/

Ejecuta este comando:

``./streaming_persistente tweet_streaming.py $HOME tarjetasblack my_app.key numeroteca.key --words words.txt &``


### Instala cron para que no reinicie los scripts por si fallan

Como los streaming se puede quedar colgados con el tiempo, por esto es muy sano hacer un reset preventivo poniendo esta línea en el crontab (`crontab -e`). Ejecuta el comando `crontab -e` ([más información sobre crontab](https://voragine.net/linux/crontab-usuarios-sistema-tareas-periodicas-cron-linux)).

![](https://cloud.githubusercontent.com/assets/306173/20834662/ce362c7e-b896-11e6-81ea-c66510bb2663.png)
(en modo imagen porque el wiki quita las comillas simples).

Esta línea mata todos los streamings arrancados a la 7 de la mañana. Como los streaming se arrancan con el script persiatente tras 10 segundos se vuelven a rearracar.



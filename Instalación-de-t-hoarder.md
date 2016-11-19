## 1. Entorno Linux

### 1.1 SW necesario

Python 2.7.12 o superior  siempre que sea 2.7. No se garantiza el funcionamiento en 3.x

Escribe en tu línea de comandos:
`python`
para ver si lo tienes instalado.
Si está instalado te dirá qué versión es.


Instalar módulo request de python. Para ello necesitas instalar pip:

`apt-get install python-pip`

Instala request:

`pip install request`


### 1.2 Instalar t-hoarder

T-hoarder tiene una estructura de directorios prefijada para facilitar la organización de los datos pero se puede instalar debajo de cualquier directorio.

Crear el directorio t-hoarder, en el ejemplo se crea desde la home del usuario y situarse en él

`~/$ mkdir t-hoarder`

`~/$ cd t-hoarder`

`~/t-hoarder$`

Descargar el zip de t-hoarder https://github.com/congosto/t-hoarder/archive/master.zip y descomprimirlo en el directorio t-hoarder. 

Alternativamente se puede descargar con git: `git clone https://github.com/congosto/t-hoarder.git`
El respositorio con todos los arhicovs actualizados es https://github.com/congosto/t-hoarder/

Situarse en el directorio t-hoarder-master (si l has descargado con git el directorio será `t-hoarder/t-hoarder`):

`~/t-hoarder$ cd t-hoarder-master`

`~/t-hoarder/t-hoarder-master$`

Ejecutar el script install-thoarder que creará el entorno de trabajo. También incluye el path de los scripts en el $PATH para que al invocar los comandos los encuentre:

`~/t-hoarder/t-hoarder-master$ ./install-thoarder`

El comando ./install-thoarder debe tener permisos de ejecución si no no se ejecutará bien. Ponle permiso de ejecución: `chmod +x install-thoarder`.

Si no funciona basta con ejecutar los comandos que se incluyen en el script, pero primer hay que situarse en `~/t-hoarder/`:

`mkdir scripts`

`cp t-hoarder-master/*.py scripts `

`cp t-hoarder-master/make* scripts`

`cp t-hoarder-master/join* scripts`

`cp -r t-hoarder-master/resources .`

`cp -r t-hoarder-master/templates .`

`mkdir store`

`mkdir keys`

`mkdir web`

`dir_scripts=`pwd`/scripts`

`echo "export PATH=${dir_scripts}:$PATH" >> $HOME/.bashrc`

`echo "enviroment created"`

Subir al directorio t-hoarder (../) allí se verá el entorno creado. 

`~/t-hoarder/t-hoarder-master$ cd ..`

En este momento se podría borrar t-hoarder-master, no se borra automáticamente para por si se quiere conservar
ahí queda. Si listamos los archivos que contiene `~/t-hoarder/` con el comando `ls`

`~/t-hoarder$ ls`

Deberíamos tener los siguientes directorios:

`keys  resources  scripts  store  templates  t-hoarder-master   web`

Salir de la sesión y volver a entrar para que tome el $PATH actualizado
`echo $PATH`

Comprobar que el `$PATH` incluye `/home/usuario/t-hoarder/scripts`

Nota: A mi lo que me funcionó es:
`export PATH=/myuser/t-hoarder/scripts:$PATH`

###1.3 Instalar módulos con lo que tiene dependencias

Es mejor instalar los módulos Python en el propio entorno por si es un servidor compartido y `puede haber cambios de versión de los módulos que le afecten.

####1.3.1 módulo tweepy

Descargar zip de tweepy https://github.com/tweepy/tweepy/archive/master.zip y descomprimirlo en directorio t-hoarder
Situarse en directorio t-hoarder y copiar directorio tweepy de tweepy-master a scripts

`~/t-hoarder$ cp -r tweepy-master/tweepy scripts`

Con git es más fácil. Ve al directorio t-hoarder/scripts/ y ejecuta:

`git clone https://github.com/tweepy/tweepy.git`

Nota: ¿además hace falta instalarlo con pip? `pip install tweepy` Al correr el script más tarde me lo pidió. 

####1.3.2 Módulo requests_oauthlib

Descargar zip de requests_oauthlib https://github.com/requests/requests-oauthlib/archive/master.zip y descomprimirlo en directorio t-hoarder
Situarse en directorio t-hoarder y copiar directorio requests-oauthlib de requests-oauthlib-master a scripts

`~/t-hoarder$ cp -r requests-oauthlib-master/requests_oauthlib scripts`

Otra opción es situarse en t-hoarder/scripts/ y ejecuta:

`git clone https://github.com/requests/requests-oauthlib.git`

Borra todos los archivos y carpetas `/requests-oauthlib `excepto `/requests-oauthlib/requests-oauthlib`

`cd requests-oauthlib`

`rm *.rst`
`rm setup.*`
`rm tox.ini `
`rm LICENSE `
`rm MANIFEST.in`
`rm requirements.txt `
`rm -r docs`
`rm -r tests/`

Mueve los archivos de la carpeta a donde estás:

`mv requests_oauthlib/* .`

Borra la carpeta ahora que está vacía:

`rm -r requests_oauthlib/`

Hay que instalar estos dos módulos:

`pip install six `
`pip install requests_oauthlib`

##2 Arrancar t-hoarder

###2.1 Autentificación OAuth

Se necesita una app de Twitter y varios usuarios. Cada streaming de t-hoarder necesita un usuario diferente.  Por ese motivo será necesario crera tantos usuarios como streamings tengamos en paralelo.

####2.1.1 Crear una app

Crear una  app para Twitter en  https://apps.twitter.com/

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

###2.1.2 Crear claves de usuario

Advertencia: ¡Cerrar todas las sesiones de twitter! 
 
Crearemos tantos usuarios como posibles streamings tengamos en paralelo y para cada uno de ellos tenemos que crear un token de acceso con la app que hemos creado.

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

###.2 Crear un nuevo experimento

Los datos de las capturas de Ttwitter se guardan en la carpeta store, desde este punto se creará una carpeta por cada uno de los experimentos. Estas carpetas empezarán siempre por “datos_” e irán seguidas del nombre del experimento. 

Cada experimento se recoge por separado mediante un streaming

Los streamings se arrancar con el comando `tweet_streaming.py`

usage: tweet_streaming.py [-h] [--users USERS] [--words WORDS]
                          [--locations LOCATIONS]
                          app_keys user_keys dir_out file_dest

Este comando tiene cuatro parámetros obligatorios posicionales app_keys user_keys dir_out file_dest y cuatro parámetros opcionales [-h] [--users USERS] [--words WORDS] [--locations LOCATIONS]
[--users USERS] [--words WORDS] [--locations LOCATIONS]  son parámetros excluyentes

Nota de @congosto: (me acabo de dar cuenta que [--users USERS] [--words WORDS] [--locations LOCATIONS]son parámetros excluyentes y no lo he reflejado en el script. Tendré que cambiarlo)

###2.2.1 Monitorizar keywords

Situarse en el directorio `~/t-hoarder/store` y crear el directorio para el nuevo experimento y situarnos en él. En el ejemplo le llamaremos prueba_1

`~/t-hoarder/store$ mkdir datos_prueba1`

`~/t-hoarder/store$ cd datos_prueba1`

Crear un fichero con las palabras keywords, separadas por comas

`~/t-hoarder/store/datos_prueba1$ echo 'paro,desempleo,trabajo,minijobs' >words.txt`

Invocar al comando

`tweet_streaming.py $HOME/t-hoarder/keys/tweetdekc.key $HOME/t-hoarder/keys/streaming_001.key $HOME/t-hoarder/store/ prueba1.txt --words $HOME/t-hoarder/store/datos_prueba1/words.txt &`

TODO: debería simplificarse la invocación asumiendo el contexto de t-hoarder en el comando. Solo se debería dar el directorio raíz de t-hoarder y asumir el resto de la estructura de directorios algo así:
`tweet_streaming.py $HOME/t-hoarder prueba1 my_app.key streaming_001.key --words words.txt & )`

En el directorio `store` se almacenaran tres ficheros

`prueba1_0.txt` -> el contenido de los tuits

`prueba1.log` -> fichero log de arranques y errores

`prueba1.number` -> número del paquete de datos del experimento

###2.2.2 Monitorizar usuarios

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






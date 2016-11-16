## 1. Entorno Linux

### 1.2 SW necesario

Python 2.7.12 o superior  siempre que sea 2.7. No se garantiza el funcionamiento en 3.x
Instalar módulo request.

### 1.3 Instalar t-hoarder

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




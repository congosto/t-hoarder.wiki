Dentro de el directorio de un experimento hay un archivo llamado `command_process` que tiene un contenido como este:

`make_experiment /home/numeroteca cifuentes-master 1`

¿Qué hace este si se ejecuta este script con `bash command_process`?

Para que funcione el comando `bash command_process` hay que añadir el "path" para que el sistema lo encuentre al ejecutar: `export PATH=/home/numeroteca/t-hoarder/scripts:$PATH`

Llama al script [make_experiment](https://github.com/congosto/t-hoarder/blob/master/scripts/make_experiment) que lo que hace es buscar todos los .tar.gz con el nombre del experimento para procesarlos y genera un preanálisis interactivo en formato web similar al que se usa en la propia web de t-hoarder: http://t-hoarder.com/bankia/index.html

Hace falta un servidor web para verlo funcionar (funciona en local, solamente necesitas instalarlo). No he conseguido hacerlo funcionar ¿alguien más con problemas de CGI? [He creado issue para intentar resolverlo](https://github.com/congosto/t-hoarder/issues/12).

## ¿Dónde se genera este archivo generado?

El archivo se genera en `t-hoarder/web/nombre-del-experimento/index.html`

## Otros métodos

Antes de saber que esta funcionalidad existía dentro de t-hoarder desarrollé otra parecida con bash: http://numeroteca.org/2020/05/29/como-empezar-a-procesar-millones-de-tuits-o-tweets/

Para observar la evolución de los datos almacenados con t-hoarder existe la opción de calcular una serie de indicadores `7. Processing tweets (entities| classify| users | spread)` que usa los scrips `tweets_entity.py`, `tweets_classify.py`, `users_types.py y `tweets_spread.py` de [t-hoarder_kit](https://github.com/congosto/t-hoarder_kit/tree/master/scripts). Estos indicadores proporcionan una idea de la participación y modo de publicación de los mensajes.

Parte de la información extraía de la página 67 de la Tesis de Mariluz Congosto (https://e-archivo.uc3m.es/handle/10016/22826). 

## ¿Cómo es el procesado?

El modo de análisis es el siguiente:

1. Primer paso

Para cada tuit:

* Obtener autor y contabilizarlo
* Obtener menciones a usuarios y contabilizarlas
* Obtener el origen del tuit y contabilizarlo
* Obtener la localización declarada del autor y almacenarla
* Obtener las palabras del tuit que no sean stopwords y almacenarlas
* Obtener los hashtags del tuit y almacenarlos

2. Segundo paso:

* Obtener el top de autores, menciones, orígenes del tuit,
* localizaciones, palabras y hashtags

3. Para cada día:

Para cada tuit de ese día:

* Contabilizar el top de autores
* Contabilizar el top menciones a usuarios
* Contabilizar el top de los orígenes del tuit
* Contabilizar el top de localizaciones
* Contabilizar el top de palabras
* Contabilizar el top de hashtags

## Archivos generados:

* name_apps.txt Number of tuits per app.
* name_authors_day.txt Date, Number of tweets, unique users, new users by day.
* name_authors.txt Number of tweets per author??
* name_counter_status.txt
* name_day_sentences.csv
* name_geolocation_day.csv
* name_global_sentences.csv
* name_hashtags.txt
* name_location_day.csv
* name_location.txt
* name_loc_status.txt
* name_locs.txt
* name_loc.txt
* name_mentions.txt
* name_recent_sentences.csv
* name_replies.txt
* name_RT.txt
* name_talk_status.txt
* name_top_apps_day.txt
* name_top_apps.txt
* name_top_authors_day.txt
* name_top_authors.txt
* name_top_hashtags_day.txt
* name_top_hashtags.txt
* name_top_mention_day.txt
* name_top_mentions.txt
* name_top_reply_day.txt
* name_top_RT_day.txt
* name_top_words_day.txt
* name_top_words.txt
* name_tweets_day.txt
* name_words.txt


## Pendiente: mover estas descripciones a los nombres de los archivos:

* Número de tuits: cantidad de tuits recogidos.
* Número de RTs: cantidad de tuits que son difundidos mediante el mecanismo de retransmisión.
* Número de replies: cantidad de tuits que son respuestas a otro tuit.
* Número de menciones: cantidad de tuits que contienen menciones.
* Número de usuarios únicos: cantidad de usuarios diferentes que han tuiteado.
* Número de usuarios nuevos: cantidad de usuarios que tuitean por primera vez ese día.
* Top hashtags: para cada uno de los hashtags más mencionados, la cantidad de veces que aparece en los tuits.
* Top palabras: para cada una de las palabras más frecuentes (no se tienen en cuenta las stop words), la cantidad de veces que aparece en los tuits.
* Top usuarios mencionados: para cada uno de los usuarios más mencionados, la cantidad de veces que aparece en los tuits.
* Top usuarios activos: para cada uno de los usuarios más activos, la cantidad de tuits que han publicado.

Los indicadores se extraen mediante el componente tweets_counter en dos pasos. El primer paso va descomponiendo cada tuit en entidades que se van acumulando de forma global. Una vez finalizado, el otro paso obtiene las entidades de cada tipo más frecuentes y se contabiliza su aparición día a día.
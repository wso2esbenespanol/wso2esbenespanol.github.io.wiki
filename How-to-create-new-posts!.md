Para escribir post es necesario crear un un fichero en el directorio "_posts/" del repositorio con el siguiente esquema:

`2016-10-03-que-es-un-esb.markdown`

Dicho documento debe tener el siguiente formato:

...

Una vez hecho esto, se necesita subir el post siguiendo los siguientes pasos:

1. Con el comando `git status` visualizamos que ficheros han cambiado para posteriormente añadirlos cuando proceda.
2. Con el comando `git add <file or directory>` añadimos los ficheros al repositorio.
3. Con el comando `git commit -m "Added new post"` registramos la creación de un nuevo post (el mensaje puede variar).
4. Finalmente, con el comando `git push origin master` subimos los cambios. Sólo trabajamos sobre la rama master.
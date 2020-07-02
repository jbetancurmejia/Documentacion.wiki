**git --version**  > Muestra la version de git

**git --help**  >Muestra ayuda para los comandos

**git --help  comando**  (commit e.t.c)  > muestra detalle de los comandos (parametros)

**git config --global user.name "CamiloBetancur"** nombre de usuario en toda la session

**git config --global user.email "jcbmdeveloper@gmail.com"** email del usuario en toda la session

**git config --global -e** muestra los datos de la configuracion de la cuenta de git en un editor

**git config --global -l** en linea de comandos

**git init** clear carpeta git(oculta) en el proyecto, se inicia el proyecto git

**git status** muestra estados de los archivos (rojos no agregados)(verdes agregados)

**git status -s** (silence) muestra el estado de los archivos mas resumido (M modificado, Verde y rojo, R Renombrado)

**git status -s -b** (silence,branch) muestra el estado de los archivos mas resumido (M modificado, Verde y rojo, R Renombrado)

**git add.** agrega todos los archivos, al darle **git status** ya saldrian verdes los rojos

**git add --all** agregar todos los archivos al stage commit

**git add nombrearchivo.md** agregar archivo al stage commit

**git add *.md***  agregar todos los archivos de extension.md dentro del directorio al stage commit

**git add "*.md"** agregar todos los archivos de extension.md dentro del del proyecto  al stage commit

**git add css/** agregar todos los archivos que se encuentren dentro de la carpeta css al stage commit

**git add css/*.pdf** agregar todos los archivos que se encuentren dentro de la carpeta css y que tengan extension pdf al stage commit

**git add <archivouno archivodos>** agrega litado dearchivos al stage commit

**git commit -am "comentario"** agrega los arvhivos y hace el commit al mismo tiempo

**git commit -m"mensaje commit".** registra los archivos.

**git commit --amend -m "Este si es el comentario adecuado"**

**git checkout --.** devuelve los cambios hasta el ultimo commit

**git reset nombrearchivo.md** excluye archivo al stage commit

**git reset HEAD nombrearchivo.md** excluye archivo al stage commit

**git checkout -- README.md** devuelve los cambios del archivo, ultimo commit


**LOG**

**git log** historial de commit con usuario

**git log --oneline** muestra una descripción mas corta de log

**git log --oneline --decorate --all --graph** log mas detallado

**git reflog** muestra todo el historial de cambias hasta los archivos borrados



**ALIAS**

**git config --global alias.lg "log --oneline --decorate --all --graph"** creación de alias

**ERROR CRLF**

**git config core.autocrlf true**

**COMPARAR**

**git diff** muestra la modificaciones que se le ha realizado al archivo si no se ha agregado al staged

**git diff --staged** muestra la modificaciones que se le ha realizado al archivo que se ha agregado al staged


**RESET**   por defecto es --mixed

**git reset --soft HEAD^ ** deshace el penultimo commit

**git reset --soft HEAD** deshace el ultimo commit

**git reset --soft 4as3c6d9** deshace hasta el id del commit 

**git reset --mixed 4as3c6d9** deshace hasta el id del commit 

**git reset --hard 7ff1a07** elimina o recupera los cambios hasta el commit indicado (luego de un reflog)

**git mv destruir-mundo.txt salvar-mundo.txt** renombrar archivo en git, para conservar el historia de cambios

**git rm salvar-mundo.txt** borrando archivo desde git



**RAMAS**

**git branch** lista la ramas

**git branch rama-villanos** crea una rama llama rama-villanos

**git checkout rama-villanos** nos movemos para la rama que indicamos

**git diff rama-villanos master** compara las dos ramas en indicadas en el comando

**git merge rama-villanos** hibicados en la rama que queremos combinar le indicamos la rama con la cual queremos combinar

**git branch -d rama-villanos** eliminamos rama villanos

**TAG**
**git tag** lista los tags

**git tag superRelease** creación de tags

**git tag -d superRelease** eliminamos tag superRelease

**git tag -a v1.0.0.0 -m"Version 1.0.0"** agrega tag mas explicito con comentario

**git tag -a v0.1.0 345d7de -m"Version alfa"** creamos un tag en un punto especifico por id de commit

**git show v1.0.0** visualiza detalle de la version por nombre de tag

**GITHUB**

**git remote add origin https://github.com/jbetancurmejia/udemy-heroes.git** 
Agregamos un remote origin, la palabra origin puede cambiar pero se recomienda dejarlo asi,por defecto.

**git remote** Visualiza los remote

**git remote -v** Visualiza cual es el fetch(obtener) push(persistir)

**git push -u origin master** sube el proyecto a la origin y rama master, la u es para grabar las credenciales.

**git push --tags** Sube los tags al repositorio

**git pull (origin master)** obtiene los cambios si ya se guardaron las credenciales con -u no es necesario indicarlos de nuevo

**git fetch(origin master)** obtiene los cambios si ya se guardaron las credenciales con -u no es necesario indicarlos de nuevo si presenta conflictos el pull

**git clone https://github.com/jbetancurmejia/udemy-heroes.git demo-10** clona el repositorio con todas las caracteristicas
































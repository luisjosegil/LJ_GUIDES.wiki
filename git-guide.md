cl. Lxxx.OO

http://rogerdudler.github.io/git-guide/

Pasos sencillos:

## Bajar proyecto
git clone path_

## añadir archivos directorios
git add _file
git add *

## Acomenter cambios (en local):
git commit -m "mensaje de commit"

## Sincronizar con la rama "master" del servidor
git push origin master

# Branches
Son ramas de desarrollo separadas del código principal

## crear nueva rama
git checkout -b rama_01
## Cambiar a principal
git checkout master
## borrar la rama
git branch -d rama_01

## Las ramas no se ven hasta que se suben al remoto
	git push origin rama_01

## actualizar el repositorio local con lo último
git pull

## traer otra rama en la actual (por ejemplo la principal)
git merge master

## Ver los cambios antes de hacer un merge (por si hay conflictos)
gitt diff rama_01 master

## Etiquetar, para hacer versiones de SW:
git tag 1.0.0 1bxdafdd
1bxdafdd = los 10 primeros caracteres del commit id

# Para depurar:

A new repo from scratch
Say you’ve just got some data from a collaborator and are about to start exploring it.

Create a directory to contain the project.
Go into the new directory.
Type git init.
Write some code.
Type git add to add the files (see the typical use page).
Type git commit.

Connect it to github
You’ve now got a local git repository. You can use git locally, like that, if you want. But if you want the thing to have a home on github, do the following.

Go to github.
Log in to your account.
Click the new repository button in the top-right. You’ll have an option there to initialize the repository with a README file, but I don’t.
Click the “Create repository” button.

# - Push an existing repository
git remote add origin git@github.com:username/new_repo
git push -u origin master

## Los pasos a seguir para crear son:
1. Lo principal es empezar con la instalación de Git.
2. Crear una carpeta en documentos la cual sera asociada a nuestra cuenta de GitHub y sera monitoreada gracias a Git.
3. Abrimos la carpeta de nuestro proyecto con GitBash.
4. Una vez se abra la consola de GitBash tecleamos git init, que nos serviría para indicarle a git que empiece a monitorear, que controle todo lo que estamos agregando a nuestro proyecto, así sea si agregamos una imagen, o cambiamos un estilo, etc...
5. Seguidamente procedemos a registrar nuestro usuario con el comando [git config --global user.name"nombre de usuario"] y el correo con el comando[git config --global user.email "nombre del correo"]
6. Para conseguir asociar la cuenta con GitHub debemos digitar el comando: Git clone [Link que se encuentra en nuestro repositorio]
![](https://github.com/mrnarvaez3/cfp0-aa19/blob/master/imagenes/cap.png)
7. Tecleamos git status para verificar el estado de lo que se encuentra agregado o no, en nuestra carpeta de proyecto.
8. Para agregar un archivo por ejemplo html. o una imagen debemos teclear git add [nombre del archivo] o si desea agregar todos y no de uno en uno se teclea: git add -A.
9. Seguidamente debemos digitar el comando: git commit -m "iniciamos", cabe recalcar que entre comillas se coloca un mensaje para identificar nuestro commit, se recomienda algo especifico para poder saber lo que hicimos en ese comando.
10. Finalmente con el comando git push estaríamos ya guardando todos los cambios para así luego poderlos visualizar en nuestro proyecto.

![](https://github.com/mrnarvaez3/cfp0-aa19/blob/master/git.jpg?raw=true)
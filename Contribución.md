Paso 1: Clonar el repositorio
Lo primero que debes hacer es clonar el repositorio en tu máquina local. Para ello, sigue estos pasos:

Abre GitHub y navega hasta el repositorio al que deseas contribuir.

Haz clic en el botón Code (Código) y copia la URL del repositorio.

Abre tu terminal o consola en tu computadora.

Ejecuta el siguiente comando para clonar el repositorio:

bash
Copiar código
git clone https://github.com/AbimaelBecerril/ProyectoGestion
Nota: Asegúrate de reemplazar la URL del repositorio con la URL correspondiente al repositorio que estás clonando.

Accede al directorio del repositorio clonado:

bash
cd Breadcrumbs[ProyectoGestion](https://github.com/AbimaelBecerril/ProyectoGestion/tree/main)
/GestionCliente/
Paso 2: Crear un nuevo branch
Una vez que el repositorio esté clonado, debes crear un branch (rama) para trabajar en tu cambio de manera aislada. Así, no modificarás el código principal directamente. Sigue estos pasos:

Asegúrate de que tu repositorio esté actualizado con la última versión de la rama principal (main o master). Puedes hacerlo ejecutando:

bash
git checkout main o git checkout master si el nombre de la rama principal es 'master'
git pull origin main  o git pull origin master si la rama se llama 'master'
Crea un nuevo branch con un nombre descriptivo. Por ejemplo, si estás agregando una nueva función de búsqueda, el nombre del branch podría ser feature/buscar-funcionalidad:
git checkout
Paso 3: Hacer cambios y commit
Ahora puedes hacer los cambios necesarios en el código. Una vez que hayas terminado de realizar tus cambios, sigue estos pasos para registrar tus modificaciones:

Verifica los cambios que has realizado:

bash
git status
Agrega los archivos modificados al staging area para prepararlos para el commit:

bash
git add .
Nota: Si solo deseas agregar archivos específicos, reemplaza el . por el nombre del archivo, por ejemplo, git add archivo1.py.

Haz el commit de tus cambios, asegurándote de escribir un mensaje claro y conciso:

bash

git commit -m "Agregar funcionalidad de búsqueda"
Paso 4: Enviar el pull request (PR)
Una vez que hayas hecho el commit, es hora de enviar un pull request para que tu contribución sea revisada. Sigue estos pasos:

Sube tu branch al repositorio remoto en GitHub:

bash

git push origin feature/buscar-funcionalidad
Abre GitHub y navega hasta el repositorio en el que estás trabajando.

Verás un mensaje que te invita a crear un pull request para tu nuevo branch. Haz clic en "Compare & pull request".

Asegúrate de que el pull request esté configurado correctamente. En la pantalla de creación del PR, selecciona:

La base (la rama en la que deseas hacer el merge, generalmente main o master).
La rama de comparación, que será la rama que acabas de subir (por ejemplo, feature/buscar-funcionalidad).
Añade una descripción detallada del PR, explicando qué cambios has realizado y por qué.

Haz clic en "Create pull request" para enviarlo.

Paso 5: Esperar a que el PR sea revisado
Una vez que hayas enviado el PR, espera que los mantenedores del repositorio revisen tus cambios. Pueden hacer algunos comentarios o sugerir modificaciones.

Si es necesario realizar ajustes, realiza los cambios requeridos en tu branch local.

Después de hacer los cambios, realiza un nuevo commit y sube el branch nuevamente:

bash
git add .
git commit -m "Corregir errores según revisión"
git push origin feature/buscar-funcionalidad
El pull request se actualizará automáticamente con los nuevos cambios.

Paso 6: Hacer el merge
Una vez que los mantenedores aprueben tu PR, ellos harán el merge de tu branch en la rama principal del proyecto. No es necesario que realices el merge tú mismo, ya que este paso generalmente lo lleva a cabo el administrador del repositorio.

Paso 7: Eliminar tu branch
Después de que el merge sea completado, puedes eliminar tu branch local y remoto para mantener tu entorno limpio:

Elimina el branch local:

bash
git branch -d feature/buscar-funcionalidad
Elimina el branch remoto:

bash
git push origin --delete feature/buscar-funcionalidad

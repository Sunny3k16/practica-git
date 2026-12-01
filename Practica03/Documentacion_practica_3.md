# Documentacion Práctica 3 Conflictos de fusión, stash y colaboración

**Asignatura:** Fundamentos Ingenieria de Software  
**Alumno:** Guzman Medina Jose Armando  
**Fecha:** 1 de diciembre de 2026  

---

**Enlaces a los repositorios de GitHub:**  
- **Repositorio Principal:** [https://github.com/Sunny3k16/practica-git](https://github.com/Sunny3k16/practica-git)  
- **Repositorio Fork (Práctica D):** [https://github.com/Sunny3k16/Spoon-Knife](https://github.com/Sunny3k16/Spoon-Knife)  

---

## 1. Introducción

En el desarrollo de software moderno, el trabajo rara vez se realiza de manera aislada. Cuando múltiples desarrolladores colaboran sobre un mismo proyecto, surgen situaciones cotidianas que requieren un manejo preciso del historial de versiones: desde la necesidad de pausar una tarea incompleta para atender un error crítico en producción, hasta la resolución de conflictos cuando dos personas modifican simultáneamente las mismas líneas de código.

Esta práctica aborda el flujo de trabajo colaborativo real utilizando **Git** y **GitHub**. A lo largo de cinco etapas y un ejercicio final integrador, se ponen a prueba herramientas avanzadas como el almacenamiento temporal (`stash`), la fusión manual de conflictos (`merge`), la sincronización entre múltiples clones locales (`fetch` y `pull`), la contribución a proyectos de terceros mediante el modelo *Fork + Pull Request*, y el etiquetado de versiones (`tag`).

---

## 2. Desarrollo

### Parte A. Guardar cambios a medias con `stash`

#### Descripción detallada
Se partió de un estado limpio en la rama `master` del repositorio `practica-git`. Se simuló el inicio de una tarea en el archivo `pendientes.md` sin llegar a confirmarla. Ante la necesidad de atender una corrección urgente en el archivo `README.md`, se utilizó `git stash` para guardar temporalmente el borrador y limpiar el directorio de trabajo. Posteriormente, se creó la rama `corrige-readme`, se aplicó y fusionó el arreglo urgente en `master`, y finalmente se recuperó el trabajo pendiente con `git stash pop` para terminarlo y subirlo al repositorio remoto.

#### Bloques de código
```bash
# 1. Verificar estado limpio e iniciar cambio a medias
cd practica-git
git switch master
git pull
echo "- Tarea a medias (borrador)" >> pendientes.md

# 2. Guardar borrador en el stash
git stash push -m "borrador de tareas"
git stash list

# 3. Atender urgencia en nueva rama y fusionar
git switch -c corrige-readme
echo "Autor: Armando" >> README.md
git add README.md
git commit -m "Agrega autor al README"
git switch master
git merge corrige-readme
git branch -d corrige-readme

# 4. Recuperar borrador y finalizar commit
git stash pop
git add pendientes.md
git commit -m "Agrega tarea pendiente"
git push
```

#### Resultados obtenidos
- Se logró cambiar de contexto sin realizar *commits* de código incompleto ni perder el progreso realizado en `pendientes.md`.
- Tras ejecutar `git stash pop`, la pila de *stash* (`git stash list`) quedó completamente vacía y ambos cambios quedaron registrados en el historial de `master`.

#### Evidencia visual
![Evidencia Parte A - Uso de git stash y recuperación](./1.png) 

![Evidencia Parte A - Uso de git stash y recuperación](1.2.png)  

![Evidencia Parte A - Uso de git stash y recuperación](./1.3.png)

![Evidencia Parte A - Uso de git stash y recuperación](./1.4.png)  

---

### Parte B. Provocar y resolver un conflicto de fusión

#### Descripción detallada
Para simular una edición concurrente, se crearon dos ramas (`version-a` y `version-b`) a partir del mismo punto en `master`, modificando en ambas la primera línea del archivo `pendientes.md` con encabezados diferentes. Al fusionar primero `version-a`, Git realizó una fusión directa (*Fast-forward*). Sin embargo, al intentar fusionar `version-b`, Git detectó una colisión en la misma línea y detuvo el proceso para solicitar intervención manual. Se editaron las marcas de conflicto dejando un título unificado y se finalizó la fusión.

#### Bloques de código
```bash
# 1. Crear rama version-a y modificar línea 1
git switch master
git switch -c version-a
sed -i.bak '1s/.*/# Lista de pendientes (versión A)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión A"

# 2. Crear rama version-b desde master y modificar línea 1
git switch master
git switch -c version-b
sed -i.bak '1s/.*/# Pendientes del proyecto (versión B)/' pendientes.md && rm pendientes.md.bak
git add pendientes.md
git commit -m "Cambia título a versión B"

# 3. Fusionar ramas y provocar el conflicto
git switch master
git merge version-a
git merge version-b

# 4. (Tras editar pendientes.md y borrar marcas <<<<<<<, =======, >>>>>>>)
git add pendientes.md
git commit -m "Resuelve conflicto de título en pendientes"
git branch -d version-a version-b
git push
```

#### Resultados obtenidos
- Se comprendió la anatomía de un conflicto (`<<<<<<< HEAD`, `=======`, `>>>>>>> version-b`) y se resolvió de forma limpia.
- Se verificó mediante `grep -r "<<<<<<<" .` que no quedaran marcadores residuales en ningún archivo del repositorio.

#### Evidencia visual
![Evidencia Parte B - Resolución de conflicto y gráfico de ramas](2.png)

![Evidencia Parte B - Resolución de conflicto y gráfico de ramas](2.1.png)

![Evidencia Parte B - Resolución de conflicto y gráfico de ramas](2.2.png)

---

### Parte C. Simular colaboración: dos copias del mismo repositorio

#### Descripción detallada
Se simuló el trabajo simultáneo de dos personas clonando el repositorio mediante HTTPS en una segunda carpeta local (`practica-git-companera`). Desde esta copia secundaria se realizaron y subieron cambios que posteriormente fueron inspeccionados desde la copia original utilizando `git fetch` antes de integrarlos con `git pull`. Luego, se provocó intencionalmente un rechazo de subida (`rejected ... fetch first`) al intentar hacer `push` sin descargar previamente los cambios remotos de la compañera, solucionándolo mediante `git pull --no-rebase` y resolviendo el conflicto generado.

#### Bloques de código
```bash
# 1. Clonar copia de la compañera mediante HTTPS y subir un cambio
cd ..
git clone https://github.com/Sunny3k16/practica-git.git practica-git-companera
cd practica-git-companera
echo "- Revisar documentación de GitHub" >> pendientes.md
git add pendientes.md
git commit -m "Compañera: agrega tarea de documentación"
git push

# 2. Inspeccionar y traer cambios desde la carpeta original
cd ../practica-git
git fetch
git log --oneline master..origin/master
git pull

# 3. Provocar rechazo de push y resolver con pull --no-rebase
cd ../practica-git-companera
echo "- Tarea de la compañera 2" >> pendientes.md
git add pendientes.md && git commit -m "Compañera: tarea 2" && git push

cd ../practica-git
echo "- Tarea mía 2" >> pendientes.md
git add pendientes.md && git commit -m "Agrega mi tarea 2"
git push # Error: rejected (fetch first)

git pull --no-rebase
# (Tras resolver conflicto en pendientes.md conservando ambas tareas)
git add pendientes.md
git commit -m "Fusiona tareas de ambos"
git push
```

#### Resultados obtenidos
- Se experimentó la protección de Git ante la sobrescritura de historial remoto y se aplicó el flujo correcto de integración (`pull --no-rebase`) conservando los aportes de ambos colaboradores.

#### Evidencia visual
![Evidencia Parte C - Clonación HTTPS y solución de push rechazado](3.png)

![Evidencia Parte C - Clonación HTTPS y solución de push rechazado](3.1.png)

![Evidencia Parte C - Clonación HTTPS y solución de push rechazado](3.2.png)

![Evidencia Parte C - Clonación HTTPS y solución de push rechazado](3.3.png)

---

### Parte D. Fork + Pull Request (contribuir a un proyecto ajeno)

#### Descripción detallada
Para practicar la contribución a proyectos externos sin permisos directos de escritura, se realizó un **Fork** del repositorio oficial `octocat/Spoon-Knife` hacia la cuenta personal `Sunny3k16`. Se clonó el fork localmente, se vinculó el repositorio original como remoto `upstream`, se creó la rama `mi-primera-contribucion` con el archivo `saludo.txt` y se subió al fork. Finalmente, se abrió un *Pull Request* desde GitHub hacia el repositorio original y se sincronizó la rama principal (`main`) con `upstream`.

#### Bloques de código
```bash
# 1. Clonar el fork personal y configurar upstream
cd ..
git clone https://github.com/Sunny3k16/Spoon-Knife.git
cd Spoon-Knife
git remote add upstream https://github.com/octocat/Spoon-Knife.git
git remote -v

# 2. Crear rama de contribución, confirmar y subir al fork
git switch -c mi-primera-contribucion
echo "Hola, soy Armando y estoy practicando Git" > saludo.txt
git add saludo.txt
git commit -m "Agrega saludo de práctica"
git push -u origin mi-primera-contribucion

# 3. Sincronizar rama main local con el repositorio original
git switch main
git fetch upstream
git merge upstream/main
git push
```

#### Resultados obtenidos
- Se configuraron correctamente los dos remotos (`origin` apuntando al fork personal y `upstream` al repositorio original).
- El *Pull Request* quedó abierto y visible en la plataforma de GitHub.

#### Evidencia visual
![Evidencia Parte D - Fork y Pull Request en GitHub](4.png)

![Evidencia Parte D - Fork y Pull Request en GitHub](4.1.png)

![Evidencia Parte D - Fork y Pull Request en GitHub](4.2.png)
---

### Parte E y Ejercicio Final Integrador

#### Descripción detallada
En la Parte E se marcó el estado estable del repositorio `practica-git` con la etiqueta anotada `v1.0`. Posteriormente, para el **Ejercicio Final**, se creó la rama `final` donde se realizaron tres *commits* independientes sobre tres archivos nuevos (`archivo1.txt`, `archivo2.txt`, `archivo3.txt`). A mitad del proceso se empleó `git stash` para atender una urgencia en `master` que modificó `archivo3.txt`. Al retomar `final`, se recuperó el *stash*, se fusionó `master` resolviendo el conflicto en `archivo3.txt`, se subió la rama, se fusionó mediante un **Pull Request** en GitHub y se etiquetó la entrega final como `v1.1`.

#### Bloques de código
```bash
# Parte E: Etiqueta v1.0
cd ~/practica-git
git switch master
git tag -a v1.0 -m "Primera versión estable"
git push origin v1.0

# Ejercicio Final: Rama final y 3 commits
git switch -c final
echo "Archivo 1" > archivo1.txt && git add archivo1.txt && git commit -m "Agrega archivo 1"
echo "Archivo 2" > archivo2.txt && git add archivo2.txt && git commit -m "Agrega archivo 2"
echo "Linea original" > archivo3.txt && git add archivo3.txt && git commit -m "Agrega archivo 3"

# Stash y urgencia en master
echo "Cambio incompleto en final" >> archivo1.txt
git stash push -m "trabajo a medias en final"
git switch master
echo "Linea conflictiva desde master" > archivo3.txt
git add archivo3.txt && git commit -m "Urgencia en master sobre archivo 3"

# Recuperar stash, resolver conflicto con master y subir rama
git switch final
git stash pop
git add archivo1.txt && git commit -m "Completa cambio en archivo 1"
git merge master
# (Resolución manual del conflicto en archivo3.txt)
git add archivo3.txt && git commit -m "Resuelve conflicto en archivo 3"
git push -u origin final

# (Tras fusionar el Pull Request en GitHub)
git switch master
git pull
git branch -d final
git tag -a v1.1 -m "Versión 1.1 tras ejercicio final"
git push origin v1.1
```

#### Resultados obtenidos
- Se integró todo el ciclo de vida de una funcionalidad colaborativa: desarrollo aislado en rama, manejo de interrupciones con `stash`, resolución de conflictos, revisión e integración mediante *Pull Request* en GitHub y publicación de versión `v1.1`.

#### Evidencia visual
![Evidencia Final - Pull Request fusionado y Tags v1.0 / v1.1](5.png)

![Evidencia Final - Pull Request fusionado y Tags v1.0 / v1.1](5.1.png)

![Evidencia Final - Pull Request fusionado y Tags v1.0 / v1.1](5.2.png)

![Evidencia Final - Pull Request fusionado y Tags v1.0 / v1.1](5.3.png)

---

## 3. Conclusiones

La realización de esta práctica permitió comprender que los conflictos en Git no son errores del sistema, sino mecanismos de seguridad diseñados para evitar la pérdida silenciosa de código cuando varias personas editan los mismos recursos. Dominar herramientas como `git stash` brinda flexibilidad para cambiar de contexto ante imprevistos sin ensuciar el historial con *commits* incompletos.

Asimismo, se consolidó la diferencia entre trabajar directamente sobre ramas compartidas frente al flujo profesional basado en *Forks*, ramas temáticas y *Pull Requests*, el cual garantiza la integridad del proyecto principal y facilita la revisión de código en equipos de desarrollo. Finalmente, el uso de etiquetas (`tags`) aporta trazabilidad clara sobre los hitos y versiones estables entregadas.

---

## 4. Anexo: Investigación de términos y herramientas

A continuación se detalla el funcionamiento técnico de los conceptos, comandos y herramientas empleados durante la práctica:

### 1. `git stash` (Almacenamiento temporal)
- **Definición:** Es una utilidad de Git que toma el estado sucio del directorio de trabajo (modificaciones rastreadas y archivos en el área de preparación o *staging*) y lo guarda en una pila interna de cambios inacabados, devolviendo el directorio de trabajo al estado del último `HEAD`.
- **Utilidad:** Permite cambiar de rama rápidamente para atender urgencias o revisar código sin necesidad de hacer un *commit* temporal ni perder el trabajo en curso.

### 2. Conflicto de fusión (*Merge Conflict*)
- **Definición:** Ocurre cuando Git intenta combinar dos historiales divergentes (`git merge` o `git pull`) y detecta que ambas ramas han modificado las mismas líneas de un mismo archivo, o que una rama eliminó un archivo mientras la otra lo modificó.
- **Marcadores estándar:**
  - `<<<<<<< HEAD`: Delimita el inicio del bloque perteneciente a la rama actual donde se ejecuta la fusión.
  - `=======`: Divide visualmente los cambios locales de los entrantes.
  - `>>>>>>> <rama>`: Indica el final del bloque proveniente de la rama que se está intentando integrar.

### 3. Diferencia entre `git fetch` y `git pull`
- **`git fetch`:** Se comunica con el repositorio remoto y descarga todos los *commits*, archivos y referencias nuevas hacia las ramas de seguimiento remoto (por ejemplo, `origin/master`), **sin modificar** los archivos del directorio de trabajo local. Es seguro para inspeccionar cambios antes de integrarlos.
- **`git pull`:** Es una operación compuesta que ejecuta primero `git fetch` y, a continuación, integra automáticamente los cambios descargados en la rama local actual (mediante `git merge` por defecto, o `git rebase` si se configura).

### 4. Autenticación HTTPS vs. SSH en GitHub
- **SSH (*Secure Shell*):** Utiliza un par de claves criptográficas (una privada almacenada en el equipo local y una pública registrada en GitHub) para autenticar conexiones sin escribir credenciales en cada operación. Si no existe una clave vinculada, Git devuelve el error `Permission denied (publickey)`.
- **HTTPS:** Realiza la comunicación sobre protocolo web cifrado. Para operaciones de escritura (`push`), GitHub exige autenticar mediante un **Personal Access Token (PAT)** en lugar de la contraseña tradicional de la cuenta.

### 5. Fork y Remoto `upstream`
- **Fork:** Es una copia independiente de un repositorio alojada en la cuenta de otro usuario en GitHub. Permite experimentar y realizar cambios libremente sin afectar el proyecto original ni requerir permisos de colaborador en él.
- **`origin` vs. `upstream`:** Por convención, `origin` apunta al repositorio propio (el *fork* del usuario), mientras que `upstream` es el nombre estándar asignado al remoto del repositorio original del cual se derivó el *fork*, permitiendo mantener la copia sincronizada con las actualizaciones del proyecto base.

### 6. Pull Request (PR)
- **Definición:** Es una funcionalidad propia de plataformas como GitHub (no de Git nativo) mediante la cual un desarrollador notifica a los mantenedores de un repositorio que ha completado una serie de cambios en una rama o *fork* y solicita que sean revisados, discutidos y fusionados en la rama principal.

### 7. Etiquetas anotadas (`git tag -a`)
- **Definición:** Son punteros inmutables hacia un *commit* específico utilizados para marcar puntos relevantes en la historia del proyecto, habitualmente lanzamientos de versiones (`v1.0`, `v1.1`). A diferencia de las etiquetas ligeras, las etiquetas anotadas (`-a`) se almacenan como objetos completos en la base de datos de Git, incluyendo el nombre del creador, fecha, mensaje descriptivo y firma verificable.

### 8. Herramienta `sed` (*Stream Editor*)
- **Definición:** Es una utilidad de línea de comandos en sistemas tipo Unix/Linux utilizada para filtrar y transformar texto de manera no interactiva mediante expresiones regulares. En la práctica, `sed -i.bak '1s/.*/texto/'` se empleó para sustituir el contenido completo de la primera línea de un archivo creando un respaldo temporal `.bak`.
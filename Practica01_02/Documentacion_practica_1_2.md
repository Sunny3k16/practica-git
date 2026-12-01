# Documentación: Prácticas 1 y 2 de Git y GitHub

**Nombre del estudiante:** Guzman Medina Jose Armando

**Materia** Fundamentos Desarrollo de Software

**Fecha:** 30 de noviembre de 2026

**Enlace al repositorio:** <https://github.com/Sunny3k16/practica-git>

---

## Introducción

El control de versiones es una herramienta fundamental en el desarrollo de software moderno, ya que permite registrar cada cambio realizado sobre un proyecto, colaborar de manera ordenada en equipo y revertir modificaciones cuando ocurre algún fallo. **Git** actúa como el sistema de control de versiones distribuido a nivel local, mientras que **GitHub** funciona como la plataforma en la nube que aloja los repositorios remotos y habilita flujos de trabajo colaborativos.

En esta oractica se reúne el desarrollo integral de las **Prácticas 1 y 2**, abarcando desde la creación de un repositorio local, el manejo del área de preparación (*staging area*) y la vinculación con GitHub, hasta el flujo profesional basado en ramas (*branches*), la creación y fusión de *Pull Requests* y el uso de comandos seguros para deshacer errores.

---

## Desarrollo — Práctica 1: Fundamentos de Git y GitHub

### Paso 1 y 2. Creación de la carpeta, inicialización y revisión de estado

Se creó el directorio de trabajo `practica-git`, se accedió a él y se inicializó un repositorio vacío de Git mediante `git init`. Posteriormente, se consultó el estado inicial con `git status` para verificar la rama base y el estado del árbol de trabajo.

```bash
mkdir practica-git
cd practica-git
git init
git status
```

**Resultado obtenido:**

```text
Initialized empty Git repository in /home/sunny3k16/practica-git/.git/
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

![Práctica 1 - Paso 1 y 2: Inicialización del repositorio](./1.png)
![Práctica 1 - Paso 1 y 2: Inicialización del repositorio](./2.png)

---

### Paso 3 y 4. Creación del primer archivo, staging y primer commit

Se generó el archivo `pendientes.md` con un encabezado inicial. Al consultar `git status`, Git lo detectó como un archivo sin seguimiento (*Untracked file*). Se añadió al área de preparación (*staging area*) con `git add` y se confirmó la primera versión en el historial mediante `git commit`.

```bash
echo "# Mi lista de pendientes" > pendientes.md
git status
git add pendientes.md
git status
git commit -m "Crea lista de pendientes"
```

**Resultado obtenido:**

```text
[master (root-commit) ...] Crea lista de pendientes
 1 file changed, 1 insertion(+)
 create mode 100644 pendientes.md
```

![Práctica 1 - Paso 3 y 4: Primer commit](./3.png)
![Práctica 1 - Paso 3 y 4: Primer commit](./3.1.png)

---

### Paso 5 y 6. Nuevas modificaciones, creación de README e historial

Se añadieron tareas iniciales a `pendientes.md` y se creó el archivo descriptivo `README.md`. Ambos cambios fueron registrados mediante commits independientes y se inspeccionó el historial de versiones utilizando `git log --oneline`.

```bash
echo "- Aprender comandos básicos de Git" >> pendientes.md
git add pendientes.md
git commit -m "Agrega primera tarea a pendientes"

echo "# Práctica Git" > README.md
echo "Repositorio de prueba para aprender Git y GitHub." >> README.md
git add README.md
git commit -m "Agrega archivo README"

git log --oneline
```

**Resultado obtenido:**

```text
... Agrega archivo README
... Agrega primera tarea a pendientes
... Crea lista de pendientes
```

![Práctica 1 - Paso 5 y 6: Historial de commits](./4.png)

---

### Paso 7 y 8. Vinculación con GitHub y subida inicial (`push`)

Tras crear el repositorio remoto `practica-git` en GitHub, se vinculó la dirección remota `origin` al repositorio local, se confirmó la rama principal `master` y se subieron todos los commits locales a la nube utilizando `git push -u origin master`.

```bash
git remote add origin https://github.com/Sunny3k16/practica-git.git
git remote -v
git branch -M master
git push -u origin master
```

**Resultado obtenido:**

```text
origin  https://github.com/Sunny3k16/practica-git.git (fetch)
origin  https://github.com/Sunny3k16/practica-git.git (push)
To https://github.com/Sunny3k16/practica-git.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
```

![Práctica 1 - Paso 7 y 8: Vinculación y push inicial](./6.png)
![Práctica 1 - Paso 7 y 8: Vinculación y push inicial](./6.1.png)
![Práctica 1 - Paso 7 y 8: Vinculación y push inicial](./6.2.png)

---

## Desarrollo — Práctica 2: Ramas y Pull Request

### Paso 1 y 2. Actualización del repositorio y creación de rama

Continuando sobre el mismo directorio `practica-git`, se verificó que la rama principal `master` estuviera sincronizada con el repositorio remoto mediante `git pull`. Posteriormente, se creó y activó una nueva rama de trabajo llamada `agrega-seccion-metas` utilizando `git switch -c`, confirmando la rama activa con `git branch`.

```bash
cd practica-git
git switch master
git pull
git switch -c agrega-seccion-metas
git branch
```

**Resultado obtenido:**

```text
Already up to date.
Switched to a new branch 'agrega-seccion-metas'
* agrega-seccion-metas
  master
```

![Práctica 2 - Paso 1 y 2: Creación de rama](./1a.png)

---

### Paso 3 y 4. Edición de archivos, commit y comprobación de aislamiento

Ubicados dentro de la rama `agrega-seccion-metas`, se añadió una nueva sección titulada "Metas" al archivo `README.md`. Se inspeccionó el estado del área de trabajo con `git status` y las diferencias línea por línea mediante `git diff`. Después, se confirmaron los cambios en la rama. Para comprobar el aislamiento entre ramas, se alternó entre `master` y `agrega-seccion-metas`, verificando que el contenido modificado existiera únicamente en la rama secundaria.

```bash
echo "" >> README.md
echo "## Metas" >> README.md
echo "- Dominar los comandos básicos de Git" >> README.md
echo "- Colaborar en un proyecto de GitHub" >> README.md
git status
git diff
git add README.md
git commit -m "Agrega sección de metas al README"
git switch master
cat README.md
git switch agrega-seccion-metas
cat README.md
```

**Resultado obtenido:**

```text
[agrega-seccion-metas ...] Agrega sección de metas al README
 1 file changed, 4 insertions(+)
```

![Práctica 2 - Paso 3 y 4: Commit y aislamiento de ramas](./2a.png)
![Práctica 2 - Paso 3 y 4: Commit y aislamiento de ramas](./2.1a.png)


---

### Paso 5, 6 y 7. Subida de rama, Pull Request y fusión (`Merge`) en GitHub

Se subió la rama `agrega-seccion-metas` al repositorio remoto en GitHub mediante `git push -u origin`. En la interfaz web de GitHub, se utilizó la opción *Compare & pull request* para solicitar la integración de `agrega-seccion-metas` hacia `master`. Tras revisar las líneas añadidas en la pestaña *Files changed*, se ejecutó la fusión (*Merge pull request* → *Confirm merge*) y se eliminó la rama remota para mantener limpio el repositorio.

```bash
git push -u origin agrega-seccion-metas
```

**Resultado obtenido:**

```text
To https://github.com/Sunny3k16/practica-git.git
 * [new branch]      agrega-seccion-metas -> agrega-seccion-metas
branch 'agrega-seccion-metas' set up to track 'origin/agrega-seccion-metas'.
```

![Práctica 2 - Paso 5, 6 y 7: Pull Request y Merge en GitHub](./3a.png)

---

### Paso 8. Sincronización local y limpieza de rama

Con los cambios ya integrados en la nube, se regresó a la rama `master` en la terminal local y se descargó la actualización mediante `git pull`. Se verificó con `git log --oneline` que el commit de la sección de metas formara parte del historial principal y se procedió a eliminar la rama local `agrega-seccion-metas` utilizando `git branch -d`.

```bash
git switch master
git pull
git log --oneline
git branch -d agrega-seccion-metas
```

**Resultado obtenido:**

```text
Updating ...
Fast-forward
 README.md | 4 ++++
 1 file changed, 4 insertions(+)
Deleted branch agrega-seccion-metas (was ...).
```

![Práctica 2 - Paso 8: Sincronización y limpieza local](./4a.png)
![Práctica 2 - Paso 8: Sincronización y limpieza local](./4.1a.png)
![Práctica 2 - Paso 8: Sincronización y limpieza local](./4.2a.png)

---

### Paso 9. Práctica de reversión de errores (`restore` y `revert`)

Se simularon dos escenarios de error sobre el archivo `pendientes.md`:

1. **Descarte antes del commit (Opción A):** Se introdujo una línea errónea en el directorio de trabajo y se descartó antes de ser confirmada utilizando `git restore`, devolviendo el archivo a su último estado confirmado.
2. **Reversión después del commit (Opción B):** Se volvió a introducir texto erróneo, se registró en un commit y posteriormente se deshizo de manera segura con `git revert HEAD`, generando un nuevo commit inverso que conserva la trazabilidad en el historial. Finalmente, se subieron los cambios a GitHub con `git push`.

```bash
# Opción A: Descartar cambio sin commit
echo "TEXTO EQUIVOCADO" >> pendientes.md
git status
git restore pendientes.md
git status
```

**Resultado obtenido:**

![Práctica 2 - Paso 9: Reversión de errores](./5a.png)

---

## Conclusiones

A través de la ejecución conjunta de las Prácticas 1 y 2 se consolidó el ciclo completo de gestión de código con Git y GitHub. En una primera etapa se comprendió la arquitectura básica de un repositorio local (directorio de trabajo, *staging area* y repositorio) y su sincronización inicial con la nube. Posteriormente, la implementación de ramas y *Pull Requests* demostró cómo aislar nuevas funcionalidades para revisarlas e integrarlas sin poner en riesgo la estabilidad de la rama principal `master`. Finalmente, la práctica con `git restore` y `git revert` evidenció que el control de versiones no solo guarda el progreso, sino que proporciona herramientas seguras para corregir equivocaciones manteniendo intacta la trazabilidad del proyecto.

---

## Anexo: Investigación de términos y herramientas

* **Repositorio (`.git`):** Directorio oculto donde Git almacena toda la base de datos de objetos, el historial de commits, las ramas y la configuración del proyecto.
* **Staging Area (Área de preparación):** Zona intermedia donde se agrupan y preparan los cambios específicos (`git add`) antes de confirmarlos definitivamente en el historial (`git commit`).
* **Commit:** Instantánea (*snapshot*) inmutable del estado de los archivos preparados en un momento dado, identificada por un código hash SHA-1 único.
* **Rama (*Branch*):** Apuntador móvil ligero hacia un commit específico que permite bifurcar la línea principal de desarrollo para trabajar de manera aislada.
* **`git switch`:** Comando moderno de Git diseñado para cambiar entre ramas existentes o crear y activar una nueva (`git switch -c`), separando esta tarea del comando tradicional `git checkout`.
* **`git diff`:** Utilidad que muestra las diferencias exactas línea por línea entre el directorio de trabajo, el *staging area* y los commits anteriores.
* **Pull Request (PR):** Mecanismo colaborativo de GitHub que permite solicitar la integración de los cambios de una rama hacia otra, habilitando la revisión de código y discusión previa.
* **Merge (Fusión):** Operación que integra el historial y los cambios de una rama secundaria dentro de una rama destino (por ejemplo, hacia `master`).
* **`git restore`:** Comando utilizado para descartar modificaciones locales no confirmadas o retirar archivos del *staging area*, devolviéndolos al estado del último commit.
* **`git revert`:** Comando seguro para deshacer commits ya publicados en repositorios compartidos; en lugar de borrar el historial, crea un nuevo commit con los cambios inversos.
* **`git pull`:** Comando compuesto que descarga los cambios del repositorio remoto (`git fetch`) y los fusiona automáticamente en la rama local actual (`git merge`).

---

## Enlace al repositorio de GitHub

* **Repositorio:** <https://github.com/Sunny3k16/practica-git>
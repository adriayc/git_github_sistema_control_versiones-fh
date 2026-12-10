GIT - FUNDAMENTOS

* Inicializando
    - Tasks:
        + Primeros pasos con git
            * Mostrar la version
                ```sh
                $ git --version
                $ git -v
                ```
            * Mostrar la ayuda o documentación
                ```sh
                # Muestra la ayuda de todos los comandos
                $ git help

                # Mostrar la ayuda de un comando específico
                $ git --help commit
                ## Tecla q: para salir
                ``` 
            * Configurar el nombre y email
                ```sh
                $ git config --global user.name "Adriano Ayala"
                $ git config --global user.email "adriano@mail.com"
                ```
            * Mostrar todas las configuraciones
                ```sh
                $ git config --list
                ```
            * Establecer el editor de texto
                ```sh
                $ git config --global core.editor "nano"
                $ git config --global core.editor "vi"
                $ git config --global core.editor "code --wait" # VSCode
                ```
            * Ingresar al editor de texto
                ```sh
                $ git config --global -e
                ## nano: 
                ### CTRL + s - Guardar
                ### CTRL + x - Salir
                ## vi:
                ### * i - insertar texto antes del cursor
                ### * a - insertar texto después del cursor
                ### * h, j, k, l: izquierda, abajo, arriba, derecha
                ### * x - borrar el carácter bajo el cursor
                ### * dd - borrar la línea completa
                ### * ESC + :wq! - guardar y salir (forzado)
                ```
        + Nuestro primer repositorio
            * Descargar y copiar el repositorio `01-evil-plan-01`
            * Navegar dentro del repositorio
                - Inicializar el repositorio
                    ```sh
                    $ git init
                    ```
                - Renombrar la rama actual
                    ```sh
                    $ git branch -M main
                    ```
                - Configurar la rama por defecto
                    ```sh
                    $ git config --global init.defaultBranch main
                    ```
                - Muestra el estado actual del directorio de trabajo y área de staging
                    ```sh
                    $ git status
                    ```
                - Agregar los archivos al área de staging
                    ```sh
                    $ git add index.html
                    ```
                - Muestra el estado actual del directorio de trabajo y área de staging
                    ```sh
                    $ git status
                    ```
                - Remover o quitar del área de staging
                    ```sh
                    # Usando reset
                    $ git reset index.html

                    # Usando restore                
                    $ git restore --staged index.html       # Recomendado!!!
                    ```
        + Flujo normal en git
            * Muestra el estado actual del directorio de trabajo y área de staging
                ```sh
                $ git status
                ```
            * Agregar todos los archivos
                ```sh
                $ git add .
                ```
            * Remove o quitar todos del área de staging
                ```sh
                $ git reset
                ````
            * Remover o quitar un archivo del área de staging
                ```sh
                $ git restore --staged index.html       # Recomendado!!!
                ```
            * Agregar todos los archivos
                ```sh
                $ git add .
                ```
            * Regitrar los cambios en el repositorio
                ```sh
                $ git commit -m "Initial commit - Primer commit"
                ```
            * Muestra el estado actual del directorio de trabajo y área de staging
                ```sh
                $ git status
                ```
        +  ¿Qué hace git por nosotros en estos momentos?
            * Borrar por error algunas líneas de código del repositorio!!!.
            * Descartar cambios locales no confirmados
                ```sh
                # Descartar todos los cambios
                $ git restore .

                # Descartar los cambios de una archivo especifico
                $ git restore index.html
                ```
            * Descartar todos los cambios no guardados (no confirmados) [No se recomienda su uso!!!]
                ```sh
                $ git checkout -- .
                ```
        + Tarea: Proyecto Omega
            * Modificar lineas de código:
                1. Modificar las coordenadas de la línea 24 del archivo `script.js`.
                2. Modificar el texto de la línea 6 del archivo `index.html`.
            * Muestra el estado actual del directorio de trabajo y área de staging
                ```sh
                $ git status
                ```
            * Agregar todos los cambios al staging
                ```sh
                $ git add .
                ```
            * Registrar los cambios en el repositorio
                ```sh
                $ git commit -m "chore: Cambiar las coordenadas y el título"
                ```
            * Modificar algunas líneas de código por error!!!
            * Remover o quitar del área de staging
                ```sh
                # Restaurar de todos los archivos
                $ git restore .

                # Restaurar de una archivo específico
                $ git restore script.js
                ```
        + Git Log: ver historial de cambios
            * Crear y agregar contenido al archivo `README.md`.
            * Muestra el estado actual del directorio de trabajo y área de staging
                ```sh
                $ git status

                # Proporciona el resultado en formato corto
                $ git status -s
                ```
            * Agregar y registrar los cambios por medio de `Source Control` de VSCode.
                1. Agrear los cambios «+».
                2. Mensaje: chore: `Agregar una descripción en el archivo README` y click 'Commit'.
            * Mostrar el historial de cambios
                ```sh
                $ git log

                # Formato largo
                $ git log -p

                # Historial de confirmaciones (commits) con estadisticas de los archivos modificados
                $ git log --stat

                # De los últimos dos cambios
                $ git log -2

                # De hace 2 semanas
                $ git log --since="2 weeks ago"

                # De un usuario particular
                $ git log --author='Adriano'

                # A partir de un termino de busqueda
                $ git log --grep="chore"

                # Formato corto
                $ git log --oneline
                ```
        + Creando alias para nuestros comandos
            * Modifcar algunas líneas de código del respositorio.
            * Muestra el estado actual del directorio de trabajo y área de staging
                ```sh
                $ git status --short
                ```
            * Crear un alias del `git status -s`
                ```sh
                $ git config --global alias.s "status s"
                ```
            * Mostrar el estado en formato corto (con alias)
                ```sh
                $ git s
                ```
            * Actualizar el alias
                ```sh
                $ git config --global -e
                ## [alias]
                ##          s = status -sb      // Agregamos `b` para mostrar la información de las ramas
                ## CTRL + s y CTRL + x
                ```
            * Mostrar el estado en formato corto y la información de ramas (con alias)
                ```sh
                $ git s
                ```
            * Crear un alias del `git log --oneline --graph --all --decorate`
                ```sh
                $ git config --global alias.lg "log --oneline --graph --all --decorate"
                ```
            * Mostrar el historial de cambios con formato corto, representación gráfica, todas las referencias y indicadores visuales (con alias)
                ```sh
                $ git lg
                ```
            * Actualiar los alias
                ```sh
                $ git config --global -e
                ## [alias]
                ##     ...
                ##      lgf = log --pretty=format:'%h - %an, %ar: %s'
                ## CTRL + s y CTRL + x
                ```
            * Mostrar el historial de cambios con el hash, author, cuando se modifico y mensaje del commit (con alias)
                ```sh
                $ git lgf
                ```
            
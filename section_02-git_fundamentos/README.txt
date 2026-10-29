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
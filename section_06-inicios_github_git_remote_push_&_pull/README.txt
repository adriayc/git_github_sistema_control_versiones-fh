INICIOS EN GITHUB, GIT REMORE, PUSH & PULL

* Inicializando
    - Tasks:
        + GitHub: Introducción al flujo de Trabajos
        + GitHub: Creación de cuenta
            * Sign up/Sign in en GitHub (URL: https://github.com/)
            * Abrir el text editor de las configuraciones
                ```sh
                $ git config --global -e
                ```
            * Vincular Git con GitHub
                - Configurar tu identidad Git.
                    ```sh
                    $ git config --global user.name "<YOUR_NAME>"
                    $ git config --global user.email "<YOUR_EMAIL>"
                    ```
                - Autentícarte en GitHub.
                    + SSH Keys (Passwordless & Secure)
                        1. Generar un par de claves.
                            ```sh
                            $ ssh-keygen -t ed25519 -C "YOUR_GITHUB_EMAIL"
                            ```
                        2. Copiar tu clave pública.
                            ```sh
                            cat ~/.ssh/id_ed25519.pub
                            ```
                        3. Agregar la key a GitHub (Settings > SSH and GPG keys > 'New SSH key').
                        4 Probar la conexión.
                            ```sh
                            $ ssh -T git@github.com
                            ```
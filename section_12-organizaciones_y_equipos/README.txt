ORGANIZACIONES Y EQUIPOS

* Inicializando
    - Tasks:
        + Creando una organización
            * Crear un nueva organización (GITHUB > Click '+' | 'New Organization' > Free | 'Create a free organization')
                > Set up your organization
                    > Organization name*: legion-del-mal
                    > Contact email*: {{CONTACT-EMAIL}}
                    > This organization belongs to: 
                        [TRUE] My Personal account
                    [TRUE] I hereby accept the Terms of Service. For more...
                    Cick 'Next'
                > Welcome to legion-del-mal
                    > Add organization members
                        Search by username, full name or email address: ...
                    Click 'Complete setup' | 'Skip this step'
            * NOTA: Los miembros agregados a la organizacion pueden aceptar/rechazar la invitación!!!
        + Tranferir repositorios a la organización
            * Selecionar una repositorio a Tranferir
                - Transferencia de propiedad (REPOSITORY > Settings > General > Transfer ownership | Click 'Transfer')
                    > Tranfer repository: ....
                        > New owner*:
                            [TRUE] Select one of my organization
                                Choose an owner: {{ ORGANIZACIONES-NAME }}
                        > Respository name*: {{ REPOSITORY-NAME }}
                        > Type {{OWNER/RESPOSITORY-NAME}} to confirm.*: {{OWNER/RESPOSITORY-NAME}}
                        Click 'I understand, transfer this repository.'
            * Ir a la Organization para verificar la transferencia del repositorio (Home > Switch organizacion dashbord)
                - Seleccionar la organizacion (Click "Browser organizacion's repositories")
            * NOTA: Si desea nuevamente el repositorio puede ser transferido a otra organizacion o owner!!!
        + GitHub Teams - Equipos de trabajo
            * Crear un nuevo team en la organizacion (ORGANIZATION > Teams > Click 'New team')
                > Create  new team
                    > Team name: Frontend
                    > Description: ...              # Optinal
                    > Team visible: Visible
                    > Team notifications: Enabled
                    Click 'Create team'
            * Agregar miembros al team (ORGANIZATION > Teams > Select team > Click 'Add a member')
                > Add member to {{TEAM-NAME}}
                    > Search by username, full name or email address: ....
                    Click 'Invite'
            * Crear otro nuevo team en la organizacion (ORGANIZATION > Teams > Click 'New team')
                > Create  new team
                    > Team name: Backend
                    > Description: ...              # Optinal
                    > Team visible: Visible
                    > Team notifications: Enabled
                    Click 'Create team'
            * Crear un sub team dentro del team `Backend` ({{TEAM-NAME}} > Teams > Click 'Add a team')
                > Add a team to Backend
                    > Search by team name or create a new team: NodeJS              # Crea uno nuevo si no existe
            * Crear un sub team `NestJS` dentro del team `Backend` ({{TEAM-NAME}} > Teams > Click 'Add a team')
            * Crear otro nuevo team `Q&A` en la organizacion (ORGANIZATION > Teams > Click 'New team')
            * Agregar repositorios al team `Backend` (ORGANIZATION > Teams > Select {{TEAM-NAME}} > Repositories > Click 'Add repository')
                > Add repository to {{TEAM-NAME}}
                    > Search by repository name ... {{REPOSITORY-NAME}}
                    Click 'Add repository to team'
            * Modicar el role al repositorio para el acceso de los miembros ({{TEAM-NAME}} > Respositories > Change 'Role')
                > {{REPOSITORY-NAME}}                   Role: Triage                # Selecionar el role
        
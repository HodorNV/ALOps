```yaml
    - task: ALOpsDockerStart@3
      displayName: 'ALOps Docker Start'
      inputs:
        fixed_tag:                            # Fixed container label. When set, the container is tagged with this value instead of the build ID. Enables container reuse across builds. $(fixed_tag) $(fixed_tag) $(fixed_tag)
        ignore_no_container_warning: true     # Suppress the warning when no existing container is found for reuse. $(ignore_no_container_warning) $(ignore_no_container_warning) $(ignore_no_container_warning)
        docker_image:                         # Full Docker image name including tag, for example mcr.microsoft.com/businesscentral:ltsc2022. Leave empty to use the default BC sandbox image. $(docker_image) $(docker_image) $(docker_image)
        docker_pull: true                     # Pull the Docker image before creating the container. Disable to use a locally cached image. $(docker_pull) $(docker_pull) $(docker_pull)
        accept_image_eula: true               # Accept the End User License Agreement for the Business Central Docker image. $(accept_image_eula) $(accept_image_eula) $(accept_image_eula)
        accept_image_outdated: true           # Accept an outdated Docker image without failing the task. $(accept_image_outdated) $(accept_image_outdated) $(accept_image_outdated)
        container_restart: no                 # Docker restart policy for the container. $(container_restart) $(container_restart) $(container_restart)
        memory_gb: -1                         # Memory limit in GB for the container. Set to -1 for no limit. $(memory_gb) $(memory_gb) $(memory_gb)
        docker_parameters:                    # Additional parameters passed to docker create. One parameter per line. $(docker_parameters) $(docker_parameters) $(docker_parameters)
        enable_symbol_loading: false          # Enable symbol loading in the Business Central server instance. $(enable_symbol_loading) $(enable_symbol_loading) $(enable_symbol_loading)
        enable_api_services: false            # Enable API services in the Business Central server instance. $(enable_api_services) $(enable_api_services) $(enable_api_services)
        multitenant: false                    # Configure the Business Central server instance for multitenancy. $(multitenant) $(multitenant) $(multitenant)
        docker_authentication: None           # Authentication method for the Docker registry. $(docker_authentication) $(docker_authentication) $(docker_authentication)
        docker_username:                      # Username for Docker registry authentication. $(docker_username) $(docker_username) $(docker_username)
        docker_password:                      # Password for Docker registry authentication. Store this in a pipeline secret variable. $(docker_password) $(docker_password) $(docker_password)
        docker_registry:                      # Docker registry URL. When empty, the registry is derived from the image name. $(docker_registry) $(docker_registry) $(docker_registry)
        sql_server:                           # External SQL Server hostname. Leave empty to use the container's built-in SQL instance. $(sql_server) $(sql_server) $(sql_server)
        sql_server_instance:                  # SQL Server named instance. $(sql_server_instance) $(sql_server_instance) $(sql_server_instance)
        sql_database:                         # SQL database name to use for the Business Central service tier. $(sql_database) $(sql_database) $(sql_database)
        sql_database_user:                    # SQL Server authentication username. $(sql_database_user) $(sql_database_user) $(sql_database_user)
        sql_database_user_password:           # SQL Server authentication password. Store this in a pipeline secret variable. $(sql_database_user_password) $(sql_database_user_password) $(sql_database_user_password)
        sql_backup_file:                      # Path to a .bak file to restore into the container's SQL instance. $(sql_backup_file) $(sql_backup_file) $(sql_backup_file)
        licensefile:                          # Path to a Business Central license file (.flf or .bclicense) to import into the container. $(licensefile) $(licensefile) $(licensefile)
        encryption_key:                       # Path to an encryption key file to import into the container. $(encryption_key) $(encryption_key) $(encryption_key)
        taskscheduler: Keep                   # Configure the BC task scheduler. Keep preserves the default, Enable starts it, Disable stops it. $(taskscheduler) $(taskscheduler) $(taskscheduler)
        keyvault_pfxfile:                     # PFX certificate, with its private key, of the Azure AD app that reads Key Vault secrets: an absolute path, a path relative to the workspace, or a URL (a SAS token is never logged). It is imported into `LocalMachine\My` of the container and the service tier is configured with its thumbprint. A new container gets it through `C:\Run\my\7de12f67-010d-4bbe-ac2c-11bcb663a8cf.ps1` at its first start; a reused container is updated in place and its service tier restarts only when a setting changed. $(keyvault_pfxfile) $(keyvault_pfxfile) $(keyvault_pfxfile)
        keyvault_pfxpassword:                 # Password for the PFX certificate. Store this in a pipeline secret variable. $(keyvault_pfxpassword) $(keyvault_pfxpassword) $(keyvault_pfxpassword)
        keyvault_clientid:                    # Application (client) ID of the Azure AD app that reads Key Vault secrets (`AzureKeyVaultClientId`). Required when `keyvault_pfxfile` is set. $(keyvault_clientid) $(keyvault_clientid) $(keyvault_clientid)
        keyvault_publisher_validation: false  # Sets `AzureKeyVaultAppSecretsPublisherValidationEnabled`. When enabled, an extension can only read the key vault when its publisher is listed in the vault's `AllowedPublishers` secret. $(keyvault_publisher_validation) $(keyvault_publisher_validation) $(keyvault_publisher_validation)
        install_addins: true                  # Copy add-in DLLs from the repository into the container's `Service\Add-ins` folder. Each source folder becomes its own folder under `Add-ins` (a second folder with the same name gets a `_2` suffix); DLLs in the scan root go straight into `Add-ins`. A DLL that cannot be copied fails the step. $(install_addins) $(install_addins) $(install_addins)
        addins_path:                          # Folder that is scanned (recursively) for add-in DLLs. Empty: the sources folder (workspace). $(addins_path) $(addins_path) $(addins_path)
        addins_exclude: .alcops
.alpackages
.ALOPSCache
.git
bin
obj
node_modules
*Cop.dll
ALCops.*.dll
Microsoft.Dynamics.Nav.*.dll# DLLs that are not add-ins, separated by new lines, commas or spaces. An entry ending in `.dll` is a file name pattern (wildcards allowed); any other entry is a folder name pattern that skips every DLL below a folder with that name. The default skips code analyzers (`.alcops`, `*Cop.dll`, `ALCops.*.dll`, `Microsoft.Dynamics.Nav.*.dll`) and build, package and tool folders. Set it to empty to copy every DLL. $(addins_exclude) $(addins_exclude) $(addins_exclude)
```


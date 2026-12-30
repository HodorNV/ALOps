```yaml
    - task: ALOpsAppSign@3
      displayName: 'ALOps App Sign'
      inputs:
        signmethod: PFX                       # Signing method: PFX for file-based certificate signing, HSM for hardware security module signing (Azure Key Vault or Trusted Signing). $(signmethod) $(signmethod) $(signmethod)
        usedocker: false                      # Run signing inside a Docker container. The app and PFX are copied into the container, signed, and copied back. $(usedocker) $(usedocker) $(usedocker)
        fixed_tag:                            # Fixed container label. When set, uses this value to locate the Docker container instead of the build ID. $(fixed_tag) $(fixed_tag) $(fixed_tag)
        timestamp_uri:                        # Time-stamping authority URL, or a comma or newline separated list tried in order. Empty: http://timestamp.digicert.com, then http://timestamp.sectigo.com. Each server gets 3 attempts (2 retries with a growing pause) before the next one is tried; the log names the server that worked. $(timestamp_uri) $(timestamp_uri) $(timestamp_uri)
        timestamp_fallback_uris:              # Timestamp servers tried after timestamp_uri fails, comma or newline separated. Empty: http://timestamp.digicert.com and http://timestamp.sectigo.com (servers already listed are skipped). Set to `none` to use only timestamp_uri. $(timestamp_fallback_uris) $(timestamp_fallback_uris) $(timestamp_fallback_uris)
        sign_tool_version: 0.9.1-beta.25379.1 # Version of the `sign` dotnet tool used for HSM signing (Key Vault, Trusted Signing). It is installed once per version into the agent tool cache (ALOps.SignTool/<version>), without changing global tools or NuGet sources. Needs the .NET SDK on the agent. $(sign_tool_version) $(sign_tool_version) $(sign_tool_version)
        hsmmethod: KEYVAULT                   # HSM signing method: KEYVAULT for Azure Key Vault, TRUSTED for Azure Trusted Signing. $(hsmmethod) $(hsmmethod) $(hsmmethod)
        hsm_description:                      # Description text embedded in the digital signature. $(hsm_description) $(hsm_description) $(hsm_description)
        hsm_description_url:                  # URL embedded in the digital signature description. $(hsm_description_url) $(hsm_description_url) $(hsm_description_url)
        hsm_digestalgorithm: sha256           # Hash algorithm for digest and timestamp. Default: sha256. $(hsm_digestalgorithm) $(hsm_digestalgorithm) $(hsm_digestalgorithm)
        batchsigncompiledapps: false          # Sign the apps from the ALOPS_COMPILE_ARTIFACT_ARRAY variable (set by ALOpsAppCompiler) whose file name matches nav_artifact_app_filter, e.g. the app but not its test app. $(batchsigncompiledapps) $(batchsigncompiledapps) $(batchsigncompiledapps)
        artifact_path:                        # Path to the folder containing .app files to sign. Leave empty to scan the workspace directory. $(artifact_path) $(artifact_path) $(artifact_path)
        nav_artifact_app_filter: *.app        # Glob filter on the file name of the .app files to sign. Also applies in batch mode (batchsigncompiledapps). $(nav_artifact_app_filter) $(nav_artifact_app_filter) $(nav_artifact_app_filter)
        publish_artifact: true                # Upload signed .app files as build artifacts. $(publish_artifact) $(publish_artifact) $(publish_artifact)
        pfx_path:                             # Path or URL to the PFX certificate file. If a URL is provided, the file is downloaded automatically. $(pfx_path) $(pfx_path) $(pfx_path)
        pfx_password:                         # Password for the PFX certificate. Store this in a pipeline secret variable. $(pfx_password) $(pfx_password) $(pfx_password)
        hsm_signing_endpoint:                 # Azure Trusted Signing endpoint URL. $(hsm_signing_endpoint) $(hsm_signing_endpoint) $(hsm_signing_endpoint)
        hsm_signing_account:                  # Azure Trusted Signing account name. $(hsm_signing_account) $(hsm_signing_account) $(hsm_signing_account)
        hsm_trusted_certificateprofile:       # Certificate profile name for Azure Trusted Signing. $(hsm_trusted_certificateprofile) $(hsm_trusted_certificateprofile) $(hsm_trusted_certificateprofile)
        hsm_keyvault_name:                    # Azure Key Vault name (just the name, not the full URL). $(hsm_keyvault_name) $(hsm_keyvault_name) $(hsm_keyvault_name)
        hsm_keyvault_certificate_name:        # Certificate name in the Azure Key Vault. $(hsm_keyvault_certificate_name) $(hsm_keyvault_certificate_name) $(hsm_keyvault_certificate_name)
        hsm_tenantid:                         # Entra ID tenant ID of the service principal. All three of hsm_tenantid, hsm_clientid and hsm_client_secret set: service principal. All three empty: managed identity or the agent's default Azure credentials. Only some of them set fails the task. Used by Key Vault and Trusted Signing. $(hsm_tenantid) $(hsm_tenantid) $(hsm_tenantid)
        hsm_clientid:                         # Application (client) ID of the service principal. All three of hsm_tenantid, hsm_clientid and hsm_client_secret set: service principal. All three empty: managed identity or the agent's default Azure credentials. Only some of them set fails the task. Used by Key Vault and Trusted Signing. $(hsm_clientid) $(hsm_clientid) $(hsm_clientid)
        hsm_client_secret:                    # Client secret of the service principal; store it in a secret variable. All three of hsm_tenantid, hsm_clientid and hsm_client_secret set: service principal. All three empty: managed identity or the agent's default Azure credentials. Only some of them set fails the task. Used by Key Vault and Trusted Signing. $(hsm_client_secret) $(hsm_client_secret) $(hsm_client_secret)
```


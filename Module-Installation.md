## How to install module

 1. Download zip file to the computer that will run the module
 2. Unzip and rename folder that holds files from `PSHealth-Master` to `PSADHealth`
 3. Place renamed folder in the appropriate PowerShell folder on computer
    
    ```
    C:\Program Files (x86)\WindowsPowerShell\Modules 
    C:\Program Files\WindowsPowerShell\Modules
    C:\Users\%username%\Documents\WindowsPowerShell\Modules
    ```

 4. Import Module
    `Import-Module PSADHealth`

 5. Verify Module is loaded
    `get-command -module PSADHealth`

 6. Run `Get-ADConfig` to see the default values included in module config JSON.

 7. Run `Set-PSADHealthConfig` to change/specify the values you want to use

 8. Verify the values you set are loaded.
   `Get-ADConfig -ConfigurationFile c:\users\%username%\adconfig.json`

9. Configure scheduled Tasks or Scheduled Jobs to run the tests at intervals you choose. 

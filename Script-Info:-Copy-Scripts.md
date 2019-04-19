### SYNOPSIS
    A quick way to push updated scripts.

    
### DESCRIPTION
  This script was designed to push updated versions of these scripts out to tool servers in multiple domains.

 
### Script Type:
  One author was running this tool set in 10 Domains.  When an update was made to an individual script, this was used to push the new version out to shares on all the separate tool servers.  The shares had permissions set to a Domain Local group containing authorized accounts from a Trusted Domain.  Alternatively, this can be modified to collect, and pass the required credentials.  

Note - This was tested across multiple forests, and one-way trusts.  
Note - Only a subset of examples of the scripts to push are included, and if using as a module, the paths will need to be changed.

As this was converted to a Module, simply updating the module may be the preferred method for updating.


### Connection type:
    PowerShell Copy-Files


### Automatic repair option:
    N/A


### EventID Definitions:
    N/A


### Alert Cleared Notice
    N/A


### Currently Configured Output Options:
    N/A


### NOTES
    Authors: Greg Onstot

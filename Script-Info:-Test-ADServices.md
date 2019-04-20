### SYNOPSIS
  This script will remotely connect to your DCs and validate Critical Service Status. 

    
### DESCRIPTION
  This service will connect to each DC and validate that the listed critical services are running.  

 
### Script Type:
  This script runs from a source server and connects to each DC, and validates service status.  Remove services from this list if they are NOT running on your DCs (for example, DNS and/or DHCP if they are running on other systems).
If any services are not running an alert will be generated.


### Connection type:
    PowerShell ActiveDirectory Module


### Automatic repair option:
    TBD


### EventID Definitions:
    TBD


### Alert Cleared Notice
    TBD


### Currently Configured Output Options:
    Email


### NOTES
    Authors:  Mike Kanakos

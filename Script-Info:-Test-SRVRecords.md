### SYNOPSIS
    This script will validate required SRV records have been registered on MS DNS servers.

    
### DESCRIPTION
  Using Get-DnsServerResourceRecord this Script will lookup the required DNS SRV records.

 
### Script Type:
  This script runs from a source server and validates DNS entries for each Domain Controller. If the DNS SRV records do not exist, an alert will be generated.


### Connection type:
    PowerShell ActiveDirectory Module


### Automatic repair option:
    N/A


### EventID Definitions:
    TBD


### Alert Cleared Notice
    TBD


### Currently Configured Output Options:
    Email


### NOTES
    Authors:  Mike Kanakos

### SYNOPSIS
    Monitor Disk Space on DCs
    
### DESCRIPTION
  This script will enumerate the disks on your DCs and calculate the free space.  If the free space is lower than the defined limit, an alert will be generated.

 
### Script Type:
  This script runs from a source server, determines the list of DCs in the domain and runs a remote WMI query for disk space.
  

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
    Authors: Mike Kanakos



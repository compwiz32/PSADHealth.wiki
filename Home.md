## Welcome to the PSADHealth wiki!

### What does this toolkit do?
This toolkit contains a number of monitors for validating the health of Active Directory. The toolkit consists of functions and scripts that will check specific areas of Active Directory that can be troublesome to keep an eye on with other tools. Each tool in the kit is meant to check a particular aspect of Active Directory and return a result.

**The goal is to have this tool run the various included tasks at regular intervals and alert you only when there is an issue.** These tools are designed to be run as scheduled tasks or scheduled jobs and send email alerts, chatbot updates, slack notifications, etc. You can send the results to the tool that works best for you!

These scripts are built by a group of individuals who recognized that the monitoring tools in their org's were either not able to perform these tests or the tools that could, were too expensive to purchase. They created their own tools and collaborated to make a toolkit of unique, yet useful functions to help them keep better tabs on their AD infrastructure.

----

## Required Service Account
To fully be able allow for the scripts to attempt repairs of issues found on the DCs, a Domain Admin level service account would need to be created for running the associated scheduled tasks.  
Alternatively, to run all the monitors, you could avoid making the account a Domain Admin by delegating read/write access to a location in SYSVOL, and to the default computers container. Additional access to attempt repairs could also be delegated.
Either way, our guidance would be to lock the usage of this service account to only the Tier0 systems.

## Which tools should you use
We understand that every environment is unique.  As such, you may not need all of the scripts included here.
Feel free to pick and choose what you want to be run.  Each tool is independent of the others.

## Functionality 
  All scripts have been tested for full functionality in multiple environments by the authors.
 That said, there is probably room for improvement in all of the scripts, and not all options have been enabled in each script/function.  See the TBD highlights in the WIKI for each script to see where we have identified these missing levels of configuration.  Most scripts could use better error handling as well.
 Please select any of these items and create a Pull Request to help improve this tool set.

## Style Guide
- Contact us to reserve an event ID range so there are no conflicts
- Include the following in your code

#
    <#
    .SYNOPSIS
    What it is
    
    .DESCRIPTION
    What it Does

    .EXAMPLE
    Example of how to use this

    .EXAMPLE
    More examples of how to use this
   
    .NOTES
    Authors: Your Name Here
    Version: 0.0.0
    Version Date: MM/DD/YYY
    
    
    EventID Definitions:

    17XX0 - Failure
    17XX1 - Beginning of test
    17XX2 - Testing individual systems
    17XX3 - End of test
    17XX4 - Alert Sent
    17XX5 - Automated Repair Attempted
    #>

## Welcome to the PSADHealth wiki!

### What does this toolkit do?
This toolkit contains a number of monitors for validating the health of Active Directory. The toolkit consists of functions and scripts that will check specific areas of Active Directory that can be troublesome to keep an eye on with other tools. Each tool in the kit is meant to check a particular aspect of Active Directory and return a result.

**The goal is to have this tool run the various included tasks at regular intervals and alert you only when there is an issue.** These tools are designed to be run as scheduled tasks or scheduled jobs and send email alerts, chatbot updates, slack notifications, etc. You can send the results to the tool that works best for you!

These scripts are built by a group of individuals who recognized that the monitoring tools in their org's were either not able to perform these tests or the tools that could, were too expensive to purchase. They created their own tools and collaborated to make a toolkit of unique, yet useful functions to help them keep better tabs on their AD infrastructure.


# 

We have provided some guidance as to the timing and configuration we believe would be a good baseline for many environments, however, be sure to review these settings and make sure they will work for you.

We believe that the configuration should be separate from the test code to provide maximum portability between multiple environments and protect code updates from overwriting your configuration.

Some of the concepts followed when creating these tools are listed below.

1. Identify the tests you want to automate:
    * Built-in commands parsed for output
    * Simple commands run against multiple systems (i.e. check systems are online with Ping)
    * Custom commands that read data
    * Custom commands that create and track data

2. Identify where the tests should run:
   * Run on a single server, reaching out to remote systems
   * Initiate on a single server, and spawn local jobs on remote systems

3. Identify timing for the tests to run:
   * Hourly, multiple-times a day, daily, weekly, etc.

4. Identify the Desired output level
   * Do you want to be notified if this fails a single time?
   * Do you want to be notified only if this fails for multiple runs?
   * Do you want to be notified when the failure no longer occurs?


5. Identify the alerting methods
   * Everything should write to the event log.
       * Alerts can be configured in Event Log management systems, in conjunction with alerts from the script.  For critical issues, multiple alerting methods can be configured to provide redundancy to make sure no alerts are missed.
       * Custom Event IDs and Providers are used for all alerts in this project.
   * Email Alerts
   * Slack Alerts
   * Toast Alerts
   * MS Teams Alerts
   * What can you Add?  Help add support for other options.


## Recommendations for running these tools
If you are familiar with the tiered access model you know that Domain Controllers are considered to be Tier0 systems.
Our guidance is to create a Tier0 Tool server, secure access to it as if it were another DC, and run these monitors from there.

If your environment is smaller and you don't have all your systems segregated into tiers, then our recommendation is to set up a server to run scheduled jobs/scheduled task from. Ideally, this server would only serve this function but we get it that not everyone can dedicate a server to just running batch jobs. The main point here is that these scripts are meant to run on a repeatable schedule day in and day out, day after day. You want to run these scripts on a server that isn't going to be interrupted with other functions or fighting for resources. 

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

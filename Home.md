### Welcome to the PSADHealth wiki!

This toolkit contains a number of monitors for validating health of Active Directory.
We have provided some guidance as to the timing, and configuration we believe would be a good baseline for many environments, however be sure to review these settings and make sure they will work for you.

We believe that the configuration should be separate from the test code to provide maximum portability between multiple environments, and protect code updates from overwriting your configuration.

Some of the concepts followed when creating these tools are listed below.

1.  Identify the tests you want to automate.
     These tests can be as simple, or complex as you would like to make them:
        * Built-in commands parsed for output.
        * Simple commands run against multiple systems (i.e. check systems are online with Ping).
        * Custom commands that read data.
        * Custom commands that create and track data.

2. Identify where the tests should run:
   * Run on a single server, reaching out to remote systems.
   * Initiate on a single server, and spawn local jobs on remote systems.

3. Identify timing for the tests to run:
   * Hourly, multiple-times a day, daily, weekly, etc.

4. Identify the Desired output level.
   * Do you want to be notified if this fails a single time?
   * Do you want to be notified only if this fails for multiple runs?
   * Do you want to be notified when the failure no longer occurs?


5. Identify the alerting methods.
   * Everything should write to the event log.
       * Alerts can be configured in Event Log management systems, in conjunction with alerts from the script.  For critical issues, multiple alerting methods can be configured to provide redundancy to make sure no alerts are missed.
       * Custom Event IDs and Providers are used for all alerts in this project.
   * Email Alerts
   * Slack Alerts
   * Toast Alerts
   * MS Teams Alerts
   * What can you Add?  Help add support for other options.



## Required Service Account

A **Domain Admin level service account** is needed for running the associated scheduled tasks so that the scripts would be able to attempt repairs of issues found on the DCs.

Alternatively, to run all the monitors, you could avoid making the account a Domain Admin by delegating read/write access to a location in SYSVOL, and to the default computers container. Additional access to attempt repairs could also be delegated. Either way, our guidance would be to lock the usage of this service account to only the Tier0 systems.
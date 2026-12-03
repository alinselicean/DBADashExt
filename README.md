# DBADashExt
## DBADash Extension - Alerting Project

> [!NOTE]
> **Project Archived / Discontinued**
>
> **DBADashExt** is no longer actively maintained. When this project was started in early 2023 (see [trimble-oss/dba-dash#516](https://github.com/trimble-oss/dba-dash/discussions/516)), [DBA Dash](https://github.com/trimble-oss/dba-dash) did not yet include a native alerting engine. Since then, DBA Dash has introduced a mature, built-in alerting and notification system that covers the core functionality this extension was designed to provide.
>
> This repository remains available for reference and historical purposes. For new deployments, please use the native alerting features in DBA Dash.

This is v0.2 of the DBADash Alerting Extenstion Project.

Please keep in mind that this is still wip and changes are most likely to occur. 

High level overview:
![image](https://user-images.githubusercontent.com/20295322/217355558-1e182939-8d08-440c-be3e-e3a13a994706.png)

You are free to download, change, modify the scripts here to better suit your needs. For now, this script is under no license.

With regards to the DBADash, full licensing terms can be found here: https://github.com/trimble-oss/dba-dash

Current development directions:
- add more alerts. To name a few: corruption, running queries (duration, critical waits, etc), DBs with no or old backups 
- currently, overriding alert defaults only works if alerts are targeted at specific tag names / tag values. There's a development direction to overcome this limitation and make overrides work all the time



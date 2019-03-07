# Get-CMHealthCheck

This function queries the Configuration Manager environment to export data files to a folder for separate processing.  Information is pulled from Configuration Manager, the SQL Server database instance, the Windows Server host(s), and all site systems in the hierarchy.

By default, the output folder is created under $env:USERPROFILE\Documents\.  Two folders are created by default:

* _Logs
* YYYY-MM-DD

Beneath the folder YYYY-MM-DD (ex. 2019-03-06) will be sub-folders for each site system.  For example...

* 2019-03-06\cm01.contoso.local

When the query process is complete, the Export-CMHealthCheck (or Export-CMHealthCheckHTML) function will refer to the site-system folder using the -ReportFolder parameter.
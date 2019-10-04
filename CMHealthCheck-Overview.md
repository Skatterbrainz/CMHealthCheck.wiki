# Overview

## Usage and Syntax

### Option 1 - Run on a Site System Server

1. Run Invoke-CMHealthCheck to gather and produce an HTML report

### Option 2 - Run on a Workstation (or non-Site System server)

1. Run Get-CMHealthCheck
2. Run Export-CMHealthCheck (or Export-CMHealthCheckHTML)

## Report Options

The *Invoke-CMHealthCheck* function exports to an HTML document.
The *Export-CMHealthCheck* function exports to Microsoft Word.
The *Export-CMHealthCheck* function exports to an HTML document.

## Outputs and Logging

The Get-CMHealthCheck and Invoke-CMHealthCheck functions both create folders under the Documents folder of the user session. Information is pulled from Configuration Manager, the SQL Server database instance, the Windows Server host(s), and all site systems in the hierarchy.

By default, the output folder is created under $env:USERPROFILE\Documents\.  Two folders are created by default:

* _Logs
* YYYY-MM-DD

Beneath the folder YYYY-MM-DD (ex. 2019-03-06) will be sub-folders for each site system.  For example...

* 2019-10-03\cm01.contoso.local

When the query process is complete, the Export-CMHealthCheck (or Export-CMHealthCheckHTML) function will refer to the site-system folder using the -ReportFolder parameter.

## More Information

* Refer to the [Docs](/Skatterbrainz/CMHealthCheck/tree/master/Docs) markdown documents or use the Get-Help function, to view detailed examples.

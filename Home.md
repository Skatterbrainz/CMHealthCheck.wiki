# Welcome to the CMHealthCheck wiki!

Configuration Manager Health-Check Reporting PowerShell Module

## Summary

CMHealthCheck is a PowerShell module which provides a few functions for collecting and reporting health and status information about a Configuration Manager site.

It began as a "fork", of sorts, from earlier work by Raphael Perez, which included pieces of other works by others as well.  As far as I'm aware, those who contributed to the beginning of this project are accredited in the module comments and documentation.  If I missed anyone, please let me know.

PowerShell modules require PowerShell version 4.0 or later.  This was tested mostly with Windows PowerShell 4.0 and 5.1.

## Installation and Usage

* Open a PowerShell console using "Run as administrator"

```powershell
Install-Module CMHealthCheck
Get-Command -Module CMHealthCheck
Get-Help Invoke-CMHealthCheck -Full
```

## Requirements

* The user must have FULL ADMINISTRATOR access to:
  * The ConfigMgr site (CAS or Primary)
  * The Windows Server hosts for all site systems
  * The SQL Server instance and database
* Host Operating System (where module is installed/used):
  * Minimum: Windows 7 or later, or Windows Server 2008 R2 or later with PowerShell 4.0 or later
  * Recommended: Windows 10 or Windows Server 2019
* For Export-CMHealthCheck (MS Word reports):
  * Minimum: Microsoft Office 2013 or later 
  * Recommended: Office 365 ProPlus or 2019

## Notes

* Previous versions of this module were tested with ConfigMgr 2012 R2, however, that was a long time ago.
* Same goes for Office 2013 and Windows 7, 8.1
* Refer to the markdown files under \Docs for syntax and examples.
* Recently-tested with the following environments:
   * ConfigMgr 1810, 1902, 1906, 1909
   * Windows Server 2012, 2012 R2, 2016, 2019
   * SQL Server 2012, 2016, 2017
   * Windows 10 - 1903
   * Office 2016, 2019, 365 ProPlus
   * Windows PowerShell 4.0, 5.1
* If you like it, please share with others.  If you hate it, tell me why so I can improve on it?
* Please submit bugs, comments, requests via the "Issues" link above.

## Removal and Cleanup

* To remove CMHealthCheck module and related files, use the ```Remove-Module``` or ```Uninstall-Module``` cmdlets.

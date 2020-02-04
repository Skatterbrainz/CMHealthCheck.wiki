If you are are working with a Configuration Manager host which does not have Internet connectivity, you can install the module on any Windows workstation which has PowerShell 4.0 or later (5.1 or later strongly recommended).

## Workstation vs. Server

If you cannot run CMHealthCheck from a workstation for some reason, and you must run it from your Primary Site Server (PS) or CAS, you can perform a manual installation.  Details for using ```Install-Script``` are available on [Microsoft Docs](https://docs.microsoft.com/en-us/powershell/scripting/gallery/how-to/working-with-packages/manual-download?view=powershell-7).

## Alternative: GitHub Download

To install the module and dependencies manually, can perform the following steps:

### Option 1

* Download and install the module **dbatools** ( [instructions](https://dbatools.io/download/) )
* Download the ZIP file from the GitHub repo for [CMHealthCheck](https://github.com/Skatterbrainz/CMHealthCheck).
* Create target folders on the server:
  * C:\Program Files\WindowsPowerShell\Modules\CMHealthCheck\x.x.x (replace x.x.x with current module version)
* Import the module to confirm results:
  ```powershell
  Import-Module CMHealthCheck
  ```


#RebootWorkerGroups.ps1

Contains the functions necessary to automate the reboot of worker groups in a XenApp 6.5 farm. This script will reboot worker groups without interrupting end users. The script disables logins on servers within a worker group, leaving some servers available to accept incoming connections, and waits for users to bleed off. Once there are no active ICA sessions, each server is rebooted.

###Usage
For more information see the help section of the RebootWorkerGroups function

In powershell, dot source the RebootWorkerGroups.ps1 file
```powershell
. .\RebootWorkerGroups.ps1
```
Run Get-Help against the RebootWorkerGroups function
```powershell
Get-Help RebootWorkerGroups
```

Here is a snippet of the help section
```powershell
<#
      .SYNOPSIS
        Reboots Xenapp servers within worker groups on a XenApp 6.5 farm.
    
    .DESCRIPTION
        Creates background jobs for each worker group in XenApp farm and runs them concurrently.
        For each worker group, script evaluates how many servers are alive and able to take users.
        Script will place servers in maintenance mode with the option "Prevent logons and reconnections until server reboot."
        Script will then check the servers every 15 minutes (by default) and re-evaluate their status.
        Once all users have vacated the server, it is rebooted and placed back into circulation.
        It is recommended that all servers in each worker group have logons set to either "Allow logons and reconnections" or "Prevent logons and reconnections until server reboot." before running this script.
        Reference the "RebootWorkerGroup" function for more details on actions preformed on each worker group.
    
    .PARAMETER wgNames
        A list of worker group names to reboot
        By default all worker groups are targeted.
    
    .PARAMETER excludeWorkerGroups
        A list of worker group names to exclude.
        You may not use this in conjunction with the wgNames parameter.
    
    .PARAMETER schTask
        Switch will disable the user confirmation prompt to enable script to be run as scheduled task without interruption
    
    .PARAMETER availableServers
        Specifies the number of servers to remain available in each worker group.
        By default if not specified, half the worker group will remain available.
    
    .PARAMETER loopDelay
        Specifies the number of seconds between delaying each loop
        Defaults to 900 seconds (15 minutes)
    
    .PARAMETER logFile
        Specifies directory of log file
        Defaults to directory where script is initialized in "Log.txt"
    
    .PARAMETER rebootComment
        Specifies optional reboot comment to supply when rebooting servers
    
    .EXAMPLE
        CitrixServerMaintenance -schTask
    
    .EXAMPLE
        CitrixServerMaintenance -excludeWorkerGroups "Production Worker Group"
    
    .EXAMPLE
        CitrixServerMaintenance -wgNames "Non Production Worker Group" -loopDelay 1800 -logFile "\\FolderShare\LogDirectory\CitrixRebootLogs.txt" -rebootComment "Rebooting server for scheduled maintenance"
    
    .NOTES
        Ensure this is run from a Zone Data Collector within the XenApp farm you wish to manage.
        This must be run with an account with the appropriate permissions to preform maintenance on the worker groups.
        Also, I am not responsible for breaking anything.  Test in a lab before implementing.
#>

```
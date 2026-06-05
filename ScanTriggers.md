Scan Triggers

ScanTriggers are used to execute WardenEvents from bioscan state changes.

Available scan trigger modes:

* OnScanActivated
* OnPlayerExitScan
* OnAllPlayersEnterScan
* OnAllPlayersInsideScan
* OnAllPlayersExitScan
* OnAllPlayersExitedScan
````
{
  "ID": "Test_Scan_Activated",
  "TriggerMode": "OnScanActivated",
  "Enabled": true,
  "Index": 0,
  "Cooldown": 1.0,
  "RequireAlivePlayers": true,
  "Events": []，
  "UsePlayerCountEvents": false, 
  "PlayerCountEvents": { 
  "1": [],
  "2": [],
  "3": [],
  "4": [] 
 }, 
  "UseTriggerCycleEvents": false,
  "TriggerCycleCount": 0,
  "TriggerCycleEvents": []
}
````

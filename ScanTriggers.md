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
  "ID": "scan_1_activated",
  "TriggerMode": "OnScanActivated",
  "Enabled": true,
  "Index": 0,
  "Cooldown": 1.0,
  "RequireAlivePlayers": true,
  "Events": []
}
````
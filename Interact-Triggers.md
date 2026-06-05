
InteractTriggers are used for interaction-based triggers.

Available target types:

* BigPickup
* Terminal

***
BigPickup Triggers

BigPickup triggers execute WardenEvents when a big pickup item is picked up, dropped, held, or placed.

Available trigger modes:

* OnBigPickupPickup
* OnBigPickupDrop
* OnBigPickupHeld
* OnBigPickupPlaced

The Index field should match the BigPickup index printed in the BepInEx log.
***
````
{
 "ID": "bigpickup_1_pickup", 
 "TargetType": "BigPickup", 
 "TriggerMode": "OnBigPickupPickup",
 "Enabled": true, 
 "Index": 0,
 "Cooldown": 1.0,
 "Events": [],
 "UsePickupDropCycleEvents": false, 
 "PickupDropCycleCount": 0, 
 "PickupDropCycleEvents": [] 
}
````

***

Terminal Triggers

Terminal triggers execute WardenEvents when a terminal is used, exited, continuously used, or remains exited after being used.

Available trigger modes:

* OnTerminalUse
* OnTerminalUnused
* OnTerminalUsing
* OnTerminalExited

Recommended terminal selector format:

"TerminalSelector": "[TERMINAL_0_0_0_0]"

Format:

[TERMINAL_DimensionIndex_LayerIndex_ZoneLocalIndex_TerminalIndexInZone]


````
{ 
 "ID": "terminal_use", 
 "TargetType": "Terminal", 
 "TriggerMode": "OnTerminalUse", 
 "Enabled": true, 
 "TerminalSelector": "[TERMINAL_0_0_0_0]",
 "Cooldown": 1.0, 
 "Events": []
 }
````
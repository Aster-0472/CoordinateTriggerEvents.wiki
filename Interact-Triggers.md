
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
      "ID": "bigpickup_pickup",
      "Enabled": true,
      "TargetType": "BigPickup",
      "TriggerMode": "OnBigPickupPickup",
      "Index": 0,
      "Cooldown": 1.0,
      "UseTriggerArea": true,
      "TriggerArea": {
        "DimensionIndex": 0,
        "Layer": 0,
        "LocalIndex": 0,
        "Count": -1
      },
      "Events": [],
      "PlayerTriggerEvents": {
        "1": [],
        "2": [],
        "3": [],
        "4": []
      }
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
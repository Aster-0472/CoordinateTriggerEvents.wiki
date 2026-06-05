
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
 "Events": [] 
}
````
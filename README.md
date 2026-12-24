# Halo 2 Tags
 
A collection of my own created Halo 2 tags.

If you like my work, please consider donating at https://ko-fi.com/lalsy
 
## Usage
 
To use these tags, simply drop `lalsy-tag-releases` into your H2EK/tags folder. 
Every tag should just work out of the box and has been compressed into their own folder.

* [Characters](#characters)
* [Vehicles](#vehicles)
  * [ODST Pod](#odst-hev-pod)


---
 
  
## Vehicles
### Renewed ODST Biped
Note: By request of *digital_dud3.* Please thank him for the great idea!

The retail H2 ODST biped is very minimalistic - and after H3 ODST, the ODST has been fleshed out properly. This is an attempt to get those details back into H2.

All ODSTs have been updated with additional armor plating (chest and shoulders) and a revised helmet.

![Default](img/characters/odst_advanced/default_2.png) 

This ODST comes in 4 variants, regulated via variant/permutations in the model.

#### Default
![Default](img/characters/odst_advanced/default.png) 

The default ODST has gotten the chest plate and shoulder plating from H3 ODST.


![Sargeant](img/characters/odst_advanced/sargeant.png) 

The sargeant has an additional radio on his helmet.


![Heavy](img/characters/odst_advanced/heavy.png) 

The heavy has additional armor plating, a reinforced helmet and a red color scheme.


![Sniper](img/characters/odst_advanced/sniper.png) 

The sniper has a different shoulder plating, a visor on his helmet and a blue color scheme.

 
## Vehicles
### ODST HEV Pod
 
The ODST drop pod (HEV), now fully set up for use in gameplay. Below an example script on how to have it be placed.
The marine animation has the aditional animations for being inside the pod and an exit animation. These will need to be parented/added to an existing marine animation graph.

Please follow the tutorial on C20 here: https://c20.reclaimers.net/h2/guides/encounters/insertion_pod/
 
[Video](img/vehicles/mdnafj.mp4) 
![HEV](img/vehicles/odst_1.png) 

```
(global effect pod_effect "scenarios\custom_levels\solo_headlong\effects\insertion_pod_impact")

(script static void script_pod1
    (object_create hev_inserter)

    (device_set_position hev_inserter 1.0)
    (sleep (random_range 25 30))

    (ai_place hev/hev1)

    (objects_attach hev_inserter "pod_attach" (ai_vehicle_get hev/hev1) "pod_attach")
    (effect_new_on_object_marker effects\cinematics\05\hev_retro_rocket_short (ai_vehicle_get hev/hev1) "retro_rocket")

    (sleep_until (>= (device_get_position hev_inserter) 1) 1)
    (effect_new_on_object_marker pod_effect (ai_vehicle_get hev/hev1) "hev_base")

    (sleep (random_range 20 40))

    (effect_new_on_object_marker effects\cinematics\05\hev_door_release (ai_vehicle_get hev/hev1) "door_release")
    (sleep 30)
    (object_damage_damage_section (ai_vehicle_get hev/hev1) "door" 500)

    (sleep (random_range 20 40))
    (ai_vehicle_exit hev/hev1)

    (objects_detach hev_inserter (ai_vehicle_get hev/hev1))
    (object_destroy hev_inserter)
)
```

### Phantom Advanced (Under development)

In my vision, the Phantom was supposed to be what it was in Halo 2 E3, Halo 2 and Halo 3 but due to constraints it was never fully realized. My version has:
 
 ![](/img/vehicles/phantom_1.png)
 ![](/img/vehicles/phantom_2.png)
 
* Useable rear door
* Open grav lift
* Full interior
* Manned turrets that open via sides
* Landing gear
* TODO: Full open-able hatches on the side, like Halo 3.
 
### Halo 2 Cut Vehicle: Covenant Lightbridge Ship (Under development)
 
The covenant lightbridge ship that enables traversal across large chasms due to its deployable lightbridge ship. Requires some scripting
![Covenant Lightbridge Ship preview](img/vehicles/lightship.png)
 
### Halo 2 Cut Vehicle: Command Shuttle (Under development)
The covenant command shuttle seen in storyboards and blockouts, fully re-imagined as a full vehicle with deployable (scripted) drop pods.
 ![](/img/vehicles/command_shuttle.png)

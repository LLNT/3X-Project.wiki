# Module `map_controller`

## `class Main`
A class representing one map (see game concepts), containing the status and controlling the flow of the map. <br>

| Member | Type | Description | Example |
| - | - | - | - |
| terrain_container | terrain_container.Main | terrain map of the map | N/A |
| person_container | person_container.Main | status of people on the map | N/A |
| global_vars | global_vars.Main | link to the global status of the map | N/A |
| turn | int | the current turn, 1 for the first | 1 |
| controller | int | whose phase is active, 0 for player, 1 for enemy, 2 for ally | 0 |
| eventlist | Dict[str,] | dumped json data of the eventlist file | {"Turns":[],"General":{},...} |
| pre | List[Dict[]] | dumped json data of the pre-map event file | [{"Event":"",...},...] |
| after | List[Dict[]] | dumped json data of the after-map event file | [{"Event":"",...},...] |
| pic | str | url of the default scene background of the map | "background_test.jpg" |
| title | str | title of the chapter which the map belongs to | "Chapter 1. Overture of the War" |
| reconstruct_log | List[Dict[]] | queue of the map reconstructions performed | [{"M":1,"N":1,"Anchor_X":8,...},...] |
| leader | str | the leader's pid of player side who would be focused to | "1" |

* **`__init__()`** <br>
> Default constructor. <br>
* **`__init__(terrain_map,person_container,glb,reconstruct_log=[],eventlist={},pre=[],after=[],pic="",scene="",title="",leader="1")`**<br> 
> Constructor. Fill the members. `turn` and `controller` are set both 0.<br>


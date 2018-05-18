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
| vic | str | the description of the victory condition of the map | "Seize the Throne" |

* **`__init__()`** <br>
> Default constructor. <br>
* **`__init__(terrain_map,person_container,glb,reconstruct_log=[],eventlist={},pre=[],after=[],pic="",scene="",title="",leader="1",vic="")`**<br> 
> Constructor. Fill the members. `turn` and `controller` are set both 0.<br>
* **`unstable_valid_grid(pid)`**<br>
> Given a pid existing in the person container. **Returns** a list contain grid tuples, which the person can go across in one turn but not stay in because of the occupation of person of same side.<br>
* **`move_and_attack_range(pid)`**<br>
> Given a pid existing in the person container. Returns a triplet. **[0]** is a list of grid tuples, which the person can reach in one turn including the unstable grids occupied by person of same side. **[1]** is a set of grid tuples, which the person can attack in one turn even if he must attack from an unstable grid. **[2]** is a list of grid tuples, which are included in [1] but not in [0].
* **`collective_range()`**<br>
> **Returns** a set of grid tuples, which is the union of the attack range of all enemies, including those must be attacked from an unstable grid occupied by a person of same side.
* **`send_mapstate()`**<br>
> Behaves differently according to `self.controller`. When `self.controller==0`: returns a quadruple. **[0]** "valid" is a dict hashed by pid which the player can move right now, and valued by another dict which has grid tuples as keys, representing all the positions the person can move to and stay in one turn, and the value is a list of grid tuples, which is the nearest route. **[1]** "invalid" is a similar dict to [0], whose keys are the pids of the player's moved people, and the values are dicts with unique key, representing their current position. **[2]** "ally" and **[3]** "enemy" are similar dicts, whose keys are people of ally and enemy, and the values show where they can reach and stay in one turn, excluding the positions occupied by person of same side. If `self.controller==1` or `self.controller==2`: returns a tuple. **[0]** is a similar dict "valid" to the mentioned valid dict but with different controller. **[1]** is a list of command given by `ai_controller.AI_Controller`. It is a list with various length. Basically it would be a singleton of "E", a quadruple led by "M", or a sextuple led by "A".
* **`reset_state(cont)`**<br>
> Given a controller of 0, 1 or 2. Reset the movable state of people of that controller.
* **`drive_map()`**<br>
> Drive the map automatically from turn 0 to turn 5. Controllers take turn to move. Not in fact used in the game and cannot work since the lack of player's simulator.
* **`ai_turn(arena)`**<br>
> Given the display arena of the game. To analysis and perform one command from AI controller. Returning the control to the display arena if AI ends its turn. Not in fact used but its duplication `self.ai_turn2(arena)` used. Cannot work since the lack of processor of command led by "A".
* **`take_turn(arena)`**<br>
> Given the display arena of the game. Dividing the control to either AI or player according to `self.controller`. Not in fact used. The corresponding method is moved to the module `display_item.arena`.
* **`ai_turn2(arena)`**<br>
> The duplication of `self.ai_turn(arena)`. The actually working method.
* **`attackable(weapon)`**<br>
> Given a str of name of an item's type like "Lance" or "Usable". **Returns** `True` if it is a type which can be used to battle, i.e., in the list of `["Sword","Lance","Axe","Bow","Light","Dark","Wind","Fire","Thunder"]`, otherwise `False`. A too simplified method to check whether an item is applicable for battle, thus not in fact used.
* **`can_support(pid,pos)`**<br>
> Given a pid existing in the person container and a grid tuple where the person would move to. Check whether the corresponding person can promote his support level with anyone locating strictly close to his destination position. **Returns** a dict with keys of pids of the available objects to promote support level, and the values are the objects' position represented by grid tuple. Generally the method would only be used to check the support object of people whose `controller==0`, meaning that the result would decide whether to show "Support" item in the movement menu or not.
* **`build_support(pid1,pid2)`**<br>
> Given two pids existing in the person container. Generally their controller are both 0 (the player) and that pair must be verified by `self.can_support(pid,pos)`. Their support level would be promoted by 1. **Returns** a list of dicts of "Text" with `type=="S"`. That is the conversation between the pair which have been promoted. If the conversation is not found from the data, returns an empty list. 
* **`defeated_character(pid)`**<br>
> Given a pid existing in the person container but has just been defeated. Handle the afterprocessing of the defeated person.
* **`exchange_item(p1,p2,i1,i2)`**<br>
> Given the pid of the sender and receiver of an exchange transaction, and the index of the exchanged items represented by two ints, typically 0 for the first item, 1 for the second, and `len(item)` for empty (to receive). Note that in one exchange transaction, the sender and receiver can be the same person and this transaction is used to change the equiping weapon generally. To perform the exchange transaction.
 * **`can_rescue(pid,pos)`**<br>
> Given a pid existing in the person container and a grid tuple where the person would move to. Check whether there are anyone of same side strictly locating closed to the destination position can be carried by the person. **Returns** a dict hashed by pids the person can rescue and values are their positions represented by grid tuples. Note that since the mechanic of rescue has not been implemented right now, the method has not been used. Generally the method only checks when the person's controller is 0 (the player). So the rescue objects are all belongs to player or ally.
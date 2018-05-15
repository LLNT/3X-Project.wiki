This page records all bugs confronted in development.

## Unhandled Bugs

* UD21 **CRITICAL** "Turn 1 Side 0 Scene Event Conflict"<br>
  
  > **Description**: When triggering an event with `"Text_type" == "S"` at the very beginning of the first turn, it should behave as "Finish the pre-map scenes -> Map preparation -> Show "Turn 1. Player Phase" -> Play the event -> Player begin to control". However since some maps do not have map preparation, those events are concatenated with pre-map scenes. And after playing those events, a black screen is shown and the game is blocked. Such events including `General Events` and `Turn Events` with `Turn == 1 and Side == 0`.<br>
  > **Category**: Universal Display<br>
  > **Importance**: Critical, Rank 1<br>
  > **First Detected**: 2018/04/03<br>
  > **Reproduce Method**: Modify event "U01001" of map 010 to `Turn == 1`. Play map 010.<br>




## Fixed Bugs

* UD34 **LOW** "Covered Highlight"<br>
  
  > **Description**: The move range of a selected character should be highlighted. However when the move range includes some varied blocks, the varied blocks are not highlighted.<br>
  > **Category**: Universal Display<br>
  > **Importance**: Low, Rank 4<br>
  > **First Detected**: 2018/05/11<br>
  > **Reproduce Method**: Open the first door of map 000. Select someone whose move range covers that block.<br>
  > **Reason**:<br>
  > **Correction**:<br>
  > **Version Modified**:Git commit [6b5e3c2e94161b15e378b04f21e10125d84ff549](https://github.com/LLNT/3X-Project/commit/6b5e3c2e94161b15e378b04f21e10125d84ff549).<br>
  > **Tested**: 2018/05/15-18:45:36<br>

* UD40 **FATAL** "Ally Phase Blocked"<br>
  
  > **Description**: If there are no ally characters on the map and the enemies finish their phase, the game blocks before showing the banner of "Ally Phase". Normally, it should have an idle ally phase and turn to player phase. It will not be blocked if there are no enemy characters too. Otherwise, a player phase followed by an idle enemy phase and an idle ally phase will not be blocked.<br>
  > **Category**: Universal Display<br>
  > **Importance**: Fatal, Rank 0<br>
  > **First Detected**: 2018/05/11<br>
  > **Reproduce Method**: Play map 010. Wait for the end of Enemy Phase of TURN 1.<br>
  > **Reason**:<br>
  > **Correction**:<br>
  > **Version Modified**:Git commit [000df846ad7655e4e2af7a69d6ffa6d81c4dbd67](https://github.com/LLNT/3X-Project/commit/000df846ad7655e4e2af7a69d6ffa6d81c4dbd67).<br>
  > **Tested**: 2018/05/15-14:04:35<br>

* UD12 **HIGH** "Focus Misoperation"<br>
  > **Description**: The game window should focus on `pid == "1"` (Yury) or the map leader (according to the map metadata) at the very beginning of the player phase every turn. Meanwhile at the moment that one character finished it's movement, it should focus on that character (even if it has been defeated). It now behaves as it never focuses on `pid == "1"` at the beginning of the player phase.<br>
  > **Category**: Universal Display<br>
  > **Importance**: High, Rank 2<br>
  > **First Detected**: 2018/03/02<br>
  > **Reproduce Method**: Play any map. Wait for the end of TURN 1 and it will not focus on Yury at the beginning of TURN 2.<br>
  > **Reason**: Line 320 from `display_item/arena.py`. Function duplicated. `display_item.arena.Arena._callback(self)` duplicated and should be renamed.<br>
  > **Correction**: Line 320-323 from `display_item/arena.py` removed and relaced by line 314-317 with the function renamed as `display_item.arena.Arena._callbk(self,**kwargs)`.<br>
  > **Version Modified**: Git commit [41dd320a85fb4784c9be83a59371fbf9da94586c](https://github.com/LLNT/3X-Project/commit/41dd320a85fb4784c9be83a59371fbf9da94586c).<br>
  > **Tested**: 2018/05/10-21:00:18<br>

* LA11 **CRITICAL** "Ally Attack One Another"<br>
  
  > **Description**: Ally character may attack another ally character. Normally, AI controller for ally character will only output the command to attack enemy character. What interesting is, ally characters will not attack one another if there aren't an enemy in their range.<br>
  > **Category**: Local AI (Map 010)<br>
  > **Importance**: Critical, Rank 1<br>
  > **First Detected**: 2018/05/10<br>
  > **Reproduce Method**: Play map 010 and wait for Ally Phase of TURN 3. Check the behaviour of the ally characters.<br>
  > **Reason**: Line 505 from `map_controller.py`. In the function `map_controller.Main.find_attackable(self,pid,pos)` which is called by `ai_controller.AI_Controller.individual_movement(self,_valid,_invalid,_ally,_enemy,_map,_person_to_move)` and then `map_controller.Main.get_attack_target(self,pid,valid)` to find all possible attackable targets if the route to the destination of pursuit is blocked, the character from alliance must be filtered. The filter statement is <br> `if (self.person_container.controller[p] % 2 == self.person_container.controller[pid] %2) : continue`<br>. It was mistaken as `(self.person_container.controller[p] % 2 == self.person_container.controller[pid])`.<br>
  > **Correction**: Modify line 505 from `map_controller.py` as `if (self.person_container.controller[p]%2==self.person_container.controller[pid]%2):`.<br>
  > **Version Modified**: Git commit [166ae587e33610cd4d8aa5334395a81d2a5ad07f](https://github.com/LLNT/3X-Project/commit/166ae587e33610cd4d8aa5334395a81d2a5ad07f).<br>
  > **Tested**: 2018/05/10-16:24:13<br>
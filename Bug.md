This page records all bugs confronted in development.

## Unhandled Bugs

* LA11 **CRITICAL** "Ally Attack One Another"<br>
  
  > **Description**: Ally character may attack another ally character. Normally, AI controller for ally character will only output the command to attack enemy character. What interesting is, ally characters will not attack one another if there aren't an enemy in their range.<br>
  > **Category**: Local AI (Map 010)<br>
  > **Importance**: Critical, Rank 1<br>
  > **First Detected**: 2018/05/10<br>
  > **Reproduce Method**: Play map 010 and wait for Ally Phase of TURN 3. Check the behaviour of the ally characters.<br>

* UD21 **CRITICAL** "Turn 1 Side 0 Scene Event Conflict"<br>
  
  > **Description**: When triggering an event with `"Text_type" == "S"` at the very beginning of the first turn, it should behave as "Finish the pre-map scenes -> Map preparation -> Show "Turn 1. Player Phase" -> Play the event -> Player begin to control". However since some maps do not have map preparation, those events are concatenated with pre-map scenes. And after playing those events, a black screen is shown and the game is blocked. Such events including `General Events` and `Turn Events` with `Turn == 1 and Side == 0`.<br>
  > **Category**: Universal Display<br>
  > **Importance**: Critical, Rank 1<br>
  > **First Detected**: 2018/04/03<br>
  > **Reproduce Method**: Modify event "U01001" of map 1 to `Turn == 1`. Play map 010.<br>

* UD12 **HIGH** "Focus Misoperation"<br>
  > **Description**: The game window should focus on `pid == "1"` (Yury) or the map leader (according to the map metadata) at the very beginning of the player phase every turn. Meanwhile at the moment that one character finished it's movement, it should focus on that character (even if it has been defeated). It now behaves as it never focuses on `pid == "1"` at the beginning of the player phase.<br>
  > **Category**: Universal Display<br>
  > **Importance**: High, Rank 2<br>
  > **First Detected**: 2018/03/02<br>
  > **Reproduce Method**: Play any map. Wait for the end of TURN 1 and it will not focus on Yury at the beginning of TURN 2.


## Fixed Bugs
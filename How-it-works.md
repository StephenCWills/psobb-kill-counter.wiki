### How is the data collected?
There are five dimensions by which individual counters are stored so they can be filtered and aggregated in different ways. Below is a list of the dimensions.

* Difficulty
* Episode
* Section ID (the game's, not the player's)
* Area (Forest, Caves, Mines, Ruins, etc.)
* Monster type

[[With a few exceptions|Edge-cases]], the kill counter for a particular monster type is incremented by 1 when a monster of that type is brought to zero HP for the first time. Perhaps the most significant implication of this is that the kill counter will go up regardless of who in your party gets the kill. Counting kills this way not only simplifies the logic in the addon, but also improves the accuracy of the data when analyzing probabilities based on the drop tables.

### How is the data stored?
The kill counters are stored in a file called `kill-counters.txt`, which will typically be located at the root directory of your PSO installation. The name and location of this file can be changed by modifying the `cfgFileName` variable toward the top of the `init.lua` script.

Each line of this file contains six numbers, separated by commas. The first five numbers represent each of the five dimensions by which this data can be filtered and aggregated. The order in which these numbers appear on each line is the same as the order in which they are listed above. The last number on each line is the number of kills.

Each of the numbers that represent the five dimensions can be interpreted by checking the appropriate lua file. For clarity's sake, the names of these files are listed below in their respective order.

* difficulties.lua
* episodes.lua
* section-ids.lua
* areas.lua
* monsters.lua

The addon stores the data in a text file using a format called comma-separated values (CSV). This format was chosen to give the user the utmost flexibility in analyzing and manipulating the data as they see fit using common programs such as Notepad or Excel. The data can be easily backed up by copying this one file to another location.

**Example of a line from the kill-counters.txt file:**

```
+ --------------- Very Hard
| + ------------- Episode 1
| | + ----------- Oran
| | | + --------- Caves
| | | |  + ------ Evil Shark
| | | |  |  + --- 42 kills
| | | |  |  |
2,0,7,1,16,42
```

### How is the data displayed?
To keep from loading the in-game overlay with too much information that the player would have to search through to find anything relevant, the data is filtered in an attempt at displaying the absolute most relevant information to the player at any given time.

* Based on the fact that the PSO drop tables are partitioned by difficulty, episode, section ID, and monster type, the kill counter also uses these dimensions to filter the list down based on those four parameters.
* After filtering the list by those four dimensions, if there is more than one kill counter for a given monster type, these counters are added together and the sum is what gets displayed in the overlay.
  * This is really only relevant for the monsters in episode 4, some of which show up in all three areas.
* After aggregating the counters, the list is filtered one more time to display only the counters for the monsters you've killed in the area that you are in.

**Example 1:**
For example, suppose you have defeated 20 Sand Rappies and 5 Astarks in `Crater (Exterior)` and 15 more Sand Rappies in `Crater (Interior)`, but you have only defeated a single Goran in `Subterranean Desert`. If you enter an area in `Crater (Exterior)`, the overlay would display 35 Sand Rappy kills and 5 Astark kills. If you enter `Crater (Interior)`, the overlay would display only the 35 Sand Rappy kills. If you enter `Subterranean Desert`, the overlay would display 1 Goran kill. If you then proceeded to defeat a Sand Rappy, the overlay would immediately display 36 Sand Rappy kills.

**Example 2:**
Suppose you have 10 Dimenian kills in `Ruins`, but 45 Dimenian kills in `VR Spaceship`. Since these kills were collected in separate episodes, they are also kept separate on the overlay. Therefore, if you enter the `Ruins` area, you will see 10 Dimenian kills. If you enter the `VR Spaceship` area, you will see 45 Dimenian kills.

There is a details window that allows you to view all your counters in a more readable format. This window contains exactly the same information as the primary data file, but words are used instead of numbers to represent the five dimensions. There is also an export feature to save that data to a file in a more readable format. **Note that the addon cannot read the export file, and therefore it cannot be used in place of the primary data file to recover your data.**
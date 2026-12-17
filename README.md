# Smart City Navigator — Police vs Thief

## Project idea
This project models a small city as a graph. Places are **nodes** and roads are **edges**. The main navigator compares search algorithms to find routes. The advanced part models a police-and-thief chase on the same map using **Minimax with Alpha-Beta Pruning**.

## Police vs Thief implementation
The code in `police_thief_minimax.py` is designed to be added to the existing `Smart city navigator` Jupyter notebook.

- The police is the **MAX** player: it tries to catch the thief.
- The thief is the **MIN** player: it tries to reach the exit or avoid capture.
- Each move takes one turn and moves a player to an adjacent node.
- The police moves first in the search.
- `depth_limit` is the maximum number of individual moves (plies) searched.
- Alpha-Beta Pruning skips branches that cannot affect the final Minimax decision.

## Requirements
- Python 3
- The existing notebook variables `NODES` and `ROAD_LIST`
- No extra package is required for this chase code; it uses Python standard-library modules.

The chase code must be run **after** the notebook cell that defines `NODES` and `ROAD_LIST`.

## How to run
1. Open `Smart city navigator(1).ipynb` in Jupyter Notebook or Google Colab.
2. Run the notebook cells that define the city map (`NODES` and `ROAD_LIST`).
3. Add the full contents of `police_thief_minimax.py` in a new code cell.
4. Edit the following values near the bottom of the code:
   - `POLICE_START`: police starting place.
   - `THIEF_START`: thief starting place.
   - `EXIT_NODE`: destination/exit for the thief.
   - `SEARCH_DEPTH`: Minimax search depth.
5. Run the cell. It prints the recommended police move, evaluation score, predicted result, expanded nodes, pruned branches, and runtime.

Example settings:
```python
POLICE_START = "Bibliotheca"
THIEF_START = "Raml Station"
EXIT_NODE = "Montaza"
SEARCH_DEPTH = 6
```

Use place names exactly as they appear in `NODES`.

## State and evaluation
A game state is `(police_position, thief_position, turn)`.
- Initial state: the selected police and thief positions, with the police to move.
- Goal for police: police and thief occupy the same node.
- Goal for thief: thief reaches `EXIT_NODE`.
- Actions: move to an adjacent node.
- Evaluation: positive values favor the police; negative values favor the thief. The evaluation uses shortest road-hop distances to the thief and to the exit.

## Output notes
- A positive terminal score indicates a police capture.
- A negative terminal score indicates the thief reaches the exit.
- If neither terminal result is found within the chosen depth, the output says that the result is not decided within the depth limit.
- Increasing the depth may improve look-ahead but can increase runtime.

## Important limitation
This is a search-based decision step: it recommends the police's next move for the current state. It does not automatically animate or repeatedly run the whole chase. To make a playable/animated game, call the search again after updating the police/thief positions each turn and add the GUI/visualization.

## Team information
- Team name: [Add team name]
- Member 1: [Yara Ashraf Elshabrawy] — [202500896]
- Member 2: [Marwan Emad Swedan] — [202501259]
- Member 3: [Yousef Islam Adel] — [202500770]
- Member 4: [Eriny Magdy] — [202502403]
- Member 5: [Huda Mohamed Elrashidy] — [202503113]

## References
- Course project specification: *Intelligent Systems Mini Project — Search Algorithms*.
- Add citations here for any external code or sources used. Do not submit copied public code without citing it.

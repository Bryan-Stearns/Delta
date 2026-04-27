Merging LLMs with symbolic cognitive architecture by having LLMs select task sets (procedure contexts):
1. State elaborations
    * Match WM var state on set of rules for the Working Task Set (WTS)
    * Trigger script actions based on matching rules
    * Actions can do anything scripts can normally do
    * Actions can modify WM vars (class method)
    * Actions can select goals (class method)
        * Goals represent missing WM vars (w/ description data?)
        * Selected goals automatically activate/propose task sets that can supply the var
    * Continue triggering rules until quiescence
2. Decision
    * Group proposed task sets so that task sets that intersect in target vars are put in the same group
    * If a group has only 1 task set, auto select it
    * Per remaining group:
        * Ask LLM to select from group task sets
        * Give LLM goal description + target WM vars w/ descriptions + group task sets
3. Application
    * Merge the selected task sets into the working tast set (WTS)

---
WM Locking
- WM has a map of var:value
	- WM vars must be defined in a separate config file that gives map of var:description
- WM has a map of var:[task_set], stacks of task sets that are active and controlling the WM var
- Task set actions can modify WM vars
	- Tast sets track at "compile time" what WM vars they modify for easy reference
- When a task set action is selected/attended, the task set is pushed to the var:stack map for all affected vars
- If a task set is covered in a WM var stack, it is inhibited until uncovered
	- When covered, increment a counter
	- When uncovered, decrement the counter; uninhibhit when count = 0
- Inhibited task sets are omitted from proposed decisions

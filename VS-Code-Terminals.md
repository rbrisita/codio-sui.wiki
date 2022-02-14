# Events
* Activate
* Change
* Close
* Create
* Open

# Recorder Responsibilities
* Close any open terminals.
* Record create event to create (from UI) and show terminal.
* Using history file, record allowed commands.
* Convert paths to absolute paths and guard against path traversal outside of workspace.
* Clean up storage used.

# Player Responsibilities
* Close any open terminals.
* Process events of terminal manipulation
  * Convert paths to absolute paths and guard against path traversal outside of workspace.
  * Only process allowed commands.

## Forward
* Aggregate terminal commands to execute as a Bash command.
* Create storage file to communicate execution is done.
* Clean up storage used.
# Events
* Activate (Converted to an open event)
* Change
* Close
* Create
* Delete
* Open
* Save
* Selection (Cursor movement)
* Visible Selection (Scrolling)

# Recorder Responsibilities
* Create events for any open documents in the editor area.
* Record editor and text document events.
* On save of recording request saving of any modified files to ensure end state.

# Player Responsibilities
* Close and request saving of opened modified files to start with a clean editor area.
  * Revert any unsaved files to previous state to close cleanly.
* Execute events according to time stamps.
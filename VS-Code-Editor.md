# Events
Events can be found [here](https://github.com/rbrisita/codio-sui/wiki/Codio-Format#text-editor-and-document-events).

# Recorder Responsibilities
* Reset (scroll to top, unfold, and ungroup) and create events for any open documents in the editor area.
* Record editor and text document events.
* On save of recording request saving of any modified files to ensure end state.

# Player Responsibilities
* Close and request saving of opened modified files to start with a clean editor area.
  * Revert any unsaved files to previous state to close cleanly.
* Execute events according to timestamps.
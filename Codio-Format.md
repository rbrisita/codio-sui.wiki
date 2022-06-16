# Codio Spec
v0.2.0

A codio file is a compression of:

- An [audio.mp3](https://github.com/rbrisita/codio-sui/wiki/Codio-Format/_edit#audiomp3) file.
- A [debug.json](https://github.com/rbrisita/codio-sui/wiki/Codio-Format/_edit#debugjson) file.
- A [editor.json](https://github.com/rbrisita/codio-sui/wiki/Codio-Format/_edit#editorjson) file.
- A [meta.json](https://github.com/rbrisita/codio-sui/wiki/Codio-Format/_edit#metajson) file.
- A [subtitles.srt](https://github.com/rbrisita/codio-sui/wiki/Codio-Format/_edit#subtitlessrt) file.

## audio.mp3
The audio file is, unsuprisingly, the audio recording part of codio.

## debug.json

Starts and stops debugging.

An array of debugging events.

### Debug Events
1. DEBUG_START
    * When the debugger starts.
1. DEBUG_STOP
    * When the debugger stops.

## editor.json

editor.json is where the  magic happens.

An array of text editor and text document events.

These events include:
* type
    * Type of text editor or text document event.
* path
    * Relative file path; the file on which the action was performed.
* time
    * Relative time from beginning in milliseconds; when the operation should be done.

### Text Editor and Document Events
1. DOCUMENT_ACTIVE
    * When an already opened text editor is the active editor.
1. DOCUMENT_CHANGE
    * Text changed in a document.
1. DOCUMENT_CLOSE
    * A text document closes.
1. DOCUMENT_CREATE
    * A text document was created.
1. DOCUMENT_DELETE
    * When a text document is deleted.
1. DOCUMENT_FOLD_UP
    * When a text editor region if folded up.
1. DOCUMENT_FOLD_DOWN
    * When a text editor region if folded down.
1. DOCUMENT_GROUP
    * When a text editor is grouped.
1. DOCUMENT_OPEN
    * When a text document is opened.
1. DOCUMENT_RENAME
    * When a text document is renamed.
1. DOCUMENT_SAVE
    * When a text document is saved.
1. DOCUMENT_SELECTION
    * When a text editor selection changes or text cursor movement.
1. DOCUMENT_UNGROUP
    * When a text editor is ungrouped.
1. DOCUMENT_VIEW_COLUMN
    * When a text editor view column changes to or from 3.
1. DOCUMENT_VISIBLE
    * Detect when a text editor groups, splits, or is dragged and dropped into another view column.
1. DOCUMENT_VISIBLE_RANGE
    * Detect when a text editor scrolls or folds a region.

## meta.json
The meta.json file contains the following meta data about the codio:

* *name*: The name of the codio recording - a string.
* *length*: The length of the codio recording in milliseconds - a number.
* *date - an optional*: the time the codio was created - unix time in milliseconds.

Here is an example of a meta.json file:
```
{
  name: "How to use forEach",
  length: 24422,
}
```

## subtitles.srt
The SRT file for the audio.mp3 file. At the moment, this is produced outside of the extension.

# Compression/Decompression
After review of all OSes: Linux, OS X, and Windows there is only one option that is natively supported by all OSes: `tar`. Zip comes in many forms on OSes and isn't supported by Manjaro on ARM laptops (only Gzip).

## Process
`tar` to archive and then Node.js' Zlib to compress and decompress. 

Compression and decompression will be Brotli because of its advantages over Gzip and is supported by major browsers too.


# Splitting
## Events
The two main events that give some indication of text editor splitting are:

* [window.onDidChangeVisibleTextEditors](https://code.visualstudio.com/api/references/vscode-api#window.onDidChangeVisibleTextEditors)
* [window.onDidChangeTextEditorViewColumn](https://code.visualstudio.com/api/references/vscode-api#window.onDidChangeTextEditorViewColumn)

Unfortunately, there is no indication of when a "[Circular]" (a VSCode label) file closes. The event [`TextEditorViewColumnChangeEvent`](https://code.visualstudio.com/api/references/vscode-api#TextEditorViewColumnChangeEvent) only fires when a text editor's [`viewColum`](https://code.visualstudio.com/api/references/vscode-api#TextEditor.viewColumn) changes to or from 3 by introducing a split that forces a change of a previous split.

### Example
1. There is a source text editor.
1. A vertical split from source was created and has a `viewColumn` value of 2.
1. Then a horizontal split (orthogonal) is created from source.
1. The horizontal split's `viewColumn` value is now 2.
1. This forces the vertical split `viewColumn` to change to 3; creating an event.

It also can't be told if a split is horizontal or vertical.

## Trade-offs
The main aspect of a codio is to teach and there could be situations where an instructor needs to split or duplicate from a source file. The lack of a close event for "[Circular]" files will have them displayed while a codio is playing until a close event happens to the source file.
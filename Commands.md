This is the list of supported commands in X3270.Rest 

A more detailed description of each can be found under 
* [script actions](http://x3270.bgp.nu/wc3270-script.html)
* [keymap-callable actions](http://x3270.bgp.nu/x3270-man.html#Keymaps)

All commands support their native arguments to be provided in a strong typed manner.

**Hint:** If you want to provide more complex strings as an argument for example in _String_ command, then do this as follows:
```csharp
await this.apiClient.String("\"insert this (wow)\"").ConfigureAwait(false); // Prints 'insert this (wow)' in terminal.
```

# Supported Actions
* AnsiText
* Ascii
* AsciiField
* Attn
* BackSpace
* BackTab
* CircumNot
* Clear
* Compose
* CursorSelect
* Cut
* Delete
* DeleteField
* DeleteWord
* Disconnect
* Down
* Dup
* Ebcdic
* EbcdicField
* Enter
* Erase
* EraseEof
* EraseInput
* Execute
* FieldEnd
* FieldMark
* HexString
* Home
* Info
* Insert
* Ignore
* Key
* Keymap
* Left
* Left2
* Macro
* MonoCase
* MoveCursor
* Newline
* NextWord
* PreviousWord
* Pf
* PrintText
* Query
* Quit
* ReadBuffer
* Redraw
* Reset
* Right
* Right2
* Raw
* Script
* Scroll
* Snap
* Source
* Title
* Tab
* Up

## The Raw Command
If there is a command missing or maybe does not support all the features that you wish, you can use the Raw command to define your own calls to the x3270 terminal session:
```csharp
// If the Ascii command would be missing, Raw would do the trick:
response = await this.apiClient.Raw("Ascii()").ConfigureAwait(false);
```
Bash Call Hierarchy was introduced with version [V2.4.0](https://github.com/de-jcup/eclipse-bash-editor/releases/tag/v2.4.0). Initial issue was [#60](https://github.com/de-jcup/eclipse-bash-editor/issues/60)

## Screenshot
![image](https://user-images.githubusercontent.com/11644753/89134560-59c86400-d526-11ea-9f31-d73df8564030.png)

## Usage
### Show call hierarchy
You can use
- context menu inside your editor either on a function or at script level
- context menu inside outline of editor (only at function items)
- context menu inside project explorer, navigator etc.
- source menu when your active editor is bash editor
- Just press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> inside bash editor at function name or when just search for script usage, click inside editor (without selection)

### Open part shown in call hiararchy view
Just doubleclick on a tree item inside `Bash Call Hierarchy` view and location will be opened in `Bash Editor`

## What is searched?
- scripts (source, exec)
- functions (usage)

## Which directions are supported? 
### Bottom-up : "Who calls this function/script ?"
This is supported. E.g. when selecting function "foo" inside "example1.sh" file and example2.sh is using foo inside its code, you will see example2.sh inside call hierarchy.

### "Top-Down: What is function/script calling?"
At the moment this is not implemented/available.

## False positives
When you are using function names inside comments or strings, those parts will also be recognized inside call hierarchy.
Please be gentle and just ignore those entries/noise. Mabye in future this will be improved.

## Project/Workspace level
Inside Bash Call Hierarchy View there is a blue bullet icon available. This shows that your call hierarchy search does only search inside same project. When you click on the icon it will switch to a 3 bullet variant which scans complete workspace. Clicking again to the icon switches back to project only mode.



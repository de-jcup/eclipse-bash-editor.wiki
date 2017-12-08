### How to apply default dark theme colours?
Please go to 
`Window->Preferences->Bash Editor->Syntax coloring`
 and klick on Button `"Restore Defaults for Dark Theme"` and then `"Apply and close"` (or `"OK"` on eclipse older than oxygen)

![Syntax color preferences](https://github.com/de-jcup/eclipse-bash-editor/blob/master/basheditor-other/images/basheditor-preferences-2.png)

### Do I need cygwin etc. on windows?
No. The editor has not such dependencies.

### Why is bash editor not automatically associated with other script file types?
It seems it's possible to edit fish shell scripts (see https://github.com/de-jcup/eclipse-bash-editor/issues/85) also with bash editor.
But the bash editor is for bash scripts designed. If it works with other shell script languages too this is very nice, but
those script languages will not be official supported. The bash editor is written for bash scripts.

Anyway, if you want to associate other script files with bash editor you can do this the standard way, by
`Window->Preferences->"file"->Add->*.fish as shown` in next picture:  
![image](https://user-images.githubusercontent.com/11644753/33759753-bb97c0c8-dc03-11e7-9c1c-d8b721796eee.png)  
Then add associated editor:  
![image](https://user-images.githubusercontent.com/11644753/33759673-76943808-dc03-11e7-975b-3a289ae247a6.png)

### How can I execute shell scripts with bash editor?
There was a discussion about this at https://github.com/de-jcup/eclipse-bash-editor/issues/81 with result that
bash editor has no such implementation because there exists already plugins for this case - e.g.
https://marketplace.eclipse.org/content/easyshell . 


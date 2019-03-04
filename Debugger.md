With Bash Editor V2.0.0 a bash script debugger is included.
## What must be installed
There is not much to do. Please refer to OS specific blocks below.
- [Linux](https://github.com/de-jcup/eclipse-bash-editor/wiki/Debugger#does-it-work-with-linux)
- [Windows](https://github.com/de-jcup/eclipse-bash-editor/wiki/Debugger#does-it-work-with-windows)
- [Mac](https://github.com/de-jcup/eclipse-bash-editor/wiki/Debugger#does-it-work-with-mac)

## Screenshot
![image](https://user-images.githubusercontent.com/11644753/53704592-39224900-3e1e-11e9-93e4-5720305596e2.png)

## Video
There is a video at YouTube available showing the debugger in action:
https://youtu.be/RADZtPY_rCQ

## How does it work?
- Debugger will temporary add a special remote connection script by adding a include line at top of debugged
script.
- Eclipse will do a remote connection to the remote connection script and start debug session.
- Temporary code will be automatically removed when debug session ends

## Thank goes to...
Thanks to Alex Kosinsky and his previous work on [basheclipse](https://sourceforge.net/projects/basheclipse/). The idea used there to enable debugging of Bash scripts in Eclipse by using bash function trace outputs was also reused in Bash-Editor. Without this inspiration the debugger would never been integrated. Thank you!

## Where are the preferences?
![image](https://user-images.githubusercontent.com/11644753/53704410-bcdb3600-3e1c-11e9-911b-50e1e9925a5d.png)

## Does it work with Linux?
Of course... When you are working with Gnome or Mate Desktop you have nothing to setup.
If your are using another Desktop Environment - e.g. KDE you will have to change `x-terminal-emulator -e` in Preferences to an option where terminal will execute a given shell script string.

You can test if your changes are working by pressing the `Test Terminal`button.

## Does it work with Windows?
Yes it does, but you have to install `GIT for Windows`, which comes up with a bash shell.  
Bash editor will simply use cmd.exe and bash to bring up a terminal visualization on debug time. So you need at least 
access to cmd.exe and a bash installation which is inside `PATH`.

## Does it work with Mac?
It should work - currently I have no possibility to test it. Please see Linux block before and the XTerminal command. There should be a terminal command for apple which could be entered there.

  

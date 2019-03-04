:toc: macro
:toc-title:
:toclevels: 9

toc::[]

= Introduction

== About
With Bash Editor V2.0.0 a bash script debugger is included.

There is a https://youtu.be/RADZtPY_rCQ[YouTube Video] available showing the debugger in action.

video::RADZtPY_rCQ[youtube]

image::https://user-images.githubusercontent.com/11644753/53704592-39224900-3e1e-11e9-93e4-5720305596e2.png[Screenshot]

Thanks to Alex Kosinsky and his previous work on https://sourceforge.net/projects/basheclipse[basheclipse]. The idea used there to enable debugging of bash scripts in Eclipse by using bash function trace outputs was also reused in Bash-Editor. Without this inspiration the debugger would have never been integrated.

== Configuration
Open `Window->Preferences` and type `debug` into search field. Select then debug settings of bash editor:

image::https://user-images.githubusercontent.com/11644753/53704410-bcdb3600-3e1c-11e9-911b-50e1e9925a5d.png[Screenshot preferences]

== Automatical launch in terminal
When enabled a debug session will automatically open a terminal and starts the bash script to debug. When disabled
only the remote debug session will be started and you have to start the bashscript by your own and include the remote script part in top line.

== Keep Terminal open on errors
When an error occurres the terminal will be kept open, exit code 0 will close the terminal automatically when debug session
ends. 

TIP: You have to use `set -e` inside your code to have correct exit codes...

== Keep Terminal always open
With this option enabled, the terminal will always be open, no matter which exit code returned.


= Prerequisites
There is not much to do. Please refer to OS specific blocks below.

* <<section-linux,Linux>> 
* <<section-windows,Windows>> 
* <<section-mac,Mac>> 

[[section-linux]]
== Linux
When you are working with `Gnome` or `Mate` desktop environment it will work out of the box.

If your are using another Desktop Environment (e.g. KDE) you will have to change `x-terminal-emulator -e` in preferences to an option where terminal will execute a given shell script string. (Or you isntall and setup the x-terminal-emulator alternative package so it uses gnome or mate shell).

You can test if your preference changes are working by pressing the `Test Terminal`button.

[[section-windows]]
== Windows
You have to install a bash variant, e.g. `GIT for Windows` includes a full working bash. Bash editor will simply use `cmd.exe` and `bash` to bring up a terminal visualization on debug time. So you need at least 
access to `cmd.exe` and have a bash installation inside `PATH`.

[[section-mac]]
== Mac
It should work - currently I have no possibility to test it. Please see <<sectino-linux,Linux>> block before and the XTerminal command. There should be a terminal command for apple which could be entered there.

= Technical details
== How does it work?
- Debugger will temporary add a special remote connection script by adding a include line at top of debugged script.
- Eclipse will do a remote connection to the remote connection script and start debug session.
- Temporary code will be automatically removed when debug session ends


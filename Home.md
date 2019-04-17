Welcome to the _StopChime_ wiki!

## Structure
1. `install` file
2. `uninstall` file
3. `Stuff` folder -> `stopchime_logout`, `stopchime_login` files
4. `Icons` folder -> `bell.png`, `bell-red.png` files
5. `.gitignore` file
6. `README.md` file
7. `LICENSE` file

##  Behaviour
1. The `install` script file moves the two scripts placed into `Stuff` folder to the new directory ~/Library/StopChime, makes them both executables and then registers as logout and login hooks (see [Reference](#reference) for further info).
In order to achieve a proper execution, the administrative previlege status is first checked.
2. The `uninstall` script file removes the logout and login hooks, deletes the all script files placed in to ~/Library/StopChime directory.
Before the execution of the script, the existence of script files is checked.
3. The `Stuff` folder contains the core of the scripts:
   1. `stopchime_logout`: first stores the current volume state in external files and then sets the mute state before the shutdown.
   2. `stopchime_login`: reads the value stored in external files and restores the volume state (if it was muted before the shutdown, does nothing).
4. The `Icons` folder contains the .png files needed for Platypus bundle.
5. The `.gitignore` file helps to avoid committing useless files from working directory.
6. The `README.md` file is a text file written in Markdown that contains information for the user about the software program. Furthermore, it contains instructions and additional details about patches or updates.
7. The `LICENSE` file is used to share open-source software.

##  Reference
* Registering/removing hooks: [link](https://wiki.afp548.com/index.php/Login/Logout_Hooks_in_OS_X)
* Shell script command: [link](https://coderwall.com/p/22p0ja/set-get-osx-volume-mute-from-the-command-line)
* Write gitignore file: [link](https://www.gitignore.io)
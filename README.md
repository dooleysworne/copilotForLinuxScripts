After downloading and unzipping the copilotForLinux.zip from https://github.com/IoIxD/IoIxD/releases,

$ sudo mv copilotForLinux /usr/local/bin/<br>
$ sudo chmod +x /usr/local/bin/copilotForLinux

Download copilotForLinux-scripts.zip from this repository and unzip the archive.

There are two scripts: copilot_wrapper.sh & copilot_gui.sh

$ sudo mv copilot_wrapper.sh /usr/local/bin/copilot<br>
$ sudo chmod +x /usr/local/bin/copilot

$ copilot
<hr>
Copilot Wrapper Menu:<br>
1) Start Copilot<br>
2) Stop Copilot<br>
3) View Logs<br>
4) Exit<br>
Choose an option:
<hr>
$ sudo mv copilot_gui.sh /usr/local/bin/copilotgui<br>
$ sudo chmod +x /usr/local/bin/copilotgui

$ copilotgui
<hr>
<img width="549" height="383" alt="copilot-zenity-control-panel" src="https://github.com/user-attachments/assets/e2de4d2d-8b93-4461-8090-0191f81d55c7" />
<hr>

If copilotForLinux complains that your system lacks libwebkitgtk . . .

$ sudo apt install libwebkitgtk-6.0-4

- option 1: please try to use the docker official installation [solutions](https://docs.docker.com/docker-for-windows/)
- option 2:
``` Open "Window Security"
Open "App & Browser control"
Click "Exploit protection settings" at the bottom
Switch to "Program settings" tab
Locate "C:\WINDOWS\System32\vmcompute.exe" in the list and expand it
Click "Edit"
Scroll down to "Code flow guard (CFG)" and uncheck "Override system settings"
Start vmcompute from powershell "net start vmcompute"
Then restart your system
```
- option 3: you may try many other solutions on [stack-over-flow](https://stackoverflow.com/questions/40459280/docker-cannot-start-on-windows)

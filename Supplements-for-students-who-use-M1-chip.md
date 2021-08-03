## *Notice: Cannot debug/step-in program with M1 chip. 
- Some students report us some issues when deploying docker container of SVF-teaching materials in M1-chip machine. We are here to tell you that currently docker is still now in progress to solve these problems. 
- You can still ```cmake ../ && make``` to compile it and then run it in ```cmd``` with each executable program e.g. ```./bin/hello```
- The second solution is to use [Google Computer Platform (GCP)](https://cloud.google.com/)
    - Students can freely register and gain $300 credit for the first time.
    - Follow the instructions below to debug in SVF-teaching program


## Deploy GCP start from here

#### 1.Register in [GCP](https://cloud.google.com/) and open the GCP console
[[https://github.com/charles32110/svfpic/blob/main/M1goConsole.png|width=400px]]
----
#### 2.Create a new instance 
[[https://github.com/charles32110/svfpic/blob/main/M1VM.png|width=400px]]

[[https://github.com/charles32110/svfpic/blob/main/createInstance.png|width=400px]]
----
#### 3.Config Server
- select Sydney server location
- CPU series
- select Memory (The more memory you deployed, the more money you will pay, but it run faster)

[[https://github.com/charles32110/svfpic/blob/main/configVM.png|width=400px]]

- select ubuntuOS 18.04 and more than 10GB disk volume

[[https://github.com/charles32110/svfpic/blob/main/selectUbuntu.png|width=800px]]
----
#### 4.Online ssh link
- select open in browser window and remember the external IP

[[https://github.com/charles32110/svfpic/blob/main/sshIP.png|width=400px]]
----
#### 5.Set the remote login permission

[[https://github.com/charles32110/svfpic/blob/main/onlineConfig.png|width=400px]]
- login to root ```sudo -i```
- change passwd and input twice ```passwd```
- config remote login

   ```sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/g' /etc/ssh/sshd_config```

   ```sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config```
----
#### 6.Open the local VSCode
- select remote-ssh you have installed and config it with your external IP in GCP 

[[https://github.com/charles32110/svfpic/blob/main/M1host.png|width=400px]]

- double click the folder icon and enter the passwd you have set

[[https://github.com/charles32110/svfpic/blob/main/M1login.png|width=400px]]
----
#### *Now you have all set with the GCP virtual machine, then you can follow the [Configure IDE](https://github.com/SVF-tools/SVF-Teaching/wiki/Installation-of-Docker,-VSCode-and-its-extensions) in the same way to debug.
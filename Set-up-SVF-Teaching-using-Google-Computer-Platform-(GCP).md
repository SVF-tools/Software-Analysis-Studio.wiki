## Problem: debugging with the M1 chip does not work 
- The solution is to use [Google Computer Platform (GCP)](https://cloud.google.com/)
    - Students can freely register and gain $300 credit for the first time.
    - Follow the instructions below to debug your assignments.


## Deploy GCP

#### 1.Register in [GCP](https://cloud.google.com/) and open the GCP console
[[https://github.com/charles32110/svfpic/blob/main/M1goConsole.png|width=400px]]
----
#### 2.Create a new instance 
[[https://github.com/charles32110/svfpic/blob/main/M1VM.png|width=400px]]

[[https://github.com/charles32110/svfpic/blob/main/createInstance.png|width=400px]]
----
#### 3.Config Server
- Choose a Sydney server location
- Choose the **E2** CPU series
- Choose memory capacity under machine type (the more memory you deploy, the more money you will pay from your trial amount)

[[https://github.com/charles32110/svfpic/blob/main/configVM.png|width=400px]]

- Choose Ubuntu 18.04 LTS and at least 10GB disk volume

[[https://github.com/charles32110/svfpic/blob/main/selectUbuntu.png|width=800px]]
----
#### 4.Config in browser
- Select **open in browser window** and remember the external IP which will be used in step 6

[[https://github.com/charles32110/svfpic/blob/main/sshIP.png|width=400px]]
----
#### 5.Set the remote login permission

[[https://github.com/charles32110/svfpic/blob/main/onlineConfig.png|width=400px]]
- Login to root ```sudo -i```
- Change passwd and input twice ```passwd```
- Config remote login

   ```sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin yes/g' /etc/ssh/sshd_config```

   ```sed -i 's/PasswordAuthentication no/PasswordAuthentication yes/g' /etc/ssh/sshd_config```
----
#### 6.Open the local VSCode
- Install Remote - SSH & Remote - SSH:editing

[[https://github.com/charles32110/svfpic/blob/main/M1RemoteSSH.png|width=400px]]

[[https://github.com/charles32110/svfpic/blob/main/M1RemoteSSH-edit.png|width=400px]]

- Select remote-ssh you have installed and config it with your external IP in GCP 

[[https://github.com/charles32110/svfpic/blob/main/M1host.png|width=400px]]

- Double click the folder icon and enter the password you have set

[[https://github.com/charles32110/svfpic/blob/main/M1login.png|width=400px]]
----
#### Now you should be all set with the GCP virtual machine, then you can follow the [Configure IDE](https://github.com/SVF-tools/SVF-Teaching/wiki/Installation-of-Docker,-VSCode-and-its-extensions) in the same way to debug.
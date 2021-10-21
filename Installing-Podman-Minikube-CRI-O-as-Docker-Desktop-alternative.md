You are a few steps far from moving away from Docker Desktop to a much powerful free alternative, which will enable you to introduce Kubernetes in your development environment if desired, or continue working as normal with plain Docker-like containers.


# Installation
**The given commands are expected to be run in a PowerShell console. Both parts must be executed.**

**IMPORTANT: Before starting the installation, uninstall Docker Desktop from your computer!**
## 1. As administrator

You need to open an administrator powershell prompt (research inside your windows "powershell", then right click on it and "run as administrator")

![](https://user-images.githubusercontent.com/90399827/137125763-d617cb47-be83-422c-b643-247353c83f3e.png)

Then you need to execute the script `Administrator.ps1` that is located in the archive of the podman installation folder (normally in your downloads folder), if you never used powershell, to go inside the folder you need, use the command `cd <folder>` and to execute the script `.\Administrator.ps1`


⚠️ **Note:** For the last command of the script, if your Windows base localization (regardless of language packs later installed) is not English, the command will fail, but with an error message helping you to solve it, **so please read the outuput of the script**

After executing the script succesfully (also the last command) you need to restart your computer to apply the changes made before.


Download and install [Minikube](https://storage.googleapis.com/minikube/releases/latest/minikube-installer.exe)

## 2. As standard user

Execute the script `installation_podman.ps1`.

```
cd <path_to_the_extracted_archive>

.\installation_podman.ps1
```
There are different ways to use this script, you can choose the memory that the minikube VM will use, and also the size of the virtual disk it will use.
for that, here are the flags you can use:

`-m <value> ` or ` -memory <value>` will allow you to choose how much memory you will allocate to the VM (you must write the value in Mb, and it must be more than 1800), if not used, it will be your total memory minus 8Gb (if the results is under 1800Mb, it will be 1800Mb)

`-d` will activate dynamic memory, this will use 1800 Mb as minimum, and the value you set with the `-m` flag as maximum, if the `-m` flag is not used, it will calculate your total memory minus 8Gb (we advise you to use this flag only if you have more than 8Gb of RAM)

`-s <value> ` or ` -storage <value>` Allows you to choose the size of the virtual disk for your VM (in Mb), if not set, the default value is 20000Mb)

Now you are able to use `podman <command>` (or its alias `docker <command>`) as well as `minikube` and `kubectl` freely.

# How to use Podman and what are the most used commands
The goal of this section is to give you the basics of minikube and podman, some links are given at the end if you desire to go further with podman.

## 3. Add an option to launch podman with right click on a folder (optional but recommended)

If you want to add an option as shown below, you can play (**with administrator rights**) the script `Create_right_click_option.ps1`

![](https://user-images.githubusercontent.com/90399827/137120421-3c44ffdd-a2d8-4921-a76e-d8d234c25a95.png)


## 4. Minikube

_"Minikube is a tools which enables you to run Kubernetes locally. It runs a single-node Kubernetes cluster on your computer"._

Podman is not normally compatible with Windows, that is why we will be using _Minikube_, we will have a Linux Virtual Machine with podman installed, and a podman remote client installed in our local windows machine. Every time that podman is called in our windows machine it will connect to the VM and execute the podman command.

⚠️ **Note:** Be careful when you try to access and application in a container, as with Docker Desktop you used to connect to your localhost, but with podman you will need to connect to the virtual machines IP. In order to know the virtual machines IP, execute the following command: `minikube ip`.

Other commands that you will also need are the following:

* `minikube start` Starts a local kubernetes cluster on your machine.
* `minikube stop` Used to stop minikube correctly.

⚠️ If you do a `minikube stop` then `minikube start`, the IP of the VM can change, in this case you also need need to change it in the configuration of podman remote, you need to execute :
`& minikube -p minikube podman-env | Invoke-Expression`
(if you open a new powershell prompt, this command is played automatically when opening, so if you open a new powershell prompt you will not need this command in this prompt)

* `minikube pause` Leaves kubernetes in pause, but the VM will continue running. (If you just need podman, we advice you to use this command in order to get a better performance.
* `minikube delete` This command will remove permanently your minikube node.
* `minikube minikube start --container-runtime=cri-o --cpus 4 --memory $(((Get-CimInstance Win32_PhysicalMemory | Measure-Object -Property capacity -Sum).sum - 6gb) /1mb)` Used to create a new minikube node, it only works if there is no other node running.

You can also check `minikube --help` for more information on commands.

We also created custom commands to save all images or load them at the start, because if you use minikube stop, all your local images will be deleted:
* `minikube_save_images` Save all images as tar files in a tmp directory, if the `-s` is detected, will shut down the VM (as a `minikube stop` would do)
* `minikube_load_images` Load all the tar files generated by `minikube_save_images` to recreate the images on the VM, then for every tar file loading succesfuly it deletes it. If the `-s` flag is detected, will start the VM (as a `minikube start` would do), Note: the loading of images cananot work if your VM is shutdown 


ℹ️ Every time you stop/start your VM, nothing will be saved. You should not modify anything directly on the VM.

⚠️ Sometimes, if you shut down your VM with existing containers inside, when you start again your VM, you may have problems with the container names. It may tell you that the name of container is already in use but that container name will not exists if you try to erase it.

## 5. How to use Podman

⚠️ **To execute Podman commands, you need to execute the podman_client shortcut on your desktop** (or use right click > "open podman here" if you did the optional step 3), the podman client is basically just a powershell window with a specific profile loaded, so any command you can do with powershell, you can execute them in the podman client if needed (as minikube commands)

With the installation of podman, an alias for docker was created, this means that whenever you write `docker <command>` in your command line, you will be calling `podman <command>`.

The vast majority of commands that you were using with Docker will work exactly the same with podman. Podman will read Dockerfiles the same way as Docker Desktop was doing.

ℹ️ For those who have not used Docker, here is a quick memo of basic commands: [https://www.pluralsight.com/courses/getting-started-docker](https://www.pluralsight.com/courses/getting-started-docker).

In order to build an image and run a container with this image, follow these steps:

1. Create the Dockerfile with the instructions to build your app.
2. Once you got your Dockerfile, open a Powershell prompt where your file is located.
3. Execute `podman build -t <tag> .`, if you want to push it to an online repository, then the tag should look similar to this: `<user>/<repository>:<tag>`.
4. Execute `podman push "image tag" --creds <user>:<password>` (Optional). Execute this step only if you want to push your image into an online repository. It uses Docker hub as predetermined.
5. Run the container with the command `podman run --name <name_of_your_container> <tag> -d -p <container_port:local_port>`.
6. You are able to check that your container is running with `podman ps`.
7. To access into your web app, execute `minikube ip` in order to know the VMs ip, and search `<VM_ip>:<container_port>` in your web browser.
8. Finally, you will need to stop, start and delete your containers sometimes, this is done with the following commands:
* `podman stop <name_of_your_container>`
* `podman start <name_of_your_container>`
* `podman rm <name_of_your_container>`

In some cases you might get a problem with pulling images from repository because the certificate is not recognized.
In this case you can modify the registries.conf file (inside the folder `C:\Users\<User>\AppData\Roaming\podman-2.2.1\bin`)
this file looks initially like that:

```shell
[registries.search]
registries = ['docker.io']

[registries.insecure]
registries = ['']
```
if you want to authorize connection to the repository you have to change your file so it looks like this (in this example we authorized two registry) :

```shell
[registries.search]
registries = ['docker.io']

[registries.insecure]
registries = ['registry.example']
insecure=false
registries = ['registry2.example2']
insecure=false
```
After adding the insecure registries to the `registries.conf` execute the command `copy_registry_conf`.

## 6. Podman-compose

Podman does not include a function to launch interdependent containers. For this, a python script has been created, and has been installed with the installation script. This script can read docker-compose.yml files, and will create a pod and launch your different containers inside this pod.

### What is a pod?
_"Pods are a way of grouping containers together inside their own namespace, network and security context"._

Fore more information about pods: [https://developers.redhat.com/blog/2019/01/15/podman-managing-containers-pods#:~:text=The%20Pod%20concept%20was%20introduced,other%20containers%20to%20the%20pod.](https://developers.redhat.com/blog/2019/01/15/podman-managing-containers-pods#:~:text=The%20Pod%20concept%20was%20introduced,other%20containers%20to%20the%20pod).

For the moment, it is not possible to use podman-compose in windows, and it is not included in the minikube yet, so a script has been created in order to execute podman-compose.

ℹ️ This script creates a unix container with podman-compose installed on it and will use this container to generate all the commands that podman-compose will execute and then execute them inside the minikube VM.

To call this script just:
1. Place yourself inside the directory where your docker-compose.yml file is.
2. Execute `podman-compose` which is an alias for `C:\Users\<User>\AppData\Roaming\podman-2.2.1\bin\podman_compose_Windows_part.ps1`.

There are two flags that can be used, `-m` and `-u`:
* It needs to have a shared folder between the windows host and the minikube VM, in order to create it, add the `-m` flag. This will open a new Powershell prompt in the background, once the sharing is done the script will continue. (You have to let this prompt open at leat until the podman-compose is over).

NOTE: Once the podman-compose is over, you can close the prompt that have been open, this will stop the folder sharing between your VM and your window, but you can also choose to let it run, in this case, you will not need to use the `-m` on next use and save 30 seconds.

* It is possible that inside the shared folder that we have just created in the VM becomes corrupted. In this case, close the Powershell prompt which is running the process and use the `-u` flag. This flag will unmount the folder inside the VM. (If you activate this flag, the `-m` one will be automatically triggered).

## 7. Differences with Docker

* No HMI.
* In order to use compose, you can only play the "xxxxx compose up".
* No equivalent for docker-swarm.
* It is possible to manage pods with podman.

## 8. Preservation of images

Unlike Docker Desktop, minikube's virtual machine does not keep any modifications inside itself when shutting down, so all local images could be lost.

Two scripts have been in order to save all images and to load them again.

1. **save_images:** When this command is executed a folder in `C:\Users\<user>\` called `tmp_images` will be created and all the images in your VM will be saved as ".tar" files inside. (You can use the `-s` flag if you want to turn off your VM once the images are saved).

2. **load_images:** When this command is executed all the images in the temporary folder are imported in the VM and the ".tar" files are deleted. (You can use the `-s` flag to start your VM before the image load).

## 9. Using podman with the VPN

It is not allowed for security reason to have a VM on the network when connectiong to VPN.

## 10 Update the custom scripts

As we can still add new features or fix bugs, you can update your installation of podman by executing the script `update_podman.ps1` (You need to download the archive again so that it will have last commits)

## 11 Uninstall Podman

In the podman folder there is a script to remove podman from your computer: `C:\Users\<User>\AppData\Roaming\podman-2.2.1\Uninstallation_podman.ps1`

It will delete the powershell profile (it will make a copy of it in case you added your own lines to the file, in this repository: `C:\Users\<User>\Documents\WindowsPowerShell\`)

It will delete the VM created by Minikube and Hyper-V, remove the folder `C:\Users\<User>\AppData\Roaming\podman-2.2.1\bin`

And removes the zip file you downloaded to install podman,`C:\Users\$($env:USERNAME)\Downloads\podman-remote-release-windows.zip`, so if you already deleted it it will give you an error on this step but this is the last step so the uninstallation is succesful.

Note: the folder `C:\Users\<User>\AppData\Roaming\podman-2.2.1\` will still exists but inside there will only be the uninstallation script (because if you are inside the folder you cannot delete it, so feel free to delete it after that)

## 12. Changing the memory settings of your VM

You can change the memory settings you chose when executing the installation script of podman, for that you need to stop your VM (`minikube stop`).

You will need on of this two command : 

* To have a dynamic memory

`Set-VMMemory minikube -DynamicMemoryEnabled $true -MinimumBytes 1800MB -StartupBytes 1800MB -MaximumBytes <Maximum_memory>MB -Priority 50 -Buffer 20`

* To have a static memory

`Set-VMMemory minikube -DynamicMemoryEnabled $false -StartupBytes <Memory_value>MB`

You can then start your VM with `minikube start`

## 13. More documentation

Minikube documentation:
[https://minikube.sigs.k8s.io/docs/start/](https://minikube.sigs.k8s.io/docs/start/)

Oficial documentation of Podman
[https://docs.podman.io/en/latest/](https://docs.podman.io/en/latest/)

News feed about podman:
[https://podman.io/](https://podman.io/)

Github for podman and podman-compose:
[https://github.com/containers/podman](https://github.com/containers/podman)
[https://github.com/containers/podman-compose](https://github.com/containers/podman-compose)

# Known issues

## Installation issues

### Not enough memory in the system to start the virtual machine minikube

This error may appear when setting up the virtual machine. This is caused because there is not enough free RAM to run the minikube VM.

In order to solve this free some memory by closing applications which consume lots of RAM and execute again the installation script.

## After the installation

### Podman cannot access the VM 
```
PS > podman images
Error: failed to create sshClient: Connection to bastion host (ssh://docker@172.27.217.19:22/run/podman/podman.sock) failed.: dial tcp 172.27.217.19:22: i/o timeout
```

Different reason can cause this problem:

* Your VM is shut down, use `minikube status` to see the state of the VM. if it is stopped, use `minikube start`, if it is started, see next reason

* Your VM has been restarted, when restarting an new IP can be given to the VM, so the IP configured in the podman client will not be good, you can load the profile of powershell to get the configuration correctly, just type: `& $PROFILE`

* You are connected to the VPN and the VM is not accesible from the VPN

### Problem of minikube delete that does not work (to do)


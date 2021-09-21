You are a few steps far from moving away from Docker Desktop to a much powerful free alternative, which will enable you to introduce Kubernetes in your development environment if desired, or continue working as normal with plain Docker-like containers.


# Installation
**The given commands are expected to be run in a PowerShell console. Both parts must be executed.**
## 1. As administrator

`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All`

Reboot if asked to do so.

```
([adsi]"WinNT://./Hyper-V Administrators,group").Add("WinNT://$env:UserDomain/$env:Username,user")

logoff;exit
```

Yo will be logged off. This is needed to make Windows aware of the needed group membership. Do not skip this step.

Install: [https://storage.googleapis.com/minikube/releases/latest/minikube-installer.exe](https://storage.googleapis.com/minikube/releases/latest/minikube-installer.exe)

## 2. As standard user
Now execute the script `installation_podman.ps1` (you can find this script inside the installation folder). Right click on the file and select "Run with Powershell".

Now you are able to use `podman <command>` (or its alias `docker <command>`) as well as `minikube` and `kubectl` freely.

# How to use Podman and what are the most used commands
The goal of this section is to give you the basics of minikube and podman, some links are given at the end if you desire to go further with podman.

## 3. Minikube

_"Minikube is a tools which enables you to run Kubernetes locally. It runs a single-node Kubernetes cluster on your computer"._

Podman is not normally compatible with Windows, that is why we will be using _Minikube_, we will have a Linux Virtual Machine with podman installed, and a podman remote client installed in our local windows machine. Every time that podman is called in our windows machine it will connect to the VM and execute the podman command.

⚠️ **Note:** Be careful when you try to access and application in a container, as with Docker Desktop you used to connect to your localhost, but with podman you will need to connect to the virtual machines IP. In order to know the virtual machines IP, execute the following command: `minikube ip`.

Other commands that you will also need are the following:

* `minikube start` Starts a local kubernetes cluster on your machine.
* `minikube stop` Used to stop minikube correctly.
* `minikube pause` Leaves kubernetes in pause, but the VM will continue running. (If you just need podman, we advice you to use this command in order to get a better performance.
* `minikube delete` This command will remove permanently your minikube node.
* `minikube minikube start --container-runtime=cri-o --cpus 4 --memory $(((Get-CimInstance Win32_PhysicalMemory | Measure-Object -Property capacity -Sum).sum - 6gb) /1mb)` Used to create a new minikube node, it only works if there is no other node running.

You can also check `minikube --help` for more information on commands.

ℹ️ Every time you stop/start your VM, nothing will be saved. You should not modify anything directly on the VM.

⚠️ Sometimes, if you shut down your VM with existing containers inside, when you start again your VM, you may have problems with the container names. It may tell you that the name of container is already in use but that container name will not exists if you try to erase it.

## 4. How to use Podman

With the installation of podman, an alias for docker was created, this means that whenever you write `docker <command>` in your command line, you will be calling `podman <command>`.

The vast majority of commands that you were using with Docker will work exactly the same with podman. Podman will read Dockerfiles the same way as Docker Desktop was doing.

ℹ️ For those who have not used Docker, here is a quick memo of basic commands: [https://www.pluralsight.com/courses/getting-started-docker](https://www.pluralsight.com/courses/getting-started-docker).

In order to build an image and run a container with this image, follow these steps:

1. Create the Dockerfile with the instructions to build your app.
2. Once you got your Dockerfile, open a Powershell prompt where your file is located.
3. Execute `podman build -t <tag>`, if you want to push it to an online repository, then the tag should look similar to this: `<user>/<repository>:<tag>`.
4. Execute `podman push "image tag" --creds <user>:<password>` (Optional). Execute this step only if you want to push your image into an online repository. It uses Docker hub as predetermined.

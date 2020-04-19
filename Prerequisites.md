# Create new user

For security reason is a great idea to create an user and not make the installation from root user.


```console
sudo adduser bjlanza
sudo usermod -aG sudo bjlanza

```
## Switch to the newly created user

```console
su - bjlanza
```
Test the sudo command.
```console
sudo ls
```


# Prerequisites
According to fabric v.1.4 [documentation](https://hyperledger-fabric.readthedocs.io/en/release-1.4/prereqs.html) these are prerequisites:

1. cURL — latest version
1. Docker — version 17.06.2-ce or greater
1. Docker Compose — version 1.14.0 or greater
1. Golang — version 1.12.x
1. Nodejs — version 8.9.4+ or 10.15.3+
1. NPM — version 5.x
1. Python 2.7
1. Pip

## Update Upgrade

```console
sudo apt-get update
sudo apt-get upgrade -y
```
Optionally the machine can be rebooted

```console
sudo reboot
```


## Curl

```console
sudo apt-get install curl
```
```console
curl --version
```

***
## Git

## Docker
[https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
### Docker Prerequisites

```console
 sudo apt-get install apt-transport-https ca-certificates software-properties-common 
```


Adding the GPG key of the official Docker repository to the system:
```console
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Add the Docker repository to APT sources:

```console
sudo add-apt-repository “deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable”
```
Updating the APT sources

```console
sudo apt update
```
Checking that the installation sources are from the Docker repo instead of the default Ubuntu repo:

```console
apt-cache policy docker-ce
```
Docker CE installation
```console
sudo apt install -y docker-ce
```

Docker version 17.06.2-ce or greater is required for the Hyperledger Fabric 1.4.x

```console
docker --version 
```


Once the installation finishes, start and enable the Docker engine with the commands:

```console
sudo systemctl start docker
sudo systemctl enable docker
```
```console
sudo systemctl status docker
```



Next, you need to add your user to the Docker group. If you don’t do this, you’ll only be able to run the Docker command with sudo, which can lead to security issues. To add your user to the Docker group, issue the command:

```console
sudo usermod -aG docker $USER
```
Check that the user is added to docker group

```console
 id -nG
```

## Docker Compose

Update the command below with the current release. We can check [here](https://github.com/docker/compose/releases).


```console
sudo curl -L https://github.com/docker/compose/releases/download/1.25.5/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
```
Set permissions
```console
sudo chmod +x /usr/local/bin/docker-compose
```

```console
docker-compose --version 
```

## Go (Golang)

## Node

Hyperledger Fabric SDK for Node.js, version 8 is supported from 8.9.4 and higher. Node.js version 10 is supported from 10.15.3 and higher.


## Python 2.7

Python 2.7 is required for Node.js to compile. 

```console
sudo apt-get install python-minimal 
```


# Hyperledger Fabric

## Install Samples and Binaries

```console
curl -sSL http://bit.ly/2ysbOFE | bash -s 1.4.4
```
```console
curl -sSL http://bit.ly/2ysbOFE | bash -s 2.0.0
```
latest
```console
curl -sSL http://bit.ly/2ysbOFE | bash -s
```

```console
sudo chmod 777 -R fabric-samples 
```


## Run the First Network example
We will be running the first-network sample.

```console
cd fabric-samples/first-network
```



Now, we need to generate the certs and genesis blocks.

```console
./byfn.sh generate
```

We start the test network.

```console
./byfn.sh up
```
Verify

```console
docker ps -a
```

To bring the network down

```console
sudo ./byfn.sh down
```

To run commands without being in the folder

export PATH=<path to download location>/bin:$PATH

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
1. Nodejs — version 8.x (other versions are not in support yet)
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

```console
 sudo apt-get install curl apt-transport-https ca-certificates software-properties-common 
```


## Curl

```console
sudo apt-get install curl
```
***
## Git

## Docker

Docker version 17.06.2-ce or greater is required for the Hyperledger Fabric 1.4.x

```console
docker --version 
```


Once the installation finishes, start and enable the Docker engine with the commands:

```console
sudo systemctl start docker
sudo systemctl enable docker
```



Next, you need to add your user to the Docker group. If you don’t do this, you’ll only be able to run the Docker command with sudo, which can lead to security issues. To add your user to the Docker group, issue the command:

```console
sudo usermod -aG docker $USER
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

# Hyperledger Fabric

## Install Samples and Binaries

```console
curl -sSL http://bit.ly/2ysbOFE | bash -s 1.4.4
```
```console
curl -sSL http://bit.ly/2ysbOFE | bash -s 2.0.0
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

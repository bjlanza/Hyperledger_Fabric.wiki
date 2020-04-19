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


# Prerequisites
## Update Upgrade

```console
sudo apt-get update
sudo apt-get upgrade -y
```


 sudo apt-get install curl apt-transport-https ca-certificates software-properties-common 

## Curl

```console
sudo apt-get install curl
```
***
## Git

## Docker

## Docker Compose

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

## Run the First Network example
We will be running the first-network sample.


cd fabric-samples/first-network

Now, we need to generate the certs and genesis blocks.

```console
./byfn.sh generate
```

We start the test network.

```console
./byfn.sh up
```

# How to install Hyperledger-Fabric, dependencies, & 'hello world' project.

 Based off https://hyperledger-fabric.readthedocs.io/en/latest/asset_setup.html



## Install go 


1) wget https://storage.googleapis.com/golang/go1.8.1.linux-amd64.tar.gz

2) sudo tar -C /usr/local -xzf go1.8.1.linux-amd64.tar.gz

3) add > export "PATH=$PATH:/usr/local/go/bin" < to ~/.profile

4) mkdir -p ~/go/src/hello 
4.1) nano ~/go/src/hello/hello.go
4.2) 
add this to hello.go
>>

package main

import "fmt"

func main() {
    fmt.Printf("hello, world\n")
}

<<
4.3) cd ~/go/src/hello && go build && ./hello


## get docker



### Set up the Docker CE repository on Ubuntu.
sudo apt-get -y install \
  apt-transport-https \
  ca-certificates \
  curl
  
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
       "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
       $(lsb_release -cs) \
       stable"

sudo apt-get update

### Install the latest version of Docker CE on Ubuntu:
sudo apt-get -y install docker-ce

### test docker
sudo docker run hello-world


## get docker-compose


### get compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.11.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

### check installation 
docker-compose --version


## get docker-compose


### install node 

curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -

sudo apt-get install -y nodejs

## To compile and install native addons from npm
sudo apt-get install -y build-essential


## Curl the source code to create network entities


### NOT WORKING!!! Docs are bad, this is what it has
curl -L https://raw.githubusercontent.com/hyperledger/fabric/master/examples/sfhackfest/sfhackfest.tar.gz -o sfhackfest.tar.gz 2> /dev/null;  tar -xvf sfhackfest.tar.gz

### This works, but needs to make sure is most recent commit... *shrugs*
curl -L https://github.com/hyperledger/fabric/raw/0c07573430f11c50dae713a0add596f3e9959633/examples/sfhackfest/sfhackfest.tar.gz 2> /dev/null; tar -xvf sfhackfest.tar.gz



## run test code


### Ensure the hyperledger/fabric-ccenv image is tagged as latest:

sudo docker-compose -f docker-compose-gettingstarted.yml build

### Create network entities, create channel, join peers to channel:

sudo docker-compose -f docker-compose-gettingstarted.yml up -d



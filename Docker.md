Learning objectives
* Installing Docker on Mac, Windows, and Linux
* Understanding the Docker flow
* Running processes in containers
* Managing, networking, and linking containers
* Working with Docker images, volumes, and registries
* Building Dockerfiles
* Managing networking and namespaces with Docker
* Building entire systems with Docker


**Introduction**
 - What dockers does:
	+ Carves up a computer into sealed containers that run your code
	+ Gets the code to and from your computer
	+ Build these containers for you 
	+ Is a social platform for you to find and share containers, which are different from virtual machines
	
 - What is a containers
    + A self-containted sealed unit of software
	+ Contains everything required to run the code
	+ Includes batteries and operation system
	+ A containers cludes:
	  - Code
	  - Config
	  - Processes
	  - Networking
	  - Dependencies
	  - Operation system
  - About Docker
    + A client program named Docker
	+ A server program that manages a Linux system
	+ A program that builds containers from code
	+ A service that distributes containers


**I. Installation**

  - Install docker in Linux System

    + OS requirements
    To install Docker Engine, you need the 64-bit version of one of these Ubuntu versions:
      * Ubuntu Groovy 20.10
      * Ubuntu Focal 20.04 (LTS)
      * Ubuntu Bionic 18.04 (LTS)
      * Ubuntu Xenial 16.04 (LTS)
      * Docker Engine is supported on x86_64 (or amd64), armhf, and arm64 architectures.

    + Uninstall old version
      `$ sudo apt-get remove docker docker-engine docker.io containerd runc`

    + Install using the repository
      1. Setup the repository
        `$ sudo apt-get update

        $ sudo apt-get install \
            apt-transport-https \
            ca-certificates \
            curl \
            gnupg-agent \
            software-properties-common`

      2. Add Docker's official GPG key:
        `$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
         $ sudo apt-key fingerprint 0EBFCD88
        `
    
      3. Setup the stable repository
        `$ sudo add-apt-repository \
          "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
          $(lsb_release -cs) \
          stable"`

   + Install docker engine
     1. Update apt package
       ` $ sudo apt-get update
         $ sudo apt-get install docker-ce docker-ce-cli containerd.io
       `
     2. Verify that Docker Engine is installed correctly by running the hello-world image.
       `$ sudo docker run hello-world`
# Jetson Demo 
Creating this wiki to document the steps I took to create a Deep learning image recognition demo. 
Refer to the 2 days to a demo from the Nvidia website.
_Note: This page is not written as a tutorial. It serves only to document the key issues / steps during the workflow_

## System setup
https://github.com/dusty-nv/jetson-inference#system-setup

This youtube video and the corresponding links are useful for the setup process.
https://www.youtube.com/watch?v=D7lkth34rgM

https://www.jetsonhacks.com/2017/03/21/jetpack-3-0-nvidia-jetson-tx2-development-kit/
The youtube video is for an older version of Jetpack. I used Jetpack 3.3 where the steps to run the car detection demo were different. I followed the steps used in this website instead

https://tm3.ghost.io/2018/07/06/setting-up-the-nvidia-jetson-tx2/

## Setting up NGC registry container on your local host machine
Follow the steps in this [guide](https://docs.nvidia.com/ngc/ngc-titan-setup-guide/index.html) 

### Determining the gpu installed in my laptop
`$ sudo update-pciids`
`$ lspci`

01:00.0 3D controller: NVIDIA Corporation GM107GLM [Quadro M1200 Mobile] (rev a2)

### Issue with CUDA driver installation

Issue with sudo apt-get update
E: Failed to fetch http://us.archive.ubuntu.com/ubuntu/dists/xenial/main/binary-arm64/Packages  404  Not Found [IP: 91.189.91.23 80]

Solved the above problem by changing: 
deb http://archive.ubuntu.com/ubuntu xenial universe
into
deb [arch=amd64,i386] http://archive.ubuntu.com/ubuntu xenial universe

Refer to this [link](https://devtalk.nvidia.com/default/topic/1004601/jetson-tx2/after-installing-jetpack3-0-host-computer-is-not-able-to-apt-get-update/)

Other links referred
https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#advanced-setup
https://ubuntuforums.org/showthread.php?t=2377056

### Retraining the network with DIGITS
Image folder specification: Check this [link](https://github.com/NVIDIA/DIGITS/blob/master/docs/ImageFolderFormat.md)



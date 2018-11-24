# Jetson Demo 
Creating this wiki to document the steps I took to create a Deep learning image recognition demo. 
Refer to the 2 days to a demo from the Nvidia website.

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



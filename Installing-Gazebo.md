You may refer to the following three links for installing gazebo 8 alongside ROS.
* If someone installs ros barebone version - (https://github.com/CentroEPiaggio/iliad_wiki/wiki/1.-ROS-Kinetic-and-Gazebo8-setup)
* http://gazebosim.org/tutorials?cat=install&tut=install_ubuntu&ver=8.0 
* https://medium.com/@abhiksingla10/setting-up-ros-kinetic-and-gazebo-8-or-9-70f2231af21a

The following command may be used to remove ROS if needed- 
```
sudo apt-get purge '^ros-*'
```
The following command can be used to completely remove gazebo-
```
sudo apt-get remove '.*gazebo.*' '.*sdformat.*' '.*ignition-math.*' '.*ignition-msgs.*' '.*ignition-transport.*'
```
Here is the osrf car demo github page link-
https://github.com/osrf/car_demo

Note-
1. Do not forget to install ROS dependencies after installing everything. Following command can be used -
```
rosdep install --from-paths src --ignore-src -r -y
```
2. If there is a problem in map to odom transform, try to fresh install the osrf car demo package.

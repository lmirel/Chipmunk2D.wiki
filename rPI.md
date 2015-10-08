Welcome to the Chipmunk2D wiki!

-raspberry pi-<br>
:prereqs:<br>
<code>
sudo apt-get install cmake libglfw-dev libglew-dev libgl1-mesa-dev libglapi-mesa mesa-common-dev libgles1-mesa libgles1-mesa-dev
</code>
<br>
:build:<br>
<code>
cmake -D CMAKE_BUILD_TYPE=Debug .<br>
make
</code>
<br>
if the -D CMAKE_BUILD_TYPE=Debug option is left out, it will make a release build instead.
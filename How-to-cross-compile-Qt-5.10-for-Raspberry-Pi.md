# How to cross compile Qt 5.10 for Raspberry Pi

Here are the shortcuts to the steps we're gonna take:
+ [Prepare Pi](#prepare-pi)
+ [Prepare PC](#prepare-pc)
+ [Build Qt](#build-qt)
+ [Upload Qt to the Pi](#upload-qt-to-the-pi)
+ [Configure QtCreator](#configure-qtcreator)
+ [Configure Project](#configure-project)
+ [Cross compile with GUI and RDP](#cross-compile-with-gui-and-rdp)
+ [Add external libraries](#add-external-libraries)
+ Bonus: [Use another Pi](#use-another-pi)

So let's grab some coffee and get to work :)

## Prepare Pi
Get the latest operating system for your pi, like for example [raspbian stretch light](https://downloads.raspberrypi.org/raspbian_lite_latest). If you want to have a gui in the end, use an image with a desktop environt like [raspbian](https://downloads.raspberrypi.org/raspbian_latest). Unzip and burn it to the SD card.

Now we're gonna create a file in the boot partition to enable ssh on the pi. With the sd card still in your pc, run
```
lsblk
```
and look for the boot partition of the SD card. It should be about 50 MB and be named something like `mmcblk0p1`. Create a mountpiont and mount it
```
sudo mkdir -p /mnt/boot
sudo mount /dev/mmcblk0p1 /mnt/boot
```
Have a look inside `ls /mnt/boot`. You should see a bunch of files there. Create another one named "ssh":
```
sudo touch /mnt/boot/ssh
```
then unmount the partition and remove the mountpoint
```
sudo umount /mnt/boot
sudo rmdir /mnt/boot
```
Make sure not be in the directory that you want to unmount. Now you can remove the sd card and insert it into the pi. Then connect an ethernet cable and boot it. The pi should be accessible via ssh at "raspberrypi.local". Confirm this by logging in as user *pi* with password *raspberry* (you might wanna change that as soon as possible ;)).

To make our life easier, we will now add an ssh key, so that we don't have to enter the pi's password everytime we log in or transfer files to or from it. So log out from the pi (`CTRL-D`), generate yourself a key if you don't have on already and move it over to the pi:
```
ssh-keygen -o -t rsa -C "<name for your key>"
ssh-copy-id -i ~/.ssh/id_rsa pi@raspberrypi.local
```
Now you should be able to login via ssh without entering the pi's password.

Do so (all further commands in this section are run on the pi) and configure apt to use sources:
```
sudo nano /etc/apt/sources.list
```
and uncomment the line with deb-src at the beginning. Then read the new packages and use them
```
sudo apt-get update
sudo apt-get dist-upgrade
sudo reboot
```
Do a kernel update on the pi to get some openGL libraries in /opt/vc/lib:
```
sudo rpi-update
sudo reboot
```
Now install required packages: (gdbserver is needed because the debugger of QtCreator is not working properly. We will use our own debugging tools)
```
sudo apt-get build-dep qt5-qmake
sudo apt-get build-dep libqt5gui5
sudo apt-get build-dep libqt5webengine-data
sudo apt-get build-dep libqt5webkit5
sudo apt-get install libudev-dev libinput-dev libts-dev libxcb-xinerama0-dev libxcb-xinerama0 gdbserver
```
Leave the pi running and move on to preparing your Ubuntu.

## Prepare PC
Make sure your system is up-to-date:
```
sudo apt-get update
sudo apt-get upgrade
```
Install some packages: (notice that we're installing gdb-multiarch as the second half of our custom debugging tool)
```
sudo apt-get install gcc git bison python gperf pkg-config gdb-multiarch
```
Create a folder for the customized qt to live in:
```
sudo mkdir /opt/qt5.10.1_rpi/
sudo chown <user>:<group> /opt/qt5.10.1_rpi/
cd /opt/qt5.10.1_rpi/
```
of course you wanna use your user and group there. Now get the required tools from the raspberrypi guys:
```
git clone https://github.com/raspberrypi/tools
```
Add the toolchain binary folder to $PATH: Open ~/.bashrc
```
nano ~/.bashrc
```
and add line to the end
```
export PATH=$PATH:/opt/qt5.10.1_rpi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin
```
*Note*: On a 32-bit system, use the /opt/qt5.10.1_rpi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin toolchain.
In order to make the changes active, need to restart your terminal.

## Build Qt
Even Qt 5.11 is already available, it still contains a lot of bugs, so will stick to 5.10 at the moment.
First, get the Qt sources
```
wget http://download.qt.io/official_releases/qt/5.10/5.10.1/single/qt-everywhere-src-5.10.1.tar.xz

```
and untar them
```
tar -xf qt-everywhere-src-5.10.1.tar.xz

```
Then create the hf configuration
```
cp -R qt-everywhere-src-5.10.1/qtbase/mkspecs/linux-arm-gnueabi-g++ qt-everywhere-src-5.10.1/qtbase/mkspecs/linux-arm-gnueabihf-g++
sed -i -e 's/arm-linux-gnueabi-/arm-linux-gnueabihf-/g' qt-everywhere-src-5.10.1/qtbase/mkspecs/linux-arm-gnueabihf-g++/qmake.conf
```
Create a folder to hold the pi's sysroot
```
mkdir -p sysroot/usr sysroot/opt
```
and copy it over from the pi:
```
rsync -avz pi@raspberrypi.local:/lib sysroot
rsync -avz pi@raspberrypi.local:/usr/include sysroot/usr
rsync -avz pi@raspberrypi.local:/usr/lib sysroot/usr
rsync -avz pi@raspberrypi.local:/opt/vc sysroot/opt
```
*Note:* As this takes a few minutes I would recommend linking the commands with `&&` into on single line, so you can go and get some coffee while it is running.

Once all files are copied, is time to correct some links for libEGL and libGLESv2:
```
mv sysroot/usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0 /opt/qt5.10.1_rpi/sysroot/usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0.bak
ln -s /opt/qt5.10.1_rpi/sysroot/opt/vc/lib/libEGL.so /opt/qt5.10.1_rpi/sysroot/usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0
ln -s /opt/qt5.10.1_rpi/sysroot/opt/vc/lib/libEGL.so /opt/qt5.10.1_rpi/sysroot/opt/vc/lib/libEGL.so.1
```
and
```
mv sysroot/usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0 /opt/qt5.10.1_rpi/sysroot/usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0.bak
ln -s /opt/qt5.10.1_rpi/sysroot/opt/vc/lib/libGLESv2.so /opt/qt5.10.1_rpi/sysroot/usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0
ln -s /opt/qt5.10.1_rpi/sysroot/opt/vc/lib/libGLESv2.so /opt/qt5.10.1_rpi/sysroot/opt/vc/lib/libGLESv2.so.2
```
Use this python script to fix a lot of symlinks
```
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
./sysroot-relativelinks.py sysroot
```
Creat a build directory
```
mkdir qt5.10.1_rpi_build
cd qt5.10.1_rpi_build

```
Prior to building Qt for our pi, we need to do some configuration:
```
../qt-everywhere-src-5.10.1/configure -opengl es2 -device linux-rasp-pi3-g++ -device-option CROSS_COMPILE=arm-linux-gnueabihf- -sysroot /opt/qt5.10.1_rpi/sysroot -prefix /usr/local/qt5.10.1_rpi -opensource -confirm-license -no-gbm -skip qtscript -nomake tests -nomake examples -make libs -pkg-config -no-use-gold-linker -v
```
As this is the step, where you get to see, if all of the previous steps have been correct, let me make some *notes* here:
1. For different Pi's, you need to put in different devices:
	+ Raspberry Pi 1 (+ Zero and Zero W): -device linux-rasp-pi-g++
	+ Raspberry Pi 2: -device linux-rasp-pi2-g++
	+ Raspberry Pi 3: -device linux-rasp-pi3-g++
2. If You get OpenGL related errors, it is most likely that some of the
previously configured links are wrong. Go back and check them. If you
have a colored prompt, you can list the directories <br>
	`ls -l /opt/qt5.10.1_rpi/sysroot/usr/lib/arm-linux-gnueabihf/libGLESv2*` and <br>
	`ls -l /opt/qt5.10.1_rpi/sysroot/usr/lib/arm-linux-gnueabihf/libEGL*` and <br>
	`ls -l /opt/qt5.10.1_rpi/sysroot/opt/vc/lib/`. <br>
	and should not see any itmes marked in red.
3. Make sure that the configuration finishes without any errors.

Now it is finally time to build Qt for the RaspberryPi
```
make -j 4
make install
```
*Notes:*
1. Make sure to pass the number of cores you have available on your system to the make command in order to speed up the process
2. make will take a lot of time (~1.5 hours for me), so you might wanna go and have some lunch or dinner or late night snack…

## Upload Qt to the Pi
```
cd /opt/qt5.10.1_rpi
rsync -avz sysroot/usr/local/qt5.10.1_rpi pi@raspberrypi.local:/usr/local
```
*Note:*
As rsync needs to change the ownership of some of the copied files, it might run into permission trouble. If so, allow root login over ssh for this command and deny it again, if finished:

	(on the pi)
	```
	sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
	sudo nano /etc/ssh/sshd_config
	```
	uncomment PermitRootLogin and change argument to yes, should read `PermitRootLogin yes` afterwords
	```
	sudo service ssh restart
	sudo cp /etc/shadow /etc/shadow.bak
	sudo passwd root
	```
	Run `rsync -avz sysroot/usr/local/qt5.10.1_rpi root@raspberrypi.local:/usr/local` on the PC.
	If all files are copied succesfully, restore the old settings
	```
	sudo mv /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
	sudo service ssh restart
	sudo mv /etc/shadow.bak /etc/shadow
	```
## Configure QtCreator
All settings are done in Tools -> Options (DE: Extras -> Einstellungen)
1.  Add the Pi to the devices
	+ Geräte (linke Spalte) -> Geräte (Reiter oben) -> Hinzufügen -> Generisches Linux Gerät <br> Insert ip or hostname (*raspberrypi.local* by default) and user for the pi and your ssh key.
2.  Add Debugger
	+ Kit (linke Spalte) -> Debugger (Reiter oben) -> Hinzufügen -> /usr/bin/gdb-multiarch <br> *Notice* that we are entering here gdb-multiarch instead of the qt debugger. You might wanna check the location of your gdb-multiarch installation with `which gdb-multiarch` and use that.
3.  Add Compiler
	+ Kit (linke Spalte) -> Compiler (Reiter oben) -> Hinzufügen -> GCC -> C -> /opt/qt5.10.1_rpi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-gcc
	+ Kit (linke Spalte) -> Compiler (Reiter oben) -> Hinzufügen -> GCC -> C++ -> /opt/qt5.10.1_rpi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-g++
	+ make sure, that the ABI is set to "arm-linux-generic-elf-32bit".
	+ Once again: on a 32bit system, use …gcc-linaro-arm-linux-gnueabihf-raspbian/bin/…
4.  Add Qt version
	+ Kit (linke Spalte) -> Qt Version (Reiter oben) -> /opt/qt5.10.1_rpi/sysroot/usr/local/qt5.10.1_rpi/bin/qmake
5.  Combine everything into on kit
	+ Kit (linke Spalte) -> Kit (erster Reiter):
	+ Name: name your kit, for example "RPi3"
	+ Icon: if you wanna go crazy, add a raspberry
	+ Gerätetyp: Generisches Linux Gerät
	+ Compiler: select the one from (3)
	+ Debugger: select the one from (2)
	+ Qt-Version: select the one from (4)
6.  Hit "Ok". Make sure to select the RPi3 kit for your pi application and QtCreator is ready to go.
7.  Use all of your cores
    + With an open project, select "Projekte" in the left sidebar, then click on "Erstellen" in the RPi3 kit, expand the "Make" section in "Erstellungsschritte" and add `-j <corecount>` to "Kommandozeilenargumente". This last step has to be done for every project

## Configure project
There is not much to be done here, just one step in order to tell the QtCreator, to which folder to deploy the compiled program. Add to .pro file:
```
# rules for deployment.
target.path = /home/pi
INSTALLS += target
```
For pure Qt applications, everything is done now and ready to go. Just use CTRL-R to run the project. Our toolchain will automatically compile the programm, transfer it to the pi and run it there. All output of the programm is send back to us. To use the debugger, hit F5. This will start a debugging session and connect to the gdb server on the pi.

Have fun programming cool stuff! :)

## Cross compile with GUI and RDP
If you are developing applications with a gui, you surely want to have some kind of monitor to display it. Since QtCreator is starting the application over ssh, we need to explicitly tell the Pi to use a screen. I prefer using rdp to view the gui running on the Pi.

Raspbian comes with VNC Server by default, but remmina does not really work out of the box with it, so I found it to be mouch easier to use RDP instead. Remove VNC and install RDP on the pi:
```
sudo apt purge realvnc-vnc-server
sudo apt install xrdp
```
Log onto the Pi using an RDP client like remmina and open a terminal in the rdp session. Get the value of ```DISPLAY```:
```
echo $DISPLAY
```
It should give you something like ```:10.0```. Now enter this into the project settings of QtCreator. Therefore go to "Projekte -> Ausführen". At the bottom there is the menue "Ausführungsumgebung", where you can set environtal variables. Click on "Hinzufügen" and add the variable ```DISPLAY``` with the value you got previously.

Now you should at least have some kind of graphical output in your rdb session if you deploy and run the project. If it looks weird and behaves improperly, try using another platform. Have a look into ```/usr/local/qt5.10.1_rpi/plugins/platforms```. You should see a bunch of libs there for the available platforms. Pass one of these into your project by specifying the command line argument ```-platform <platform>```in "Projekt -> Ausführen". ```-platform xcb``` has worked best for me.

To use another screen (e.g. touchscreen, monitor), simply get the ```DISPLAY``` value for this specific screen and adjust QtCreator accordingly.

## Add external libraries
In order to use external libraries, install them on the pi and then update your `/opt/qt5.10.1_rpi/sysroot`.<br>
For wiringPi, it goes like this:

Installing wiringPi on the pi:
```
sudo apt install git-core
cd && git clone git://git.drogon.net/wiringPi
cd wiringPi
./build
```
Then update the PC
```
rsync -avz pi@raspberrypi.local:/usr/local/lib /opt/qt5.10.1_rpi/sysroot/usr/local
rsync -avz pi@raspberrypi.local:/usr/local/include /opt/qt5.10.1_rpi/sysroot/usr/local
```
Now the compiled libraries are in `/opt/qt5.10.1_rpi/sysroot/usr/local/lib` and the headers in `/opt/qt5.10.1_rpi/sysroot/usr/local/include`. So tell Qt about this by adding to the end of `.pro`:
```
LIBS += -L/opt/qt5.10.1_rpi/sysroot/usr/local/lib -lwiringPi
INCLUDEPATH += /opt/qt5.10.1_rpi/sysroot/usr/local/include
```
Now you are good to go, but be aware of the fact, that you have to sysnc the pi's sysroot with the version on your PC everytime the library is updated.

## Add another Pi
Cross compiling qt for another Pi is now quite easy. You just need to put Qt on it and rock'n'roll:
1. [Prepare Pi](#prepare-pi)
2. [Upload Qt to the Pi](#upload-qt-to-the-pi)

Add libraries as described above if neccassary.

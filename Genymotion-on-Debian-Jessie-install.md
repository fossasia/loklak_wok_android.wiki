The loklak_wok Alpha build link for later on or if you have a phone or tablet.
[loklak_wok_20151129.apk](https://t.co/wROi29pS42)

### Install Genymotion on Debian Jessie

Can also be used for games on your desktop.
Source is in German. [Here](http://www.all4pages.com/2015/09/23/genymotion-auf-debian-jessie-installieren/)
Posted SEP 23 2015 by MICHAEL ROSKOSCH in GENERAL, ANDROID, DEBIAN JESSIE, DEVELOPER ENVIRONMENT
Edited and tested 2 Dec 2015 by @smokingwheels.

The installation of Genymotion is very simple on Debian Jessie taking into consideration a few things after the installation.

First download is the latest version of Genymotion Linux Debian 64 bit (the 32-bit version is available only for Ubuntu available). You find the download at the bottom on this page [Genymotion Downloads](https://www.genymotion.com/#!/download) , select the Linux operating system.

Then you need the VirtualBox by Oracle and that in turn requires Java (best the current Java 8 from Oracle).
The VirtualBox there in the current version 5.x.x is [Here](https://www.virtualbox.org/wiki/Downloads)
Alternatively, you can install the version 4.x.x of the Debian Package Manager (apt-get install virtualbox). When I wrote the article the current version was the 4.3.30 and Genymotion recommends at this time at least the version 4.3.12. It should fit so. However, I have used the version 5.0.4 and make everything work smoothly.

So, and then we need yet, as already mentioned, the Java 8. To keep this up-to-date, it is advisable in any case via the package manager to install this. However, we must help a source list of APT a foreign sources in our. This source however can be trusted in my opinion.

So we with the installation of Java started, then the VirtualBox and most recently Genymotion.

### Installation Oracle Java 8

The Debian Package Manager using the following commands you can carry 2 new sources by webupd8 in the sources list of APT.
Then you get still the key for these sources and install following Java 8.
```
su
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee /etc/apt/sources.list.d/webupd8team-java.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu trusty main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
apt-get update
apt-get install oracle-java8-installer
exit
```
You can display the Java version now using the following command.

`java -version`
The output should look like in this
```
java version "1.8.0_60"
Java(TM) SE Runtime Environment (build 1.8.0_60-b27)
Java HotSpot(TM) 64-Bit Server VM (build 25.60-b23, mixed mode)
```
If this is not the case, then you can set the Java version using the following command.
```
update-alternatives --config java
```
### Installation Oracle VirtualBox

As I said you can use the Debian Package Manager (apt-get install virtualbox), or download the newer version directly from Oracle. Family situations, nor even the link: https://www.virtualbox.org/wiki/Downloads
Ensure the right Linux distribution (Jessie) and the correct processor architecture (AMD64 for 64 bit) to choose from.
The file that is downloading can run easily a .deb and these as root to install the VirtualBox then.
You can rename the file to something like vb5-64.deb if you are typing or the version has changed later on.
```
su
chmod +x virtualbox-5.0_5.0.4-102546~Debian~jessie_amd64.deb
./virtualbox-5.0_5.0.4-102546~Debian~jessie_amd64.deb
Installation Genymotion
```
As described at the beginning, download the Linux variant of Genymotion see the following page: [genymotion downloads](https://www.genymotion.com/#!/download)

Then you make this file executable and install it in the `/opt/` directory.
You can rename the file to something like gm-2-64.bin if the version changes in the future.
```
su
chmod +x genymotion-2.5.2_x64_debian.bin
./genymotion-2.5.2_x64_debian.bin -d /opt/
```
Now, Genymotion is created in the directory `/opt/genymotion` 
If you want to start this now you very likely get a program crash.
```
cd /opt/genymotion/
./genymotion
```
In the log file from Genymotion, we get information that there are problems with the Qt libraries.
```
cat /root/.Genymobile/genymotion.log
```
We find there a line that looks like this:
`[Genymotion] [Fatal] Indicated mix incompatible Qt library (version 0 x 40806) with this library (version 0 x 40802)`

(needs comparing with source)
The Qt library from Genymotion is not compatible. To fix this, you no longer move all Qt files within from Genymotion to a new folder, so that Genymotion on this, but accessed from Debian. This access is done automatically if the corresponding files are no longer in the main directory of Genymotion. If you need them again later, then you have them in the new folder to the security.
```
cd /opt/genymotion/
mkdir QtLibs
mv *Qt*.so* QtLibs
```
When you now restart Genymotion, then 2-3 of this moved libraries might be missing, as these are not yet available in Debian.
I had four packages, which then contained the missing libraries.
```
cd /opt/genymotion/
./genymotion
```
Point out, I got the following error message:
`. / genymotion: error while loading shared libraries: libQtWebKit.so. 4: cannot open shared object file: no such file or directory`.
`. / genymotion: error while loading shared libraries: libQtScript.so. 4: cannot open shared object file: no such file or directory`.
`. / genymotion: error while loading shared libraries: libQtSql.so. 4: cannot open shared object file: no such file or directory`.
`. / genymotion: error while loading shared libraries: libQtSvt.so. 4: cannot open shared object file: no such file or directory`.

`To resolve`, you install the following packages with APT
```
apt-get install libqtwebkit4
apt-get install libqt4-script
apt-get install libqt4-sql
apt-get install libqt4-svt
```
```
cd /opt/genymontion
./genymotion
```

Then you can run Genymotion perfectly. Should you be missing any more Qt libraries in your system, then look for example "libQtSql Jessie" in your search engine for the missing file. You should then get exercise in which package this missing file is located.

Finally, you can create even a launcher which points to the file `/opt/genymotion/genymotion`
Or you can create a soft link in the Directory `/Users/local/bin/`, from this file to Genymotion from anywhere in the Terminal to start.


To get started with loklak_wok_android, download the APK file [Alpha build](https://t.co/wROi29pS42) using either Google Chrome or the stock Android browser.
Next, go to your app drawer and click Downloads; here you will find the file you just downloaded.
Open the file and install the app, you have to allow unsecured apps to install though.

loklak_wok_android tried on these devices so far.
 
HTC One XL APK 1.7 [Youtube](https://youtu.be/2iGju3yVVTk)
HTC Evo APK 1.8 [Youtube](https://youtu.be/ju9cmY4M5CQ)


Debian 8.2 Jessie

22-12-2015
Genymotion have updated there qtlibs to version 5 so you may skip these steps now I am not too sure but.

apt-get install libqtwebkit4
apt-get install libqt4-script
apt-get install libqt4-sql
apt-get install libqt4-svt  (Could not resolve this one)
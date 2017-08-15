# Background
blinky-dome can run on a raspi or odroid in headless mode.  A raspi can maintain a decent framerate when the number of pixels is small (like a bike or a totem) but struggles at larger sizes.  For those, an ODroid does the trick.

The key with both is to not do any OpenGL stuff.  That's the part that will drop you down to a framerate of like 5-10fps.

Our two main dependencies are LX and P3LX:
* LX
  * Lighting engine that just churns out calcs
  * No dependencies
* P3LX
  * GUI front-end around LX
  * Runs processing and does OpenGL stuff

So, headless mode in blinky-dome means "run LX but not P3LX".  Save your limited CPU cycles for doing blinky calcs, not openGL rendering.  This is why the [configs](https://github.com/star-cats/blinky-dome/tree/master/src/main/java/com/github/starcats/blinkydome/configuration) in blinky-dome are separated into `*Config` and `*GuiConfig extends *Config` classes -- the `*Config`'s should have no P3LX dependencies on them.

## A bit more complicated: fake headless
Now, the reality is even in headless, we DO have a processing dependency -- even without a GUI, we're using a bunch of processing utilities (image loading for color sampling, FFT, etc.).  This is a problem because Processing can run without a window driver, but it's hackish.  This means *we're going to jump through some hoops to make Processing run headless on raspi/odroid*.

Now, even though we're technically running a Processing applet even in headless, we're not actually *rendering* anything using Processing. We just want it's utilities, but the way its written requires the app to be a Processing applet to access it's utilities.  "Headless" blinky-dome is actually just a 1x1px Processing window that doesn't draw anything.  The problem is because it is _a_ window, it needs a window driver.  That's where the hacks are gonna come in.

A future TODO would be to completely remove the Processing utils completely so blinky-dome headless is not at all a Processing applet.  

# Provisioning a New Raspi/ODroid
This is some common setup to do with a new linux image on your embedded device.  Use the most lightweight distro for your platform (faster bootup times, more cpu spent on blinky calcs, etc.).  eg use one that doesn't come with an xwindow GUI... you're not going to be running this with the GUI, so don't waste resources on anything more than a command line.

These commands were done on odroid MATE, should be same on ubuntu flavors, your linux commands may vary.

## User Setup
Optional, but good practice not to use root credentials.  Especially since we're going to be running a few executables. 

After logging in as root,

```sh
# change root user pw
passwd

sudo install vim
useradd -d /home/starcat -m starcat
passwd starcat
sudo adduser starcat sudo
```

(If you want to use a different user than `starcat`, **be sure to change the init.d scripts appropriately!**)

## SSH config
```sh
sudo su - starcat

# <add your public SSH key to ~/.ssh for easy login>

# Lockdown sshd per https://help.ubuntu.com/community/SSH/OpenSSH/Configuring
sudo vim /etc/ssh/sshd_config
# eg 
# - set PasswordAuthentication no
# - add DenyUsers root
# - MaxStartups 2:60:10
```

## Hacks to Make Processing Work Headless
Processing can run on a headless display if you give it a "virtual frame buffer".  These steps taken largely from  https://github.com/processing/processing/wiki/Running-without-a-Display

```
sudo apt-get update
sudo apt-get install xvfb libxrender1 libxtst6 libxi6 
sudo Xvfb :1 -screen 0 1024x768x24 &
export DISPLAY=":1"
```

**Note the `export DISPLAY=":1"` line!** Any time you run a processing jar, this will have to be defined in the environment for Processing to be able to find the fame buffer.  We'll add it to a bootup script later.

## Oracle JDK vs OpenJDK
Without getting into a pissing fight about proprietary vs. open-source, last I tried it, the Oracle JDK performed better on ARM.  Got faster framerates with Oracle, and sound drivers worked with Oracle but not OpenJDK.  You should run Oracle JDK when running blinky-dome.

Rasbian [now ships with Oracle java](https://www.raspberrypi.org/blog/oracle-java-on-raspberry-pi/), but min (headless) distros might not have it.  To get it,

```
sudo apt-get install oracle-java8-jdk
```

When all is working, you should be able to run `java --version` and see Oracle JDK.

### Non Rasbian Oracle JDK
This is instructions I found that worked for non-rasbian oracle JDK:

Last I tried it, http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html was up to date:

```sh
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
```

## Misc Dependencies

### Audio
On Ubuntu MIN (but not Mate): Install pulseaudio to get sound-reactivity support:

```sh
sudo apt-get install pulseaudio
```

### Shell
On Ubuntu MIN (not Mate): Make bash default shell

```sh
sudo vim /etc/passwd
# add "/bin/bash" to starcat entry
```

# Checkpoint: Start the jar
If you got everything configured, go ahead and try to start the jar.

Per the main README, build the fatjar: `./gradlew headlessShadowJar` and scp it from `build/libs/blinky-dome-headless-all.jar` onto your odroidpi.

Then, on the odroidpi, first startup your virtual frame buffer to make Processing happy:

`Xvfb :1 -screen 0 1024x768x24`

Make sure pulseaudio is running.

Finally, run blinky-dome with:

`DISPLAY=\":1\" sudo java -jar blinky-dome-headless-all.jar`

Note the `DISPLAY=\":1\"` Xvfb trick from above, and note you have to run as sudo to make things like fc-output work.

Getting some blinky-blinks?  Great.  Now lets automate this so it all goes at startup.

# Install init.d scripts

To make everything startup automatically when you turn the device on (you're not going to be ssh'ing on-playa, are you?), we have a few init.d scripts.

We'll be running three/four services:

- `sc-Xvfb`: virtual frame buffer to make Processing happy
- `sc-pulseaudio`: Audio driver to read mic levels
- `sc-blinky-jar`: blinky-dome java
- Optional: `sc-fcserver`: Fadecandy server if using fadecandy LED driver in your config

SCP the scripts from https://github.com/star-cats/blinky-dome/tree/master/sc-initd-scripts onto your device, then follow the instructions on that README to get everything wired up for bootup.

Per [sc-blinky-jar](https://github.com/star-cats/blinky-dome/blob/master/sc-initd-scripts/sc-blinky-jar#L13), you need to put your blinky-dome jar into `/etc/starcats/blinky-dome-headless-all.jar`

And if running fadecandy, per [sc-fcserver](https://github.com/star-cats/blinky-dome/blob/master/sc-initd-scripts/sc-fcserver#L13), put your `bin/fcserver-rpi` into `/etc/starcats/fcserver-rpi` (even though it's called `-rpi`, it's really `-arm`, so it works on ODROID).

To test: run `sudo service fc-XXX start`.  If it all works, reboot your device and things should start blinking after a minute.

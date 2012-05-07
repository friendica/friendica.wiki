This guide was translated to [Japanese](http://oss.infoscience.co.jp/friendica/wiki/How-to%253A-Hosting-a-Friendica-site-at-home.html) you can find it on the site of [oss.infoscience.co.jp](http://oss.infoscience.co.jp/friendica/wiki/How-to%253A-Hosting-a-Friendica-site-at-home.html).

You can host a fully federated Friendica site at home using DynDns or a similar dynamic DNS service service - either on a physical computer of its own or in a Virtual Box. We have a ready-made and very easily configured Virtual Box image for this purpose. It makes 'home Friendica' a viable option for a great many people - not just 'geeks'.

**A couple of explanations**

A Virtual Box is a virtual computer installed within another computer. This is done by easy-to-use software. In effect, the virtual computer looks like window on your desktop (though you will usually keep that window hidden). For example: If you are running Microsoft Windows as your operating system, you can install a Virtual Box to run a GNU/Linux computer as a window within it. This can then be used to set up a server to run things like a Friendica site.

A dynamic DNS service solves the following common problem: You have a decent enough Internet connection to run a server at home. However, your IP (numerical) address changes periodically - possibly every 24 hours. For that reason, computers trying to communicate with your server wouldn't know how to reach you. By obtaining an address like ``me.dyns.org`` and installing software that periodically sends your current IP to the dynamic DNS service's server, you overcome that restriction - with ``me.dyns.org`` now rerouting to whatever your IP happens to be at any point in time.

If you do decide to use DynDns itself as your dynamic DNS service, you'll find that new accounts are no longer free, as they once were. But you get a 14 day free trial and pay just $20 a year if you decide to keep the service - considerably less than for most shared hosting deals (and with the additional advantage of having your data on your own desk!). Also, you can register up to 30 hostnames in that basic deal - meaning that you can use your home server for other web services beside Friendica. Here's where to look: http://dyn.com/dns/dyndns-pro-free-trial/

**How to do it**

1) Register a DynDns or similar account and install the respective/provided IP updater on your machine (that is the host computer). As explained above, this ensures that other sites can find your server, even though it is probably running on a dynamic IP. You will get a subdomain from the dynamic DNS service you choose: e.g. ``yourname.dyndns.org``

2) Install Virtual Box on your machine: [[https://www.virtualbox.org/]]. It's advisable to familiarize yourself with the program a little by reading the chapter **First steps** in its help pages. At the very least, for now, read sections 1.5 to 1.8. Be sure to read 1.9 later on, because it describes a very easy way to back up your server.

3) Download and unzip this image: [[http://downloads.friendica.eu/Friendica.zip]] Make a copy of it in case something goes wrong and you want to start over again.

4) In Virtual Box, set up a new virtual machine for a Linux/Debian system, specifying the downloaded disk as your hard disk. 256 MB of RAM should suffice. The network mode should be set to "bridged".

5) Start the new machine and log on as the (admin) user called "root" (password: "friendica"). At this point in time, the virtual machine is using a U.S. keyboard layout. If that's confusing you, take a look here: https://en.wikipedia.org/wiki/File:KB_United_States-NoAltGr.svg 

6) Enter the command ``ifconfig`` to discover the virtual machine's internal IP. The entry you are looking for will be something like this ``inet Address:12.345.678.9`` - **not** this one: ``inet Address:127.0.0.1``.

7) Configure your router to pass http to that IP. This means forwarding traffic on port 80 to it. Consult your router documentation on how to do this. Many routers have so-called rules that are pre-configured for you. If that's the case, this is the most common of them and will be called something like 'web' - meaning that you only have to enter the IP and activate it.

8) At the command prompt, type ``cd /root`` then ``bash setup-friendica.sh all``

9) You will prompted to change the keyboard configuration for your region and language, if you so wish.

10) You will be prompted to enter your (normal) email address, your domain (which should be your DynDns subdomain) and a legitimate SMTP account to relay mail from. The latter can be taken from the SMTP settings in any standard mail client you use - also use the port specified there. Your user name for this account will usually be your mail address (but just use the settings that work for the mail client) and your password is your standard mail password. 

11) Press ``crtl-x`` and then ``y`` to save these settings.

12) The process continues and asks you to select locales (or all) and whether you want to change the root password. Change the password and remember it. If you don't know what locales are, select ``all`` .

13) You are also asked for the admin mail address your Friendica site will use. Enter your normal email address.

14) When installation is complete, point a browser at your DynDns address and register an account on your new Friendica site using the admin email address you specified in #13.

_Note: Now that you have configured your router to forward port 80 to the virtual machine, you will need to make sure that the machine's IP doesn't change too often. The easiest way of achieving this is to check the router's DHCP settings and to set leases for the longest time period the router allows - e.g. three weeks. But that still means that your Friendica server may become unreachable after that time period, especially if you reboot it. To solve that problem. just run ifconfig again and reconfigure the router to reflect the new IP._

_Of course, if you are a GNU/Linux expert, you will know how to configure your virtual machine to use a static IP and solve the problem permanently._

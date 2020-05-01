![YIO Remote](https://ksr-ugc.imgix.net/assets/027/324/439/48d70a00287c06ba316639e1cb50ed23_original.jpg?ixlib=rb-2.1.0&crop=faces&w=1552&h=873&fit=crop&v=1574614151&auto=format&frame=1&q=92&s=05569929cda0488e7951aca2af8be208)

# What is the YIO Remote
YIO Remote is an open-source, Raspberry Pi Zero W based, high quality DIY touchscreen remote. It comes in a form of a self-assembly kit, made for smart home and tech enthusiasts, who like to tinker with electronics and software. 

It started as a hobby project, but after sharing it on the [Home Assistant Forum](https://community.home-assistant.io/t/touchscreen-remote-for-ha/99161), Marton was overwhelmed by the positive feedback and started working on a kit so people could easily build their own YIO Remote. After almost a year and lot of work later, the YIO Remote DIY kits were released at a kickstarter campaign.

# What is inside the YIO Remote?
The YIO Remote is a combination of a remote and a smart charging dock. But let's focus on the remote itself first. It has a CNC milled, bead blasted and black anodised housing with a 3D printed back plate. Features a 3.5" high resolution, 480x800 pixel, 18 bit color LCD panel with a glass capacitive touch panel. On the PCB, there is a proximity/gesture/ambient light sensor, a battery fuel gauge, a haptic motor driver, GPIO expanders to handle all the buttons and a lithium polymer battery charger. 

![YIO Remote](https://ksr-ugc.imgix.net/assets/027/337/323/df8876535f91b0e46870a0682308a0f9_original.png?ixlib=rb-2.1.0&w=680&fit=max&v=1574717739&auto=format&frame=1&lossless=true&s=331ef08ac92374c9a7c793e1af2ebee2)

The YIO Dock serves as the charging station for the remote and has some nice features too! It has a smart LED indicator that informs about different states like connection statuses, but also signals when it's about time to charge the remote. It houses infrared LEDs and an IR receiver for sending/learning IR commands accompanied by both Bluetooth and WiFi radios. There is also a 3.5 mm jack port connector for IR extenders.

The dock has the same CNC milled and finished aluminium body as the remote, a 3D printed insert and an acrylic plate on top that hides both the IR LEDs and IR receiver. The heart of the dock is powered by an ESP32 chip. The dock can be powered using the USB-C port, that adheres to the USB-C standards. You can use it with any charger that does too, from laptop to phone chargers. Just make sure it supplies 3 amps. The USB-C port can also be used to connect to your computer to debug and program it.

![YIO Remote](https://ksr-ugc.imgix.net/assets/027/431/920/b80e54a1ac0d84df551a8b71b112f21d_original.jpg?ixlib=rb-2.1.0&w=680&fit=max&v=1575580760&auto=format&frame=1&q=92&s=87d8a1a3d1c91fa06bf7aca35d47d875)


# Assembling the remote
Please keep in mind that even though it looks like a finished, retail product, it's actually a self-assembly kit you're backing. All it requires a day or two, the necessary tools and some soldering and maker skills to build a YIO Remote.

Click [here](https://www.yio-remote.com/assembly-guide) for the assembly guide or click [here](https://youtu.be/v4413mxCUZk) to view the assembly video.

**You will need the following tools to assemble the remote and dock:**

* Soldering iron
* Tweezers
* Flush cutter
* Glue and hot glue. We recommend B-7000 to glue in the display and parts in the dock. Superglue can leave white residue therefore not recommended.
* Polyimid tape

# Software
The software is open source and developed by the community. The code is available on our GitHub repository or join the discussion on the [forum](https://community.yio-remote.com/) or [chat](http://chat.yio-remote.com/). It is under heavy development thus constantly evolving and being extended with new features.

YIO Remote allows users to directly interact with their smart home hubs by using our modular integration system and extend its usage. An integration allows YIO to support its connected devices. Next to smart home hub integrations, direct device control is also supported, for example Spotify. 

**Supported integrations so far:**

* Home Assistant
* Homey
* Roon
* Spotify
* YIO Dock
We support various devices types, aka. entities. 

**Supported entities so far:**
* Lights
* Blinds
* Media players
* remote(infrared devices)
* Climate control

A beautifully designed user interface gathers all the various integrations and devices under one unified look. The UI was designed to be usable by anyone that can use a smarthome app. The goal was to provide UI choices that look clean and simple while offering as many features as possible.

If you're not into coding, but would like to follow the development of the project, we provide an SD card image and regular software updates. On top of that, we made the initial setup very simple. You can setup your YIO Remote with your smartphone or computer in just a couple of minutes. There's also a web configuration interface, where you can simple edit your configuration on the remote, add new entities or integrations, rearrange your UI pages and much more. Every change you make is automatically saved and live updated on the YIO Remote!

We created a guide on how to run the YIO Remote software on your PC or Mac. Check out the[wiki page](https://github.com/YIO-Remote/documentation/wiki/development) and give the app a test drive.

And we have many more ideas! We would love to hear your ideas too or if you're interested, join the development of the project!


# YIO in real life!
There have been a few, who had the chance to test ride the prototypes of the DIY kit. Check out these forum posts, about their experiences:

Markus' journey in Germany [click here](https://community.yio-remote.com/t/the-yio-remote-a-small-journey/240)
Niels' encounter in the Netherlands [click here](https://community.yio-remote.com/t/yio-the-first-encounter/283)
Markus' impressions from Switzerland [click here](https://community.yio-remote.com/t/yio-remote-first-impressions-or-yio-vs-neeo/374)

# How did it start?
Marton was looking at smart remotes on the market, but couldn't find anything that fitted his needs. He wanted something that he could use with my setup, not locked into any proprietary sytem and works locally. But most importantly, looks good both on the inside and outside.

For that reason Marro decided to build one myself. Here is a photo of how the remote evolved. 

![YIO Remote](https://ksr-ugc.imgix.net/assets/027/450/494/e9c094c1ea597834d7b2d269448dd6b7_original.jpg?ixlib=rb-2.1.0&w=680&fit=max&v=1575808891&auto=format&frame=1&q=92&s=dec02deaab1d6ae88537d252c7244ec3)

Marton being a designer, was not satisfied with the first version. It did all the things he was missing, but it looked bulky. It also needed a higher resolution screen, the charging was cumbersome and the wire ratsnest were a pain to the eyes. He set a new goal to improve upon all these and make it look like something you could find in stores.

![YIO Remote](https://ksr-ugc.imgix.net/assets/027/450/497/6a81ef6bf25b2d43fbe29f2f38d494fa_original.jpg?ixlib=rb-2.1.0&w=680&fit=max&v=1575808938&auto=format&frame=1&q=92&s=f59c117ea0fc33e9d073d8c6d94a3204)

And that is when the first version of the YIO Remote was born. It had no buttons, but it worked. After using it for an entire year, Marton decided to share it with the Home Assistant community. After that, things took off and together with a few enthusiasts, we have spent the rest of the year working towards the version that was made available as a kit on the kickstarter campaign.  

![YIO Remote](https://ksr-ugc.imgix.net/assets/027/431/548/e49eb98a516f24570ae828f1b9581aa3_original.jpg?ixlib=rb-2.1.0&w=680&fit=max&v=1575578334&auto=format&frame=1&q=92&s=80bb2f50d5c29b34480380ffa3aeb0ac)

Thinkers and DIY enthousiasts like us can build a remote by using their own parts and design or use the same [hardware parts](hardware-remote) for the best experience. Read more about the hardware and features [here.](hardware-remote)



## User interface.
The user interface is designed to be adoptable by anyone that can use a smartphone app. Our goal is to provide UI choices that look clean and simple while offering as many features as posible.

![YIO User interface](https://github.com/YIO-Remote/documentation/blob/master/images/ui-example.png) 

1. Notification indicator
2. Current time
3. Battery status indicator
4. Active page name
5. Group name
6. Group power switch
7. Entity
8. Entity power switch
9. Active page selection
10. Page selection.



### Pages
The interface selection is based on pages that can be swiped left and right. A page can either be the favourite, settings page or custom pages. Pages have an image header providing more visual information to a page. A page could be used to segment rooms, areas, a specific purpose or anything else that makes sense to you.

![YIO Pages](https://github.com/YIO-Remote/documentation/blob/master/images/ui-pages.png) 

### Groups
A custom page consists of one or more groups. Groups are a set of entities that can be defined by the user. Groups are another way of organizing entities. A group can be configured to have a group switch, this switch can turn on/off every device within the group at once.
![YIO Groups](https://github.com/YIO-Remote/documentation/blob/master/images/ui-groups.png) 

### Favorites page
The favorites page is a reserved page that do not show groups but entities directly. The favorites page is a optional page that like all pages can be sorted at any place.
![YIO Favorites](https://github.com/YIO-Remote/documentation/blob/master/images/ui-favorites.png) 

### Settings page
The settings page is a reserved page that offers all user settings. The settings page is a optional page that like all pages can be sorted at any place.
![YIO settings](https://github.com/YIO-Remote/documentation/blob/master/images/ui-settings.png)

### Profiles
Profiles can be selected by holding the status bar for 1 second. A profile consist of a group of pages.
Every user can have their own UI preferences. Configurate profiles through the web configurator.
![YIO Profiles](https://github.com/YIO-Remote/documentation/blob/master/images/ui-profiles.png)


#### Customization
The YIO interface can be configured by using the web configurator. Here the user can add Profiles, Pages, Groups and manage their integrations, settings and entities.


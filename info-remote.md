# The remote
The YIO remote references to the DIY kit remote. Eventhough the YIO remote looks and feels like a big company's retail product, it's actually a DIY project based on specific hardware sometimes referenced as the development kit as we are using it for development and testing of the YIO-Software and YIO-os. Thinkers and DIY enthousiasts like us can build a remote by using their own parts and design or use the same [hardware parts](hardware-remote) for the best experience. We are working on a DIY kit so we can provide most of the parts you will need to build a YIO remote yourself. Read more about the hardware and features [here.](hardware-remote)


## Core
The YIO remote uses a powerfull core to interact with 3rd party hubs and devices by using integrations and offer controll of all end nodes like lights uniformly through the user interface. The YIO-Software provides the UI components and handelin, while the intergration intermediates between the end node or hub and the YIO userinterface.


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


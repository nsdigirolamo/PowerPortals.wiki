# PowerPortals Wiki Home
## Introduction
Welcome to the PowerPortals wiki! This page will explain the features of the PowerPortals plugin. PowerPortals adds interconnected portals that players can use to travel. There are currently two kinds of portals, and their designs are shown below. Both portals must be built _exactly_ as shown. The first line of the sign should have the name of the portal.

<img src="https://i.imgur.com/fgRovSm.png" alt="an example of a powerportal" width=40%/>

<img src="https://i.imgur.com/j5Vw8GH.png" alt="an example of a powerportal" width=40%/>

## Using PowerPortals
After right-clicking the portal's lever, the portal will tell the player it is registered. Players can have a maximum of 20 portals at any given time, which can be changed in the plugin's config file. A portal will not be unregistered unless it is destroyed. Be careful, because any player can destroy a portal and unregister it!

If the portal is built correctly and is still not registering, try clearing blocks around the portal and trying again. The plugin checks to make sure the portal has open space around it, so there may be some spare blocks that make the checks fail. Once a portal is registered, it is ready to be used! Right-click the lever after registering a portal and it will be activated. Use `/link <portalName>` to link an activated portal to another portal. If the exit portal has a password it will need to be provided via `/link <portalName> <password>`.

## Other Features
* `/portals <pageNumber>` provides a list of portals a player owns. If the player has permission, they can use `/portals all` and see a list of all portals.
* `/ppassword <portalName> set <password>` lets a player set a password for their portal. Players will only be able to link to a password protected portal if they know the password. `/ppassword <portalName> delete` removes the portal's password.
* `/pwarp <portalName>` warps a player to a powerportal without having to activate an entrance portal first. Players do not have permission to use this command by default. If the exit portal has a password it will need to be provided via `/pwarp <portalName> <password>`.








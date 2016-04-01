
## Welcome

* [What is d3?](#what-is-d3)
* [History](#history)
* [Installing d3](#installing-d3)
* [Basic vocabulary](#basic-vocabulary)
  * [Basename](#basename)
  * [Version](#version)
  * [Revision](#revision)
  * [Edition](#edition)
  * [Package](#package)
  * [Receipt](#receipt)
  * [Status](#status)
  * [Puppytime!](#puppytime)
* [Documentation](#documentation)
* [License](#license)


## What is d3?

d3 is a package deployment and patch management system for OS X that enhances the 
Casper Suite from [JAMF Software](http://www.jamfsoftware.com/). It was created by Pixar Animation Studios.

d3 adds these capabilities and more to Casper's package handling:

* Automatic software updates on clients when new versions are released on the server
* Pre-release piloting of new packages
* Customizable slideshow presented during logout/reboot installs
* Installs and uninstalls are conditional on the exit status of pre-flight scripts
* Packages can be expired (auto-uninstalled) after a period of disuse
* Both the client and admin tools are command-line only and fully scriptable
* Admin command-line options allow integration with developer workflows and package-retrieval tools

d3 is written in Ruby and available as a [github project](https://github.com/PixarAnimationStudios/depot3) and a [Ruby gem](https://rubygems.org/gems/depot3/) called 'depot3'. It interfaces with Casper mostly via it's REST API using the [JSS Ruby module](https://github.com/PixarAnimationStudios/ruby-jss). It also accesses the JSS's backend MySQL database directly to provide enhanced features.

d3 was written to meet Pixar's needs, in our relatively simple Casper environment. Our needs included:

* Fully usable from the command-line and scriptable.
* Ease-of-use for software developers to package, pilot, and deploy their wares.
* Automatic installation of software based on tags or group membership
* Automatic updating of installed software.
* The ability to pilot pre-release software, and disable auto-updating during pilot.
* Automatic removal of unused software

That said, part of the reason we've made it open-source is with the hopes that others will be able to improve it, making it useful for a wider range of Casper users.

##### What d3 isn't

d3 makes no attempt to automatically search and retrieve newly-available patches or updates from the internet. It works with packages you provide or create (d3 can build them for you!)

An eventual goal is to integrate a tool like [AutoPkg](https://autopkg.github.io/autopkg/) for this purpose.

d3 will not work with Cloud instances of the JSS. It requires MySQL access to the JSS database. 

It also requires that the the master distribution point be a regular fileshare distribution point, not a JDS.  There is minimal support for a cloud-based distribution point for failover access to package installers (the Casper REST API has no access to cloud distribution point data)


[(top)](#welcome)


## History

#### depot and d2
Nearly 30 years ago, Pixar's original NFS-based software deployment system for Unix workstations was called "depot". When it had outgrown itself, a replacement based on RPM packages was created and called "depot2", or "d2" for short. When Mac OS X arrived at Pixar in 2002, the Mac team adopted many of the Linux team's existing tools, including d2. 

#### PuppyTime!
d2 was useful as far it went, but Macs aren't Linux, and d2 couldn't handle the installation of .pkg's, especially those requiring a reboot. To deal with those, Pixar's Mac team created PuppyTime! - a system that could install .pkgs from a server, and if they needed a reboot, would queue them to be installed at the next logout. 

During logout installation, something had to be displayed on the screen, or the users would think the machine was crashed, and might force-reboot.  So puppytime would display a slideshow of cute puppies to let the users know what was up, and placate their mood.

#### d3
By 2008 the original developer of d2 had left, and d2's sustainability for the Macs was waning. Also, the world of Mac Sys Admins was changing to become what it is today. In 2009 the Pixar Mac team starting looking at third-party tools that might replace d2.  

Nothing seemed to be an exact fit for our needs, but the Casper Suite from JAMF Software seemed promising, and offered other tools very similar to our own home-grown Mac infrastructure. We realized that with a little customization, Casper could provide the features we wanted.  The first version of d3 was created in 2010 to add those features. 

The second version of d3, which utilised the newly-released Casper REST API, was presented at the 2012 JAMF Nation User Conference in Minneapolis. One of the first questions from the audience was "Is it open-sourced?", to which we had to say no. 

#### open-source
Since then, work has been progressing on the third version of d3 with a goal of enhancing its features and refactoring the code-base for eventual open-source release. The first step towards that goal was the 2014 release of the [ruby-jss](https://github.com/PixarAnimationStudios/ruby-jss), a Ruby module which provides quick-and-easy access to the Casper REST API. 

ruby-jss was created specifically as the API connection for d3, but has become useful in it's own right for all of our access to the API. d3 itself took another 18 months before the first upload to [github](https://github.com/PixarAnimationStudios/depot3).

[(top)](#welcome)


## Installing d3

To start using d3 with your JSS Take a look at the [Setup Guide](https://github.com/PixarAnimationStudios/depot3/wiki/home#table-of-contents)

[(top)](#welcome)

## Basic Vocabulary

The following terms are fundamental to understanding any discussion of d3.

### Basename

A basename in d3 is a word used to identify all packages that install any version of the same thing. Every package has a basename, and will share it with other packages that install the same thing. For example "transmogrifier" could refer to all packages in d3 that install any version of Transmogrifier.app. 

When a basename alone is used to specify a package, it always refers to the currently live package ([see Status below)](#status) for the basename. 

[(top)](#welcome)


### Version

Every package also has a version, which is the version of the thing installed by the package. A package that installs Transmogrifier might install version 2.1.2, while another package that installs Transmogrifier might install version 2.2.3. Versions can include any alpha-numeric characters, e.g. "12.5a3", but they can't include spaces, which will be converted to underscores.

[(top)](#welcome)


### Revision

A package's revision is an integer representing how many times a single version of a basename has been added to d3. 

When Transmogrifier 2.2.3 is added to d3 for the first time, it's revision will be 1.  Later, a problem may be discovered with the .pkg itself, and a new .pkg for version 2.2.3 might be created. When added to d3, the fixed .pkg will have revision 2.

[(top)](#welcome)

### Edition

The edition is a combination of basename, version, and revision of a package, joined by hyphens. It is a unique identifier for each package in d3.

For example, there might be three editions of the basename 'transmogrifier' in d3 at the same time:  transmogrifier-2.1.2-1, transmogrifier-2.1.2-2, and transmogrifier-2.2.3-1. When specifying any package that isn't live ([see Status below)](#status), the edition is used to identify it.

Only one edition of a basename can be installed at a time.

[(top)](#welcome)

### Package

A package in d3 is a package in Casper. It can be used as any other package in Casper, in policies and Casper Remote (but be careful with that!). When a package is added to d3 (possibly by importing from an existing Casper package), extra data about it is stored in the JSS, which allows for d3's enhanced features. 

[(top)](#welcome)

### Receipt

A receipt is the on-disk representation of a d3 Package installed onto a client computer. Receipts have basenames, editions, and status, just like packages. Only one receipt per basename can be installed at a time. d3 receipts are stored separately from JAMF receipts and Apple .pkg receipts.

[(top)](#welcome)

### Status

As a package spends time in d3, its status will change. Here are the statuses and a brief description of each. Receipts update their status from their matching package at every sync. For details about the signifigance of each status, see the full discussion of [packages](https://github.com/PixarAnimationStudios/depot3/wiki/Packages) and [receipts](https://github.com/PixarAnimationStudios/depot3/wiki/Receipts).

[(top)](#welcome)

##### pilot

When a package is first added to d3, it's considered to be 'in pilot'. Pilot packages are not yet approved for general deployment, but can be manually installed (i.e. 'piloted') on individual machines for testing purposes.

##### live

Once a package has been piloted and is ready for general deployment, it is released by making it 'live'.
  
There can only be one live package per [basename](#basename) at a time, and using a basename to refer to a package will always yield the currently live one (if any). 

##### deprecated

A package that was once live, but has been superceded by a newer edition of it's basename being made live.

##### skipped

A package that is older than the currently live one for its basename, but was never made live itself. 
  
##### missing

A package that is still listed in d3, but has been removed from Casper.  Or, a [receipt](#receipt) who's the matching package has status 'missing', or no longer exists in d3.

[(top)](#welcome)

### PuppyTime!

Some packages require a reboot, so auto-installing them can be problematic. 

When d3 installs a package that needs a reboot, it doesn't actually install it, but adds its edition to the "puppy queue" - a list of packages awaiting logout before they are installed.

When a package is added to the puppy queue, a policy is potentially triggered which can notify the user to log out as soon as possible.

When logout happens, a logout policy is execute which runs `puppytime`.

Puppytime examines the queue, and installs any packages listed. While doing so, it displays a slideshow - originally of cute puppies - to let the user know the machine isn't hung.

The default images that come with d3 are still puppies, but you can use any images you'd like.

When the installs are complete, puppytime will either:

- reboot the machine with `shutdown -r now`

or

- run a policy which will reboot the machine (and possibly do other things first)

[(top)](#welcome)

## Documentation

The [GitHub project wiki](https://github.com/PixarAnimationStudios/depot3/wiki) has the full documentation for Casper administrators who want to use d3.

The Ruby module documentation for both [d3](http://www.rubydoc.info/gems/depot3), and [ruby-jss](http://www.rubydoc.info/gems/ruby-jss) are available for developers who wish to contribute, or just use the modules for their own projects.

[(top)](#welcome)

## Contact

Hopefully the [documentation](https://github.com/PixarAnimationStudios/depot3/wiki) is enough to get you going. I'm happy to provide as much assistance as I can, but please be patient if I'm unable to respond quickly. The [#d3 channel in Slack](https://macadmins.slack.com/messages/#d3/) exists for general discussion, questions, and mutual assistance. Remember, this is the first version released outside of our environment.

* [Email](mailto:d3@pixar.com)
* [Macadmins Slack Channel](https://macadmins.slack.com/messages/#d3/) (@glenfarclas17)

## License

Copyright 2016 Pixar

Licensed under the Apache License, Version 2.0 (the "Apache License")
with the following modification; you may not use d3 except in
compliance with the Apache License and the following modification to it:

Section 6. Trademarks. is deleted and replaced with:

  6\. Trademarks. This License does not grant permission to use the trade
  names, trademarks, service marks, or product names of the Licensor
  and its affiliates, except as required to comply with Section 4(c) of
  the License and to reproduce the content of the NOTICE file.

You may obtain a copy of the Apache License at

   [http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software
distributed under the Apache License with the above modification is
distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied. See the Apache License for the specific
language governing permissions and limitations under the Apache License.

[(top)](#welcome)

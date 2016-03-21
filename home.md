# D3 Documentation

This is the place for Casper Admins who want to use d3 to enhance package management with their Casper installation.

The Ruby module documentation for both [d3](http://www.rubydoc.info/gems/depot3), and [ruby-jss](http://www.rubydoc.info/gems/ruby-jss) are available for developers who wish to contribute, or just use the modules for their own projects.

For a general overview, and some basic d3-vocabulary, please read the [Welcome Page](http://pixaranimationstudios.github.io/depot3/index.html)

Feedback is encouraged! d3 was developed in a closed environment to meet our very specific needs. While it won't be for everyone, we hope others will contribute to making it better and more widely used. 

Here's how to contact us:

* [Email the developer](mailto:d3@pixar.com)
* [Macadmins Slack Channel](https://macadmins.slack.com/messages/#d3/) (@glenfarclas17)


## Table of Contents

* [Welcome to d3](http://pixaranimationstudios.github.io/depot3/index.html)
  * [What is d3?](http://pixaranimationstudios.github.io/depot3/index.html#what-is-d3)
  * [History](http://pixaranimationstudios.github.io/depot3/index.html#history)
  * [Basic Vocabulary](http://pixaranimationstudios.github.io/depot3/index.html#basic-vocabulary)

* [Setting up d3](Setup)
  1. [Preparing the servers](Setup-server-prep)
  7. [Policies, Scripts, and Extension Attributes](Setup-policies-scripts-eas)
  2. [Installing d3 on your own machine](Setup-install-d3-on-your-mac)
  8. [Expiration setup](Setup-expiration)
  2. [Editing the config files](Setup-config-files)
  3. [Adding your first package](Setup-add-first-package)
  4. [Deploy your first package to your machine](Setup-manually-deploy)
  5. [Test sync for auto-updates](Setup-sync-auto-update)
  6. [Import packages from Casper](Setup-import-casper-packages)
  9. [Deploy d3](Setup-push-to-computers)

* [Packages](Packages)
  * [Status](Packages#status)
  * [Package properties](Packages#package-properties)
    * [Description](Packages#description) 
    * [Auto groups](Packages#auto-groups)
    * [Excluded groups](Packages#excluded-groups)
    * [Pre- and Post- scripts](Packages#pre-and-post-scripts)
      * [Exit status 111 on pre- scripts](Packages#exit-status-111-on-pre--scripts) 
    * [Prohibiting process](Packages#prohibiting-process)
    * [Remove first](Packages#remove-first)
    * [Uninstallable](Packages#uninstallable)
    * [Reboot (PuppyTime!)](Packages#reboot--puppytime--)
    * [OS limitations](Packages#os-limitations)
    * [Expiration](Packages#expiration)

* [Receipts](Receipts)
  * [Status](Receipts#status)
  * [Freezing](Receipts#freezing)
  * [Reports](Receipts#reports)   

* [Client](Client)
  * [d3 command-line utility](Client#d3-command-line-utility)
	  * [installing packages](Client#installing-packages)
	    * [piloting](Client#piloting)
	    * [conditional installs](Client#conditional-installs)
	    * [uninstalling](Client#uninstalling)
	  * [Getting Info About Packages](getting-info-about-packages) 
	  * [Syncing](Client#syncing)
	  * [force](Client#force)
  * [Expiration](expiration)
    * [d3RepoMan](Client#d3RepoMan)
  * [puppytime](Client#puppytime)
    * [puppy queue](Client#puppy-queue)

* [Admin](Admin)
  * [d3admin](Admin#d3admin)
    * [add](Admin#add)
    * [edit](Admin#edit)
    * [make live](Admin#make-live)
    * [delete](Admin#delete)
    * [package searches](#Admin#package-lists)
    * [reports](Admin#reports)
  * [Auto-cleaning](Admin#auto-cleaning)

* [Configuration](Config)
  * [jss_gem.conf](Config#jssgemconf)
  * [d3.conf](Config#d3conf)
  * [admin keychains](Config#admin-keychains)
  * [casper policies and scripts used by d3](Configuration#policies-and-scripts-used-by-d3)
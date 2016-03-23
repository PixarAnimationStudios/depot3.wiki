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
	  * [Scoping](Packages#scoping)
	     * [Auto groups](Packages#auto-groups)
	     * [Excluded groups](Packages#excluded-groups)
	  * [Pre- and Post scripts](Packages#pre-and-post-scripts)
	     * [Exit status 111 on pre- scripts](Packages#exit-status-111-on-pre-scripts)
	  * [Prohibiting process](Packages#prohibiting-process)
	  * [Removable](Packages#removable)
	  * [Remove first](Packages#remove-first)
	  * [Reboot (PuppyTime!)](Packages#reboot-puppytime)
	  * [OS limitations](Packages#os-limitations)
	  * [Expiration](Packages#expiration)

* [Receipts](Receipts)
  * [Status](Receipts#status)
  * [Updating receipts](Receipts#updating-receipts)
  * [Freezing](Receipts#freezing)
  * [Reports](Receipts#reports)   

* [Client](Client)
	* [The d3 command-line utility](Client#d3-command-line-utility)
	* [Receipts](Client#receipts)
	* [Installing Packages](Client#installing-packages)
	  * [Piloting](Client#piloting)
	  * [Uninstalling](Client#uninstalling)
	  * [Conditional Installs and Uninstalls](Client#conditional-installs-and-uninstalls)
	* [Syncing](Client#syncing)
	  * [Freezing](Client#freezing)
	* [Scoping](Client#scoping)
	* [Force](Client#force)
	* [Expiration](Client#expiration)
	  * [d3RepoMan](Client#d3repoman)
	* [PuppyTime](Client#puppytime)

* [Admin](Admin)
	* [d3admin](Admin#d3admin)
	  * [walkthru](Admin#walkthru)
	  * [command-line](Admin#command-line)
	* [Adding packages](Admin#adding-packages)
	  * [Importing existing Casper packages](Admin#importing-existing-casper-packages)
	* [Editing packages](Admin#editing-packages)
	* [Making packages live](Admin#making-packages-live)
	  * [Rolling back](Admin#rolling-back)
	  * [Auto-cleaning](Admin#auto-cleaning)
	  * [Make-live script](Admin#make-live-script)
	* [Deleting packages](Admin#deleting-packages)
	* [Searching for packages](Admin#searching-for-packages)
	* [Client reports](Admin#client-reports)
	* [Environment](Admin#environment)

* [Configuration](Config)
  * [jss_gem.conf](Config#jssgemconf)
  * [d3.conf](Config#d3conf)
  * [admin keychains](Config#admin-keychains)
  * [casper policies and scripts used by d3](Configuration#policies-and-scripts-used-by-d3)
# Receipts

A receipt is a d3 package that's been [installed](Client#installing-packages) on a computer. 

d3 keeps track of what's installed by maintaining a set of receipts on the local disk. These receipts are separate from the JSS package receipts, and also different from the Apple package receipt system available via `pkgutil`. A d3 receipt stores all info needed to work with the package after installation. 

Working with receipts on a managed computer is done with the [d3 command-line utitlity](Client#d3-command-line-utility), the client-side d3 tool.

Admins can generate reports about receipts on computers using [d3admin](Admin#d3admin)

* [Status](#status)
* [Updating receipts](#updating-receipts)
* [Freezing](#freezing)
* [Reports](#reports)


## Status

Like [packages](Packages#status), receipts have a status. Their status is tied to that of the package with the same [edition](Welcome#edition) and is updated at [sync time](Client#syncing) if the package's status has changed. 


##### pilot

Receipts that are newer than the currently [live](Packages#live) package for their [basename](Welcome#basename) have the status 'pilot'.

A receipt that's in pilot is ignored during a [`d3 sync`](Client#syncing) so it won't get any automatic updates if another edition is made live. However, if the matching package becomes live, so will the receipt. 

##### live

A live receipt indicates that the item installed is the currently default [edition](Welcome#edition) of that basename for general deployment.
  

##### deprecated

A deprecated receipt means that a newer [edition](Welcome#edition) of the basename has been made [live](Packages#live) on the server. This computer will get that newer edition at the next [sync](Client#syncing), unless the deprecated receipt is [frozen](#freezing).

##### skipped

If a piloted receipt becomes skipped, it still will not be updated during a sync. The admin who piloted it is responsible for making sure test machines are taken out of pilot as needed. See [Client - piloting](Client#piloting).

##### missing 
A missing receipt is one where either...

* The matching package is also [missing](Packages#missing)

or

* The matching package is no longer in d3.

In either case, the receipt can't be uninstalled using the normal process (which uses `jamf uninstall`). Instead, if the package was a .pkg, the receipt will use it's Apple package-id, as stored in the OS's installer receipt database, to delete all the files installed by the .pkg.

If that fails, or if the package was a .dmg, the d3 receipt can be removed using the --force option with [`d3`](Client#d3-command-line-utility). 


## Updating receipts

During a [`d3 sync`](Client#syncing), the receipts on the local machine are updated to match their packages on the server. Here's what gets updated: 

* [status](#status)
* [pre- and post-remove scripts](Packages#pre-and-post-scripts)
* [removability](Packages#removable)
* [prohibiting-process](Packages#prohibiting-process)
* [expiration settings](Packages#expiration)

## Freezing

Sometimes you might want a computer to stay on a specific edition of a basename, and not get any updates if a new one becomes live. That can be accompished by 'freezing' the receipt with `d3 freeze <basename>`. 

Once frozen, that basename is skipped during the [d3 sync](Client#syncing) process, so no other edition of the basename will ever be automatically installed.

[Pilot](#pilot) receipts are already skipped during sync, due to their [status](#status) and their 'in-testing' nature. Freezing is independent of status. So if you freeze a pilot receipt, and that receipt becomes live, it will still be frozen.

There are three ways to 'unfreeze' a receipt:

* `d3 thaw <basename>`
* [manually install](Client#installing-packages) any edition of the basename (note if you install a pilot, it'll be in pilot and still won't auto update)
* [uninstalling](Client#uninstalling) the receipt


## Reports

Admins will sometimes need to see collective info about what receipts are on what computers. This is done using [d3admin's](Admin#d3admin) report function. Here are some examples:

* `d3admin report portland`  lists all receipts on the computer 'portland'
* `d3admin report portland --status pilot`  lists all pilot receipts on portland
* `d3admin report portland --frozen`  lists  all frozen receipts on portland
* `d3admin report testingd3 ` lists all computers with any edition of the basename 'testingd3'
* `d3admin report testingd3 --frozen` lists all computers with any edition of testingd3 frozen
* `d3admin report testingd3 --status pilot --status skipped` lists all computers with any pilot OR skipped editions of testingd3
* `d3admin report testingd3 --computer` list all receipts on the computer named 'testingd3', ignoring any basename 'testingd3' (forces the target to be interpreted as a computer, not a basename, in case you have both)

The data for these reports is Casper's inventory data, so it's only as up-to-date as the most recent recon for a computer. That date is shown in the lists in the "as_of" column.

Some of the receipt data, such as who installed it, when it was installed, and whether it is frozen, isn't available from the regular Casper inventory data. To get that, you'll have to use an extension attribute as described in the [Confuration section](Configuration#extension-attributes)

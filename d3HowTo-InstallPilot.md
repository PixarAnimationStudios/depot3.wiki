# How to install a pilot package

## Here's how:

Install a [pilot](Packages#status) package by using the  '[install](Client#installing-packages)' action of the d3 command, with the [edition](Welcome#basic-vocabulary) of the pilot package you want.

## Examples:

<pre>sudo d3 install filemaker-14.0.1-2</pre>

<pre>sudo d3 i sketchup-pro-16.4-1</pre>

## Discussion:

When an [edition](https://github.com/PixarAnimationStudios/depot3/wiki/Welcome#basic-vocabulary) is used to refer to a package on the server, that specific package is used, regardless of its [status](https://github.com/PixarAnimationStudios/depot3/wiki/Packages#status).

When a pilot package is installed, if that edition later becomes live, the receipt will also be marked as live at the next [sync](Client#syncing).

If a newer edition becomes live, the pilot will be updated (and no longer in pilot) at the next sync, unless the receipt is [frozen](Receipts#freezing).

## See also:

*   [Installing](Client#installing-packages)
*   [d3 command-line summary](d3_help)
*   [How to freeze a receipt](d3HowTo-FreezeReceipt)
*   [How do I report errors and problems with d3 or d3admin?]()
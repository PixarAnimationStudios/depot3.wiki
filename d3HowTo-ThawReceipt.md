# How To thaw a receipt

## Here's how:


[Thawing](https://github.com/PixarAnimationStudios/depot3/wiki/Receipts#freezing) (unfreezing) a receipt can be done in several ways:

*   the 'thaw' action of the d3 command with the [basename](https://github.com/PixarAnimationStudios/depot3/wiki/Welcome#basic-vocabulary) <span>of the receipt you want to thaw.</span>
*   manually installing any edition of the basename (perhaps with --force)
*   uninstalling the receipt

Once thawed, a

## Examples:

<pre>sudo d3 thaw filemaker</pre>

<pre>sudo d3 install sketchup-pro-16.0.2-1 --force</pre>

<pre>sudo d3 u transmogrifier</pre>

## Discussion:

Frozen receipts are ignored during the auto-update part of the [sync process](Client#syncing). As such, a frozen receipt will never be automatically updated when there's a newer live package on the server.

Thawing resets the receipt to normal, allowing it to be auto-updated at the during sync.

[d3admin](Admin) can be used to report computers with frozen receipts.

## See also:

*   [Freezing](Client#freezing)
*   [d3 command-line summary](d3_help)
*   [Report all computers with a receipt for a basename]()

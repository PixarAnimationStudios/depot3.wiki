# How to freeze a receipt

## Here's how:

[Freeze](Client#freezing) an existing receipt by using the 'freeze' action of the d3 command, with the [basename](Welcome#basic-vocabulary) of the receipt you want to freeze.

To freeze a receipt immediately upon installation, use the --freeze / -F option when [installing](Client#installing-packages).

## Examples:

<pre>sudo d3 freeze filemaker</pre>

<pre>sudo d3 install sketchup-pro-16.0.2-1 --freeze</pre>

## Discussion:

Frozen receipts are ignored during the auto-update part of the [sync process](Client#syncing). As such, a frozen receipt will never be automatically updated when there's a newer live package on the server.

This can be useful for piloting, or for holding groups of machines at a specific edition, while letting others stay up to date with the live package.

d3admin can be used to report about computers with frozen receipts.

## See also:

*   [Freezing](Client#freezing)
*   [d3 command-line summary](d3_help)
*   [Report all computers with a receipt for a basename]()



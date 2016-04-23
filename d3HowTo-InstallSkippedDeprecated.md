# How to install a skipped or deprecated package

## Here's how:

Install a [skipped](Packages#status) or [deprecated](Packages#status) package by using the '[install](Client#installing-packages)' action of the d3 command, with the [edition](Welcome#basic-vocabulary) of the package you want. Because the packages are older than live, you'll need to use [--force / -f](Client#force)

If you would like it to remain installed beyond the next [sync](Client#syncing), be sure to [freeze](Receipts#freezing) it while installing it or immediately after.

## Examples:

<pre>sudo d3 install filemaker-13-1 --force</pre>

<pre>sudo d3 i sketchup-pro-15.2-2 -f --freeze</pre>

## Discussion:

When an [edition](Welcome#basic-vocabulary) is used to refer to a package on the server, that specific package is used, regardless of its [status](Packages#status).

Deprecated and skipped packages are older than the currently live one for their [basename](Welcome#basic-vocabulary). If a receipt is found to be deprecated or skipped during a d3 sync, it will be updated to the live package unless the receipt is [frozen](Receipts#freezing).

## See also:

*   [Installing](Client#installing-packages)
*   [d3 command-line summary](d3_help)
*   [How to freeze a receipt](d3HowTo-FreezeReceipt)
*   [How do I report errors and problems with d3 or d3admin?]()

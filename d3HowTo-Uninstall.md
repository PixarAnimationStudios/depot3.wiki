# How to Uninstall a package

## Here's how:

Uninstall any receipt by using the '[uninstall](Client#uninstalling)' action of the d3 command, with the [basename](Welcome#basic-vocabulary) of the receipt you want.

If the package isn't removable, you'll get an error. The [--force](Client#force) option will **not** allow you to uninstall a non-removable package.

## Examples:

<pre>sudo d3 uninstall filemaker</pre>

<pre>sudo d3 u sketchup-pro</pre>

## Discussion:

Since only one receipt is allowed to be installed per basename at a time, receipts can always be referred to by their basename.

All d3 actions have short and long versions. The short version of 'uninstall' is 'u'

NOTE: Throughout the documentation "Uninstall" and "Remove" are synonyms.

## See also:

*   [Uninstalling](Client#uninstalling)
*   [d3 command-line summary](d3_help)
*   [How do I report errors and problems with d3 or d3admin?]()
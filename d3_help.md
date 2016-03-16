# d3 Help Summary
---

Below is the command-line help output for the d3 command. 

For details about using d3, inculding definitions of important terms, see the [introduction](Welcome) and [client documentation](Client).


## Help Output
```
d3: package/patch management & deployment tool to enhance the package-
handling capabilities of the Casper Suite from JAMF Software, LLC.

Usage: d3 action [target [...]] [options]
Use -H for help

Actions:
  install   i  <basename/edition>       - Install pkgs or queue for logout
  uninstall u  <basename>               - Uninstall pkgs
  freeze    f  <basename>               - Stop auto-updates of this basename
  thaw      t  <basename>               - Resume auto-updates of this basename
  dequeue   dq <basename>               - Remove a pending logout install
  sync      s                           - Update rcpts, update installed pkgs,
                                          do group-based auto-installs, &
                                          uninstall expired pkgs
  help                                  - Show this help info

List Actions:
  list-available  la                    - Live pkgs available to this computer
  list-installed  li                    - Pkgs installed on this comptuer
  list-manual     lm                    - Manually installed pkgs
  list-pilots     lp                    - Pilots on this machine
  list-frozen     lf                    - Frozen pkgs on this machine
  list-queue      lq                    - Pending puppy (logout) installs
  list-details    ld <basename/edition> - Pkg details
  list-files      ls <basename/edition> - Files installed by the pkg
  query-file      qf <path>             - Which pkgs install <path>

Options:
  -q, --quiet                  - Be as silent as possible,
                                 use twice for more silence
  -v, --verbose                - Give more detail about what's happening,
                                 use twice for more details
  -p, --puppies                - Do puppy installs now, instead of queuing
                                 When used with 'install', the pkgs
                                 pkgs are installed immediately
                                 When used with 'sync' any queued puppies
                                 are installed immediately
  -f, --force                  - Force d3 to perform unnatural acts
  -a, --admin <admin>          - The name of the admin using d3
  -N, --no-puppy-notification  - Don't run the puppy-notification policy
  -e, --expiration <days>      - With 'install', set a custom expiration
                                 if the pkg is expirable
  -d, --debug                  - Set verbosity and logging to full blast
  -V, --version                - Show d3 version info
  -H, --help                   - Show this help info

Notes
 - All <targets> can be a list of several, space-separated
 - When a basename is given as an argument, the currently live, queued,
   or installed edition is used
```
  
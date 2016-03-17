# Installing d3 on your first admin machine

Be sure to follow the steps in ["Preparing the servers"](Setup1-server-prep) first!



To continue setup, you need to install d3 onto your own machine, and start using d3admin.

d3 and d3admin are command-line tools. You'll be doing all this in a terminal.

## Installing the depot3 gem

the command `sudo gem install depot3 -n/usr/local/bin` should install the d3 libraries, the ruby-jss libraries and all other dependencies.

**IMPORTANT**: that `-n/usr/local/bin` is required for ElCapitan and higher, and wise for Yosemite and lower.

If you store rubygems in non-standard places, you might want to use the --install-dir option or set the GEM_HOME environment variable. By default, OS X (10.9 and up, which d3 requires) it should end up in 

/Library/Ruby/Gems/2.0.0/(gems/doc/bin..)

Once installed you should be able to access the executables in the bin directory of your system-wide gem home (/Library/Ruby/Gems/2.0.0/bin if you don't use something else)

You should leave those there, but symlink to them from elsewhere, like /usr/local/bin or /usr/local/sbin.

Test out that it's installed by typing `d3 --version`

## Initial configuration

### ruby-jss.conf for API and Database access
Make a copy of the example ruby-jss config file located in the "data" folder of the newly-installed gem. (e.g. /Library/Ruby/Gems/2.0.0/gems/ruby-jss-\<version>/data/ruby-jss.conf.example)

Open up your copy of ruby-jss.conf.example, and **read through it**, adding values as appropriate.  

**IMPORTANT:**  This is where you'll put the **read-only** account names you created in 
["Preparing the servers"](Setup-server-prep.md)

When finished, put your edited copy into /etc/ruby-jss.conf.  You'll also eventually be distributing this file to all your client computers.

### The d3 support folder

d3 keeps its working data in a support folder: /Library/Application Support/d3/. To set it up, grab it from inside the data folder of the newly installed depot3 gem (e.g. /Library/Ruby/Gems/2.0.0/gems/depot3-\<version>/data/d3/). Move or copy that d3 folder into /Library/Application Support/ and make sure it's not world or group writable.

### d3.conf for d3 client and admin settings.
In the d3 support folder you'll find an example d3 config file, d3.conf.example. Make a copy of it and open the copy in your preferred text editor.

Then **read through it**, adding values as appropriate.  

For some useful basic vocabulary, see [The d3 wiki](https://github.com/PixarAnimationStudios/depot3/wiki#basic-vocabulary)

**IMPORTANT:**   Credentials for read-write access will be dealt with in [Setup-d3admin](Setup-d3admin.md)

When finished, put your edited copy into /etc/d3.conf.  You'll also eventually be distributing this file to all your client computers.


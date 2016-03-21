# Setting up the config files

d3 needs two config files: one for the ruby-jss module to use for API and MySQL connections, and another for d3 itself. 

The files are self-documented, so please read through them to understand all the options.

After editing the files appropriately on your own machine, you'll be [deploying them to your managed computers](Setup-push-to-computers). 

## ruby-jss.conf for API and Database access
Make a copy of the ruby-jss.conf.example file. 

* If you installed d3 with the .pkg it will be in /etc/
* If you installed with "gem install" it will be in the "data" folder of the newly-installed gem. 
  
  (e.g. /Library/Ruby/Gems/2.0.0/gems/ruby-jss-\<version>/data/ruby-jss.conf.example)

Open up your copy of ruby-jss.conf.example, and **read through it**, adding values as appropriate.  

**IMPORTANT:**  This is where you'll put the **read-only** account names you created in 
["Preparing the servers"](Setup-server-prep)

When finished, put your edited copy into /etc/ruby-jss.conf.  You'll also eventually be [deploying it to your managed computers](Setup-push-to-computers). 


## d3.conf for d3 client and admin settings.


Make a copy of the d3.conf.example file. 

* If you installed d3 with the .pkg it will be in /etc/
* If you installed with "gem install" it will be in the [d3 support folder](Setup-install-d3-on-your-mac#the-d3-support-folder) at /Library/Application Support/d3/.

Then **read through it**, adding values as appropriate.  

For some useful basic vocabulary, see [the Welcome page](http://pixaranimationstudios.github.io/depot3/index.html#basic-vocabulary)

**IMPORTANT:**   Credentials for read-write access will be dealt with in [Configuring d3admin](Setup-add-first-package#configuring-d3admin)

When finished, put your edited copy into /etc/d3.conf.  You'll also eventually be [deploying it to your managed computers](Setup-push-to-computers). 

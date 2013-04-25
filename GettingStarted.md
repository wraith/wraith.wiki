# Configure a PackConfig

Create a pack.cfg according to http://wraith.botpack.net/wiki/PackConfig. This should contain only a list of hubs you plan to setup and should remain the same for every bot that you setup. This is a 1-time step. Save this file somewhere safe as you will need it for every bot you setup in the future.

# Setup Hubs

Do this on each shell that you want to run a hub on.

1. Download or compile a wraith binary
2. Initialize the binary with your PackConfig
<pre>
$ ./hub -Q
[now paste in your pack config when prompted]
</pre>
3. Enter bot config
<pre>
$ ./hub -C
</pre>
4. Enter binary password
5. Add the hub information at the top or bottom. Nothing else needs to change.
<pre>
hubnick IP
</pre>
6. Save+exit
7. Run hub
<pre>
$ ./hub
[pack] -hub- initiated (42371)
</pre>

## Connect to Hub

1. Telnet
<pre>
telnet hubip hubport
</pre>
2. When presented with a blank link, enter your username and then your password
<pre>
myusername
Enter your password
[password]
Connected to hub, running [pack] Wraith v1.4.3-385-g9fe105a(d) (1365199376)
</pre>
2. Set your console settings
<pre>
.console +mcobeus
</pre>


# Setup Leaf bots

Do this on each shell you want to run bots on.

1. Download or compile a wraith binary
2. Initialize the binary with your PackConfig
<pre>
$ ./wraith -Q
[now paste in your pack config when prompted]
</pre>
3. Enter bot config
<pre>
$ ./wraith -C
</pre>
4. Enter binary password
5. Add each bot that should run on _this shell only_
<pre>
botnick IP
botnick2 IP2
</pre>
6. Save+exit
7. Run bots
<pre>
$ ./wraith
[pack] -botnick- initiated (41552)
[pack] -botnick2- initiated (34723)
</pre>
8. Look on Hub connection, it will tell you what to do to add the leaf bot.
<pre>
[16:15:57] Telnet connection: alt.dotdev.org[67.43.228.158]/18424
[16:15:58] Refused bryan@alt.dotdev.org (invalid bot handle: botnick) (Add with '.newleaf botnick -telnet!bryan@alt.dotdev.org')
.newleaf botnick -telnet!bryan@alt.dotdev.org
Added new leaf: blah
Added host '-telnet!bryan@alt.dotdev.org' to leaf: blah
Bot config line (prefix host with '+' if ipv6):
blah * alt.dotdev.org
Saving userfile...
[16:16:44] Telnet connection: alt.dotdev.org[67.43.228.158]/19044
[16:16:45] Sending encrypted link handshake to blah...
[16:16:45] Linked to blah.
*** Linked to blah.
</pre>
9. The bot will automatically connect to EFNet


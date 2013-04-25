# Configure a PackConfig

Create a pack.cfg according to http://wraith.botpack.net/wiki/PackConfig

# Setup Hubs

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
[shatow] -hub- initiated (42371)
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
Connected to hub, running [shatow] Wraith v1.4.3-385-g9fe105a(d) (1365199376)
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
[shatow] -botnick- initiated (41552)
[shatow] -botnick2- initiated (34723)
</pre>
8. Look on Hub connection, it will tell you what to do to add the leaf bot.

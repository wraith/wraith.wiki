# Configure a PackConfig

Create a pack.cfg according to http://wraith.botpack.net/wiki/PackConfig

# Setup Hubs

1. Download or compile a wraith binary
2. Initialize the binary with your PackConfig
<pre>
./hub -Q
[now paste in your pack config when prompted]
</pre>
3. Enter bot config
<pre>
./hub -C
</pre>
4. Enter binary password
5. Add the hub information at the top or bottom. Nothing else needs to change.
<pre>
hubnick IP
</pre>
6. Save+exit
7. Run hub
<pre>
./hub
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

<password>

Connected to hub, running [shatow] Wraith v1.4.3-385-g9fe105a(d) (1365199376)
                        __  __   __
__  _  ______________  |__|/  |_|  |__
\ \/ \/ /\_  __ \__  \ |  \    _\  |  \
 \     /  |  | \// __ \|  ||  | |   \  \
  \/\_/   |__|  (____  /__||__| |___|  /
                     \/              \/

</pre>
2. Set your console settings
<pre>
.console +mcobeus
</pre>


# Setup Leaf bots
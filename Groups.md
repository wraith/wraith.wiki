## Goals

* Fix `.botjoin` not saving
 * Simply a userfile saving/loading/storage issue
* Allow segregating certain bots into groups so they can be controlled independently, replacing backup bots
 * MDK-style solution may suffice
* Implement `maxbots` and `minbots`
 * Groups would not help with this as you either get all or none of a group, picking only a few is the same problem as now, minus saving which channels bots are in
 * May only want _certain_ bots to participate in joining, not +B bots for instance.

## Groups

* Groups would consist of **1 or many** _bots_
* Channels would consist of **1 or many** _groups_

no more chrec, #chan = a group, users need to be in the group

Bot groups -
 * 1 set variable

* Given bots: `bot1, bot2, bot3, ..., botN`
* Given chans: `#chan1, #chan2, #chan3, ..., #chanN`
* Using groups: `group1, group2, group3, ..., groupN`

## Adding bots to groups
<pre>
.+botset bot1 group group1
.+botset bot1 group group2
.+botset bot2 group group2
.+botset bot3 group group1
.+botset bot4 group group1
</pre>

<pre>
GROUP 1         GROUP 2
-------         -------
bot1            bot1
bot3            bot2
bot4
</pre>

## Joining groups to channels
<pre>
.groupjoin #chan1 group1
.groupjoin #chan2 group1
.groupjoin #chan3 group2
</pre>

### Cmds
1. `groupjoin`
2. `grouppart`

### A better solution
Proposed is obvious interface but means rewriting every command with an equivalent group cmd.

#### Using groupcmd
<pre>
.gc group1 +chan #chan1
.gc group1 +chan #chan2
.gc group2 +chan #chan1
.gc group2 +chan #chan3
.gc group1 netmsg #chan1 test
.gc group1 bc * dump mode #chan1 +i
</pre>

#### Console like command
<pre>
.group group1
.+chan #chan1
.+chan #chan2
.+chan group2 #chan3
.group
-> group1
</pre>

 * Both solutions require every cmd_() function be updated to have a 'Group *group' parameter, and then to have the bot use it accordingly.
<pre>
 Cmd(Group group)
        if Bot is NOT is group
                return
        ...
</pre>
 * This could even be solved with a wrapper over every cmd in the dcc() and r_simul() code.
 * Perhaps just in the core_binds.c interface.

## Potential problems
<pre>
.+chan #chan1
</pre>

 * Should this join the entire botnet? (consisting of possibly 200 bots and 10 groups)
 * Or should it default to no bots joining if groups exist?
 * Should there be a 'group-default' variable for these situations?
 * Or should only bots not in groups join?

## Maxbots
Along with groups comes the maxbots feature.
<pre>
.groupcmd group1 +chan #chan1
.chanset #chan1 maxbots 10
</pre>

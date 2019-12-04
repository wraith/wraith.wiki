There are more advanced options listed under [[BotConfigFull]]. You really do not need to worry about them though.

(Lines in bold are not displayed while in the actual editor, but are presented here to help explain common questions.)

<pre>
# Lines beginning with # are what the preceeding line SHOULD be
# They are simply comments and are not parsed at all.

! username bryan
! homedir /home/bryan

# '|' means OR, [] means the enclosed is optional
# A '+' in front of HOST means the HOST is ipv6
# A '/' in front of BOT will disable that bot.
#[/]BOT IP|* [+]HOST|* [IPV6-IP]
<b>The above syntax proves to be confusing for <u>all</u>. 
Here are some examples:
botnick 1.2.3.4 *
botnick 1.2.3.4 some.vhost.com
botnick * another.vhost.com
botnick * *
#^^ This uses the default ip of the box ^^
botnick . <font color=red>+</font>some.ipv6.vhost.com
#^^ Note the '+' preceeding the vhost. This specifies to do an IPV6 lookup on the host.
botnick * * 1234:1234:1234::1234
botnick 1234:1234:1234::1234
botnick 1.2.3.4 * 1234:1234:1234::1235
botnick * +some.vhost.com 1234:1234:1234::1236
<hr>
Any number of bots can be listed here, one on each line.
</b>
</pre>

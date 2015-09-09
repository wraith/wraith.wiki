# 1.4.6
  * Disable demo TCL support by default to prevent confusion during build.
  * Avoid apparmor ptrace(2) warnings on Ubuntu
  * Allow 'set trace ignore' again. Undoes a change from 2005.
  * Fix ptrace detection on Linux
  * Fix broken startup with GCC from ports on FreeBSD.
  * Fix simulated terminal mode (-nt) defaulting to all console flags.
  * Fix simulated terminal mode (-nt) not having color supported.
  * Fix race between DCC and terminal output which could result in
    bolds being backwards (#86).
  * Fix TCL warnings during build if TCL is not being used.
  * Rework the build to parallelize better and rebuild some things less often.
  * GCC: Always link libstdc++ statically. This avoids distributing
    a binary that would rely on having a specific compiler version installed
    and avoids issues when updating the local compiler. This also fixes
    building a binary with GCC on FreeBSD and using it on a clang-only system.
  * Fix conversion of command passes from ancient 1.3 format.

# 1.4.5
  * Remove ahbl as it now positively identifies all hosts as abusive
    http://www.ahbl.org/content/last-notice-wildcarding-services-jan-1st

# 1.4.4
  * Read in /etc/hosts on startup
  * Fix 'bl %group cmd' giving incorrect message when group/bots not found.
  * Fix cmd_slowjoin eating the first channel option (This fixes groups support)
  * Fix help for 'topic' to show optional channel argument
  * Fix cmd_hublevel not properly requiring a hublevel argument
  * Fix build with clang (FreeBSD 10)
  * Fix startup crash when some shared library symbols were missing
  * Fix build on systems without working libssp
  * Fix build detecting invalid openssl installations (ones with only static libs)
  * Give hint on bot when disconnected from hub for reason
  * Fix cmd_netnick formatting issue with offline bots
  * Fix crash when built with clang (FreeBSD)
  * Binary now uses libelf internally for handling conf data.
  * Bot responses are now clear and nice. Recompile with your own list if you want
    in doc/responses.txt
  * Remove channel limit when limitraise is disabled (#77)
  * 'fork-interval' removed.
  * Build with -fstack-protector by default
  * Remove 60 process limit

# 1.4.3
  * Default 'set promisc' to ignore since it's usually a false positive
    and doesn't matter much.
  * Bots linking in must now have a matching host on their user to succeed linking.
    This was always requiring a valid host, but was not restricted to that bot.
  * Fix leaf bots being able to initiate userfile transfer to hubs
  * Protect binary updates so that only hubs can offer/send them
  * Fix backwards compatibility with older 1.2/1.3 bots
  * Fix vulnerability in linking

# 1.4.2
  * Prevent crashing on startup if openssl can not be loaded
  * Rename option -c to -m for 'manual' edit, and redirect -c to -C
  * Show a nicer compile error when BUILDTS unable to be determined / gmake is not used.
  * Show 'Do!' in 'chaninfo' for 'Voice-moderate' to be consistent with other flags.
  * Fix CALLERID not respecting ignores (#63)
  * When using msg OP, check for and allow '#chan PASS' as well as 'PASS #chan'
  * Warn when using 'chattr +a' as some users may expect it to be auto-op (#58)
  * Really fix CAPS/COLOR flood detection not obeying x|x flags
  * Support TCL 8.6 in the beta libtcl support (no scripting support yet)
  * Fix hub startup not respecting changed HUB lines in config
  * Fix './wraith -V' not showing the updated HUB info

# 1.4.1
  * Update server list, 'set -yes servers -' and 'set -yes servers6 -' to get new list.
  * Remove 'chanset +meankicks'. You can customize your kicks in doc/responses.txt and recompile.
  * Don't allow running as root
  * Don't allow more than 5 bots per binary.
  * Fix CAPS/COLOR flood detection not obeying x|x flags
  * Fix OPs engaging the mass flood protection
  * Fix +bitch not working under some conditions
  * Fix "+d virus" causing bots to enforce deop anyone who ops someone who opped a +d user
  * Fix compiling without TCL support (#50)
  * Reading in pack.cfg will now do some sanity checks
  * Add better explanation when rejecting botlink due to not being +o (#51)

# 1.4.0
  * Updated server list, 'set -yes servers -' and 'set -yes servers6 -' to get new list.
  * Change +bitch reaction to use normal queue for deopping opper/opped clients
  * Fix +take clearing -fastop (fixes #371)
  * Added botbitch to mmode (fixes #139)
  * Added SSL support
    This includes new set options: 'servers-ssl', 'servers6-ssl', 'server-port-ssl', 'server-use-ssl'
  * libcrypto (openssl) is now loaded at startup and is required.
  * Added TCL support. This is *only* a .tcl command currently, no scripts are loadable yet.
  * Fix blowfish not working correctly on 64bit
  * Suicide will now remove all bots related to the binary being removed (fixes #435)
  * FiSH message support added.
    * FiSH support for DH1080 key-exchange. 'keyx' command added to start from bot, and responds to key-exchanges.
    * Auto FiSH key-exchange when accepting users via callerid (controllable with set 'fish-auto-keyx')
    * Automatic re-key exchange after every message to avoid replay attacks (controllable with set 'fish-paranoid')
    * Set FiSH key via cmd_setkey and 'chanset fish-key'
    * Bot expires key exchange if there's no response in 7 seconds.
    * Bot expires key-exchanged keys after 60 minutes.
  * When 'mdop' protection is on, re-op all previously opped clients automatically.
  * When 'mop' protection is on, deop all previously regular clients automatically.
  * Add './wraith -V' which will display the packconfig that the bot is using.
  * Add cmd_newhub for adding a new hub. All bots will add this to their config.
  * Hubs can now be overridden inside the botconfig (-C)
  * Optimize userfile writing by doing it asynchronously
  * Groups support added. See: http://wraith.botpack.net/wiki/Groups
    * Add [bot]set var 'groups' to configure what groups bots are in
    * Add chanset 'groups' to take a list of groups that should join. 'chanset #chan groups { main backup }'
    * Added group support to 'botcmd': 'botcmd [*|&|?] %group cmd'
    * 'botjoin' and 'botpart' have been removed. Just use .+chan, .chanset, .botset to control groups.
    * Add command 'groups' to list all groups and which bots are in them.
    * Command 'channels' now accepts a '%group' param to show which channels a group are in.
    * Add '%group' support to 'bots' command.
  * Improve output of 'bots' command by displaying and sorting nodename
  * Minus chrec if .chattr set no flags
  * Added 'chanset +floodban' to ban clients that violate 'flood-chan' and 'flood-ctcp'
  * Bots now auto-reop other bots that get deopped
  * Bots now ask for ops quicker if another bot is opped
  * Bots now request/join +ilk channels much quicker
  * Add 'chanset revenge' which will react/kick/ban/remove users who kick/ban/deop bots.
  * Fix flood kicking not properly tracking multiple clients at once (#43)
  * Add chanset 'flood-bytes' to count how many bytes:second a user sends before getting kicked for flood. (#42)
  * Bot will now lockdown channel (+im) if banlist becomes full (#37)
  * Bot will now lockdown channel (+im) if a drone flood is detected (#37)
    * Add chansets 'flood-mchan', 'flood-mbytes', 'flood-mctcp' to control reactions to mass floods (#37)
  * Remove unneeded chanset 'nomassjoin'
  * Add chanset 'caps-limit' to handle % of message that can be in caps before kick (#8)
  * Add chanset 'color-limit' to handle how many color codes are allowed in a message before kick (#8)
  * Add chanset 'closed-exempt' which will allow exempting non-users (who are opped or voice) from being kicked. (fixes #171)
  * Tweak limit range checking such that bot will set limit less often
  * Bots now again respect devoices made by other bots and will not revoice those users.
  * Add chanset 'voice-moderate' which will auto set +m in '+voice' channel and devoice flooding clients instead of kick. (#48)
  * Bots now will enforce devoices made by ops (user +o) and allow any op (user +o) to revoice to disable that enforcement.
    This used to use +m to enforce/allowed revoicing.
  * Bots will now remember a client's flood/devoice settings if they cycle (#49)

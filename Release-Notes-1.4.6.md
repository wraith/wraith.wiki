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

# Nx Custom Commands

## REBT (Reboot console)

reboots the console, same result as holding the power button -> power options -> restart.

parameters: none. 

example: ```curl -Q "REBT" ftp://192.168.1.71```

## RTOP (Reboot to payload)

reboots the console using a payload specified, ONLY for non-mariko systems.

parameters: payload_pathname.

example: ```curl -Q "RTOP /bootloader/update.bin" ftp://192.168.1.71```

## RTOH (Reboot to hekate)

reboots the console using hekate with one of the following options:

0. no options (shorthand for RTOP /bootloader/update.bin)
1. launch config specified.
2. force hekate into menu.
3. launch hekate into UMS menu with sd card mounted.

parameters: option option_args.

example 0: ```curl -Q "RTOH 0" ftp://192.168.1.71```

example 1: ```curl -Q "RTOH 1 My Config Name" ftp://192.168.1.71```

example 2: ```curl -Q "RTOH 2" ftp://192.168.1.71```

example 3: ```curl -Q "RTOH 3" ftp://192.168.1.71```

## SHUT (Shutdown console)

reboots the console, same result as holding the power button -> power options -> power off.

parameters: none. 

example: ```curl -Q "SHUT" ftp://192.168.1.71```

## APID (List application process id)

Lists the current application process id (pid).

parameters: none.

example: ```curl -Q "APID" ftp://192.168.1.71```

## ATID (List application title id)

Lists the current application title id (tid).

parameters: none.

example: ```curl -Q "ATID" ftp://192.168.1.71```

## PIDS (List all process ids)

Lists all process ids (pids).

parameters: none.

example: ```curl -Q "PIDS" ftp://192.168.1.71```

## TIDS (List all title ids)

Lists all title ids (tids).

parameters: none.

example: ```curl -Q "TIDS" ftp://192.168.1.71```

## TRMP (Terminate process id)

Terminates a process id.

parameters: pid.

example: ```curl -Q "TRMP 31" ftp://192.168.1.71```

## TRMT (Terminate title id)

Terminates a title id.

parameters: tid.

example: ```curl -Q "TRMT 0x420000000007E51A" ftp://192.168.1.71```
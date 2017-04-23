rnet communications with a Russound whole-house audio system.

Usage: `rnet <port> <command> [<zone>] [<params>]`

Commands:
```
* all on
* all off
* on <zone>
* off <zone>
* source <zone> <source>
* volume <zone> <0..100>
* loudness <zone> on|off
* message <message>
* savestate <file>
* loadstate <file>
```
If rnet is started with only a port and no command then it will enter "monitor mode" where any events received on  the port will be dumped to stdout.

## State Files

State files contain commands that will set the state of one or more audio zones. They are plain text files that look like this:

```
zone1
        power: on|off
        source: 1..6
        volume: 0..100
        bass: -10..10
        treble: -10..10
        loudness: on|off
        balance: -10..10
        power: on|off
zone2
        ...
...
```

Note: If power is on, then the power line must be first and if it's off, it must be last!

## To Do

I need a cgi that can send commands to rnet. However, cgi is run from the www user and cannot access the serial ports. I should modify the rnet program to accept commands from a pipe (the same way I control mplayer). This should happen when I run rnet with just the port name on the command line. I think all I need to do then is read lines from stdin or a file named on the command line and run those commands.
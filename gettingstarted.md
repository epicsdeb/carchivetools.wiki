# Getting Started

## Configuration

Several [configuration files](/epicsdeb/carchivetools/blob/master/arget.pod#config-files)
are used by both the CLI tools and python API.  See
[carchive.conf.example](/epicsdeb/carchivetools/blob/master/carchive.conf.example)
for a list of options.

For a Channel Archiver accessible as "http://myca.local/cgi-bin/ArchiveDataServer.cgi", the following
is sufficient

    [DEFAULT]
    #urltype=classic # the default
    host=myca.local

Additional sections my be included, and used with the '-C <section>' arguement, or the 'arsetdefault("section")' function.

For an Archiver Appliance "host=http://hostname.local:17665/mgmt/bpl/getApplianceInfo"

    [DEFAULT]
    urltype=appl
    host=hostname.local:17665

If the URL scheme or path differs from the default, then the full UR should be given as 'url='.

## Testing

    $ arinfo # uses [DEFAULT]
    # or
    $ arinfo -C section # uses [section]

Will list all Channel Archiver archive keys, or 'All' for Archiver Appliance.
This demonstrates basic communication with the archive server.

## Python setup

    >>> from carchive.untwisted import *

The following examples will demonstrate both CLI (beginning with '$') and python (beginning with '>>>').

## Specifying Archive Keys (Channel Archiver only)

The Channel Archiver backend is capable of simultaneous searching of several Archive Keys.
The list of keys to search is given as a list of key names or numbers.
Names are allowed to contain wildcard characters '?' and '*'.
The default is '*' which will search all keys.

To search the keys 'key1', 'key2', and all keys beginning with 'other':

    $ argrep -a key1 -a key2 -a 'other*' ....

    >>> arsearch(..., archs=['key1','key2','other*'])


## Name Search

To perform a simple name 
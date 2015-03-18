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

For an Archiver Appliance "host=http://hostname:17665/mgmt/bpl/getApplianceInfo"

    [DEFAULT]
    urltype=appl
    host=hostname:17665

If the URL scheme or path differs from the default, then the full UR should be given as 'url='.
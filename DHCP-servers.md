In my research there were three DHCP server candidates that we considered for this project.

1. [DHCPd](https://www.isc.org/downloads/dhcp/) (isc-dhcp-server), the reference implementation from the ISC.
2. [Kea](https://www.isc.org/kea/), the successor to dhcpd, also from the ISC.
3. [Dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html), a popular free software implementation that is commonly used for Internet Connection Sharing (ICS) configurations.

Kea is the newest. It looks quite robust, and boasts a ton of useful sounding features. Notably, the ability to use a PostgreSQL database as the back-end for the lease database. However it was not (yet) available in the Raspbian package repositories, and I was apprehensive about the overhead of running a PostgreSQL server on a Raspberry Pi.

DHCPd was the next logical choice. Purpose-built, tried and true. While I'm absolutely positive that DHCPd would be capable of handling all of our DHCP needs, the format of it's [dhcpd.leases](https://linux.die.net/man/5/dhcpd.leases) file requires some more elaborate parsing than I was interested in. Especially given that...

Dnsmasq, while not purpose-built for DHCP, is a perfectly capable server and has a simple to parse leases file. Dnsmasq's leases file is a simple table with one lease entry per line with whitespace-delimited values. Easy.

So for the simple reason of convenience, Dnsmasq is the DHCP server of choice for this project. 

The Dnsmasq leases file is normally found at `/var/lib/misc/dnsmasq.leases`.

Command to run dnsmasq for testing: `dnsmasq -d -i <interface> --dhcp-range=<start_ip>,<end_ip>,5m`

Resources for Dnsmasq:
* https://wiki.debian.org/HowTo/dnsmasq
* https://wiki.gentoo.org/wiki/Dnsmasq
* http://lists.thekelleys.org.uk/pipermail/dnsmasq-discuss/2005q1/000143.html
* https://github.com/Illizian/dnsmasq-leases
* http://lists.thekelleys.org.uk/pipermail/dnsmasq-discuss/2016q2/010595.html

Also, for DHCPd:
* https://www.npmjs.com/package/dhcpd-leases
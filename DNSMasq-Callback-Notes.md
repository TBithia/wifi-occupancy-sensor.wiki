# Using DNSMasq Callback

`dnsmasq ... --dhcp-script=/path/to/callback_script.py` --dhcp-scriptuser <username>`

If `--dhcp-scriptuser` is not specified, the default is to run as root.

There is also a `--dhcp-luascript` variant, which is probably worth looking into for better performance.

# Actions

## add
```
>>> sys.argv[1:]
(add, 08:00:27:51:8b:ac, 172.20.56.177, debian-base)

>>> os.environ
{
	'DNSMASQ_DOMAIN': 'vboxnet0',
	'DNSMASQ_REQUESTED_OPTIONS': '1,28,2,3,15,6,119,12,44,47,26,121,42',
	'DNSMASQ_INTERFACE': 'vboxnet0',
	'DNSMASQ_TIME_REMAINING': '120',
	'DNSMASQ_SUPPLIED_HOSTNAME': 'debian-base',
	'DNSMASQ_LEASE_EXPIRES': '1508022630',
	'DNSMASQ_TAGS': 'vboxnet0'
}
```

## del

```
>>> sys.argv[1:]
('del', '08:00:27:51:8b:ac', '172.20.56.177', 'debian-base')


>>> os.environ
{
	'DNSMASQ_DOMAIN': 'vboxnet0',
	'DNSMASQ_INTERFACE': 'vboxnet0',
	'DNSMASQ_LEASE_EXPIRES': '1508023269'
}
```

## old
- ???

# Arguments
`action`, `mac`, `ip`, `dhcp-hostname`

# Environment Variables
`DNSMASQ_DOMAIN` - If the fully-qualified domain name of the host is known, this is set to the domain part. (Note that the hostname passed to the script as an argument is never fully-qualified.)

`DNSMASQ_SUPPLIED_HOSTNAME` - If the client provides a hostname, 

`DNSMASQ_LEASE_EXPIRES` - The time of lease expiry is stored in 

`DNSMASQ_TIME_REMAINING` - The number of seconds until lease expiry is always stored in 

`DNSMASQ_OLD_HOSTNAME` - If a lease used to have a hostname, which is removed, an "old" event is generated with the new state of the lease, ie no name, and the former name is provided in the environment variable 

`DNSMASQ_INTERFACE` - Stores the name of the interface on which the request arrived; this is not set for "old" actions when dnsmasq restarts.

`DNSMASQ_RELAY_ADDRESS` - Is set if the client used a DHCP relay to contact dnsmasq and the IP address of the relay is known.

`DNSMASQ_TAGS` - Contains all the tags set during the DHCP transaction, separated by spaces.

`DNSMASQ_REQUESTED_OPTIONS` - A string containing the decimal values in the Parameter Request List option, comma separated, if the parameter request list option is provided by the client.



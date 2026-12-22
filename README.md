# IP country list

The world's IPv4 and IPv6 addresses and the country where they are used, built every week from public sources.

| File | |
|---|---|
| [user-country-ipv4.csv](user-country-ipv4.csv) | first address, last address, country |
| [user-country-ipv6.csv](user-country-ipv6.csv) | first address, last address, country |

Countries are two-letter ISO 3166-1 codes. Only the newest version is kept. `info.json` gives the time of the build.

## Sources

- The statistics files of the regional internet registries (AFRINIC, APNIC, ARIN, LACNIC, RIPE NCC), joined by the NRO.
- Geofeeds (RFC 8805) published by network operators for their own addresses, found and checked by [geolocatemuch.com](https://geolocatemuch.com/), and those of Google, Starlink, AWS, DigitalOcean, Linode and Vultr.
- Apple's list of iCloud Private Relay addresses.

Thanks to all of them. No WHOIS database and no commercial database is used.

## No guarantee

An IP address does not always show where a person is. The list is provided as it is, and nobody is responsible for loss or damage arising from its use. The registries' files show where addresses were first allocated or assigned; they are not an authoritative statement of where they are in use.

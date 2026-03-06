A NetBox plugin that integrates with Nokia VitalQIP IPAM, allowing you to view VitalQIP data on device pages and import IP prefixes and addresses into NetBox.

![NetBox Version](https://img.shields.io/badge/NetBox-4.0+-blue) ![Python Version](https://img.shields.io/badge/Python-3.10+-green) [![PyPI](https://img.shields.io/pypi/v/netbox-vitalqip)](https://pypi.org/project/netbox-vitalqip/)

## Features

- **Device & VM Tabs** - View VitalQIP IPAM data on device and VM detail pages
- **Endpoint Support** - Optional integration with netbox-endpoints plugin
- **Prefix Import** - Search and bulk import network prefixes from VitalQIP
- **IP Address Import** - Import individual IP addresses with auto-populated DNS names
- **Async Loading** - HTMX-powered tab content for fast page loads
- **Caching** - Configurable response caching to minimize API calls
- **Legacy SSL** - Supports legacy VitalQIP deployments with unsafe SSL renegotiation

## Wiki Pages

- [[Installation]] - How to install and configure the plugin
- [[Configuration]] - All configuration options explained
- [[Device Tab]] - Viewing VitalQIP data on device and VM pages
- [[Prefix Import]] - Importing network prefixes from VitalQIP
- [[IP Address Import]] - Importing individual IP addresses
- [[API Reference]] - VitalQIP API endpoints used
- [[Troubleshooting]] - Common issues and solutions

## Links

- [PyPI Package](https://pypi.org/project/netbox-vitalqip/)
- [GitHub Repository](https://github.com/sieteunoseis/netbox-vitalqip)
- [Issue Tracker](https://github.com/sieteunoseis/netbox-vitalqip/issues)
- [Changelog](https://github.com/sieteunoseis/netbox-vitalqip/blob/main/CHANGELOG.md)

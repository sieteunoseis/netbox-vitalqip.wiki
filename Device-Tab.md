The plugin adds a **VitalQIP** tab to Device, Virtual Machine, and (optionally) Endpoint detail pages.

## What It Shows

For each IP address assigned to the device/VM, the tab displays:

| Column | Description |
|--------|-------------|
| IP Address | The IP address from NetBox |
| Object Name | Hostname from VitalQIP (`objectName`) |
| Domain | DNS domain from VitalQIP (`domainName`) |
| Object Class | Device type (Gateway, Server, etc.) |
| Subnet | Subnet address from VitalQIP |
| Config Type | Static or DHCP badge |

## How It Works

1. When you click the **VitalQIP** tab, an HTMX request loads the content asynchronously
2. The plugin collects IP addresses assigned to the device (limited to first 5)
3. Each IP is looked up in VitalQIP via the API
4. Results are cached for the configured `cache_timeout` duration
5. A cache indicator shows whether data is fresh or from cache

## IP Limit

To avoid slow page loads, only the **first 5 IP addresses** are queried. If a device has more than 5 IPs, a warning message indicates how many IPs are not shown.

## Endpoint Support

If the [netbox-endpoints](https://github.com/sieteunoseis/netbox-endpoints) plugin is installed, the VitalQIP tab also appears on Endpoint detail pages showing the endpoint's primary IP addresses.

The plugin automatically detects whether netbox-endpoints is installed and registers the endpoint views only when available.

## States

The tab displays different content based on the situation:

- **Configuration error** - Alert if VitalQIP is not configured
- **No IPs assigned** - Info message if the device has no IP addresses
- **Results table** - VitalQIP data for each IP address
- **IP not found** - Individual IPs that don't exist in VitalQIP are noted

The plugin supports importing individual IP addresses from VitalQIP into NetBox.

## How to Import

1. Navigate to **Plugins** > **VitalQIP** > **Import from QIP**
2. Enter a full IP address (e.g., `192.168.1.1`) instead of a wildcard pattern
3. The plugin detects it's a single IP and performs an address lookup

## Lookup Results

The plugin displays VitalQIP data for the IP address:
- Object name (hostname)
- DNS domain
- Object class
- Subnet information
- Configuration type (Static/DHCP)

## Import Details

When you import the IP address, the plugin creates a NetBox IPAddress object with:

| Field | Value |
|-------|-------|
| Address | IP with /32 CIDR notation |
| Status | Active |
| DNS Name | Auto-populated from VitalQIP (`objectName.domainName`) |
| Description | Object class/name from VitalQIP |
| Tenant | OHSU |

## Duplicate Prevention

If the IP address already exists in NetBox, the plugin will indicate this and prevent duplicate creation.

## Auto-DNS Population

One of the key benefits of IP import is automatic DNS name population. The plugin combines VitalQIP's `objectName` and `domainName` fields to create the full DNS name, saving manual data entry.

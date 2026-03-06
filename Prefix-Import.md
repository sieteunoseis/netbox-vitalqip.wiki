The plugin allows you to search VitalQIP for network prefixes and bulk import them into NetBox.

## Accessing the Import Page

Navigate to **Plugins** > **VitalQIP** > **Import from QIP** (requires `ipam.add_ipaddress` permission).

## Search

Enter a wildcard pattern to search for networks in VitalQIP:

- `10.*` - All networks starting with 10
- `172.16.*` - All networks in 172.16.x.x
- `192.168.1.*` - Networks in 192.168.1.x

## Preview Results

After searching, the plugin displays:

### Summary Card
- **Total** networks found in VitalQIP
- **New** networks not yet in NetBox
- **Existing** networks already in NetBox

### New Networks Table
Networks not in NetBox, available for import:
- Checkbox for selection
- Network address with CIDR notation
- Network name/description from VitalQIP
- "DISCONNECTED" badge for networks flagged as disconnected in VitalQIP

### Existing Networks Table
Networks already in NetBox (read-only, for reference):
- Network address
- Current NetBox status

## Import Process

1. Select the networks you want to import (or use Select All)
2. Click **Import Selected**
3. The plugin creates NetBox Prefix objects with:
   - **Prefix:** Network address with CIDR notation
   - **Status:** "container" for /16 and larger, "active" for smaller
   - **Description:** Network name from VitalQIP
   - **Tenant:** OHSU

## Notes

- Import is one-way (VitalQIP to NetBox only)
- Duplicate prefixes are prevented - existing networks are shown separately
- Large searches may take longer due to VitalQIP API performance
- Results are cached for the configured `cache_timeout`

For importing individual IP addresses, see [[IP Address Import]].

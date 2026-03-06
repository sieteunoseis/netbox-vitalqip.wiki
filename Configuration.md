All configuration is done in NetBox's `configuration.py` under `PLUGINS_CONFIG`.

## Full Example

```python
PLUGINS_CONFIG = {
    'netbox_vitalqip': {
        'qip_url': 'https://dhcp.example.com/api',
        'qip_username': 'svcNetboxSync',
        'qip_password': 'your-secure-password',
        'qip_organization': 'OHSU',
        'timeout': 30,
        'cache_timeout': 300,
        'verify_ssl': False,
    }
}
```

## Options Reference

| Option | Type | Default | Required | Description |
|--------|------|---------|----------|-------------|
| `qip_url` | string | `""` | Yes | Full URL to VitalQIP REST API |
| `qip_username` | string | `""` | Yes | VitalQIP username |
| `qip_password` | string | `""` | Yes | VitalQIP password |
| `qip_organization` | string | `"OHSU"` | No | VitalQIP organization name |
| `timeout` | int | `30` | No | API request timeout in seconds |
| `cache_timeout` | int | `300` | No | Cache duration in seconds (5 minutes) |
| `verify_ssl` | bool | `False` | No | SSL certificate verification |

## Option Details

### qip_url

The full URL to the VitalQIP REST API endpoint, including `/api`:

```python
'qip_url': 'https://dhcp.example.com/api'
```

### qip_username / qip_password

Credentials for VitalQIP API authentication. A service account is recommended.

### qip_organization

The VitalQIP organization name to query. Defaults to `"OHSU"`.

### timeout

Controls how long the plugin waits for VitalQIP API responses. The VitalQIP API can be slow for large queries, so the default is 30 seconds. Large network searches may use extended timeouts (90-120 seconds) internally.

### cache_timeout

Controls how long API responses are cached. Default is 300 seconds (5 minutes). Caching is important because the VitalQIP API can be slow.

Cache keys include:
- `qip_addr_{ip}` - Individual address lookups
- `qip_auth_{username}` - Authentication tokens (cached for 10 minutes)
- `qip_networks_{pattern}` - Network search results

### verify_ssl

Set to `False` for legacy VitalQIP deployments that require unsafe SSL renegotiation. The plugin uses a custom OpenSSL configuration to handle this automatically.

## Permissions

| Permission | Description |
|-----------|-------------|
| `netbox_vitalqip.configure_vitalqip` | Access the settings/configuration page |
| `ipam.add_ipaddress` | Required for the "Import from QIP" menu item |

## Settings Page

Navigate to **Plugins** > **VitalQIP** > **Configuration** to view:
- Current configuration (password masked)
- Connection status
- Quick links to VitalQIP, test connection, and prefix import

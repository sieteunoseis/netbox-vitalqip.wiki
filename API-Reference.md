## Plugin URL Routes

| Path | Method | Description |
|------|--------|-------------|
| `/plugins/vitalqip/settings/` | GET | Plugin configuration and connection status |
| `/plugins/vitalqip/test-connection/` | GET | JSON endpoint to test VitalQIP connectivity |
| `/plugins/vitalqip/import/` | GET | Prefix/IP import search page |
| `/plugins/vitalqip/import/preview/` | GET/POST | Preview search results / execute import |
| `/plugins/vitalqip/device/<id>/content/` | GET | HTMX content for device tab |
| `/plugins/vitalqip/vm/<id>/content/` | GET | HTMX content for VM tab |
| `/plugins/vitalqip/endpoint/<id>/content/` | GET | HTMX content for endpoint tab (if available) |

## VitalQIP API Endpoints Used

### Authentication

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/login` | POST | Get authentication token |

**Request body:**
```json
{
    "username": "...",
    "password": "...",
    "organization": "..."
}
```

The authentication token is returned in the `Authentication` response header and cached for 10 minutes.

### Data Queries

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/{org}/v4address.json?address={ip}` | GET | Look up IP address |
| `/api/v1/{org}/v4network.json?address={pattern}` | GET | Search networks by pattern |
| `/api/v1/{org}/v4subnet.json?address={subnet}` | GET | Get subnet metadata |

### Response Fields

Key fields returned by VitalQIP:

| Field | Description |
|-------|-------------|
| `objectAddr` | IP address |
| `objectName` | Hostname |
| `domainName` | DNS domain |
| `objectClass` | Device/object type |
| `dynamicConfig` | "Static" or "DHCP" |
| `subnetAddr` | Subnet address |
| `address` | Network address (for networks) |
| `maskLength` | CIDR notation |
| `name` | Network/prefix name |

## SSL/TLS Notes

The plugin uses `curl` with a custom OpenSSL configuration to support legacy VitalQIP deployments that require unsafe SSL renegotiation:

```ini
[system_default_sect]
Options = UnsafeLegacyRenegotiation
```

This configuration is written to `/tmp/vitalqip_openssl.cnf` and used for all API requests.

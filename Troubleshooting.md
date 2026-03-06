## Common Issues

### "VitalQIP not configured" error

The plugin cannot find required configuration values.

**Solution:** Verify `qip_url`, `qip_username`, and `qip_password` are set in `configuration.py` under `PLUGINS_CONFIG['netbox_vitalqip']` and restart NetBox.

### Connection test fails

The settings page shows a red status indicator.

**Possible causes:**
- Incorrect `qip_url` - verify the URL includes `/api` and is reachable
- Invalid credentials - verify username and password
- SSL/TLS issues - ensure `verify_ssl: False` for legacy VitalQIP
- Network/firewall blocking access
- VitalQIP service is down

### Slow page loads on device tab

VitalQIP API can be slow, especially for devices with many IPs.

**Mitigations:**
- The plugin limits queries to the first 5 IPs per device
- HTMX async loading prevents blocking the main page
- Increase `cache_timeout` to reduce repeated API calls
- Check VitalQIP server performance

### Import fails with tenant error

The plugin assigns the "OHSU" tenant to imported prefixes/IPs.

**Solution:** Ensure a tenant named "OHSU" exists in NetBox before importing.

### SSL errors

```
SSL: UNSAFE_LEGACY_RENEGOTIATION_DISABLED
```

**Solution:** Set `verify_ssl: False` in the plugin configuration. The plugin will use a custom OpenSSL configuration to handle legacy SSL renegotiation automatically.

### IP address not found in VitalQIP

The device tab shows no data for an assigned IP.

**Possible causes:**
- IP doesn't exist in VitalQIP
- IP is in a different VitalQIP organization
- VitalQIP API returned an error (check NetBox logs)

### Duplicate IP on import

The plugin prevents importing IPs that already exist in NetBox.

**Solution:** Check the existing IP in NetBox. If you need to update it with VitalQIP data, edit the existing IP manually.

### Cache appears stale

Data doesn't reflect recent VitalQIP changes.

**Solution:** Wait for cache to expire (default 5 minutes) or reduce `cache_timeout`. The tab shows a cache indicator when displaying cached data.

## Permissions Reference

| Permission | Required For |
|-----------|-------------|
| `dcim.view_device` | Viewing device VitalQIP tab |
| `virtualization.view_virtualmachine` | Viewing VM VitalQIP tab |
| `netbox_endpoints.view_endpoint` | Viewing endpoint VitalQIP tab |
| `ipam.add_ipaddress` | Import from QIP menu access |
| `netbox_vitalqip.configure_vitalqip` | Settings page access |

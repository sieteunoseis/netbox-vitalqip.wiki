## Requirements

- NetBox 4.0.0 or higher
- Python 3.10+
- Nokia VitalQIP with REST API access
- Network access from NetBox to VitalQIP server

## Install via pip (recommended)

```bash
pip install netbox-vitalqip
```

## Install from source

```bash
git clone https://github.com/sieteunoseis/netbox-vitalqip.git
cd netbox-vitalqip
pip install .
```

## Enable the Plugin

Add to your NetBox `configuration.py`:

```python
PLUGINS = [
    'netbox_vitalqip',
]

PLUGINS_CONFIG = {
    'netbox_vitalqip': {
        'qip_url': 'https://dhcp.example.com/api',
        'qip_username': 'your-username',
        'qip_password': 'your-password',
        'qip_organization': 'OHSU',
        'verify_ssl': False,
    }
}
```

Restart NetBox to load the plugin.

## Run Migrations

```bash
cd /opt/netbox
python manage.py migrate netbox_vitalqip
```

## Verify Installation

After restarting NetBox:
1. Navigate to **Plugins** > **VitalQIP** > **Configuration**
2. The settings page will show connection status
3. A green "Connected" badge confirms successful setup

## Next Steps

See [[Configuration]] for all available options.

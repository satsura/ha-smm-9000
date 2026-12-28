# Grand Meyer SMM-9000 for Home Assistant

**Local Home Assistant integration for Grand Meyer SMM-9000 snow-melting systems.**

Connects to the controller over its local WebSocket interface and exposes device zones and sensor information as Home Assistant entities.

[Features](#features) · [Installation](#installation) · [Configuration](#configuration) · [Troubleshooting](#troubleshooting)

**Stack:** Python, Home Assistant, WebSockets, local polling.

## Features

- Controller authentication and zone discovery.
- Switch entities for zone control.
- Temperature and precipitation sensor entities.
- Device data updates and Home Assistant automation support.

## Requirements

- A Grand Meyer SMM-9000 controller reachable from your Home Assistant instance.
- Home Assistant (HACS metadata specifies version 2023.1.0 or later).
- Your controller's network address and authentication password.

## Installation

### HACS (custom repository)

1. Install [HACS](https://hacs.xyz/) if needed.
2. In HACS, open **Integrations → Custom repositories**.
3. Add `https://github.com/satsura/ha-smm-9000` using category **Integration**.
4. Install **Grand Meyer SMM-9000** and restart Home Assistant.
5. Go to **Settings → Devices & Services → Add Integration**, then select Grand Meyer SMM-9000.

### Manual installation

Copy `custom_components/smm_9000` from this repository into the `custom_components` directory inside your Home Assistant configuration directory, then restart Home Assistant.

For example, on a Home Assistant Core installation:

```sh
cp -r custom_components/smm_9000 ~/.homeassistant/custom_components/
```

## Configuration

Enter your controller's local IP address and current device password in the Home Assistant configuration flow. The discovered zones and sensors should appear as Home Assistant entities.

Use a unique password where supported by the device. Keep the controller and Home Assistant administration interfaces on a trusted network.

## Architecture

The integration uses `websockets`, Home Assistant's Data Update Coordinator, switch entities and sensor entities.

```text
custom_components/smm_9000/  # integration implementation
hacs.json                  # HACS metadata
README.md                  # documentation
```

The controller interface includes methods for authentication, device information, zone/sensor retrieval and control.

## Troubleshooting

- Confirm the controller is reachable from the Home Assistant host.
- Verify the current IP address and password.
- Check Home Assistant logs for connection or integration errors.
- Restart Home Assistant after a manual installation.

## Compatibility and limitations

This is an independent integration. Behavior depends on hardware and firmware compatibility. Test automations and safety-critical heating controls carefully on your own controller; do not treat this integration as a substitute for the manufacturer's safeguards. Hardware tests were not rerun during this documentation update.

## License

MIT, as stated in the original project documentation.

# Installation Guide - UniFi Voucher Generator

## Prerequisites

Before starting the installation, ensure you have:

1. **Home Assistant** version 2024.1.0 or newer
2. **UniFi Controller** with Guest Portal configured
3. **HACS** (Home Assistant Community Store) installed

## Step 1: Install UniFi Voucher Integration

### Via HACS (Recommended)

1. Open HACS in Home Assistant
2. Click on "Integrations"
3. Click the "+ Explore & Download Repositories" button
4. Search for "UniFi Hotspot Manager"
5. Click "Download" and restart Home Assistant

### Manual Installation

1. Download the integration from [GitHub](https://github.com/ufozone/ha-unifi-voucher)
2. Copy the `custom_components/unifi_voucher` folder to your `config/custom_components/`
3. Restart Home Assistant

## Step 2: Configure UniFi Integration

1. Go to **Settings** → **Devices & Services**
2. Click **+ Add Integration**
3. Search for "UniFi Hotspot Manager"
4. Enter your UniFi Controller details:
   - Host/IP Address
   - Username
   - Password
   - Site ID (default: "default")

## Step 3: Import the Blueprint

### Option A: One-Click Import

Click the button below to automatically import the blueprint:

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fvr6syncro%2Funifi_voucher_blueprint%2Fmain%2Funifi_voucher_blueprint.yaml)

### Option B: Manual Import

1. Copy the Blueprint URL:
   ```
   https://raw.githubusercontent.com/vr6syncro/unifi_voucher_blueprint/main/unifi_voucher_blueprint.yaml
   ```
2. Go to **Settings** → **Automations & Scenes** → **Blueprints**
3. Click **Import Blueprint**
4. Paste the URL and click **Preview Import**
5. Click **Import Blueprint**

## Step 4: Create a Trigger Button

1. Go to **Settings** → **Devices & Services** → **Helpers**
2. Click **+ Create Helper**
3. Select **Button**
4. Name it: `Guest WiFi Request` (or similar)
5. Click **Create**

## Step 5: Create Automation from Blueprint

1. Go to **Settings** → **Automations & Scenes**
2. Click **+ Create Automation**
3. Select **Use a Blueprint**
4. Choose **UniFi Voucher Generator mit Device-Auswahl**
5. Configure the automation:

### Required Settings:

| Field | Description | Example |
|-------|-------------|---------|
| **Trigger Button** | The helper button you created | `input_button.guest_wifi_request` |
| **UniFi Create Button** | From UniFi integration | `button.unifi_xxxxx_create` |
| **UniFi Voucher Sensor** | From UniFi integration | `sensor.unifi_xxxxx_voucher` |

### Device Selection:

| Field | Description |
|-------|-------------|
| **NSPanel Device** | Select your NSPanel from ESPHome dropdown |
| **Mobile Device** | Select your smartphone from Mobile App dropdown |

### Optional Settings:

| Field | Default | Description |
|-------|---------|-------------|
| **Notification Title** | 🔑 WLAN Guest-Code | Mobile notification title |
| **NSPanel Label** | GUEST-WIFI | NSPanel header text |
| **Max Wait Time** | 20s | Timeout for code generation |
| **Auto-Clear** | 60s | Clear NSPanel after (0 = never) |
| **Persistent Message** | Yes | Keep in notification bar |

6. Click **Save**
7. Give your automation a name (e.g., "Generate Guest WiFi Code")

## Step 6: Test Your Setup

1. Go to your Home Assistant dashboard
2. Add the trigger button to a dashboard card
3. Press the button
4. Check:
   - Mobile notification appears with code
   - NSPanel shows the code (if configured)
   - Code matches on both devices

## Troubleshooting

### No Notification Received

- Check Mobile App notification permissions
- Ensure device is selected in automation
- Check Home Assistant logs for errors

### NSPanel Shows Empty

- The blueprint sends two notifications (wake + code)
- Ensure NSPanel ESPHome integration is working
- Check ESPHome logs

### Code Not Generated

- Verify UniFi Controller connection
- Check Guest Portal is enabled
- Ensure voucher quota not exceeded

### Different Codes on Devices

- Use only one automation instance
- Disable duplicate automations
- Check for multiple button presses

## Advanced Configuration

### Dashboard Card Example

```yaml
type: button
entity: input_button.guest_wifi_request
name: Generate Guest WiFi
icon: mdi:wifi-plus
tap_action:
  action: call-service
  service: input_button.press
  target:
    entity_id: input_button.guest_wifi_request
```

### Multiple Voucher Types

Create separate automations for different voucher types:
- 1-hour code for quick visits
- 24-hour code for overnight guests
- 7-day code for longer stays

Each automation can use different UniFi create buttons configured for different durations.

## Support

Need help? Check these resources:

- [GitHub Issues](https://github.com/vr6syncro/unifi_voucher_blueprint/issues)
- [Home Assistant Community](https://community.home-assistant.io/)
- [Documentation](https://github.com/vr6syncro/unifi_voucher_blueprint)
# UniFi Voucher Generator for NSPanel & Mobile

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2024.1.0%2B-blue)](https://www.home-assistant.io/)

A Home Assistant Blueprint for automatic creation and display of UniFi Guest Vouchers on Sonoff NSPanel and mobile devices.

[Deutsch](docs/INSTALLATION_DE.md) | [English](docs/INSTALLATION_EN.md)

## ✨ Features

- 🎯 **One-Click Voucher Creation** - Create guest WiFi codes instantly
- 📱 **Mobile Notifications** - Persistent push notifications with voucher details
- 🖥️ **NSPanel Display** - Show codes on your wall-mounted panel
- 🔄 **Automatic Code Waiting** - Smart wait for code generation
- ⏱️ **Auto-Clear Option** - Remove notifications after set time
- 🎨 **Device Selection** - Easy dropdown selection for devices
- 🛡️ **Duplicate Protection** - Prevents multiple code creation

## 📋 Requirements

### Required:
- **Home Assistant** 2024.1.0 or newer
- **[UniFi Hotspot Manager](https://github.com/ufozone/ha-unifi-voucher)** Integration
- UniFi Controller with Guest Portal enabled

### Optional (at least one recommended):
- **Sonoff NSPanel** with [Blackymas Blueprint](https://github.com/Blackymas/NSPanel_HA_Blueprint)
- **Home Assistant Mobile App** (iOS/Android)

## 🚀 Quick Start

1. **Install UniFi Integration** via HACS
2. **Import Blueprint** using the button below
3. **Create Helper Button** in Settings → Helpers
4. **Configure Automation** from Blueprint
5. **Done!** Press button to generate vouchers

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fvr6syncro%2Funifi_voucher_blueprint%2Fmain%2Funifi_voucher_blueprint.yaml)

## 📖 Documentation

- [Installation Guide (English)](docs/INSTALLATION_EN.md)
- [Installationsanleitung (Deutsch)](docs/INSTALLATION_DE.md)
- [Changelog](CHANGELOG.md)

## 🔧 Manual Installation

<details>
<summary>Expand for manual installation steps</summary>

1. Download `unifi_voucher_blueprint.yaml`
2. Save to `/config/blueprints/automation/`
3. Reload automations or restart Home Assistant
4. Create new automation from Blueprint

</details>

## ⚙️ Configuration

### Basic Setup

| Setting | Description | Example |
|---------|-------------|---------|
| **Trigger Button** | Button to trigger creation | `input_button.guest_wifi_request` |
| **UniFi Create Button** | From UniFi Integration | `button.XXXXX_create` |
| **UniFi Voucher Sensor** | From UniFi Integration | `sensor.XXXXX_voucher` |
| **NSPanel Device** | Your NSPanel from ESPHome | Dropdown selection |
| **Mobile Device** | Your smartphone | Dropdown selection |

### Advanced Options

- **Notification Title** - Custom title for mobile notification
- **NSPanel Label** - Header text on NSPanel
- **Max Wait Time** - Timeout for code generation (default: 20s)
- **Auto-Clear** - Clear notification after X seconds (0 = never)
- **Persistent Message** - Keep in notification bar

## 🐛 Known Issues & Solutions

### NSPanel shows empty notification
**Solution**: Blueprint automatically sends two notifications (wake-up + code)

### Different codes on devices
**Solution**: Use only one automation, disable others

### No mobile notification
**Solution**: Check Mobile App permissions and notification settings

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Credits

- [Blackymas NSPanel HA Blueprint](https://github.com/Blackymas/NSPanel_HA_Blueprint) for NSPanel integration
- [ufozone/ha-unifi-voucher](https://github.com/ufozone/ha-unifi-voucher) for UniFi Voucher integration
- Home Assistant Community for testing and feedback

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/vr6syncro/unifi_voucher_blueprint/issues)
- **Discord**: [vr6syncro](https://discord.vr6syncro.de)

## 🔄 Latest Release

### Version 1.0.0 (2024-08-24)
- ✅ Initial release
- ✅ Device dropdown selection for NSPanel and Mobile
- ✅ Double-call mechanism for NSPanel reliability
- ✅ Wait-template for code generation
- ✅ Persistent mobile notifications
- ✅ Auto-clear option for NSPanel
- ✅ Comprehensive error handling

---

**Note**: This project is not officially affiliated with Ubiquiti, Sonoff, or Home Assistant.
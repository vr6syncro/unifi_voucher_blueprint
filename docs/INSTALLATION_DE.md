# Installation Anleitung (Deutsch)

## Schnellstart

1. **HACS** → UniFi Hotspot Manager installieren
2. **Blueprint** importieren
3. **Helper Button** erstellen
4. **Automation** aus Blueprint erstellen
5. **Fertig!**

## Detaillierte Schritte

### Schritt 1: UniFi Vorbereitung

Im UniFi Controller:
- Lokalen Admin-User anlegen (nicht Cloud)
- Guest Portal aktivieren
- Voucher-Einstellungen konfigurieren

### Schritt 2: HACS Installation

```yaml
# HACS → Integrationen → Custom Repositories
Repository: https://github.com/ufozone/ha-unifi-voucher
Kategorie: Integration

Schritt 3: Helper Button
yaml# configuration.yaml
input_button:
  gast_wlan_anfordern:
    name: "Gast WLAN Code"
    icon: mdi:wifi-plus

Schritt 4: Blueprint Import

Einstellungen → Automatisierungen → Blueprints
"Blueprint importieren"
URL eingeben oder Datei hochladen

Fehlerbehebung
NSPanel zeigt nichts

TFT Version prüfen
ESPHome Logs checken
Blueprint neu laden

Handy bekommt keine Nachricht

Mobile App Berechtigung prüfen
Service Name verifizieren
Push-Einstellungen checken
# Device Identifiers

A consolidated reference library of Bluetooth SIG assigned numbers, WiFi/Ethernet OUI manufacturer data, and NFC manufacturer IDs — kept as plain data files for easy use in firmware and tooling projects.

## Layout

```
bluetooth/v1/     Bluetooth company IDs, GATT UUIDs, GAP appearances, and JSON schemas
nfc/              NFC tag manufacturer identifiers (1-byte and 2-byte)
wifi/oui.manuf    Wireshark OUI database for MAC address vendor lookup
```

Each protocol folder has its own README with field definitions and usage notes:

- [bluetooth/README.md](bluetooth/README.md)
- [nfc/README.md](nfc/README.md)
- [wifi/README.md](wifi/README.md)

## Bluetooth (`bluetooth/v1/`)

| File | Contents |
|------|----------|
| `company_ids.json` | Bluetooth SIG company identifiers (manufacturer IDs) |
| `service_uuids.json` | GATT service UUIDs |
| `characteristic_uuids.json` | GATT characteristic UUIDs |
| `descriptor_uuids.json` | GATT descriptor UUIDs |
| `gap_appearance.json` | GAP appearance categories and sub-categories |
| `*_schema.json` | JSON schemas for validation |

### Using in firmware

Copy the JSON files you need into your project, or add this repo as a git submodule:

```bash
git submodule add https://github.com/stokemctoke/Device-Identifiers vendor/device-identifiers
```

Typical lookups:

- **Advertisement manufacturer data** — `company_ids.json` maps the 16-bit company ID to a name.
- **GATT services/characteristics** — resolve 16-bit or 128-bit UUIDs to human-readable names.
- **Device appearance** — `gap_appearance.json` maps the 16-bit appearance value to category/sub-category.

All JSON files are arrays of objects. See [bluetooth/README.md](bluetooth/README.md) for field definitions.

## NFC (`nfc/`)

| File | Contents |
|------|----------|
| `one_byte_manufacturer_names.json` | Legacy 1-byte NFC manufacturer IDs |
| `two_byte_manufacturer_names.json` | Current 2-byte NFC manufacturer IDs |

Use the file that matches the manufacturer ID width reported by your NFC tag. See [nfc/README.md](nfc/README.md) for field definitions.

## WiFi / Ethernet (`wifi/oui.manuf`)

Wireshark's OUI database. Maps MAC address prefixes (with netmask support) to manufacturer names.

### Using in firmware

- **Build-time** — parse `oui.manuf` and generate a lookup table (hash map, trie, or sorted prefix list).
- **Host tooling** — use the file directly for MAC vendor resolution in companion apps or test harnesses.

Format: one entry per line, `MAC/prefix  ShortName  # Long description`. See [wifi/README.md](wifi/README.md) for details.

## Updating upstream data

| Dataset | Upstream source |
|---------|-----------------|
| Bluetooth | [NordicSemiconductor/bluetooth-numbers-database](https://github.com/NordicSemiconductor/bluetooth-numbers-database) |
| NFC | [NordicSemiconductor/bluetooth-numbers-database/experimental](https://github.com/NordicSemiconductor/bluetooth-numbers-database/tree/master/experimental) |
| WiFi OUI | [Wireshark manuf file](https://gitlab.com/wireshark/wireshark/-/blob/master/manuf) |

Replace the files under `bluetooth/v1/`, `nfc/`, or `wifi/oui.manuf` when you want fresher data.

## Attribution and licenses

Upstream sources and per-dataset licenses are documented in [ATTRIBUTION.md](ATTRIBUTION.md).

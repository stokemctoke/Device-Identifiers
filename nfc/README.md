# NFC Manufacturer Identifiers

NFC tag manufacturer ID databases from the [Nordic Bluetooth Numbers Database experimental dataset](https://github.com/NordicSemiconductor/bluetooth-numbers-database/tree/master/experimental).

## Files

### `one_byte_manufacturer_names.json`

Legacy 1-byte manufacturer identifiers (hex `01`–`FF`).

```json
{
  "company": "NXP Semiconductors",
  "country": " Germany",
  "identifier": "04"
}
```

### `two_byte_manufacturer_names.json`

Current 2-byte manufacturer identifiers (hex `0000`–`FFFF`).

```json
{
  "identifier": "01",
  "company": "Panthronics AG",
  "country": "Austria"
}
```

## Fields

| Field | Description |
|-------|-------------|
| `identifier` | Manufacturer ID as a hex string |
| `company` | Manufacturer name |
| `country` | Country of registration |

Both files wrap entries in a top-level `manufacturer` array.

## Firmware usage

NFC tags expose a manufacturer byte or word in their UID or system information. Use the appropriate file based on the ID width your tag reports:

- **1-byte ID** — `one_byte_manufacturer_names.json`
- **2-byte ID** — `two_byte_manufacturer_names.json`

These files were marked experimental upstream and may not be as complete or current as the Bluetooth or WiFi datasets.

## Attribution

BSD 3-Clause (Nordic Semiconductor ASA). See [ATTRIBUTION.md](../ATTRIBUTION.md) for full upstream attribution and license details.

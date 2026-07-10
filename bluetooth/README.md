# Bluetooth Assigned Numbers

JSON databases from [NordicSemiconductor/bluetooth-numbers-database](https://github.com/NordicSemiconductor/bluetooth-numbers-database), under `v1/`.

## Files

### `company_ids.json`

```json
{ "code": 76, "name": "Apple, Inc." }
```

- `code` — 16-bit Bluetooth SIG company identifier (decimal)
- `name` — company name

### `service_uuids.json`, `characteristic_uuids.json`, `descriptor_uuids.json`

```json
{
  "uuid": "180F",
  "name": "Battery Service",
  "identifier": "org.bluetooth.service.battery_service",
  "source": "gss"
}
```

- `uuid` — 16-bit or 128-bit UUID string
- `name` — attribute name
- `identifier` — reverse-DNS style identifier
- `source` — specification source (`gss`, `nordic`, etc.)

### `gap_appearance.json`

Hierarchical appearance categories with optional sub-categories.

### Schemas

`company_schema.json`, `attribute_schema.json`, and `appearance_schema.json` define the JSON structures above for validation.

## Firmware usage

- **Advertisement manufacturer data** — look up the 16-bit company ID in `company_ids.json`.
- **GATT services/characteristics** — resolve 16-bit or 128-bit UUIDs to names via the UUID files.
- **Device appearance** — map the 16-bit appearance value using `gap_appearance.json`.

## Attribution

BSD 3-Clause (Nordic Semiconductor ASA). See [ATTRIBUTION.md](../ATTRIBUTION.md) for full upstream attribution and license details.

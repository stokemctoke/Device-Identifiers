# WiFi / Ethernet OUI Database

`oui.manuf` is Wireshark's manufacturer database. It maps MAC address ranges to vendor names.

**Upstream:** https://gitlab.com/wireshark/wireshark/-/blob/master/manuf

## Format

```
00:11:22   VendorShort   # Vendor Long Name
00:1B:C5:00:00:00/36   Convergi   # Converging Systems Inc.
```

- Standard entries use a 24-bit OUI prefix (first 3 octets).
- Entries with `/NN` use a custom netmask (fewer bits are vendor-specific).
- Lines starting with `#` are comments.

## Firmware integration

For embedded lookup, common approaches:

1. **Prefix table** — extract 24-bit OUIs into a sorted array and binary-search at runtime.
2. **Build script** — convert to a C header or protobuf at compile time.
3. **Subset** — filter to OUIs relevant to your deployment to save flash.

The full database is ~2 MB as text; plan for compression or subsetting on constrained targets.

## Attribution

The OUI database is GPLv2 (Wireshark project). See [ATTRIBUTION.md](../ATTRIBUTION.md) for full upstream attribution and license details.

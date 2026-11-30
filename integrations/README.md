# Integrations

No external integrations are implemented in this repository. Potential
integration boundaries include AION and Arybit applications, but each must
be selected, authorized and documented before code or credentials are added.

Future integration work is organized by product boundary:

- [`aion/`](aion/): AETHER-to-AION engine integration.
- [`aarab/`](aarab/): AARAB application integration.
- [`geoaltersense/`](geoaltersense/): GeoAlterSense application integration.
- [`dios/`](dios/): DIOS application integration.

Use the correct product name **AARAB** in paths and documentation. These
directories define ownership boundaries only; no connector is implemented.
Applications remain independent products and are not merged into AETHER.

See [integration architecture](../docs/architecture/integration-architecture.md)
for proposed contract and lifecycle requirements.

# FlightOS Extensions

The extension store for [FlightOS](https://github.com/Wingxtra-Aerospace/FlightOS).
FlightOS reads `manifest.json` from the `main` branch of this repository:

```
https://raw.githubusercontent.com/Wingxtra-Aerospace/FlightOS-Extensions/main/manifest.json
```

`manifest.json` is a list of extensions in the BlueOS extension-manifest format
(identifier, name, description, Docker image, and per-version metadata). It holds
only store metadata and image references, never source code.

The store is empty for now. Wingxtra extensions planned for it:

- Wingxtra Precision Landing
- DroneEngage (communicator, MAVLink and camera modules)
- Wingxtra Telemetry
- Aeryv Bridge

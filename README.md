# FlightOS Extensions

The extension store for [FlightOS](https://github.com/Wingxtra-Aerospace/FlightOS).
FlightOS reads `manifest.json` from the `main` branch of this repository:

```
https://raw.githubusercontent.com/Wingxtra-Aerospace/FlightOS-Extensions/main/manifest.json
```

`manifest.json` is a list of extensions in the BlueOS extension-manifest format
(identifier, name, description, Docker image, and per-version metadata). It holds
only store metadata and image references, never source code.

Available:

- Wingxtra Precision Landing (`ghcr.io/wingxtra-aerospace/wingxtra-de-precision-landing`, release candidate)
- DroneEngage (`ghcr.io/wingxtra-aerospace/flightos-droneengage`): communicator, MAVLink and camera modules
- Wingxtra Telemetry (`ghcr.io/wingxtra-aerospace/wingxtra-de-telemetry-plugin`): sends DroneEngage telemetry to Wingxtra Fleet
- Aeryv (`ghcr.io/wingxtra-aerospace/aeryv-bridge-installation`): Aeryv bridge, MAVLink telemetry and commands over MQTT
- Wingxtra Cockpit (`ghcr.io/wingxtra-aerospace/cockpit`): ground control station, Wingxtra's build of Blue Robotics' Cockpit
- Tailscale (`ghcr.io/wingxtra-aerospace/flightos-tailscale`): remote access to the vehicle through Tailscale

NexusOS reads `nexusos.json` instead, in the same format. Its packages are built for NexusOS and tested on it, so an
extension can have a different image there. FlightOS never reads that file.

- SIYI Gimbal (`ghcr.io/wingxtra-aerospace/nexusos-siyi`)
- Nexus Winch (`ghcr.io/wingxtra-aerospace/flightos-winch`), not yet tested with a real winch
- Wingxtra Telemetry (`ghcr.io/wingxtra-aerospace/wingxtra-de-telemetry-plugin`)
- Wingxtra Precision Landing (`ghcr.io/wingxtra-aerospace/wingxtra-de-precision-landing`), release candidate

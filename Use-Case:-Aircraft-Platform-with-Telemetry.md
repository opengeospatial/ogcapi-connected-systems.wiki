## Use Case Description

Model a simplified aircraft platform with the following sensors providing telemetry:
- GPS Sensor
- Inertial Motion Unit
- Aerodynamic Sensors
- Atmospheric Parameters Sensors
- Engines Monitoring Sensors


## Suggested Model

### Summary

The aircraft can be modeled as a `System` of type `Platform`.

Each sensor is modeled as a `System` of type `Sensor` and is a component (subsystem) of the aircraft `System`.

There are several features of interest:
  - The aircraft platform itself (location, attitude, and speed observations)
  - Each engine (engine monitoring observations)
  - The surrounding atmosphere

#### System Resources

| Name                          | Feature Type    |
| ----------------------------- | --------------- |
| Aircraft                      | `Platform`      |
| -- GPS                        | `Sensor`        |
| -- IMU                        | `Sensor`        |
| -- Airspeed Sensor            | `Sensor`        |
| -- Temperature Sensor         | `Sensor`        |
| -- Static Pressure Sensor     | `Sensor`        |
| -- Engines Monitoring System  | `Sensor`        |

#### Sampling Features

| Name                      | Feature Type       | Sampled Feature      |
| ------------------------- | ------------------ | -------------------- |
| Aircraft CG               | `Feature Part`     | Aircraft Platform    |
| Aircraft Body             | `Feature Proxy`    | Aircraft Platform    |
| Engine 1                  | `Feature Part`     | Aircraft Platform    |
| Engine 2                  | `Feature Part`     | Aircraft Platform    |
| Atmosphere Sampling Point | `Sampling Point`   | Atmosphere           |

#### Procedures



## JSON Examples

TODO: links to actual demo or example files
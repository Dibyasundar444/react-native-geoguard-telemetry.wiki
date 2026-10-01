Welcome to the react-native-geoguard-telemetry wiki!
`react-native-geoguard-telemetry` is a high-performance React Native library designed to collect, process, and transmit background location updates, geofence events, and device telemetry data to your backend infrastructure.

## Quick Links

* [[Architecture Overview]]
* [[Getting Started & Installation]]
* [[API Reference]]
* [[Configuration Options]]
* [[Battery Optimization Guidelines]]

---

## Core Features

* **Offline-First Architecture**: Queues location logs and telemetry locally in an encrypted store when network connectivity is unavailable.
* **Geofencing Support**: Track region entry, exit, and dwell events with low power overhead.
* **Adaptive Battery Management**: Dynamic sampling intervals based on device motion states (stationary vs. moving) and battery health.
* **Background Sync**: Automatic background worker to push updates to your API endpoint reliably with exponential backoff retries.
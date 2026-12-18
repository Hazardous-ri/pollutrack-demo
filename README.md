# Pollutrack

Pollutrack is an early water-quality dashboard prototype. The repository
currently contains a single source archive (`pollutrack.zip`), not an
unpacked, runnable application. The archive includes a static design mock-up
and a separate React/Express TypeScript prototype.

## Architecture in the archive

```mermaid
flowchart LR
  ui["React dashboard<br/>Dashboard.tsx"] -->|requests GET /api/sensors| expected["Requested route"]
  server["Express app"] --> routes["Sensor routes<br/>GET/POST /api/sensors"]
  routes --> controller["Sensor controller<br/>validates sensor readings"]
  controller --> service["Sensor service<br/>in-memory storage"]
  service --> model["SensorData type<br/>DO, turbidity, pH, temperature"]
```

The backend and dashboard now use the same `/api/sensors` route. The route
setup also wires the controller to its service, which accepts validated sensor
readings and keeps them in memory for the lifetime of the server process. The
dashboard displays the latest reading and handles an empty response. This is a
prototype-only store: there is no database, real-time sensor integration, or
persistent end-to-end data pipeline.

The archive also contains `design lab/ppllutrack/index.html`, a separate static
design mock-up. It is not wired to the React app or backend.

## Repository layout

```text
.
├── README.md
└── pollutrack.zip
    └── design lab/ppllutrack/
        ├── index.html
        └── pollutrack/
            ├── backend/
            │   ├── package.json
            │   └── src/
            │       ├── app.ts
            │       ├── controllers/sensorController.ts
            │       ├── models/sensorData.ts
            │       ├── routes/sensorRoutes.ts
            │       └── services/sensorService.ts
            └── frontend/
                ├── package.json
                └── src/
                    ├── App.tsx
                    ├── components/
                    └── pages/
```

To inspect the archived files:

```bash
unzip -l pollutrack.zip
unzip pollutrack.zip -d pollutrack-source
```

The backend and frontend package manifests are inside the archive. There is no
root-level development setup, and the current prototype has not been verified
as an end-to-end runnable system.

## Current engineering gaps

- Extract the source from the archive into versioned repository paths.
- Replace in-memory sensor data with persistent storage.
- Integrate a real-time sensor data source and complete the data pipeline.
- Add tests and a reproducible local development setup.

Until those pieces are in place, treat Pollutrack as a prototype and not as a
live water-monitoring service.

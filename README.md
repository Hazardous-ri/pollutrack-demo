# Pollutrack

Pollutrack is an early water-quality dashboard prototype. The repository
currently contains a single source archive (`pollutrack.zip`), not an
unpacked, runnable application. The archive includes a static design mock-up
and a separate React/Express TypeScript prototype.

## Architecture in the archive

```mermaid
flowchart LR
  ui["React dashboard<br/>Dashboard.tsx"] -->|currently requests GET /api/sensors| expected["Requested route"]
  server["Express app"] --> routes["Sensor routes<br/>GET/POST /api/sensor"]
  routes --> controller["Sensor controller"]
  controller --> service["Sensor service<br/>placeholder methods"]
  service --> model["SensorData type<br/>DO, turbidity, pH, temperature"]
```

The browser and server route names do not currently match: the dashboard asks
for `/api/sensors`, while the Express app registers `/api/sensor`. The service
methods are stubs, so sensor readings are not fetched or persisted. The
`SensorData` class describes fields but is not a storage layer. No database,
real-time sensor integration, or end-to-end data pipeline is implemented.
The route setup also constructs `SensorController` without the
`SensorService` instance required by its constructor.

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
- Agree on one sensor API route and connect the dashboard to it.
- Wire the controller to its service and implement sensor ingestion.
- Implement input validation and sensor data storage.
- Add tests and a reproducible local development setup.

Until those pieces are in place, treat Pollutrack as a prototype and not as a
live water-monitoring service.

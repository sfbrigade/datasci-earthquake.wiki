The FastAPI application follows a structured modular approach with an entry point in the `api/` directory and routers, models, and schemas in `backend/api/`.

`api/`\
`│── index.py          # FastAPI application entry point (for Vercel serverless functions)`\
`backend/`\
`│── api/`\
`│  ├── routers/      # API route handlers`\
`│  ├── models/       # SQLAlchemy models`\
`│  ├── schemas/      # Pydantic schemas that validate that responses are geojsons`

Separating the entry point (`api/index.py`) from the backend logic allows Vercel to efficiently deploy FastAPI endpoints as serverless functions while keeping the core logic modular. 

<h3>API Endpoints</h3>

|Method | Endpoint                | Description                                                 | Parameters | Response         |
| ------| ------------------------| ------------------------------------------------------------|------------|------------------|
|GET    | /api/liquefaction-zones | Returns all liquefaction zones as geojson with liquefaction level and timestamp | None     | FeatureCollection|
|GET    | /api/liquefaction-zones/is-in-liquefaction-zone | Checks if a point is in a liquefaction zone | `lon`, `lat` (float)  | {exists: boolean; last_updated: timestamp; liq: string}|
|GET    | /api/soft-stories | Returns all non-retrofitted soft story points as geojson with timestamp | None     | FeatureCollection|
|GET    | /api/soft-stories/is-soft-story | Checks if a point is a non-retrofitted soft story property | `lon`, `lat` (float)  | {exists: boolean; last_updated: timestamp}|
|GET    | /api/tsunami-zones | Returns tsunami zones as geojson with evacuation status and timestamp | None     | FeatureCollection|
|GET    | /api/tsunami-zones/is-in-tsunami-zone | Checks if a point is in a tsunami zone | `lon`, `lat` (float)  | {exists: boolean; last_updated: timestamp}|
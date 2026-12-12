# Sembrando Bits

The web dashboard of an IoT system that monitors soil and air conditions on rural farms. It was co-created with rural women to support sustainable agriculture and turn sensor data into everyday farming decisions.

## Features

- **Live sensor data**: cards for temperature, humidity, pH, nitrogen, potassium and electrical conductivity, reported by field sensors
- **Historical charts**: how each variable changes over time
- **Soil analysis**: each reading compared against the ideal range, with a plain-language assessment
- **Crop recommendations**: how well current soil conditions fit each crop, with season, growth time and expected yield
- **Sensor management**: add, edit and delete sensors and assign them to fields
- **API tester**: a built-in panel to check the backend endpoints

## Tech Stack

React 19 · TypeScript · Vite · Tailwind CSS · Radix UI / shadcn-style components · Recharts · Lucide icons

## Backend

This repository is the frontend only. It talks to a Flask API at `http://127.0.0.1:5000` that stores sensors, fields and measurements. Its endpoints include:

| Route | What it does |
|---|---|
| `GET /listar_sensores_campos` | Sensors and the fields they belong to |
| `GET /medidas` | Sensor measurements |
| `POST /agregar_sensor` | Add a sensor |
| `PUT /editar_sensor/:id` | Edit a sensor |
| `DELETE /eliminar_sensor/:id` | Delete a sensor |

## Running Locally

```bash
npm install
npm run dev      # http://localhost:5173
```

Start the Flask API first so the dashboard has data to show.

## Author

**Deniss Diaz** · [GitHub](https://github.com/DFDev3) · [LinkedIn](https://www.linkedin.com/in/deniss-diaz)

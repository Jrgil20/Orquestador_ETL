# Orquestador ETL — Análisis de Sentimientos Vinotinto

Panel web y backend local en Express para orquestar y monitorear el pipeline ETL del proyecto [**ETL_pipeline_vinotinto-sentiment**](https://github.com/Jrgil20/ETL_pipeline_vinotinto-sentiment).

Este repositorio se integra como el submódulo `orchestration/` dentro del pipeline principal, invocando los módulos hermanos `../extraction` y `../transformation`.

## Stack Tecnológico

- **Frontend:** React 19, Vite 7, Tailwind CSS 3
- **Backend:** Express 5 (`server.js`), CORS, dotenv
- **Orquestación en desarrollo:** `concurrently` (levanta Vite y Express en paralelo)

## Estructura del Proyecto

```text
Orquestador_ETL/
├── server.js                  # Servidor Express (puerto 4000 por defecto)
├── env.example                # Plantilla de variables de entorno
├── package.json               # Scripts y dependencias
└── src/
    ├── App.jsx                # Layout principal del panel
    └── components/
        ├── ServicePanel.jsx   # Control de servicios del pipeline
        ├── MetricsPanel.jsx   # Panel de métricas
        ├── LogsConsole.jsx    # Consola de registros de ejecución
        └── SupabaseConfig.jsx # Configuración de conexión a Supabase
```

## Endpoints del Backend (`server.js`)

Por defecto escucha en `process.env.PORT || 4000`:

| Método | Ruta | Descripción |
| :--- | :--- | :--- |
| `POST` | `/api/extract` | Ejecuta `../extraction/src/core/main.js` aceptando parámetros en el body (`accounts`, `maxTweets`, `startDate`, `endDate`). |
| `POST` | `/api/transform` | Ejecuta `src/chat_app.py --input ../extraction/tweets.csv --output results.json` desde `../transformation`. |

## Requisitos y Configuración

1. Instala las dependencias:
```bash
npm install
```

2. Crea tu archivo `.env` a partir de `env.example` y completa los valores necesarios:
```bash
cp env.example .env
```

Variables definidas en `env.example`:
- `PORT`
- `NODE_ENV`
- `SUPABASE_URL`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_TABLE`
- `CORS_ORIGIN`
- `SESSION_SECRET`
- `SESSION_MAX_AGE`

## Scripts Disponibles

| Comando | Descripción |
| :--- | :--- |
| `npm run dev` | Inicia Vite y el backend (`node server.js`) simultáneamente con `concurrently` |
| `npm run start:backend` | Inicia únicamente el servidor Express (`node server.js`) |
| `npm run build` | Genera la compilación de producción con Vite |
| `npm run preview` | Previsualiza la compilación de producción |
| `npm run lint` | Ejecuta ESLint |

## Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [`LICENSE`](./LICENSE) para más detalles.

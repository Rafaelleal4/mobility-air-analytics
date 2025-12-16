Dashboard público de mobilidade e qualidade do ar da cidade, com mapas e métricas em tempo real.

## Visão
Aplicação web para visualizar indicadores urbanos (qualidade do ar, clima e transporte) em mapas interativos e gráficos, com dados abertos/tempo real.

## Stack sugerida
- Frontend: React + Vite (ou Next.js) | UI: Tailwind ou CSS Modules
- Mapas: Leaflet ou Mapbox GL (tiles: OSM/MapTiler)
- Gráficos: ECharts ou Recharts
- Backend/API: FastAPI (Python) ou Express (Node)
- Dados: Postgres + PostGIS (Neon/Supabase) ou SQLite/DuckDB para MVP
- Deploy: Frontend (Vercel/Netlify), Backend (Railway/Render/Fly.io)

## Arquitetura (MVP)
- Ingestão/cron: coleta e normaliza dados (ar, clima, GTFS/GBFS, áreas verdes) a cada 5–15 min
- API: endpoints REST  
  - `/air`, `/weather`, `/transit/stops`, `/transit/routes`, `/transit/arrivals` (se GTFS-RT), `/green/areas`
- Frontend: mapa com camadas (ar, transporte, verde), filtros e gráficos de tendência

## Fontes de dados (exemplos)
- Qualidade do ar: WAQI / portais locais
- Clima: OpenWeather (One Call) ou similar
- Transporte: GTFS estático + GTFS-RT do portal de dados aberto / operadora
- Bike-sharing: GBFS da operadora local
- Áreas verdes e indicadores: dados abertos municipais/estaduais/IBGE

## Roadmap curto (MVP)
- [ ] Definir cidade-alvo e listar APIs/datasets com limites de uso
- [ ] Criar esquema de dados (tabelas: `stops`, `routes`, `arrivals`, `air_samples`, `weather_samples`, `green_zones`)
- [ ] Backend: rotas stub + primeira integração (clima ou ar) com cache/cron
- [ ] Frontend: mapa básico + toggle de camadas + gráfico de PM2.5/temperatura (mock ou real)
- [ ] Deploy inicial público (frontend + backend) com 1–2 camadas reais

## Como rodar (sugestão)
1. Clone o repo
2. Backend: configurar `.env` (keys de APIs) e rodar `docker compose up` ou `uvicorn`/`node`
3. Frontend: `npm install` && `npm run dev`
4. Ajustar URLs da API no frontend (`.env`)

## Estrutura sugerida
```
/infra          # IaC/compose
/api            # Backend (FastAPI/Express)
/web            # Frontend (React/Next)
/docs           # Diagramas, decisões (ADR)
/datasets       # Schemas/sample data
```

## Boas práticas
- Cachear respostas de APIs externas (respeitar rate limits)
- Normalizar unidades (PM2.5 em µg/m³, temperatura em °C)
- Acessibilidade (aria-labels, contraste), dark mode
- Logs estruturados e saúde (`/health`)

## Licença
Sugestão: MIT ou Apache-2.0 (adicionar LICENSE).

# A World Away â€” Exoplanet Discovery with AI

A full-stack hackathon project for exploring exoplanet candidates with machine-learning-assisted analysis.

## Overview

The project combines a Python backend with a Vue/Vuetify frontend. The application is organized around dataset upload and validation, model-backed analysis services, result presentation and challenge-oriented exploration of NASA exoplanet data.

## Architecture

```text
Nasa_Space_Challenge_M2Astra/
â”œâ”€â”€ backend/       Flask API, analysis services and data validation
â”œâ”€â”€ frontend/      Vue/Vuetify single-page application
â”œâ”€â”€ DATASET/       Challenge input tables
â””â”€â”€ README.md
```

The backend includes analysis, dataset, labels, leaderboard and model API blueprints. The frontend provides upload, navigation, status and result-oriented components.

## Local development

### Backend

```bash
cd Nasa_Space_Challenge_M2Astra/backend
pip install -r requirements.txt
python run.py
```

### Frontend

```bash
cd Nasa_Space_Challenge_M2Astra/frontend
npm install
npm run dev
```

Use the scripts and environment configuration in each subproject as the source of truth for local ports and service URLs.

## Data and limitations

The included tables are challenge assets and must be used according to their original terms. This hackathon prototype is not an astronomical discovery system and does not replace scientific validation of candidate exoplanets.

## Status

Hackathon prototype developed for the M2 Astra context.
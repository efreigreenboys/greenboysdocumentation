# EasyBooking - Documentation QA et Campagne de Tests

Ce dépôt regroupe les livrables de test, les rapports qualité et les preuves d'exécution réalisés pour le projet EasyBooking (EFREI, Master 1 Test Logiciel).

## Dépôts du projet

- Backend API et suites de tests : https://github.com/efreigreenboys/greenboysback
- Frontend Web et tests UI / E2E : https://github.com/efreigreenboys/greenboysfront
- Documentation et rapports de tests : https://github.com/efreigreenboys/greenboysdocumentation

## Livrables

- [Plan_de_test_EasyBooking.pdf](./Plan_de_test_EasyBooking.pdf) : plan de test complet, périmètre, stratégie, critères de sortie et matrice de traçabilité.
- [Documentation_API_EasyBooking.pdf](./Documentation_API_EasyBooking.pdf) : documentation d'intégration entre le frontend React et l'API FastAPI (10 endpoints, sessions, erreurs).
- [Fiche_de_tests_EasyBooking.xlsx](./Fiche_de_tests_EasyBooking.xlsx) : fiche de tests complète au format cahier de recette multi-onglets (70 cas + 1 anomalie ANO-01).
- [Fiche_de_tests_EasyBooking.pdf](./Fiche_de_tests_EasyBooking.pdf) : fiche de tests avec les captures d'écran des parcours exécutés.
- [Rapport_Synthese_Qualite_EasyBooking.pdf](./Rapport_Synthese_Qualite_EasyBooking.pdf) : rapport de synthèse qualité, couverture de code (98 % backend), résultats de performance, audit sécurité et registre des anomalies.
- [preuves/](./preuves/) :
  - `preuves/exports/` : rapports HTML pytest et Playwright, fichiers JUnit XML, rapports de couverture, métriques performance JSON/CSV et audit sécurité JSON.
  - `preuves/graphiques/` : graphiques de latence, montée en charge, concurrence et scalabilité.
  - `preuves/captures/` : 10 captures d'écran générées lors des tests E2E.

## Synthèse des résultats

| Type de test | Cas | Exécutions | Résultat | Durée |
|---|---:|---:|---|---:|
| Tests unitaires (Backend pytest + Frontend Vitest) | 18 | 44 | 44/44 OK (98 % couverture back combinée) | 1,48 s |
| Tests d'intégration (FastAPI + MongoDB 8.0) | 15 | 15 | 15/15 OK | 2,41 s |
| Tests de sécurité (OWASP Top 10 + Nginx) | 15 | 15 | 15/15 OK (0 vuln. critique/haute) | 3,05 s |
| Tests de performance et concurrence (Docker Compose) | 12 | 12 | 12/12 OK (755 RPS, 0 race condition) | 40,68 s |
| Tests E2E UI (Playwright / Chrome) | 10 (+1) | 11 | 10/10 OK + 1 XFAIL (ANO-01) | 9,50 s |
| **Total** | **70 (+1)** | **97** | **96 OK / 1 anomalie documentée** | **~57 s** |

## Exécuter les tests

### 1. Démarrer l'application avec Docker Compose
```bash
cd greenboysback
cp .env.example .env
# Renseigner MONGO_ROOT_PASSWORD et MONGODB_URI dans .env
docker compose up -d --build --wait
```

### 2. Lancer les tests Backend
```bash
cd greenboysback
python3 -m venv .venv
.venv/bin/pip install -r requirements-dev.txt
./scripts/run_all_tests.sh all
```

### 3. Lancer les tests Frontend (unitaires et E2E)
```bash
cd greenboysfront
npm install
npm run test:coverage
npm run test:e2e
```

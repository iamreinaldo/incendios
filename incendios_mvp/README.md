
# Sistema de Alerta Precoce — Chapada Diamantina (MVP)

Três notebooks para montar um protótipo **com dados abertos**:

1. **01_firms_chapada.ipynb** — Prepara FIRMS (focos) e cria rótulos diários por grade.
2. **02_inmet_fwi.ipynb** — Meteorologia diária (CSV) + cálculo de **FWI** e *lags*.
3. **03_model_risk_map.ipynb** — Modelo baseline e **risk_map.geojson** + `mapa_risco.html`.

## Uso rápido
```bash
pip install -r requirements.txt
```
Abra os notebooks na ordem (01 → 03). Coloque os CSVs em `data/`.

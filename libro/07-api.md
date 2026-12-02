# 7. API, Docker y pruebas

Desde la raíz técnica del proyecto, con Python 3.11 y los modelos y escaladores finales en `app/`:

```bash
python -m venv .venv
# Windows PowerShell: .venv/Scripts/Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements-api.txt
python -m uvicorn app.api:app --host 127.0.0.1 --port 8000
```

`GET /health` comprueba que el servicio responde. `GET /info` expone horizontes, lags y arquitectura. Swagger está disponible en `http://localhost:8000/docs`.

| Horizonte, días | Lags, días |
|---:|---:|
| 7 | 14 |
| 14 | 14 |
| 21 | 7 |
| 28 | 14 |

`POST /predict` recibe velocidades medias diarias finitas en m/s, en orden de la más antigua a la más reciente, y un horizonte admitido. Los campos inválidos, un número incorrecto de lags o valores no finitos producen HTTP 422. La respuesta contiene `horizon`, `n_lags` y `prediction` con $H$ valores en m/s.

```bash
curl --fail-with-body http://localhost:8000/predict \
  -H 'Content-Type: application/json' \
  --data '{"lags":[2.1,2.3,2.0,1.9,2.2,2.4,2.5,2.1,2.3,2.0,1.9,2.2,2.4,2.5],"horizon":7}'
```

El registro de verificación manual para el horizonte 7 informó HTTP 200 y siete predicciones.

## Modelos y escaladores

Cada horizonte tiene un archivo `model_h{H}.keras` y un archivo `scalers_h{H}.joblib` preparados de antemano. `app/config.json` registra la arquitectura y la selección. El servicio transforma la entrada con el escalador X, realiza inferencia y aplica la transformación inversa con el escalador Y.

## Contenedor y pruebas

```bash
docker build -t viento-mlp .
docker run --rm -p 8000:8000 viento-mlp
python -m pytest -q tests/
```

Las pruebas cubren la API, la validación de entradas y los modelos exportados. El registro original reportó **22 pruebas aprobadas**. Para reconstruir la imagen se requieren los artefactos de inferencia incluidos en el ZIP técnico.

Consulta las [limitaciones y la reproducibilidad](08-conclusiones.md).

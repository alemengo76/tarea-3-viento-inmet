# Pronóstico multisalida de velocidad del viento

Jupyter Book del proyecto de Deep Learning de la Universidad del Norte. Se construye con Python 3.11, Jupyter Book 1.0.4.post1 y las versiones de compilación de `requirements-book.txt`.

```bash
python -m pip install -r requirements-book.txt
jupyter-book build libro --all --warningiserror --keep-going
python -m http.server 8000 --directory libro/_build/html
```

El flujo Pages construye y publica el HTML desde la rama principal. En GitHub, la fuente de Pages se configura como GitHub Actions. El servidor local muestra el libro en `http://localhost:8000`.

La API ejecutable y sus modelos, tests y escaladores se distribuyen en el ZIP técnico de la entrega.

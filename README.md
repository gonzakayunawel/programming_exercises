# Análisis de Datos

Repositorio configurado para exploración, visualización y análisis de datos con **Jupyter Notebooks** y **uv**.

## Estructura del proyecto

```text
├── data/
│   ├── raw/          # Datos originales / crudos (ignorados en Git)
│   └── processed/    # Datos limpios o transformados (ignorados en Git)
├── notebooks/        # Jupyter Notebooks (.ipynb) de exploración y análisis
├── outputs/          # Gráficos, visualizaciones HTML (ej. d3blocks) y exportaciones
├── pyproject.toml    # Dependencias del entorno gestionadas con uv
└── uv.lock           # Versiones exactas del entorno
```

## Uso rápido

- **Sincronizar entorno:**
  ```bash
  uv sync
  ```
- **Agregar nuevas librerías (ej. `polars`, `openpyxl`, `plotly`):**
  ```bash
  uv add <libreria>
  ```
- **Abrir Jupyter Lab en el navegador** (también puedes abrir los `.ipynb` directamente en el editor seleccionando el kernel `.venv`):
  ```bash
  uv run jupyter lab
  ```

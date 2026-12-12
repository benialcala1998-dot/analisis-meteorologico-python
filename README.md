# El tiempo en Madrid y Sevilla con Open-Meteo

¿Cómo cambia el tiempo entre ciudades y entre veranos de distintas décadas?

El cuaderno consulta [Open-Meteo](https://open-meteo.com/) desde Python, carga los datos en pandas y utiliza Matplotlib para representarlos. Incluye previsiones, series históricas y ejercicios de exportación a CSV.

Las consultas necesitan internet. Las previsiones cambian con la fecha de ejecución. Las celdas de exportación pueden reemplazar los CSV locales al repetir el análisis.

## Ejecución local

Desde la carpeta del proyecto, con Python 3 instalado, ejecuta en PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab apis_tiempo.ipynb
```

Ejecuta las celdas en orden para generar los resultados y gráficos.

Proyecto de formación en análisis de datos de @benialcala1998-dot.

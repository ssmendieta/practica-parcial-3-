# Trabajo Práctico N° 3 – Simulación Basada en Agentes (ABS)

Universidad Católica Boliviana "San Pablo" – Facultad de Ingeniería – Ingeniería de Sistemas

Modelos implementados en **NetLogo 7** (`.nlogox`), experimentos con **BehaviorSpace** (`.csv`, formato Table)
y análisis en **Python** (pandas + matplotlib).

## Contenido

| # | Ejercicio | Carpeta | Archivos |
|---|-----------|---------|----------|
| 1 | Segregación espacial (Schelling) | [`ej1-schelling`](ej1-schelling) | `ej1.nlogox`, `schelling_resultados.csv`, `ej1_practica.py` |
| 2 | Tráfico y atascos fantasma (Nagel-Schreckenberg) | [`ej2-trafico-nasch`](ej2-trafico-nasch) | `ej2.nlogox`, `ej2-table.csv`, `ej2.py` |
| 3 | Incendio forestal (percolación) | [`ej3-incendio-forestal`](ej3-incendio-forestal) | `ej3.nlogox` |
| 4 | Forrajeo de hormigas (estigmergia) | [`ej4-hormigas`](ej4-hormigas) | `ej4.nlogox`, `resultados_hormigas.csv`, `resultado-hormigas.csv`, `ej4.py` |
| 5 | Difusión de una innovación (ODD) | [`ej5-difusion-innovacion`](ej5-difusion-innovacion) | `ej5.nlogox` |
| 6 | Tragedia de los comunes – pesca (ODD) | [`ej6-tragedia-comunes`](ej6-tragedia-comunes) | `ej6.nlogox` |
| 7 | Flocking (Boids) | [`ej7-boids`](ej7-boids) | `ej7.nlogox`, `ej7-table.csv`, `ej7.py` |

Ejercicio 4: `resultados_hormigas.csv` contiene todos los ticks de cada corrida; `resultado-hormigas.csv` solo el valor final (tick 1000).

## Cómo ejecutar

### NetLogo
Abrir el `.nlogox` con NetLogo 7.x → `setup` → `go`.
Los experimentos están guardados en *Tools → BehaviorSpace*.

### Python
Los scripts se exportaron desde Google Colab y leen el CSV desde `/content/`.

- **En Colab:** subir el `.csv` correspondiente y ejecutar.
- **En local:** cambiar la ruta `/content/<archivo>.csv` por el nombre del archivo y ejecutar desde la carpeta del ejercicio:

```bash
pip install pandas matplotlib numpy
cd ej2-trafico-nasch
python ej2.py
```

Las respuestas a las preguntas de cada ejercicio están dentro de los scripts `.py` y en el informe PDF.

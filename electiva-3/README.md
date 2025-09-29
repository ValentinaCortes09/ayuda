
# Electiva 3: Análisis de Desigualdad en Pruebas Saber 11 (2018)

Este proyecto analiza factores sociodemográficos asociados al desempeño en las pruebas Saber 11 en Colombia durante el año 2018.

## 📂 Estructura
- `notebooks/`: Notebook principal con el análisis (`analisis_saber11_2018.ipynb`)
- `data/`: Archivos de datos originales (`Saber_11°_2020-1_20250928.csv`, `Saber_11°_2020-2_20250928.csv`)
- `reports/`: Hallazgos clave y reportes

## ▶️ Instrucciones de uso
1. Instala las dependencias ejecutando:
	```bash
	pip install -r requirements.txt
	```
2. Coloca los archivos CSV de datos en la carpeta `data/`.
3. Abre el notebook `notebooks/analisis_saber11_2018.ipynb` en Jupyter o VS Code.
4. Selecciona el kernel `Python (electiva3)` para asegurar compatibilidad.
5. Ejecuta todas las celdas para reproducir el análisis.

## 📦 Dependencias principales
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- ipywidgets
- jupyter

Todas las dependencias están listadas en `requirements.txt`.

## 💡 Notas
- Si los archivos de datos no se encuentran, el notebook genera un dataset simulado para pruebas.
- El notebook incluye fases de carga, exploración, modelado y visualización interactiva.

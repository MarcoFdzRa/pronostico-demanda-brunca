# Pronóstico de la demanda y del inventario de seguridad de una distribuidora de consumo masivo en la Región Brunca

Proyecto integrador del curso **BCD5105 Modelado matemático** (Lead University, III cuatrimestre 2026).
Estudiante: **Marco Fernández Ramírez** (trabajo individual). Profesor: Jordy Alfaro.

## De qué trata
Una distribuidora de consumo masivo del sur de Costa Rica tiene que decidir cada mes cuánto inventario tener para el mes siguiente.
Si tiene poco, se queda sin producto; si tiene mucho, el dinero queda detenido en la bodega. El proyecto responde dos preguntas:

1. **¿Cuánto se va a vender?** Se comparan tres modelos clásicos de series temporales (ETS simple, Holt-Winters y SARIMA)
   contra dos referencias sencillas (media histórica e ingenuo estacional), con validación temporal y 12 meses de prueba.
2. **¿Cuánto inventario de seguridad hace falta?** Con una **simulación de Monte Carlo** (remuestreo de los errores del pronóstico)
   se fija el inventario para 95 % de servicio, y la política se valida contando los faltantes en los 12 meses de prueba.

**Resultado principal.** Para la venta total, el ETS simple comete menos de la mitad del error de las referencias (MASE 0,26 contra 0,53 y 0,60).
Sin inventario de seguridad habría faltantes en 37 de 72 decisiones de prueba; con la política de Monte Carlo, en 7 de 72.

## Estructura
```
datos/datos_demo.csv               datos anonimizados (6 series mensuales, ene. 2023 a oct. 2026)
notebooks/Proyecto_Final.ipynb     análisis completo, comentado y ya ejecutado
figuras/                           figuras del informe y resultados.json (los genera el notebook)
informe/                           informe final en PDF
requirements.txt                   versiones de los paquetes
LICENSE                            licencia MIT (código)
```

## Cómo correrlo
**En Google Colab:** abrir `notebooks/Proyecto_Final.ipynb` desde GitHub (Archivo → Abrir cuaderno → GitHub) y ejecutar todo.
Si el notebook no encuentra `datos/datos_demo.csv`, lo descarga desde la dirección `URL_DATOS` de la celda de datos.

**En una computadora:**
```bash
git clone https://github.com/MarcoFdzRa/pronostico-demanda-brunca.git
cd pronostico-demanda-brunca
python -m venv .venv && source .venv/bin/activate      # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd notebooks && jupyter nbconvert --to notebook --execute --inplace Proyecto_Final.ipynb
```
La ejecución completa tarda unos minutos (la validación de la política hace 72 × 4 simulaciones de 10 000 meses).
La semilla está fija (2026), así que los resultados son reproducibles.

## De dónde salen los datos
Son los registros de facturación de una distribuidora de consumo masivo de la Región Brunca (≈ 2,1 millones de líneas de factura,
extraídas en noviembre de 2026). La empresa autorizó su uso **con la condición de no publicar montos ni nombres**. Por eso:
- Se trabajó con la venta neta (facturas menos notas de crédito), sin documentos anulados ni cobros que no son mercadería.
- Cada serie se dividió entre su propio promedio de 2024 y se multiplicó por 100 (índice base 100).
- Los nombres de las líneas se reemplazaron por seudónimos (Línea A a E).

La transformación solo cambia la escala: la forma de las series y las métricas relativas (MASE, colchón en % del pronóstico) no cambian.
**Los datos originales no están en este repositorio y no deben subirse.**

## Licencia
El código se publica con licencia MIT (ver `LICENSE`). Los datos anonimizados se comparten solo con fines académicos.

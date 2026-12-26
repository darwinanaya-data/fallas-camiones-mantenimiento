# ¿Qué camión reviso primero? Fallas en camiones con datos reales

Modelo de ciencia de datos que dice qué camiones revisar y cuántos repuestos alistar cuando la falla puede venir del sistema de aire, el que usan los frenos y los cambios.

**Datos reales** de camiones pesados Scania, traídos por la API de UCI. Son camiones de carretera, no mineros: lo que se puede llevar a una mina es el método.

## Resultado en 16.000 camiones que el modelo nunca vio

| Decisión | Camiones revisados | Fallas encontradas | Costo |
|---|---|---|---|
| No revisar ninguno | 0 | 0 de 375 | 187.500 |
| Revisar todos | 16.000 | 375 de 375 | 156.250 |
| **Revisar los que avisa el modelo** | **834** | **365 de 375** | **9.690** |

El costo usa los valores de Scania: 10 por revisar de más y 500 por no avisar. El ganador del concurso oficial de 2016 obtuvo 9.920.

## Repuestos

| Forma de alistar | Alistados | Faltaron | Sobraron |
|---|---|---|---|
| Promedio histórico | 416 | 22 | 63 |
| **Con el modelo** | **433** | **2** | **60** |

## Qué incluye

- Descarga automática de los datos por la API de UCI.
- Comparación de dos modelos con validación cruzada. Los datos de prueba no se usan para decidir nada.
- Corte de aviso escogido por costo, no por porcentaje de aciertos.
- Prueba con otros costos, intervalo de confianza y probabilidades ajustadas.
- Cálculo de repuestos por grupo de camiones.

## Cómo ejecutarlo

Abre `fallas_camiones.ipynb` en Google Colab y ejecuta todas las celdas. Tarda unos minutos.

## Límites

Todos los camiones llegaron con alguna falla: el modelo dice si es del sistema de aire, no cuándo va a fallar. Los sensores no tienen nombre y los costos no tienen moneda. Para usarlo en una mina hay que entrenarlo con los registros de su propia flota.

## Fuente

*APS Failure at Scania Trucks*, Scania CV AB (2016), licencia GNU GPL v3. UCI Machine Learning Repository, https://doi.org/10.24432/C51S51

**Autor:** Darwin Anaya Acosta

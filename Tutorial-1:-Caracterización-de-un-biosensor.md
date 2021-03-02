# Limite de Detección

## Objetivo

Comprender, de forma práctica, los conceptos fundamentales de un biosensor:
* Curva de calibración
* Sensibilidad
* Límite de detección

### Planteamiento del problema:
Se tiene un biosensor para conteo celular cuyo mecanismo de transducción se basa en la medición de impedancia eléctrica. Como resultado, el biosensor arroja una función de distribución, cuyos valores pico (o máximos) están relacionados con el numero de células en un electrolito. Obtener la caracterización del sensor. 

### Paso 1: Obtención de los datos
Las mediciones se encuentran en el siguiente archivo, descargar [Aquí](https://github.com/rgunam/Biosens_Bioelectron/blob/main/data/data_Z_Biosens.xlsx).

El archivo es una hoja de cálculo con extensión .xlsx. con la siguiente estructura: 
![](https://github.com/rgunam/Biosens_Bioelectron/blob/master/img/header.PNG)

En donde la primera columna corresponde a la frecuencia de un campo eléctrico aplicado, mientras que las columnas restantes Z1,Z2,...,Z7 corresponden a 7 mediciones de impedancia, en cada frecuencia de la columna 1, y cada columna está asociada a una concentración diferente de células de acuerdo con la siguiente tabla:
![](https://github.com/rgunam/Biosens_Bioelectron/blob/master/img/tabla_cels.PNG)

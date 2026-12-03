# Taller grupal: calidad de datos y limpieza del dataset Bank Marketing
 
Trabajo del curso **Ciencia de Datos y Análisis Exploratorio**, Unidad 2: *Calidad de datos y limpieza (Data Wrangling)*. Partimos de `bank_taller.csv`, una versión del dataset *Bank Marketing* de UCI que fue modificada para el taller con problemas de calidad, y la convertimos en un dataset 100 % numérico y sin faltantes, listo para análisis. El caso es el de un banco portugués que ofreció depósitos a plazo por telemarketing. La variable objetivo `y` indica si el cliente contrató el depósito.
 
## Contenido del repositorio
 
| Archivo | Descripción |
|---|---|
| `taller_bank_desarrollado.ipynb` | Notebook desarrollado, con código, hallazgos y justificación de cada decisión |
| `bank_limpio.csv` | Dataset limpio exportado (45 211 filas × 42 columnas) |
| `README.md` | Este documento |
 
## Cómo ejecutarlo
 
El notebook está pensado para Google Colab y lee el dataset desde una ruta fija. En el panel *Archivos* de Colab, creen la carpeta `file` dentro de `/content`, suban ahí `bank_taller.csv` y ejecuten *Entorno de ejecución → Ejecutar todo*. El resultado se guarda en la misma carpeta como `/content/file/bank_limpio.csv`, junto con el pipeline del bonus (`pipeline_limpieza.joblib`).
 
## Decisiones tomadas
 
El criterio general fue **diagnosticar antes de corregir** y no eliminar datos por defecto. El único paso que redujo filas fue quitar 450 duplicados exactos (de 45 661 a 45 211). Cada duplicado era el mismo registro cargado dos veces: coincidía en todas las columnas, `id_cliente` incluido. También eliminamos `id_cliente`, que no tiene valor analítico, y `pais`, que vale "Portugal" en todas las filas. `duration` se conserva, pero se señala como **fuga de información**: la duración de la llamada solo se conoce cuando la llamada terminó, así que no debe usarse para predecir qué clientes son propensos a contratar.
 
Los errores estructurales estaban en `job` y `education`: la misma categoría escrita con mayúsculas distintas, espacios al final, o como `admin` y `admin.` a la vez. Al normalizarlos, `job` pasó de 49 a 12 categorías y `education` de 16 a 4.
 
Los atípicos se clasificaron por su naturaleza y no por una regla automática. El criterio IQR habría marcado hasta el 18 % de algunas variables. En `age` había 30 errores de procedimiento (0, 3, 150, 250 y 999 años), que pasamos a NaN para imputarlos. En `previous` había un valor aislado de 275 contactos, sin explicación; le aplicamos un tope de 58, el siguiente valor observado. `campaign` y `balance` tienen atípicos locales que son reales e informativos, así que los conservamos. En `pdays`, el -1 no es un atípico sino un código de "nunca contactado"; lo recodificamos a 999 para que no quede al lado de "contactado ayer".
 
Para los faltantes comparamos el grupo con dato y sin dato contra todas las demás variables, con chi-cuadrado y Mann-Whitney. El faltante de `balance` no depende de ninguna variable (MCAR), así que lo imputamos con la mediana global. El faltante de `age` depende de `job` (MAR): es de alrededor del 3 % en todas las ocupaciones y de cerca del 30 % en *retired* y *student*. Al excluir esos dos grupos, el faltante deja de asociarse con cualquier otra variable. Por eso lo imputamos con la mediana de edad de cada ocupación y conservamos la señal en una columna `age_faltante`.
 
La categoría `unknown` se trató según su significado en cada variable. En `poutcome` no es un faltante sino "sin campaña previa", así que la renombramos. En `contact` la conservamos como categoría, porque es muy informativa (4,1 % de contratación frente a 14,8 %). En `education` la imputamos con la moda por ocupación. En `job` la dejamos como categoría porque es marginal (0,6 %).
 
En la codificación usamos un enfoque mixto. Las variables binarias se codificaron como 0/1. `education` se codificó como ordinal (1, 2, 3), porque su orden es real y la tasa de contratación sube con él. `job`, `marital`, `contact`, `poutcome` y `month` se codificaron con dummies (`drop_first`). En el caso de `month` nos apartamos de la sugerencia de la plantilla: la tasa de contratación por mes no sigue el orden del calendario (marzo tiene 52 %, mayo 6,7 % y diciembre 46,7 %), así que codificarlo de 1 a 12 introduciría una escala falsa.
 
Como bonus, todo el proceso quedó en un `Pipeline` de scikit-learn, que reproduce exactamente el dataset obtenido a mano.
 
## Validación
 
Comparamos el resultado con el `bank-full.csv` original de UCI, que también tiene 45 211 filas. Fuera de los problemas introducidos para el taller, todas las columnas coinciden celda por celda, lo que confirma que no se perdió ni se inventó información. Con las edades reales del original también verificamos que la imputación condicionada fue la decisión correcta: su error medio es de 6,8 años, frente a 12,8 años con la mediana global.

## Version en colab

https://colab.research.google.com/drive/1tQUw1-V6LbP8WYTiFD_4Brjl7U0aeyGD?usp=sharing
 
## Fuente de los datos
 
Moro, S., Rita, P. y Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
 

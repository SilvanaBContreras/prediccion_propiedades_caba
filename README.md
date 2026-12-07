# Predicción de precios de propiedades en CABA

Predicción del precio de venta de casas, departamentos y cocheras en la Ciudad de Buenos Aires, desarrollada para una competencia en Kaggle a partir de avisos de Properati, una base de referencia del mercado inmobiliario argentino. Los avisos requirieron una depuración a fondo antes de modelar: coordenadas invertidas, superficies mal cargadas, precios en distintas monedas y barrios faltantes o mal asignados. El modelo final obtuvo el noveno puesto entre 80 participantes.

## Datos

- 113.420 avisos de venta en CABA para entrenar y 7.012 propiedades a predecir.
- Campos estructurados (tipo de propiedad, superficies, ambientes, coordenadas, barrio) combinados con el título y la descripción del aviso en texto libre.
- Los datos no se incluyen en este repositorio.

## Qué hicimos

**Limpieza**
- Corrección de latitudes y longitudes invertidas; las coordenadas fuera del rango del conjunto a predecir pasan a faltantes y se imputan por barrio.
- Conversión de los precios en pesos a dólares.
- Detección de superficies mal cargadas, intercambio de superficie cubierta y total cuando estaban invertidas y outliers por tipo de propiedad.

**Barrios: armonización de una jerarquía geográfica**
- Recuperación del barrio y el sub-barrio desde el título y la descripción con text mining: 1.003 barrios y 16.583 sub-barrios imputados.
- Reordenamiento de la jerarquía barrio y sub-barrio con reglas explícitas (por ejemplo, Congreso pasa a ser sub-barrio de Monserrat y Barrio Norte, de Recoleta).
- Imputación del barrio restante con KNN sobre coordenadas.

**Ambientes y superficies**
- Reconciliación de la cantidad de ambientes entre el campo estructurado y lo extraído del texto, con reglas de consistencia entre ambientes, dormitorios y baños.
- Imputación de superficies faltantes según ambientes y tipo de propiedad.

**Precio y atributos**
- Outliers de precio por metro cuadrado dentro de cada barrio y tipo de propiedad, con referencias de mercado de Zonaprop.
- Atributos derivados: precio medio por metro cuadrado según barrio y tipo, precio estimado por superficie y por ambiente, z-score local del precio por metro cuadrado y atributos binarios extraídos del texto (pileta, a estrenar, cochera y otros).

**Modelos**
- Tres modelos segmentados con Random Forest sobre el logaritmo del precio: Puerto Madero, resto de la ciudad y cocheras.
- Las tres predicciones se unifican y se controlan (sin IDs duplicados ni faltantes) antes de exportar el resultado final.

## Resultados

| Segmento | RMSE en validación (log del precio) |
|---|---|
| Puerto Madero | 0,11 |
| Resto de la ciudad | 0,16 |
| Cocheras | 0,21 |

El atributo más importante en el modelo del resto de la ciudad fue el precio estimado según la superficie total, seguido por la relación entre superficie cubierta y total y las coordenadas.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `prediccion_precios_propiedades_caba.ipynb` | Notebook completo: lectura, limpieza, imputación, ingeniería de atributos, los tres modelos y la unificación de predicciones |

## Cómo reproducir

1. Colocar `entrenamiento.csv` y `a_predecir.csv` en una carpeta `datos/`, o cambiar la variable `DIR` en la configuración inicial. En Google Colab, el notebook incluye comentadas las líneas para montar Drive.
2. Instalar las dependencias: `pandas`, `numpy`, `scikit-learn`, `matplotlib` y `seaborn`.
3. Ejecutar el notebook de principio a fin. Las particiones y los modelos usan semilla fija (`random_state=42`).

## Herramientas

Python, pandas, scikit-learn, matplotlib y seaborn.

---

Desarrollado en el marco de Data Mining, a cargo de Roberto Abalde, Maestría en Ciencia de Datos e IA, Facultad de Ciencias Exactas y Naturales, Universidad de Buenos Aires (2025).

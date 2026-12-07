# Rankings de vivienda y territorio (ciudades, barrios, municipios, países)
*Housing and territory rankings (cities, neighborhoods, municipalities, countries)*

[Español](#español) · [English](#english)

## Español

Datos abiertos de Aptología (https://www.aptologia.com), con licencia **CC BY 4.0**. Rankings de vivienda y territorio (ciudades, barrios, municipios, países). Hay 170 estudios de origen y **cada fila trae `estudio_url`**, el enlace al estudio exacto en aptologia.com. El archivo `ESTUDIOS.csv` lista todos los estudios del repositorio con su título y periodo.

| Archivo | Contenido | Filas | Columnas |
|---|---|---|---|
| `data/rankings.csv` · `.parquet` | Rankings (puesto, lugar, valor, muestra) | 9,304 | `posicion`, `lugar`, `pais`, `valor`, `n`, `ranking`, `estudio_url`, `periodo` |

Cada tabla está en CSV (UTF-8) y en Parquet.

### Columnas
- `estudio_url`: URL del estudio exacto en aptologia.com / exact study URL on aptologia.com
- `periodo`: periodo de los datos / reference period
- `pais`: país / country
- `lugar`: lugar (barrio, ciudad o país) / place
- `n`: avisos únicos en la muestra / unique listings in the sample

### Metodología
Los precios salen de avisos públicos de arriendo y venta (precios pedidos, no de cierre). Se publican medianas, y una cifra solo aparece con al menos 30 avisos únicos (100 para ciudades y países en los indicadores generales). Detalle: https://www.aptologia.com/datos/metodologia

### Estudios de ejemplo
- https://www.aptologia.com/estudios/ranking-barrios-rentabilidad-bruta-asuncion-paraguay
- https://www.aptologia.com/estudios/ranking-barrios-rentabilidad-bruta-barcelona-espana
- https://www.aptologia.com/estudios/ranking-barrios-rentabilidad-bruta-belo-horizonte-brasil
- https://www.aptologia.com/estudios/ranking-barrios-rentabilidad-bruta-buenos-aires-argentina
- https://www.aptologia.com/estudios/ranking-barrios-rentabilidad-bruta-caceres-espana

### Cómo citar
Fuente: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). Incluye el archivo `CITATION.cff`. Cuando uses una cifra, enlaza el `estudio_url` de su fila.

## English

Open data from Aptología (https://www.aptologia.com), licensed **CC BY 4.0**. Housing and territory rankings (cities, neighborhoods, municipalities, countries). It draws on 170 source studies and **every row carries `estudio_url`**, the link to the exact study on aptologia.com. `ESTUDIOS.csv` lists every study in this repository with its title and period.

| File | Content | Rows |
|---|---|---|
| `data/rankings.csv` · `.parquet` | Rankings (position, place, value, sample size) | 9,304 |

Each table ships as CSV (UTF-8) and Parquet.

### Methodology
Prices come from public rent and sale listings (asking prices, not closing prices). Medians are published, and a figure only appears with at least 30 unique listings (100 for cities and countries in the general indicators). Details: https://www.aptologia.com/datos/metodologia

### How to cite
Source: Aptología, https://www.aptologia.com/estudios (CC BY 4.0). See `CITATION.cff`. When you use a figure, link the `estudio_url` of its row.

Datos y estudios / Data and studies: https://www.aptologia.com/estudios

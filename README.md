# Brecha digital en Yucatán ⋆❅ . * 𖢔˚｡⋆𐂂꙳⋆✴︎

Análisis del acceso a internet en las viviendas de Yucatán con datos del Censo de Población y Vivienda 2020 (ITER, entidad 31). El proyecto responde a la pregunta del Caso 6 de la Unidad II: qué municipios tienen menor acceso a internet y dónde se concentra el mayor número de hogares sin conexión, y cómo cambia la priorización según el criterio utilizado.

## Integrantes
- Valeria Loeza Moo 
## Fuente ⋆❅*𖢔𐂂꙳✮
- Institución: INEGI
- Producto: Principales resultados por localidad (ITER), Censo de Población y Vivienda 2020, Yucatán (entidad 31)
- Identificador de metadatos: MEX-INEGI.ESD2.01-CPV-2020
- Referencia: https://www.inegi.org.mx/programas/ccpv/2020/
- Versión: archivo identificado como "Datos oportunos". Última modificación registrada en los metadatos: 19 de mayo de 2022.
- Fecha de referencia del censo: 15 de marzo de 2020
- Fecha de descarga: 09 de diciembre de 2026
- Cobertura: Yucatán, 106 municipios, 2,691 registros y 286 variables.

## Compatibilidad de fuentes
El análisis usa una sola fuente. El archivo `tam_loc.csv` es un catálogo de tamaños de localidad del mismo paquete de INEGI y se usa para clasificar localidades, sin integrar datos externos.

## Archivos
- `data/raw/conjunto_de_datos_iter_31CSV20.csv`: conjunto de datos principal, sin modificar.
- `data/raw/diccionario_datos_iter_31CSV20.csv`: diccionario de variables de INEGI.
- `data/raw/tam_loc.csv`: catálogo de tamaños de localidad.
- `data/raw/metadatos_iter_31_cpv2020.txt`: metadatos del archivo.
- `notebooks/01_recoleccion_y_descripcion.ipynb`: código, validaciones, gráficas y respuestas.
- `docs/indicadores.md`: definición, fórmula, denominador y unidad de cada indicador.

## Variables principales ⋆｡˚❆˚ ｡⋆
- `VIVPARH_CV`: viviendas particulares habitadas con características. Es el denominador de los indicadores.
- `VPH_INTER`: viviendas que disponen de internet. Contiene el valor `*` cuando el dato está suprimido.
- `VIVPAR_HAB`: viviendas particulares habitadas. Se revisó, pero no se usa como denominador porque tiene 10 registros donde internet supera el total.
- `MUN`, `LOC`, `NOM_MUN`: claves y nombres de municipio y localidad. `MUN = 0` identifica el total estatal, y `LOC = 0` el total municipal.
- `LOC = 9998` y `9999`: agregados de localidades de una y dos viviendas, dentro de cada municipio.
- `TAMLOC`: tamaño de la localidad, según el catálogo `tam_loc.csv`.

## Validaciones principales ⋆｡˚❆˚ ｡⋆
- Sin duplicados por entidad, municipio y localidad.
- Los 106 municipios suman exactamente el total estatal: 656,907 viviendas con características y 339,142 con internet.
- 1,649 registros tienen valor suprimido en internet: 1,604 localidades y 45 agregados. No se imputan.
- Ningún registro tiene más viviendas con internet que viviendas con características.

## Resultados principales
- 48.4% de las viviendas del estado no tiene internet.
- Chikindzonot tiene el mayor porcentaje sin internet (99.0%). Mérida tiene el menor (28.4%).
- Mérida concentra 86,349 viviendas sin internet, el 27.2% del total estatal.
- Ningún municipio aparece en ambos top 10 (por porcentaje y por número). La correlación de Spearman entre ambos criterios es 0.024.

## Cómo reproducir ⋆｡˚❆˚ ｡⋆
1. Abrir `notebooks/01_recoleccion_y_descripcion.ipynb` en Google Colab o Jupyter.
2. Ejecutar las celdas en orden. Los datos se cargan desde `data/raw/` de este repositorio.

## Limitaciones
- Los datos son de marzo de 2020, antes de la pandemia, y no reflejan la situación actual.
- Las localidades pequeñas tienen valores suprimidos, por lo que el análisis de internet se hace a nivel municipal.
- Algunos municipios tienen pocas viviendas, lo que hace más volátil su porcentaje.




⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣠⡤⠤⣤⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⣴⠞⠋⠁⠀⠀⠀⢻⣧⠀⠀⠀⢀⣠⣤⡀⠀⠀⠀⠀⠀⠀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⣠⣾⠏⠀⠀⠀⠀⠀⠀⠀⢸⣺⠀⢠⡾⠋⠀⢹⣿⠀⠀⠀⢀⡴⠞⢻⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⣴⡟⠁⠀⠀⠀⠀⠀⠀⠀⠀⣾⡟⣰⠏⠀⠀⠀⣾⡿⠀⢀⡴⠋⠀⢀⣾⡏⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⣼⡟⠀⠀⠀⠀⠒⠒⣦⠀⠀⢰⣿⣱⠋⠀⠀⠀⢀⣿⠃⣠⠟⠁⠀⠀⣾⡟⠀⠀⠀⠀⠀⢠⣶⡄⠀⠀⢀⣶⡆⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⣿⡇⠀⠀⠀⠀⠀⠀⣾⠁⢀⣿⡿⠁⠀⠀⠀⠀⣼⡟⣼⠋⠀⠀⠀⣼⡿⠀⢀⣴⡾⢳⡆⣼⣯⣤⣤⠀⣸⣿⣥⣤⠀⢀⣶⡶⠂⢠⣶⠖⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠹⣧⡀⠀⠀⠀⢀⡼⠋⠀⣼⡽⠁⠀⠀⠀⠀⢰⢿⡾⠁⠀⠀⠀⣸⣿⠁⢠⣿⢋⣠⠟⣰⠃⢠⣿⠃⢠⠏⢀⣾⠏⢀⣾⡟⠀⢠⣿⠏⠀⢠⡀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠈⠛⠶⠶⠖⠋⠀⠀⣼⣿⠁⠀⠀⠀⠀⢠⢯⡞⠁⠀⠀⠀⢠⣟⡇⠀⣿⡏⠉⠀⣰⠏⢠⣿⠇⢠⠏⢀⣿⡏⢀⣾⡟⠀⣰⣿⡟⠀⢀⡞⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣼⣿⠃⠀⠀⠀⠀⢠⣿⡟⠀⠀⠀⠀⠀⠸⣿⠀⠀⠻⢧⡤⠞⠋⠀⠘⢿⠴⠋⠀⠘⢿⡴⠋⠻⠧⠞⢡⣿⣁⡴⠋⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠘⠛⠃⠀⠀⠀⠀⠀⠈⠉⠀⠀⠀⠀⠀⠀⠀⠙⢷⣄⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣠⣤⠶⢶⣿⠋⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⡞⠋⠀⢀⣴⡿⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⢸⡇⠀⠀⣠⣤⣶⠶⠶⠶⠶⣦⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢿⣀⣠⣴⠿⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⢸⣇⣴⣿⠟⠉⠀⠀⠀⠀⠀⠀⠙⣿⡄⠀⠀⣀⡀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⠀⣨⣿⡟⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⣸⡇⠀⣼⡿⠃⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣴⢟⡇⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⠀⣰⣿⠟⣧⡀⠀⠀⠀⠀⠀⠀⠀⠀⣠⡿⢁⣾⡟⠁⠀⠀⢠⣤⠀⠀⠀⢀⣴⣤⠀⠀⠀⠀⠀⠀⢀⣾⠏⡼⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
⢀⣿⡟⠀⠈⠛⠶⣤⣤⣀⣀⣤⡴⠞⠋⢀⣼⡟⠀⢀⣀⠀⣼⢿⣀⣀⠀⣬⣛⠁⠀⣴⡟⠛⠀⢒⣾⢟⡾⠓⢂⣄⠀⣀⣀⠀⠀⣀⡄⠀⠀⣠⣤⡤⣤⡀⠀⣠⡞⠛⠀⠀
⢸⣿⠁⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣼⣟⡴⣾⣿⠃⢰⠏⢉⣿⠏⢠⣿⠏⠀⣸⢻⣇⠀⠀⣼⣿⠞⠀⣰⣿⣣⢾⣿⢟⡴⣾⡿⠁⣠⣾⠟⠁⣴⣾⠃⣰⢿⣧⠀⠀⠀
⢸⣿⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣼⡿⠋⣰⣿⠃⢠⠏⢠⣾⠏⢀⣾⡏⢀⣴⡃⢸⣿⡄⣰⣿⠁⠀⣰⣿⠟⢁⣿⡿⠋⣼⡿⠁⣰⣿⠋⠀⣼⣿⠃⣰⡏⠀⣿⡆⢠⠇
⠈⢿⣆⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⣾⡿⠁⠀⣿⣇⣴⠏⠀⢸⣿⣠⠾⣿⣀⣼⣟⢧⣼⣟⡴⢻⣿⣀⣴⣿⠃⠀⣾⡟⠀⠸⣿⣃⡴⢻⣇⣠⠞⣿⣇⡼⣿⢧⣰⣟⣵⠏⠀
⠀⠀⠛⢷⣤⣄⣀⣀⣠⣤⡴⠞⠉⠉⠀⠀⠀⠈⠉⠁⠀⠀⠀⠉⠁⠀⠈⠉⠀⠈⠉⠉⠉⠀⠀⠈⠉⠉⠁⠀⠀⠈⠁⠀⠀⠈⠉⠀⠀⠉⠁⠀⠈⠉⠀⠈⠉⠉⠉⠀⠀⠀
⠀⠀⠀⠀⠀⠉⠉⠉⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀

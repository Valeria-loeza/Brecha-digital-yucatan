# Indicadores

Definiciones de los indicadores del proyecto. Todos se calculan por municipio con datos del Censo de Población y Vivienda 2020 (fecha de referencia: 15 de marzo de 2020).

## Denominador

Viviendas particulares habitadas con características (`VIVPARH_CV`). Se usa este y no `VIVPAR_HAB` porque en 10 registros la cantidad de viviendas con internet supera el total de `VIVPAR_HAB`, mientras que en `VIVPARH_CV` ningún registro lo supera.

## Indicadores

### 1. Porcentaje de viviendas sin internet
- Fórmula: (viviendas con características − viviendas con internet) ÷ viviendas con características × 100
- Variables: `VIVPARH_CV` y `VPH_INTER`
- Unidad: porcentaje (%)
- Nivel: municipio y estado
- Uso: criterio por porcentaje para priorizar municipios.

### 2. Diferencia frente al estado
- Fórmula: porcentaje sin internet del municipio − porcentaje sin internet del estado (48.4%)
- Unidad: puntos porcentuales (pp)
- Uso: comparar cada municipio contra el promedio estatal. Valores positivos indican mayor brecha que el estado.

### 3. Viviendas sin internet
- Fórmula: viviendas con características − viviendas con internet
- Unidad: viviendas
- Uso: criterio por número para priorizar municipios con más hogares afectados.

### 4. Participación en el total estatal sin internet
- Fórmula: viviendas sin internet del municipio ÷ viviendas sin internet del estado × 100
- Unidad: porcentaje (%)
- Uso: medir qué parte de los hogares sin conexión del estado concentra cada municipio.

### 5. Porcentaje de acceso a internet
- Fórmula: 100 − porcentaje de viviendas sin internet
- Unidad: porcentaje (%)
- Uso: responder qué municipios tienen el menor acceso.

## Comparación de criterios
- Traslape: número de municipios que aparecen en los diez primeros según el porcentaje y según el número de viviendas sin internet.
- Correlación de Spearman entre el porcentaje y el número de viviendas sin internet, por municipio. Valores cercanos a 0 indican que ambos criterios ordenan a los municipios de forma distinta.

## Valores suprimidos
Los registros con `VPH_INTER = *` no se imputan y se excluyen de los indicadores de localidad. Los indicadores se calculan a nivel municipal, donde los totales sí incluyen todas las localidades.

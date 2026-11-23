# Pronóstico de accidentes viales con víctimas en Medellín

Proyecto Integrador 1 — Universidad EAFIT — Grupo 11.

Prototipo para analizar y pronosticar la cantidad diaria de accidentes viales con víctimas en las 16 comunas urbanas de Medellín. Integra preparación y análisis exploratorio de datos, almacenamiento dimensional, modelos de aprendizaje automático y un tablero interactivo.

El usuario propuesto es el equipo de planeación de la Secretaría de Movilidad. La herramienta busca apoyar la revisión de comunas prioritarias para acciones de prevención y control vial.

## Alcance de la entrega

- **Unidad original:** un incidente vial, no una persona.
- **Eventos incluidos:** incidentes registrados con gravedad `HERIDO` o `MUERTO`.
- **Cobertura territorial:** 16 comunas urbanas de Medellín.
- **Histórico preparado:** enero de 2021 a agosto de 2025.
- **Objetivo predictivo:** cantidad de incidentes con víctimas por comuna y día.
- **Horizonte:** un día adelante, utilizando antecedentes observados hasta el día anterior.
- **Entrenamiento principal:** julio de 2022 a agosto de 2024.
- **Validación mostrada:** del 1 de septiembre al 30 de diciembre de 2024.

El tablero presenta una evaluación retrospectiva, no pronósticos actuales. Las series semanales y mensuales están preparadas como productos de datos; sus modelos predictivos no están implementados en el flujo principal.

## Estado actual

| Componente | Implementación |
| --- | --- |
| Preparación y auditoría | Limpieza, filtros, validación de claves, revisión de faltantes y trazabilidad de fuentes. |
| Análisis exploratorio | Estadísticas, gráficos y revisión de patrones territoriales y temporales. |
| Almacenamiento | Archivos CSV/Parquet y Data Mart en tablas Delta. |
| Procesamiento | PySpark para el modelo dimensional, agregaciones y atributos temporales. |
| Modelado | Comparación de tres configuraciones de boosting y dos referencias simples. |
| Visualización | Aplicación Next.js con resultados agregados exportados desde Python. |
| Integración | Archivo `frontend/lib/dashboard-data.json`. |
| API | Estructura inicial; servicio de consulta o predicción pendiente de implementación. |
| Despliegue institucional | Propuesto como escenario futuro; la ejecución documentada es local. |

## Estructura

```text
pronostico-accidentes-medellin/
├── backend/
│   ├── app/                    # Estructura inicial para una API
│   ├── datasets/               # Archivos fuente
│   ├── data/
│   │   ├── interim/            # Datos depurados
│   │   ├── processed/          # Paneles y tabla de atributos
│   │   └── datamart/           # Tablas Delta
│   ├── data_pipeline/          # Preparación, atributos y exportación
│   ├── machinelearning/       # Entrenamiento y comparación de modelos
│   ├── modelado/              # Construcción e inspección del Data Mart
│   ├── notebooks/             # Apoyo al análisis de calidad y EDA
│   ├── tests/                 # Pruebas de preparación
│   └── requirements-data.txt
├── frontend/
│   ├── app/
│   ├── components/             # Vistas del tablero
│   ├── lib/                    # Resultados agregados y cartografía
│   └── package.json
├── docs/
│   ├── DATOS.md
│   ├── EJECUCION_MODELO_revision.md
│   ├── DASHBOARD_revision.md
│   └── eda/                    # Auditoría y resultados descriptivos
└── README.md
```

Algunas salidas se generan localmente y están excluidas de Git. Clonar el repositorio no garantiza disponer de todos los archivos necesarios para ejecutar nuevamente el flujo analítico.

## Fuentes de datos

### Accidentes de tránsito

Histórico publicado en Mendeley Data por Cristian Correa, a partir de registros de la Secretaría de Movilidad de Medellín.

- Fuente: [Dataset on Road Traffic Fatalities in Medellín, Colombia (2008–2025)](https://doi.org/10.17632/r6g5dfnpgh.1).
- Archivo utilizado: `backend/datasets/Fatal_Road_Traffic.xlsx`.
- Histórico original: **702.540 registros**.
- Selección final: **106.006 incidentes con víctimas**, correspondientes al periodo y territorio definidos.

### Población

Proyecciones de población por barrios y veredas de Medellín para 2018–2030, con información de la Alcaldía de Medellín y el DANE.

- Ruta esperada: `backend/datasets/poblacion_barrios_veredas.xlsx`.
- Se agregan las unidades territoriales a comuna y año para 2021–2025.
- La población se conserva como información contextual.
- No se utiliza como predictor ni como denominador de las cifras presentadas en el tablero actual.

El nombre `poblacion_barrios_veredas.xlsx` es el nombre de trabajo esperado por el proyecto para el Excel de proyecciones proporcionado al equipo.

### Cartografía

Límites de las comunas urbanas de [GeoMedellín](https://www.medellin.gov.co/geomedellin/), utilizados para la representación agregada del mapa.

Las reglas de lectura, versiones y controles de trazabilidad se describen en [docs/DATOS.md](docs/DATOS.md).

## Tecnologías

| Etapa | Herramientas |
| --- | --- |
| Lectura y preparación | Python, pandas y openpyxl |
| Archivos analíticos | CSV y Parquet mediante PyArrow |
| Procesamiento y almacenamiento dimensional | PySpark y Delta Lake |
| Aprendizaje automático | scikit-learn y holidays |
| Análisis y gráficos | pandas y matplotlib |
| Aplicación web | Next.js, React y TypeScript |
| Estilos y visualización | Tailwind CSS, Recharts y react-simple-maps |
| Gestión del frontend | pnpm |

Spark se ejecuta localmente con `local[2]`. Esta configuración no corresponde a un clúster distribuido en producción.

## Consultar el tablero

Para visualizar los resultados ya exportados no es necesario ejecutar nuevamente el procesamiento y entrenamiento, siempre que esté disponible `frontend/lib/dashboard-data.json`.

### Requisitos

- Node.js compatible con la versión de Next.js declarada en `frontend/package.json`.
- Next.js requiere Node.js **20.9 o superior**. Para evitar el error encontrado con Node.js 18, se recomienda utilizar Node.js 24 LTS.
- pnpm, siguiendo la versión declarada en `packageManager`.

Verificar:

```powershell
node --version
pnpm --version
```

### Instalación y ejecución

Desde la raíz del repositorio:

```powershell
cd frontend
pnpm install --frozen-lockfile
pnpm dev --hostname 127.0.0.1
```

Abrir [http://127.0.0.1:3000](http://127.0.0.1:3000).

Si PowerShell impide ejecutar el comando `pnpm`, utilizar `pnpm.cmd` en los comandos anteriores.

### Compilación y ejecución de producción

Desde `frontend`:

```powershell
pnpm build
pnpm start
```

La compilación del frontend no actualiza los datos ni vuelve a entrenar los modelos.

## Reproducir el flujo de datos y modelos

Los siguientes comandos están pensados para Windows con PowerShell. Salvo indicación contraria, deben ejecutarse desde la raíz del repositorio.

### 1. Preparar el entorno

Requisitos:

- Python 3.12.
- Java 17.
- `JAVA_HOME` configurado y Java disponible en `PATH`.
- Archivos fuente disponibles en las rutas esperadas.

Verificar:

```powershell
python --version
java -version
```

Crear el entorno e instalar dependencias:

```powershell
python -m venv backend/.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend/requirements-data.txt
```

Los comandos siguientes utilizan directamente el ejecutable del entorno y no requieren activarlo.

### 2. Disponer de los datos fuente

Comprobar estas rutas:

```text
backend/datasets/Fatal_Road_Traffic.xlsx
backend/datasets/poblacion_barrios_veredas.xlsx
```

Conservar los originales sin modificarlos. Los archivos ausentes deben obtenerse de las fuentes o del material compartido por el equipo.

### 3. Ejecutar la preparación y el EDA

```powershell
.\backend\.venv\Scripts\python.exe backend/data_pipeline/prepare.py
```

Este proceso genera:

- Incidentes urbanos depurados.
- Población por comuna y año.
- Series diarias, semanales y mensuales.
- Indicadores de cobertura.
- Auditoría de calidad y trazabilidad.
- Estadísticas y gráficos exploratorios.

La lectura del Excel original puede tardar varios minutos. La preparación regenera sus salidas y reportes; conviene revisar los archivos locales antes de repetirla.

### 4. Construir e inspeccionar el Data Mart

```powershell
.\backend\.venv\Scripts\python.exe backend/modelado/schema_load_star.py
.\backend\.venv\Scripts\python.exe backend/modelado/validar_datamart.py
```

La salida utilizada por el flujo actual se almacena en:

```text
backend/data/datamart/datamart_delta_urbanos/
```

El esquema estrella contiene:

- `fact_incidentes`
- `dim_fecha`
- `dim_hora`
- `dim_tipo_incidente`
- `dim_ubicacion`

La tabla de hechos conserva un registro por incidente. La carga valida claves, referencias y conservación de registros.

El `MERGE` inserta claves nuevas, pero no actualiza registros ya existentes. Una corrección de la fuente requiere revisar expresamente cómo propagar los cambios.

### 5. Construir la tabla de atributos

```powershell
.\backend\.venv\Scripts\python.exe backend/data_pipeline/prepare_gradient.py
```

La salida se guarda en:

```text
backend/data/processed/tabla_gradient_diaria/
```

El script utiliza `errorifexists`: si la salida ya existe, se detiene para evitar reemplazarla automáticamente. Antes de regenerarla, revisar y respaldar los resultados anteriores.

### 6. Entrenar e inspeccionar resultados

```powershell
.\backend\.venv\Scripts\python.exe backend/machinelearning/train_gradient.py
```

El script compara los modelos y referencias e imprime métricas globales y por comuna. No guarda un objeto de modelo entrenado.

### 7. Exportar resultados al tablero

```powershell
.\backend\.venv\Scripts\python.exe backend/data_pipeline/export_dashboard.py
```

Este paso vuelve a ejecutar el entrenamiento principal y genera:

```text
frontend/lib/dashboard-data.json
```

Si solo se necesita generar la exportación, el entrenamiento del paso anterior puede omitirse.

El archivo contiene predicciones, valores observados, referencias, métricas, patrones históricos, resultados de priorización y metadatos.

Después se puede iniciar el frontend con los comandos de la sección «Consultar el tablero».

### Consideraciones de Spark y Delta

La primera ejecución puede descargar dependencias Java de Delta Lake y requiere conexión a Internet. En Windows, la escritura con Hadoop puede necesitar bibliotecas nativas y configuración adicional del entorno.

La caché de dependencias se guarda por defecto en un directorio temporal. Para establecer otra ubicación:

```powershell
$env:SPARK_IVY_DIR = Join-Path $env:LOCALAPPDATA "pi-datos\ivy"
```

Consultar [docs/EJECUCION_MODELO_revision.md](docs/EJECUCION_MODELO_revision.md) para los detalles del entorno.

## Modelado predictivo

### Variables

Los modelos utilizan siete variables:

1. Comuna.
2. Día de la semana.
3. Mes.
4. Indicador de festivo colombiano.
5. Accidentes del día anterior.
6. Accidentes de siete días antes.
7. Promedio de accidentes de los siete días anteriores.

Los antecedentes se calculan por comuna y excluyen la fecha objetivo. El promedio requiere siete valores históricos válidos.

Comuna, día de semana y mes se codifican mediante `OneHotEncoder`. El preprocesamiento y el regresor se ajustan dentro de un `Pipeline`.

### Configuraciones comparadas

- **Gradient boosting:** 100 estimadores, tasa de aprendizaje 0,1 y profundidad máxima 3.
- **HistGradient sin ponderación:** 200 iteraciones, tasa 0,05, máximo 7 hojas, mínimo 20 observaciones por hoja y regularización L2 igual a 1.
- **HistGradient ponderado 180 días:** misma configuración de HistGradient, con mayor peso para observaciones recientes y semivida de 180 días.

Se comparan contra dos referencias:

- Conteo observado siete días antes.
- Promedio de los siete días anteriores.

El código principal compara configuraciones fijas; no ejecuta una búsqueda automática de hiperparámetros.

### Validación y resultados

La partición es cronológica:

| Conjunto | Periodo | Filas completas utilizadas |
| --- | --- | ---: |
| Entrenamiento | Julio de 2022–agosto de 2024 | 12.432 |
| Validación | Septiembre–diciembre de 2024 | 1.936 |

La validación incluye 121 días por comuna. El 31 de diciembre de 2024 se excluye por ausencia de cobertura.

| Modelo o referencia | MAE | RMSE |
| --- | ---: | ---: |
| HistGradient ponderado 180 días | 1,515 | 1,996 |
| HistGradient sin ponderación | 1,528 | 2,006 |
| Gradient boosting | 1,529 | 2,012 |
| Promedio últimos 7 días | 1,591 | 2,121 |
| Referencia semanal | 2,097 | 2,836 |

MAE y RMSE se expresan en accidentes por comuna y día. Menor error es mejor.

El modelo principal del tablero es **HistGradient ponderado 180 días**, por obtener el menor MAE y RMSE en esta comparación.

El estimador permanece fijo durante la validación, mientras los antecedentes diarios se actualizan con los valores realmente observados. Se evalúan predicciones sucesivas a un día, no un pronóstico simultáneo de todo el periodo.

Este bloque ya fue explorado durante el desarrollo y no constituye una prueba independiente. Los resultados no garantizan el mismo desempeño en fechas futuras.

## Tablero interactivo

La aplicación incluye seis vistas:

1. **Resumen:** indicadores principales y evolución reciente.
2. **Pronóstico por comuna:** comparación territorial de cantidades estimadas y observadas.
3. **Concentración geográfica:** mapa de comunas con modos histórico y pronóstico.
4. **Patrones temporales:** distribución histórica por día y franja, meses y años.
5. **Desempeño del modelo:** comparación de errores y selección del modelo activo.
6. **Metodología y datos:** propósito, fuentes, periodos y limitaciones.

El selector cambia entre predicciones ya calculadas. No entrena modelos ni consulta una API al navegar.

Las métricas globales y por comuna corresponden al bloque completo de validación. El cambio porcentual diario compara la estimación seleccionada con el conteo observado siete días antes.

Los colores del mapa representan niveles relativos de concentración de accidentes. No expresan probabilidades ni riesgo individual.

Consultar [docs/DASHBOARD_revision.md](docs/DASHBOARD_revision.md) para conocer la exportación y la interpretación de los indicadores.

## Ejemplo de priorización

El tablero incluye una comparación retrospectiva que selecciona cada día las tres comunas con mayor cantidad estimada y las contrasta con las tres de mayor promedio reciente.

En septiembre–diciembre de 2024:

- El modelo ponderado selecciona comunas que concentran el **36,99 %** de los incidentes observados.
- La referencia del promedio reciente concentra el **36,75 %**.

La diferencia es de aproximadamente **0,24 puntos porcentuales**. Este resultado describe concentración retrospectiva, no accidentes evitados, ahorro ni efectividad de una intervención.

El modelo con menor error de conteo no necesariamente obtiene la mejor selección territorial según esta medida.

## Pruebas de preparación

Desde la raíz:

```powershell
Push-Location backend
try {
    .\.venv\Scripts\python.exe -m unittest discover -s tests -v
} finally {
    Pop-Location
}
```

Las pruebas utilizan casos sintéticos para revisar:

- Diferencia entre cero registrado y ausencia de cobertura.
- Conservación de conteos al agregar.
- Semanas parciales y periodos con huecos.
- Conversión y revisión preliminar de coordenadas.
- Integridad de la población por comuna y año.
- Prevención del doble conteo poblacional.
- Duplicados idénticos y conflictos de `LLAVE`.

Estas pruebas cubren reglas de preparación; no sustituyen la validación integral del sistema ni certifican la completitud de las fuentes.

## Limitaciones

- La fuente puede contener subregistro y diferencias de cobertura.
- Se identificaron huecos municipales el 31 de diciembre de 2022, 2023 y 2024. Sus objetivos se conservan como faltantes.
- Los incidentes sin comuna asignable quedan fuera del conteo urbano.
- El modelo estima cantidades de incidentes, no personas afectadas.
- La población residente no mide exposición al tránsito.
- Las asociaciones territoriales y temporales no demuestran causalidad.
- No se evaluaron intervalos de predicción.
- No hay modelos semanales o mensuales implementados en el flujo principal.
- La disponibilidad real de los registros del día anterior debe verificarse antes de una operación institucional.
- La API, la ingesta automatizada y el despliegue institucional siguen pendientes.
- No se ha realizado una validación formal de utilidad con usuarios institucionales.

## Documentación

- [Preparación, fuentes y reglas de calidad](docs/DATOS.md).
- [Ejecución del Data Mart y los modelos](docs/EJECUCION_MODELO_revision.md).
- [Exportación e interpretación del tablero](docs/DASHBOARD_revision.md).
- [Auditoría de fuentes y preparación](docs/eda/auditoria.json).
- [Resumen del EDA inicial](docs/eda/RESUMEN.md).

Los documentos de preparación conservan referencias a etapas iniciales y a un corte exploratorio de 2021–2023. Para el alcance predictivo de la entrega final deben utilizarse los periodos descritos en este README y en las guías de ejecución y del tablero.


## Aplicación desplegada

[**Abrir el tablero en Vercel**](https://pronostico-accidentes-entrega-final.vercel.app?_vercel_share=LpxlCurzXhtqNEKDWjpVrIlmIYShNbGv)

La aplicación permite consultar los resultados del proyecto sin instalar el entorno local.

El tablero presenta una evaluación retrospectiva diaria de septiembre a diciembre de 2024 y patrones históricos de enero de 2021 a agosto de 2025. No corresponde a pronósticos actuales.

El procesamiento y entrenamiento se ejecutan por separado. La aplicación desplegada utiliza los resultados agregados exportados desde el flujo de datos.


## Equipo

- Alejandro Garcia Cortes.
- Luis Alberto Ortiz Quiroga.
- Esteban Salazar Orozco.
- Juan Esteban Barrios Tovar.

Universidad EAFIT — Proyecto Integrador 1 — Grupo 11.



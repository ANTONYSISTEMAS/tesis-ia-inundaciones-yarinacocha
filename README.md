
# Prototipo basado en inteligencia artificial para la detección de inundaciones en Yarinacocha, Ucayali

**Autor:** Antony Percy Piña Silva  
**Año:** 2026  
**Área:** Inteligencia artificial, visión por computadora y aprendizaje profundo.

> **Estado: proyecto de investigación en desarrollo.** Este repositorio documenta el planteamiento y el protocolo experimental propuestos. No se han incorporado resultados experimentales, conjuntos de datos locales ni modelos entrenados a esta versión del documento.

## Tabla de contenidos

- [Resumen](#resumen)
- [Objetivos](#objetivos)
- [Diseño experimental](#diseño-experimental)
- [Conjunto de datos](#conjunto-de-datos)
- [Protocolo y criterios de contraste](#protocolo-y-criterios-de-contraste)
- [Resultados esperados](#resultados-esperados)
- [Estructura prevista del repositorio](#estructura-prevista-del-repositorio)
- [Instalación y uso](#instalación-y-uso)
- [Reproducibilidad, ética y gobernanza de datos](#reproducibilidad-ética-y-gobernanza-de-datos)
- [Referencias](#referencias)
- [Citación](#citación)

## Resumen

La investigación propone diseñar, implementar y evaluar un prototipo basado en inteligencia artificial para detectar y delimitar zonas inundadas en Yarinacocha, Ucayali, mediante segmentación semántica de imágenes aéreas RGB adquiridas con drones.

Se evaluará el efecto del preprocesamiento de imágenes, la segmentación adaptativa multiescala, la robustez ante condiciones visuales adversas y el desempeño funcional y computacional del prototipo. Se buscará diferenciar superficies inundadas de cuerpos de agua habituales, evitando atribuir automáticamente toda presencia de agua a un evento de inundación.

La investigación adopta Design Science Methodology (Wieringa, 2014), FEDS (Venable et al., 2016) y experimentación computacional (Wohlin et al., 2012).

## Objetivos

**General:** Diseñar, implementar y evaluar un prototipo basado en inteligencia artificial para mejorar la detección de inundaciones mediante imágenes aéreas en Yarinacocha, Ucayali.

- **OE1:** Construir un conjunto de datos de imágenes aéreas RGB y evaluar la influencia del preprocesamiento.
- **OE2:** Diseñar, implementar y evaluar un algoritmo de segmentación adaptativa multiescala frente a modelos de referencia.
- **OE3:** Evaluar la robustez del algoritmo ante diferentes condiciones visuales.
- **OE4:** Implementar y evaluar el desempeño funcional y computacional del prototipo.

## Diseño experimental

Se propone una evaluación experimental computacional con comparaciones pareadas sobre las mismas unidades de prueba.

```mermaid
flowchart TD
    A["Imágenes aéreas RGB de drones"] --> B["Control de calidad y procedencia"]
    B --> C["Anotación y verificación de referencia"]
    C --> D["Partición por grupos espaciales y temporales"]
    D --> E["Entrenamiento y validación"]
    E --> F["Modelos de referencia y propuesta multiescala"]
    F --> G["Prueba independiente"]
    D -->|Datos reservados| G
    G --> H["IoU, F1, errores por clase y robustez"]
    G --> I["Prototipo: pruebas funcionales y eficiencia"]
```

### Configuraciones experimentales propuestas

| Factor | Niveles o condiciones candidatas |
|---|---|
| Preprocesamiento | Referencia con acondicionamiento mínimo / tratamiento específico |
| Arquitectura | U-Net, DeepLabv3+, SegFormer y propuesta adaptativa multiescala |
| Robustez | Condiciones de referencia y condiciones visuales adversas documentadas |

La arquitectura definitiva y los componentes adaptativos se especificarán antes de la prueba. No se presupone que la propuesta supere a las referencias. Las comparaciones de ablación deberán controlar el resto de las configuraciones. El diseño factorial y las repeticiones se definirán tras comprobar la viabilidad de los datos y recursos.

## Conjunto de datos

**Origen previsto:** imágenes aéreas RGB capturadas mediante drones en zonas seleccionadas de Yarinacocha.

**Restricción estricta:** no se utilizarán datos satelitales, ni como entradas, ni para etiquetas, validación, entrenamiento o información auxiliar; tampoco se emplearán gemelos digitales. Los pesos preentrenados requerirán procedencia compatible y verificable; si no puede acreditarse, se excluirán.

| Clase propuesta | Descripción |
|---|---|
| 0 | Superficie sin agua visible |
| 1 | Agua habitual no atribuida al evento |
| 2 | Zona inundada respaldada por evidencia del evento |
| Ignorar | Región indeterminada o sin referencia confiable |

La clasificación de agua habitual e inundación deberá sustentarse en evidencias verificables. Cuando una imagen aislada no permita diferenciarlas, se utilizarán referencias temporales o de campo documentadas para la anotación, o se marcará la región como indeterminada. La incorporación de imágenes bitemporales como entrada del modelo queda pendiente de definición.

### Particiones

| Partición | Proporción referencial | Propósito |
|---|---:|---|
| Entrenamiento | 70 % | Ajuste de parámetros del modelo |
| Validación | 15 % | Selección de hiperparámetros y configuraciones |
| Prueba | 15 % | Evaluación final independiente |

Las proporciones serán ajustadas por grupos; imágenes de la misma escena, vuelo o zonas superpuestas no se repartirán de forma que produzcan fuga de información. El tamaño muestral, número de vuelos, fechas, cobertura y distribución de clases están pendientes de adquisición y verificación. No se redistribuirán imágenes sin autorización.

## Protocolo y criterios de contraste

| Hipótesis | Indicador principal propuesto | Criterio |
|---|---|---|
| HG | IoU de inundación | Superioridad respecto de una referencia fijada antes de la prueba |
| H1 | Diferencia de IoU | Mejora con preprocesamiento específico |
| H2 | IoU y confusión agua habitual → inundación | Mejora de segmentación y reducción de confusión, controlando la sensibilidad |
| H3 | Degradación de IoU | Menor degradación ante condiciones adversas comparables |
| H4 | Pruebas funcionales y eficiencia | Cumplimiento de requisitos y umbrales definidos antes de la evaluación |

Métricas complementarias: mIoU, precisión, sensibilidad, F1, matriz de confusión, memoria, latencia y rendimiento de inferencia. Dice y F1 binario son equivalentes y no constituyen evidencias independientes.

La tasa de confusión de agua habitual se calculará como la cantidad de píxeles de agua habitual etiquetados por el modelo como inundación dividida entre el total de píxeles de agua habitual de referencia, multiplicada por 100, cuando el denominador sea mayor que cero.

Para comparaciones inferenciales se propone un nivel de significancia de 0,05, intervalos del 95 %, tamaños del efecto y remuestreo pareado por grupos si existe suficiencia de unidades independientes. Se predefinirán comparadores, umbrales, tratamiento de clases ausentes y ajuste por multiplicidad. Los píxeles no serán tratados como observaciones independientes. Cuando los datos no permitan inferencia válida, se reportarán análisis descriptivos.

## Resultados esperados

- Conjunto de imágenes y etiquetas con procedencia documentada.
- Modelos de referencia y propuesta evaluados con un protocolo común.
- Análisis del efecto del preprocesamiento y de componentes multiescala.
- Evaluación de errores, robustez y diferenciación de agua habitual.
- Prototipo funcional con resultados reproducibles y limitaciones documentadas.

**No se informan valores de IoU, F1, tiempos de inferencia ni superioridad del algoritmo hasta contar con resultados verificables.**

## Estructura prevista del repositorio

La estructura siguiente corresponde al plan de implementación; esta versión todavía no contiene esos módulos.

```text
tesis-ia-inundaciones-yarinacocha/
├── README.md
├── docs/                 # Metodología y protocolo
├── data/                 # Inventario y metadatos autorizados
├── configs/              # Configuraciones experimentales
├── src/
│   ├── preprocessing/    # Procesamiento de imágenes
│   ├── models/           # Referencias y propuesta
│   ├── training/         # Entrenamiento
│   ├── evaluation/       # Métricas y comparaciones
│   └── prototype/        # Prototipo
├── tests/                # Pruebas funcionales y unitarias
└── results/              # Evidencia experimental verificada
```

## Instalación y uso

Pendiente de la implementación inicial. Se documentarán las versiones de Python, bibliotecas de aprendizaje profundo, dependencias, hardware, configuración y comandos ejecutables una vez verificados. Esta versión no incluye código entrenable ni dependencias fijadas.

## Reproducibilidad, ética y gobernanza de datos

- Registrar origen, fecha, vuelo, región y autorización de cada imagen.
- Documentar evidencia de las etiquetas y tratamiento de regiones ambiguas.
- Reservar el conjunto de prueba y prevenir duplicados o solapamientos entre particiones.
- Registrar versiones, semillas, hiperparámetros y hardware.
- Respetar los requisitos de operación de drones y proteger información identificable.
- No publicar imágenes, credenciales o datos sensibles sin autorización.
- Informar resultados favorables, desfavorables y limitaciones.
- No considerar los resultados como sustitutos de alertas oficiales.

La licencia del código y las condiciones de publicación de datos se definirán antes de distribuir los materiales correspondientes.

## Referencias

- Wieringa, R. J. (2014). *Design science methodology for information systems and software engineering*. Springer. https://doi.org/10.1007/978-3-662-43839-8
- Venable, J., Pries-Heje, J., & Baskerville, R. (2016). FEDS: A framework for evaluation in design science research. *European Journal of Information Systems, 25*, 77–89. https://doi.org/10.1057/ejis.2014.36
- Wohlin, C., et al. (2012). *Experimentation in software engineering*. Springer. https://doi.org/10.1007/978-3-642-29044-2
- Roberts, D. R., et al. (2017). Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography, 40*, 913–929. https://doi.org/10.1111/ecog.02881

## Citación

Piña Silva, A. P. (2026). *Prototipo basado en inteligencia artificial para la detección de inundaciones en Yarinacocha, Ucayali* [Proyecto de investigación en desarrollo].

El enlace definitivo y la versión del repositorio se agregarán cuando se publique.

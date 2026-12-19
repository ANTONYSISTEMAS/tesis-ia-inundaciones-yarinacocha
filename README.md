
# Prototipo basado en inteligencia artificial para la detección de inundaciones en Yarinacocha, Ucayali

![Estado](https://img.shields.io/badge/Estado-Proyecto%20de%20tesis-orange)
![IA](https://img.shields.io/badge/IA-Aprendizaje%20profundo-7C3AED)
![Vision](https://img.shields.io/badge/Visi%C3%B3n-Segmentaci%C3%B3n%20sem%C3%A1ntica-2563EB)
![Datos](https://img.shields.io/badge/Datos-UAV%20RGB-16803C)
![Software](https://img.shields.io/badge/Python-Previsto-3776AB?logo=python&logoColor=white)
![Resultados](https://img.shields.io/badge/Resultados-Pendientes-lightgrey)

Proyecto de investigación orientado a **diseñar, implementar y evaluar un prototipo de detección de inundaciones** mediante visión por computadora, aprendizaje profundo y segmentación semántica de imágenes aéreas RGB capturadas con drones. Se propone comparar modelos de referencia y una estrategia adaptativa multiescala, evaluando el efecto del preprocesamiento, la robustez visual y el desempeño funcional y computacional.

**Autor:** Antony Percy Piña Silva  
**Proyecto de tesis — 2026**  
**Área de estudio:** distrito de Yarinacocha, provincia de Coronel Portillo, Ucayali, Perú.

> [!IMPORTANT]
> Este repositorio acompaña un proyecto de tesis en desarrollo. El diseño metodológico y las configuraciones que se presentan son propuestas de investigación. No se afirma haber recolectado las imágenes locales, entrenado los modelos ni obtenido resultados experimentales. Las decisiones pendientes deberán registrarse antes de la evaluación final.

---

## Tabla de contenidos

- [Resumen](#resumen)
- [Diseño experimental](#diseño-experimental)
- [Conjunto de datos](#conjunto-de-datos)
- [Protocolo experimental y pruebas estadísticas](#protocolo-experimental-y-pruebas-estadísticas)
- [Resultados esperados](#resultados-esperados)
- [Configuración experimental](#configuración-experimental)
- [Instalación](#instalación)
- [Uso](#uso)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Ética y gobernanza de datos](#ética-y-gobernanza-de-datos)
- [Licencia](#licencia)
- [Referencias](#referencias)
- [Cita](#cita)

---

## Resumen

La detección automatizada de inundaciones en Yarinacocha requiere distinguir las superficies temporalmente inundadas de los cuerpos de agua habituales. Las condiciones de iluminación, las sombras, la vegetación, los reflejos y las variaciones en la apariencia del agua pueden dificultar su interpretación visual.

La investigación propone construir y evaluar un prototipo basado en inteligencia artificial que genere máscaras de segmentación semántica a partir de imágenes aéreas RGB obtenidas mediante drones. Se examinará el efecto del preprocesamiento y de una estrategia de segmentación adaptativa multiescala frente a arquitecturas de referencia.

El desarrollo se fundamentará en la Design Science Methodology de Wieringa (2014), el marco FEDS de Venable et al. (2016) y la experimentación computacional de Wohlin et al. (2012).

### Arquitecturas candidatas

| Código | Arquitectura | Fundamento | Función experimental |
|---|---|---|---|
| A1 | U-Net | Codificador y decodificador con conexiones de salto | Referencia convolucional |
| A2 | DeepLabv3+ | Convoluciones dilatadas y representación multiescala | Referencia multiescala |
| A3 | SegFormer | Codificador jerárquico basado en Transformers | Referencia basada en atención |
| A4 | Propuesta de segmentación adaptativa multiescala | Mecanismo adaptativo y componentes por especificar | Alternativa a evaluar |

Las arquitecturas A1–A3 son candidatas; sus variantes, pesos iniciales y presupuesto de entrenamiento deberán definirse. A4 es una hipótesis de diseño, no un algoritmo cuya novedad o eficacia ya esté demostrada.

### Contribuciones previstas

1. Un conjunto de datos locales, con procedencia y procedimiento de anotación documentados.
2. Un protocolo experimental reproducible para determinar el efecto del preprocesamiento sobre la detección.
3. Una estrategia de segmentación adaptativa multiescala evaluada bajo un protocolo común frente a modelos de referencia.
4. Una evaluación de errores en la diferenciación de agua habitual e inundación, y de robustez ante condiciones visuales adversas.
5. Un prototipo con requisitos funcionales y criterios de eficiencia computacional verificables.

---

## Diseño experimental

Se propone una evaluación experimental computacional controlada. Las configuraciones serán comparadas sobre las mismas unidades de evaluación, con particiones espaciales y temporales comunes.

| Factor | Niveles candidatos | Efecto que se examinará |
|---|---|---|
| Preprocesamiento | P0: acondicionamiento básico; P1: tratamiento específico | Influencia del procesamiento de imágenes |
| Arquitectura | A1, A2, A3 y A4 | Influencia del algoritmo de segmentación |
| Condición de evaluación | Referencia y condiciones adversas documentadas | Robustez y generalización |

Si se confirma la viabilidad de cruzar las cuatro arquitecturas con los dos niveles de preprocesamiento, se obtendrán 4 × 2 = 8 configuraciones principales, antes de las repeticiones y pruebas de robustez. Esta cantidad es una propuesta de planificación, no una cantidad de experimentos ejecutados.

```mermaid
flowchart TD
    A["Adquisición autorizada de imágenes UAV RGB"] --> B["Inventario, procedencia y control de calidad"]
    B --> C["Anotación semántica y verificación de eventos"]
    C --> D["Agrupación por vuelo, región y evento"]
    D --> E["Entrenamiento y validación"]
    D --> F["Prueba independiente reservada"]
    E --> G["A1 U-Net / A2 DeepLabv3+ / A3 SegFormer"]
    E --> H["A4 Propuesta adaptativa multiescala"]
    G --> I["Comparación con P0 y P1"]
    H --> I
    I --> J["Configuraciones congeladas"]
    F --> K["Evaluación sobre unidades comunes"]
    J --> K
    K --> L["IoU, F1, matriz de confusión y robustez"]
    K --> M["Pruebas funcionales y eficiencia"]
    L --> N["Resultados y contraste de hipótesis"]
    M --> N
```

### Criterios de control

- Mantener las mismas particiones y clases semánticas.
- Controlar el presupuesto de entrenamiento y la estrategia de ajuste.
- Fijar semillas y registrar las versiones de software.
- Comparar los componentes mediante ablación sin confundir cambios de arquitectura con cambios de protocolo.
- Reservar el conjunto de prueba hasta que el diseño y los comparadores queden fijados.

---

## Conjunto de datos

**Origen previsto:** imágenes aéreas RGB capturadas mediante drones en Yarinacocha, Ucayali.

**Restricción de elegibilidad:** cero datos satelitales en las entradas, etiquetas, validación, datos auxiliares y datos de entrenamiento. Los pesos preentrenados con procedencia no verificable serán descartados. El proyecto no incluye gemelos digitales.

| Paso | Procedimiento |
|---|---|
| 1. Adquisición | Registrar zonas, vuelos, fechas, autorizaciones y condiciones de captura |
| 2. Calidad | Revisar nitidez, cobertura, duplicados y consistencia de los metadatos |
| 3. Anotación | Delimitar píxeles de cada clase según un protocolo verificable |
| 4. Agrupación | Identificar escenas, regiones superpuestas, vuelos y eventos relacionados |
| 5. Partición | Asignar grupos disjuntos a entrenamiento, validación y prueba |
| 6. Auditoría | Verificar origen de los datos, máscaras, duplicados y ausencia de fuga |

### Clases de segmentación propuestas

| ID | Clase | Definición operacional |
|---|---|---|
| 0 | Superficie sin agua visible | Píxeles donde no se observa agua superficial |
| 1 | Agua habitual | Agua cuya presencia no se atribuye al evento de inundación evaluado |
| 2 | Inundación | Ocupación temporal por agua respaldada por evidencia del evento |
| 255 | Ignorar | Etiqueta técnica candidata para regiones indeterminadas |

La presencia de agua en una imagen no basta para establecer una inundación. Las etiquetas deberán contar con evidencia temporal o de campo adecuada; las regiones ambiguas se excluyen de las métricas válidas mediante una máscara de ignorado. La entrada bitemporal al modelo queda pendiente de decisión y no es un componente aprobado por este documento.

### Particiones y tamaño muestral

| Partición | Proporción referencial | Cantidad de grupos | Cantidad de imágenes | Uso |
|---|---:|---|---|---|
| Entrenamiento | 70 % | Pendiente | Pendiente | Ajuste de parámetros |
| Validación | 15 % | Pendiente | Pendiente | Selección y ajuste |
| Prueba | 15 % | Pendiente | Pendiente | Evaluación final independiente |
| Total | 100 % | Pendiente | Pendiente | Conjunto local |

Las proporciones podrán ajustarse según los grupos disponibles. El número definitivo de imágenes, vuelos y eventos se determinará tras verificar la adquisición, la diversidad de clases y la suficiencia de unidades independientes.

### Disponibilidad y acceso

Las imágenes locales todavía no se han incorporado a este documento. No se publica un enlace de descarga inexistente. Su eventual acceso o redistribución dependerá de las autorizaciones, privacidad y licencias correspondientes.

---

## Protocolo experimental y pruebas estadísticas

| Enunciado | Objetivo | Indicador | Técnica propuesta | Regla de decisión |
|---|---|---|---|---|
| HG | OG: evaluar el prototipo | IoU de inundación | Comparación pareada frente a referencia prefijada | Mejora demostrada con efecto e inferencia válida cuando proceda |
| H1 | OE1: evaluar preprocesamiento | Diferencia de IoU P1 − P0 | Comparaciones controladas por arquitectura | Mejora de IoU con P1 respecto de P0 |
| H2 | OE2: evaluar la propuesta multiescala | IoU y confusión de agua habitual como inundación | Comparación de arquitecturas y ablación | Mejora de IoU y reducción de confusión sin un deterioro inaceptable de sensibilidad |
| H3 | OE3: evaluar robustez | Degradación de IoU en condiciones adversas | Pruebas de robustez pareadas | Menor degradación que la referencia bajo condiciones comparables |
| H4 | OE4: evaluar el prototipo | Requisitos, latencia, memoria y rendimiento | Pruebas funcionales y de eficiencia | Cumplimiento de umbrales fijados antes de la evaluación final |

### Criterios de verificación del protocolo

| Criterio | Evidencia requerida | Estado inicial |
|---|---|---|
| C1. Procedencia compatible | Inventario de imágenes, etiquetas y pesos iniciales | Pendiente |
| C2. Sin fuga de información | Identificadores de vuelo, escena, región y evento; auditoría de solapamientos | Pendiente |
| C3. Calidad de anotaciones | Máscaras, revisión y resolución de etiquetas ambiguas | Pendiente |
| C4. Comparabilidad | Configuraciones, mismas unidades de evaluación y presupuesto documentado | Pendiente |
| C5. Reproducibilidad | Semillas, versiones, scripts y registros por ejecución | Pendiente |
| C6. Evaluación independiente | Manifiesto de prueba reservado y configuración definitiva fechada | Pendiente |

### Indicadores

- **IoU de inundación (métrica principal propuesta):** TP / (TP + FP + FN).
- **mIoU:** promedio del IoU de las clases evaluables.
- **F1:** 2TP / (2TP + FP + FN); equivale al Dice binario.
- **Precisión:** TP / (TP + FP).
- **Sensibilidad:** TP / (TP + FN).
- **Tasa de confusión de agua habitual:** píxeles de agua habitual clasificados como inundación / total de píxeles de agua habitual válidos × 100.
- **Degradación de robustez:** IoU de referencia − IoU bajo condición adversa.
- **Eficiencia:** tiempo de inferencia, memoria máxima e imágenes procesadas por segundo, con hardware y configuración registrados.

### Análisis estadístico

Se propone un nivel de significancia de 0,05, intervalos de confianza del 95 % y tamaños de efecto. Las comparaciones se realizarán sobre grupos independientes pareados; podrá aplicarse bootstrap agrupado si existe suficiencia de grupos. Las repeticiones de entrenamiento no reemplazan unidades independientes. Se controlará la multiplicidad de contrastes y se informarán clases ausentes y métricas no evaluables.

Se fijarán antes de la prueba los comparadores, márgenes de relevancia práctica, reglas de decisión y umbrales de H4. Cuando no exista suficiencia para inferencia se reportarán resultados descriptivos, sin afirmar superioridad significativa. Los píxeles no constituyen observaciones independientes.

---

## Resultados esperados

> La sección se completará únicamente con experimentos ejecutados, registros trazables y métricas verificadas. Los guiones indican datos todavía no obtenidos.

### Calidad de segmentación

| Arquitectura | Preprocesamiento | IoU inundación | mIoU | F1 inundación | Confusión agua habitual (%) |
|---|---|---|---|---|---|
| A1 U-Net | P0 / P1 | — | — | — | — |
| A2 DeepLabv3+ | P0 / P1 | — | — | — | — |
| A3 SegFormer | P0 / P1 | — | — | — | — |
| A4 Propuesta | P0 / P1 | — | — | — | — |

La tabla se desdoblará en una fila por configuración ejecutada y por agrupación definida en el protocolo.

### Robustez

| Condición | IoU referencia | IoU adversa | Degradación | Observaciones |
|---|---|---|---|---|
| Iluminación | — | — | — | Pendiente |
| Sombras | — | — | — | Pendiente |
| Reflejos | — | — | — | Pendiente |
| Turbidez/apariencia visual del agua | — | — | — | Pendiente |
| Resolución | — | — | — | Pendiente |

### Evaluación funcional y computacional

| Indicador | Umbral predefinido | Resultado | Cumplimiento |
|---|---|---|---|
| Requisitos funcionales obligatorios | Pendiente | — | No evaluado |
| Tiempo de inferencia | Pendiente | — | No evaluado |
| Consumo máximo de memoria | Pendiente | — | No evaluado |
| Imágenes por segundo | Pendiente | — | No evaluado |

No se incluye una tabla comparativa con cifras de publicaciones externas sin verificar sus textos completos, procedencia, comparabilidad y métricas originales.

---

## Configuración experimental

| Elemento | Configuración candidata o estado |
|---|---|
| Entrada | Imagen RGB UAV; tamaño y resolución por definir |
| Clases | Sin agua visible, agua habitual e inundación; regiones ambiguas ignoradas |
| Arquitecturas | A1–A4, pendientes de configuración definitiva |
| Preprocesamiento | Acondicionamiento básico y tratamiento específico por definir |
| Aumento de datos | Solo entrenamiento; transformaciones y rangos por validar |
| Función de pérdida | Candidatas: entropía cruzada y Dice; decisión pendiente |
| Optimizador | Adam/AdamW como candidatos |
| Tasa de aprendizaje y batch | Pendientes de selección en validación |
| Semillas y repeticiones | Por registrar antes de los experimentos |
| Software | Python, PyTorch, NumPy, Pillow y herramientas de evaluación como alternativas previstas |
| Hardware | Registrar CPU/GPU, RAM, memoria de GPU, entorno y versiones |
| Métrica principal | IoU de la clase inundación, propuesta |
| Umbrales y requisitos | En definición antes de la prueba |

Los paquetes, las versiones, el hardware mínimo y los hiperparámetros se documentarán cuando se hayan comprobado. No se garantiza todavía una configuración ejecutable de entrenamiento.

---

## Instalación

### Clonar el repositorio

El repositorio fue creado en la cuenta del autor. Como su visibilidad inicial es privada, se requieren permisos de acceso.

```powershell
git clone https://github.com/ANTONYSISTEMAS/tesis-ia-inundaciones-yarinacocha.git
cd tesis-ia-inundaciones-yarinacocha
```

### Preparación del entorno (plan)

Los siguientes comandos básicos se podrán utilizar cuando se disponga de Python y los archivos de implementación. Son instrucciones previstas, no evidencia de una instalación comprobada.

```powershell
python --version
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

La instalación de dependencias mediante `python -m pip install -r requirements.txt` se realizará solo después de que exista y se valide el archivo de dependencias.

---

## Uso

> Los módulos siguientes son una estructura planificada. Los comandos de entrenamiento, evaluación e inferencia se incorporarán cuando esos scripts realmente existan y hayan sido probados.

### Flujo de trabajo previsto

| Etapa | Archivo previsto | Salida |
|---|---|---|
| Preparar dataset | `src/prepare_dataset.py` | Inventario de imágenes y máscaras |
| Control de datos | `src/validate_dataset.py` | Informe de calidad y procedencia |
| Generar particiones | `src/make_splits.py` | Manifiestos de grupos disjuntos |
| Entrenar | `src/train.py` | Pesos, curvas y configuraciones |
| Evaluar | `src/evaluate.py` | Métricas y matrices de confusión |
| Robustez | `src/evaluate_robustness.py` | Resultados por condición |
| Estadística | `src/stats_analysis.py` | Contrastes e intervalos |
| Inferencia | `src/predict.py` | Máscaras estimadas |
| Prototipo | `src/prototype/` | Aplicación y pruebas funcionales |

### Columnas previstas de la ficha de registro

| Columna | Descripción |
|---|---|
| `run_id` | Identificador de ejecución |
| `group_id` | Grupo espacial, temporal o evento |
| `image_id` | Imagen evaluada |
| `model_id` | Arquitectura y variante |
| `preprocessing_id` | Configuración de preprocesamiento |
| `condition` | Condición de evaluación |
| `seed` | Semilla de entrenamiento |
| `iou_flood`, `miou`, `f1_flood` | Métricas de segmentación |
| `water_to_flood_rate` | Tasa de confusión de agua habitual |
| `inference_ms`, `memory_mb` | Indicadores de eficiencia |
| `config_hash` | Identificador de configuración |
| `reference_status` | Estado de la evidencia de referencia |

---

## Estructura del repositorio

```text
tesis-ia-inundaciones-yarinacocha/
├── README.md                       # Documentación principal
├── .gitignore                      # Exclusiones de Git
├── docs/                           # (previsto) Tesis y protocolo
├── references/                     # (previsto) DOI y bibliografía verificable
├── data/
│   ├── metadata/                   # (previsto) Inventario autorizado
│   ├── annotations/                # (previsto) Etiquetas con acceso controlado
│   └── splits/                     # (previsto) Manifiestos de particiones
├── configs/                        # (previsto) Configuraciones experimentales
├── src/
│   ├── prepare_dataset.py          # (previsto)
│   ├── validate_dataset.py         # (previsto)
│   ├── make_splits.py               # (previsto)
│   ├── models/                      # (previsto) A1–A4
│   ├── train.py                     # (previsto)
│   ├── evaluate.py                  # (previsto)
│   ├── evaluate_robustness.py       # (previsto)
│   ├── stats_analysis.py            # (previsto)
│   ├── predict.py                   # (previsto)
│   └── prototype/                 # (previsto)
├── tests/                          # (previsto)
├── results/                        # (previsto) Evidencia y métricas reales
└── requirements.txt                # (previsto) Dependencias verificadas
```

No se depositarán imágenes privadas, secretos, datos identificables ni artículos sujetos a restricciones de redistribución. Los módulos y carpetas marcados como previstos no se presentan como existentes.

---

## Ética y gobernanza de datos

- **Adquisición:** operaciones de drones bajo condiciones de seguridad, permisos y normativa aplicable.
- **Privacidad:** minimizar datos identificables y aplicar medidas de anonimización y acceso restringido.
- **Procedencia:** registrar la fuente de cada imagen, anotación, recurso auxiliar y peso inicial; aplicar el criterio estricto de exclusión de datos satelitales.
- **Integridad:** reportar resultados favorables y adversos, documentar incertidumbre de etiquetas y limitaciones.
- **Reproducibilidad:** conservar configuraciones, semillas, versiones, manifiestos y registros de ejecución.
- **Uso responsable:** el prototipo es un artefacto de investigación y no sustituye los sistemas oficiales de alerta o evaluación del riesgo.

---

## Licencia

La licencia del código todavía no ha sido seleccionada. El repositorio se mantiene inicialmente privado. Las imágenes y anotaciones tendrán sus propias condiciones de utilización de acuerdo con su origen, autorizaciones y derechos correspondientes. No se afirma disponer de una licencia MIT o Creative Commons.

---

## Referencias

Las siguientes referencias fundamentan la metodología y las arquitecturas candidatas. No se presentan como estudios incluidos automáticamente en la revisión sistemática de inundaciones.

- Wieringa, R. J. (2014). *Design science methodology for information systems and software engineering*. Springer. https://doi.org/10.1007/978-3-662-43839-8
- Venable, J., Pries-Heje, J., & Baskerville, R. (2016). FEDS: A framework for evaluation in design science research. *European Journal of Information Systems, 25*, 77–89. https://doi.org/10.1057/ejis.2014.36
- Wohlin, C., et al. (2012). *Experimentation in software engineering*. Springer. https://doi.org/10.1007/978-3-642-29044-2
- Ronneberger, O., Fischer, P., & Brox, T. (2015). U-Net: Convolutional networks for biomedical image segmentation. https://doi.org/10.1007/978-3-319-24574-4_28
- Chen, L.-C., et al. (2018). Encoder-decoder with atrous separable convolution for semantic image segmentation. https://doi.org/10.1007/978-3-030-01234-2_49
- Xie, E., et al. (2021). SegFormer: Simple and efficient design for semantic segmentation with transformers. https://arxiv.org/abs/2105.15203
- Roberts, D. R., et al. (2017). Cross-validation strategies for data with temporal, spatial, hierarchical, or phylogenetic structure. *Ecography, 40*, 913–929. https://doi.org/10.1111/ecog.02881
- Maier-Hein, L., et al. (2024). Metrics reloaded: Recommendations for image analysis validation. *Nature Methods, 21*, 195–212. https://doi.org/10.1038/s41592-023-02151-z

---

## Cita

```bibtex
@misc{pinasilva2026yarinacocha,
  author = {Piña Silva, Antony Percy},
  title  = {Prototipo basado en inteligencia artificial para la detección de inundaciones en Yarinacocha, Ucayali},
  year   = {2026},
  note   = {Proyecto de tesis en desarrollo},
  url    = {https://github.com/ANTONYSISTEMAS/tesis-ia-inundaciones-yarinacocha}
}
```

**Autor:** Antony Percy Piña Silva · [GitHub @ANTONYSISTEMAS](https://github.com/ANTONYSISTEMAS)

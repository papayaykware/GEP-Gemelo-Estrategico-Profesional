# CPEA–TAE MEI-1 v0.1
## Memoria Estructural Invariante en sistemas adaptativos

**Estado:** especificación conceptual y protocolo computacional inicial.  
**Versión:** 0.1 · **Fecha:** 24/12/2026  
**Ámbito:** CPEA–TAE · MCI-1 · NPA-2  
**Naturaleza:** propuesta de investigación; no constituye un mecanismo biológico demostrado ni una arquitectura validada.

---

## 1. Problema

En aprendizaje continuo y adaptación de modelos, una actualización de parámetros puede modificar las representaciones internas y las sondas utilizadas para interpretarlas. La persistencia de los mismos datos no garantiza que conserven su significado funcional.

MEI-1 aborda una pregunta acotada:

> ¿Puede un sistema conservar relaciones y capacidades funcionales relevantes mientras cambia su representación interna?

No se presupone que deba permanecer fijo el espacio latente, ni que toda deriva sea perjudicial. Se distingue entre deriva compatible con la conservación funcional y pérdida real de capacidad.

## 2. Definición operacional

Se denomina **Memoria Estructural Invariante (MEI)** al conjunto explícito de restricciones, relaciones, pruebas y procedimientos de alineamiento que permiten evaluar si un sistema conserva determinadas propiedades funcionales entre versiones.

La invariancia es relativa a una tarea, un conjunto de consultas y un umbral previamente definido. No equivale a identidad vectorial ni a una memoria infalible.

### Tres capas

1. **Contenido:** hechos, episodios, documentos y trazas recuperables.
2. **Relacional:** relaciones entre entidades, conceptos, dependencias y secuencias.
3. **Estructural-funcional:** propiedades que deben mantenerse (orden relativo, equivalencias, implicaciones, respuestas de referencia, capacidades de transferencia).

## 3. Modelo formal mínimo

Sean:
- `f_t(x)`: representación producida por el modelo en la versión `t`.
- `R_t`: conjunto de relaciones evaluadas entre elementos de prueba.
- `Q`: conjunto congelado de consultas/probes, más un conjunto de consultas nuevas.
- `g_t`: decodificador o evaluador funcional.
- `y_q`: resultado de referencia para la consulta `q`.

La actualización del modelo es `W_{t+1}=U(W_t,D_{t+1})`. No se impone que `f_t(x)=f_{t+1}(x)`.

La continuidad se evalúa mediante una función compuesta:

`MEI(t,t+1) = α·S_rel + β·S_task + γ·S_retrieval + δ·S_calibration`

donde:
- `S_rel`: conservación de relaciones seleccionadas (por ejemplo, correlación de rangos, F1 de aristas o consistencia de restricciones).
- `S_task`: rendimiento en tareas antiguas y nuevas.
- `S_retrieval`: recuperación correcta de contenidos y vínculos.
- `S_calibration`: estabilidad de incertidumbre/confianza cuando sea medible.

Los pesos `α,β,γ,δ` se fijan antes del experimento y se reportan por separado. La puntuación agregada nunca sustituye a las métricas desglosadas.

## 4. Hipótesis falsables

- **H1:** un anclaje relacional explícito conserva mejor determinadas relaciones funcionales que una memoria de contenido sin estructura, tras actualizaciones comparables.
- **H2:** una alineación entre versiones permite detectar cambios representacionales sin confundirlos automáticamente con olvido.
- **H3:** la conservación excesiva de representaciones antiguas puede reducir la adquisición de información nueva; MEI debe medir el compromiso estabilidad-plasticidad, no maximizar invariancia indiscriminadamente.
- **H4:** la combinación de replay, memoria relacional y evaluación con probes congelados mejora la detección de regresiones respecto a una línea base sin esos controles.

## 5. Protocolo computacional v0.1

### Condiciones
- Modelo base congelado y copia adaptativa.
- Secuencia de tareas/dominios con orden documentado.
- Conjunto de evaluación antiguo congelado, conjunto de evaluación nuevo y conjunto de transferencia.
- Semillas, versiones, hiperparámetros y datos registrados.
- Al menos tres condiciones: (A) actualización estándar; (B) replay; (C) replay + memoria relacional MEI.

### Procedimiento
1. Registrar rendimiento y relaciones antes de la actualización.
2. Guardar versión, hash del modelo, tokenizer, prompts y configuración.
3. Aplicar una actualización idéntica en condiciones comparables.
4. Repetir las pruebas congeladas y las nuevas.
5. Alinear representaciones cuando proceda (p. ej., Procrustes/CCA como análisis, no como prueba de equivalencia semántica).
6. Medir rendimiento antiguo, nuevo, transferencia, recuperación, deriva y calibración.
7. Analizar errores cualitativamente y publicar resultados nulos.

### Métricas mínimas
- Exactitud/F1 o métrica de tarea apropiada.
- Retención de tareas anteriores y aprendizaje de tareas nuevas.
- Consistencia de relaciones (F1 de aristas, Spearman/Kendall o métrica predefinida).
- Recall@k / MRR de recuperación.
- Error de calibración (ECE/Brier, si hay probabilidades interpretables).
- Magnitud de deriva representacional, reportada separadamente del rendimiento.
- Coste computacional y memoria adicional.

## 6. Criterios de falsación y cautelas

H1 no se sostiene si MEI no supera la línea base en replicaciones y bajo presupuesto comparable. H2 se debilita si las medidas de alineamiento no distinguen cambios funcionales de transformaciones inocuas. H3 requiere medir aprendizaje nuevo; no basta con demostrar retención.

No se inferirá continuidad semántica a partir de similitud coseno aislada. No se asumirá que una sonda mecanística sigue siendo válida tras cambiar el modelo. Se versionarán sondas, datasets, tokenizer, prompt, capa, métrica y procedimiento de alineamiento.

## 7. Extensión biofísica: fuera del núcleo validado

La piezoelectricidad, iontrónica, espintrónica, microtúbulos y acoplamiento epháptico se registran como **líneas de inspiración y posibles soportes físicos**, no como explicación establecida de la memoria cognitiva o de los LLM.

El trabajo de Chen et al. (2025) sobre nanofibras de ionogel comunica dispositivos sinápticos iónicos con acoplamiento entre dispositivos y consumo energético de 6 fJ en el mecanismo descrito. Esto demuestra una implementación material neuromórfica concreta; no demuestra que la memoria biológica o la memoria de IA se almacenen mediante el mismo mecanismo.

Cualquier futura extensión material deberá definir variables observables, transducción, retención, ruido, escalabilidad, reproducibilidad y comparación con una línea base electrónica.

## 8. Integración en el corpus

- **MCI-1:** aporta memoria, coordinación e invariancia como problema común.
- **NPA-2:** aporta adaptación predictiva, resiliencia y dinámica neurofuncional.
- **BEM-1:** aporta la línea bioeléctrica intracelular, mantenida como hipótesis diferenciada.
- **SCI-INT:** mantiene trazabilidad de fuentes, afirmaciones y grado de evidencia.

## 9. Entregables

- Este documento conceptual.
- Registro experimental con versión de modelo, tareas, probes y métricas.
- Dataset sintético reproducible y código de evaluación en una siguiente iteración.
- Informe que separe resultados, limitaciones e hipótesis no verificadas.

## 10. Referencias iniciales

1. Chen, Y. et al. (2025). *Ephaptic Coupling in Ultralow-Power Ion-Gel Nanofiber Artificial Synapses for Enhanced Working Memory*. Advanced Materials, 37, 2419013. https://doi.org/10.1002/adma.202419013
2. Janetzky, P., Schlagenhauf, T. & Feuerriegel, S. (2026). *Continual Learning of Domain-Invariant Representations*. ICML / PMLR 306. https://proceedings.mlr.press/v306/janetzky26a.html
3. *Stability through plasticity: Finding robust memories through representational drift* (2025). PubMed PMID: 41201824. https://pubmed.ncbi.nlm.nih.gov/41201824/
4. Mitra, P. P. et al. (2026). *The neuronal circuit architecture of mouse brains*. Nature. https://doi.org/10.1038/s41586-026-11381-y

---

**Regla de interpretación:** MEI-1 es una propuesta para medir continuidad funcional bajo cambio representacional. No postula un sustrato molecular necesario ni equipara memoria artificial y biológica.

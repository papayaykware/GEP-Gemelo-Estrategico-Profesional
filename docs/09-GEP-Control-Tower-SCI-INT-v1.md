# GEP Control Tower — SCI-INT v1.0
## Scientific Intelligence & Content Integration

**Versión:** 1.0 · **Fecha:** 24/12/2026  
**Función:** convertir señales del PLE en entradas científicas trazables, contrastadas y priorizadas para el corpus y el calendario editorial.

## 1. Principio operativo

Una publicación, hilo o preprint no entra directamente en producción. Primero se registra, identifica, contrasta, clasifica y vincula con el corpus. La prioridad editorial no equivale a calidad científica.

## 2. Flujo

`PLE → Captura → Identificación bibliográfica → Verificación → Extracción de afirmaciones → Clasificación de evidencia → Conexión con corpus → Priorización → Decisión editorial → Seguimiento`

### Estados
- `CAPTURADO`: referencia recibida, aún no verificada.
- `IDENTIFICADO`: título, autores, fecha e identificador confirmados.
- `CONTRASTADO`: resumen/texto y afirmaciones clave revisados.
- `INTEGRADO`: vínculo con uno o varios módulos documentado.
- `EN_DESARROLLO`: pieza o experimento en elaboración.
- `PUBLICADO`: salida pública con URL.
- `ARCHIVADO`: sin acción inmediata; se conserva trazabilidad.

## 3. Clasificación de evidencia

| Código | Tipo | Tratamiento |
|---|---|---|
| E1 | Resultado experimental primario | Registrar método, muestra, sistema y límites |
| E2 | Revisión / síntesis | Usar para mapa de campo, no como experimento nuevo |
| E3 | Modelo teórico / computacional | Distinguir predicción de observación |
| E4 | Preprint no revisado | Identificar explícitamente su estado |
| E5 | Opinión, hilo o comentario | Pista para localizar fuentes, no evidencia |
| E6 | Especificación técnica / repositorio | Evidencia de implementación, no necesariamente de eficacia |

La etiqueta de evidencia describe la fuente; la confianza en una afirmación se evalúa por separado.

## 4. Ficha de extracción obligatoria

Cada entrada debe registrar:
1. Identificador estable.
2. Referencia primaria y DOI/PMID/URL.
3. Fecha de publicación y fecha de captura.
4. Tipo de documento y diseño.
5. Sistema estudiado (humano, animal, in vitro, simulación, dispositivo, LLM).
6. Afirmación concreta que respalda la fuente.
7. Afirmación que NO respalda.
8. Limitaciones, tamaño de muestra y conflictos de interés si constan.
9. Módulos del corpus relacionados.
10. Próxima acción y responsable/fecha de revisión.

## 5. Priorización editorial

- **P1:** aporta evidencia o mecanismo directamente útil para una línea activa, y puede convertirse en análisis contrastable.
- **P2:** aporta contexto, analogía o línea exploratoria que requiere más contraste.
- **P3:** interés periférico, duplicado o insuficiente para acción inmediata.

P1/P2/P3 no son puntuaciones de calidad metodológica.

## 6. Reglas de CoVe y falsabilidad

- Verificar identificadores en PubMed, Crossref o editorial.
- Consultar el texto completo cuando el resumen no permita comprobar una afirmación.
- Contrastar al menos la afirmación central con fuente primaria o documentación oficial.
- Separar observación, interpretación, hipótesis y extrapolación.
- Registrar evidencia contraria y resultados nulos cuando existan.
- No transformar correlación en causalidad.
- No equiparar analogía funcional con identidad mecanística.
- No describir un prototipo como tecnología madura.
- Corregir metadatos o clasificaciones erróneas antes de publicar.

## 7. Esquema mínimo de datos

`id, captured_at, source_type, title, authors, year, doi, pmid, url, system, evidence_code, claim_supported, claim_not_supported, limitations, corpus_links, priority, status, next_action, review_date, output_url`

## 8. Registro piloto 24/12/2026

| ID | Fuente | Evidencia | Conexión | Prioridad | Estado |
|---|---|---|---|---|---|
| SCI-001 | Mitra et al., Nature 2026, PMID 43199644 | E1 / atlas y análisis de circuitos de ratón | NPA-2, MCI-1 | P1 | CONTRASTADO |
| SCI-002 | Hameroff 2022, PMID 35782391 | E2 / propuesta teórica sobre citoesqueleto y conciencia | BEM-1, METFI-ORC | P2 | CAPTURADO; revisar alcance |
| SCI-003 | Chen et al., Advanced Materials 2025, PMID 40059495 | E1 / dispositivo iontrónico neuromórfico | MCI-1, BEM-1 | P1 | CONTRASTADO |
| SCI-004 | Reflexión PLE sobre memoria como estructura física | E5 | MEI-1, BEM-2 | P2 | CAPTURADO |
| SCI-005 | Analogía cerebelo–Engram | E5 / hipótesis comparativa | NPA-3, TAE | P1 | CAPTURADO; descomponer afirmaciones |
| SCI-006 | Janetzky et al., ICML 2026 | E3/E1 computacional | MEI-1 | P1 | CONTRASTADO |
| SCI-007 | Stability through plasticity, PMID 41201824 | E3 / trabajo teórico-computacional | MEI-1, NPA-2 | P1 | CONTRASTADO |

## 9. Política de publicación

La producción diaria no obliga a publicar cada entrada capturada. La prioridad es publicar análisis que añadan una pregunta, contraste o síntesis original. Los registros duplicados se vinculan al registro maestro y no generan piezas nuevas por defecto.

## 10. Indicadores de SCI-INT

- Entradas capturadas por semana.
- Porcentaje de entradas identificadas y contrastadas.
- Tiempo medio captura→contraste.
- Porcentaje con afirmación respaldada y límite explícito.
- Entradas integradas en el corpus.
- Publicaciones derivadas y correcciones posteriores.
- Tasa de duplicados y de entradas archivadas sin publicación.

**Regla de calidad:** no publicar una afirmación central si no se puede rastrear hasta la fuente que realmente la respalda.

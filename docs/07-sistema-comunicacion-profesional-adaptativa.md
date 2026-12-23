# GEP v3.2 · Sistema de Comunicación Profesional Adaptativa (SCPA)

**Javi Ciborro · Francisco Javier Ciborro Granados · 23/12/2026**

[![GEP](https://img.shields.io/badge/GEP-v3.2-blue)](../README.md)
[![Módulo](https://img.shields.io/badge/módulo-SCPA-0A7D91)](#arquitectura)
[![Estado](https://img.shields.io/badge/estado-especificación%20documental-yellow)](#estado-de-implementación)

> [!IMPORTANT]
> Esta versión define la arquitectura documental y el contrato de datos del sistema. No afirma que exista ya un generador autónomo desplegado ni que las salidas estén automatizadas en producción. La generación asistida se considera válida únicamente cuando puede rastrearse hasta la base documental y pasa revisión humana.

## 1. Propósito

El Sistema de Comunicación Profesional Adaptativa (SCPA) convierte una única base documental de competencias, experiencias, proyectos y evidencias en comunicaciones ajustadas a una oportunidad y una audiencia concretas.

Su principio rector es:

**Una fuente documental maestra; múltiples salidas contextuales; ninguna afirmación sin procedencia identificable.**

El sistema no debe limitarse a reescribir un mismo texto. Debe seleccionar qué información resulta pertinente, explicar por qué, adaptar el nivel de detalle y conservar los límites de cada evidencia.

## 2. Objetivos funcionales

1. Mantener una fuente de verdad común para el perfil profesional.
2. Relacionar cada competencia con una experiencia, producto o evidencia.
3. Recibir un contexto de comunicación: destinatario, objetivo, sector, puesto y requisitos.
4. Seleccionar afirmaciones relevantes sin inventar credenciales, resultados ni responsabilidades.
5. Generar cuatro familias de documentos:
   - Presentaciones profesionales e institucionales.
   - Cartas de motivación y candidatura.
   - Preparación de entrevistas: pitch, preguntas, respuestas y ejemplos.
   - Propuestas de colaboración técnica, educativa o institucional.
6. Entregar una matriz de trazabilidad y una lista de comprobación para revisión.
7. Incorporar correcciones aprobadas sin alterar retrospectivamente la evidencia original.

## 3. Arquitectura

```text
BASE DOCUMENTAL MAESTRA
  ├── Identidad y propuesta de valor
  ├── Experiencia y funciones
  ├── Formación y acreditaciones
  ├── Competencias y productos
  ├── Proyectos y estado de madurez
  └── Evidencias, restricciones y fechas
             |
             v
MOTOR DE INTERPRETACIÓN
  ├── Normalización de competencias
  ├── Resolución de referencias
  ├── Clasificación de evidencias
  ├── Detección de lagunas y contradicciones
  └── Selección justificable de afirmaciones
             |
             v
PERFIL DE CONTEXTO
  ├── Organización y destinatario
  ├── Puesto / colaboración
  ├── Requisitos y necesidades
  ├── Objetivo y canal
  └── Tono, extensión y formato
             |
             v
MOTOR DE COMPOSICIÓN
  ├── Presentación
  ├── Carta de motivación
  ├── Entrevista
  └── Propuesta de colaboración
             |
             v
CONTROL DE CALIDAD Y REVISIÓN HUMANA
  ├── Trazabilidad por afirmación
  ├── Coherencia con la fuente
  ├── Privacidad y confidencialidad
  ├── Revisión factual y lingüística
  └── Aprobación antes del uso externo
```

### 3.1 Fuente maestra

El repositorio GEP actúa como índice público y documentación de referencia. Los documentos privados o sensibles deben permanecer fuera del repositorio público. La fuente maestra puede combinar Markdown, registros estructurados y enlaces a evidencias autorizadas.

No se deben duplicar manualmente los mismos datos en cada plantilla. Las salidas se generan a partir de identificadores de competencia y evidencia.

### 3.2 Motor de selección

Para cada contexto, el sistema:

1. Extrae requisitos explícitos e implícitos de la oportunidad.
2. Los traduce a competencias y resultados esperados.
3. Recupera los registros compatibles.
4. comprueba estado, fecha, alcance y restricciones.
5. Ordena los elementos por pertinencia y solidez documental.
6. Excluye afirmaciones incompatibles, caducadas o insuficientemente respaldadas.
7. Expone las lagunas que requieren información adicional.

La puntuación de pertinencia puede orientar el orden, pero nunca convertir una evidencia débil en una afirmación fuerte. La calidad documental prevalece sobre la coincidencia léxica.

## 4. Modelo de datos de competencia y evidencia

La primera semilla de ocho registros está publicada en [data/competencias-evidencias.json](../data/competencias-evidencias.json). Es una base inicial orientativa, no un expediente probatorio completo. Los registros no quedan aprobados para uso externo por defecto.\n\nCada registro debe incluir, como mínimo:

| Campo | Función |
|---|---|
| `id` | Identificador estable y único |
| `competency` | Nombre normalizado de la competencia |
| `area` | Área funcional |
| `description` | Qué puede hacer la persona y en qué contexto |
| `status` | V, D, I o H |
| `evidence_refs` | Referencias a documentos o productos |
| `scope` | Alcance real de la experiencia |
| `limitations` | Qué no puede afirmarse |
| `valid_from` / `reviewed_at` | Vigencia y última revisión |
| `audience_tags` | Contextos en los que puede resultar pertinente |

### 4.1 Estados epistemológicos

- **V — Verificado:** respaldado por documentación o evidencia comprobable disponible.
- **D — Desarrollado:** producto, material, prototipo o actividad desarrollada que puede mostrarse; no implica validación externa ni eficacia demostrada.
- **I — Inferido:** interpretación razonable a partir de varias evidencias; debe formularse con cautela y no como hecho documental.
- **H — Hipótesis:** propuesta, expectativa o línea exploratoria pendiente de contraste.

El estado describe la relación entre la afirmación y su respaldo. No es una puntuación de valor personal ni una jerarquía de capacidades.

### 4.2 Reglas específicas del perfil actual

El motor debe conservar, entre otras, estas distinciones:

- Ministerio de Defensa (2003–2023): experiencia profesional en gestión administrativa, documental y de personal.
- Apoyo formativo interno en las FAS: actividad no formal; no atribuir horas docentes acreditadas.
- SSCE0110: formación de nivel 3 superada según el extracto SCE; el extracto no sustituye al certificado oficial.
- 5SSCG0109: formación completada el 04/12/2026 según declaración del titular; la expedición del certificado oficial constaba pendiente en la última actualización conocida. Verificar el estado antes de cada uso.
- FEM en CEP Formación Acaten 2020, S.L.: describir diseño y preparación de recursos para ADGD0091; no afirmar impartición completa ni implantación de todos los materiales sin evidencia.
- Fundación Sonsoles Soriano: describir prácticas y actividades concretas de apoyo; no transformarlas en un puesto laboral independiente.
- GCD-EDU, CPEA–TAE y METFI: diferenciar especificación, prototipo, simulación, hipótesis y validación. Un repositorio público no equivale por sí mismo a validación científica.

## 5. Perfil de contexto comunicativo

Antes de generar una salida se debe disponer de un brief que contenga:

- Destinatario u organización.
- Puesto, programa o ámbito de colaboración.
- Necesidad o requisitos conocidos.
- Objetivo de la comunicación.
- Canal: correo, documento, presentación oral, reunión o entrevista.
- Extensión y tono deseados.
- Fecha límite y datos de contacto autorizados.
- Restricciones o información que debe excluirse.

Si falta un dato esencial, el sistema debe pedirlo o utilizar un marcador explícito como `[nombre de la organización]`. No debe inventar nombres, fechas, resultados, compromisos ni relaciones previas.

## 6. Módulos de salida

### 6.1 Presentaciones profesionales

Genera presentaciones breves o extensas para selección, reuniones institucionales, centros de formación, entidades sociales y encuentros técnicos.

Estructura sugerida:
1. Identidad y propósito.
2. Necesidad de la audiencia.
3. Competencias relevantes.
4. Ejemplos y evidencias.
5. Propuesta de valor para ese contexto.
6. Siguiente paso.

Puede producir un pitch oral de 30, 60 o 90 segundos, una presentación ejecutiva o una introducción escrita. La duración debe comprobarse mediante ensayo, no inferirse solo por el título.

### 6.2 Cartas de motivación

La carta debe conectar requisitos concretos con evidencias seleccionadas. No repetir el CV completo ni atribuir conocimiento interno de la organización que no se haya investigado.

Estructura:
1. Motivo de contacto y referencia a la oportunidad.
2. Comprensión de la necesidad.
3. Dos o tres correspondencias competencia–evidencia.
4. Contribución posible, formulada proporcionalmente.
5. Cierre y disponibilidad real.

### 6.3 Preparación de entrevistas

Genera:
- Presentación inicial adaptada.
- Preguntas previsibles por requisito.
- Respuestas con estructura STAR (situación, tarea, acción y resultado) cuando la fuente aporte los cuatro elementos.
- Ejemplos alternativos basados en experiencia, FEM, prácticas o proyectos.
- Preguntas que el candidato puede formular.
- Lagunas documentales y respuestas prudentes.

Si no existe un resultado medible, no se inventa. Puede describirse la acción y el producto verificable, indicando que no hay una métrica disponible.

### 6.4 Propuestas de colaboración

Deben definir:
1. Problema u oportunidad compartida.
2. Encaje entre capacidades y necesidad.
3. Contribución concreta que se propone.
4. Alcance inicial y entregables posibles.
5. Recursos, dependencias y responsabilidades por acordar.
6. Criterios de éxito verificables.
7. Invitación a una conversación exploratoria.

No presentar como acordados presupuestos, plazos, disponibilidad, titularidad intelectual ni compromisos que no hayan sido autorizados.

## 7. Contrato de salida y trazabilidad

Cada documento generado debe acompañarse de una ficha interna con:

| Elemento | Contenido |
|---|---|
| Contexto | Organización, puesto, destinatario y objetivo |
| Registros utilizados | Identificadores de competencias y evidencias |
| Afirmaciones | Frases factuales incluidas en el documento |
| Procedencia | Evidencia que respalda cada afirmación |
| Exclusiones | Datos descartados y motivo |
| Incertidumbres | Datos pendientes o inferencias |
| Versión | Fecha, versión de base documental y versión de plantilla |
| Revisión | Pendiente / revisado / aprobado por el titular |

La ficha de trazabilidad es parte del producto, aunque no se envíe al destinatario.

## 8. Reglas de adaptación

La adaptación puede modificar:
- Orden y selección de competencias.
- Nivel de detalle y vocabulario.
- Ejemplos y proyectos destacados.
- Tono, estructura y extensión.
- Llamada a la acción.

La adaptación no puede modificar:
- Fechas, titulaciones o estados administrativos.
- Naturaleza de una relación laboral, prácticas o FEM.
- Alcance real de funciones y responsabilidades.
- Estado de validación de un proyecto.
- Resultados, cifras o logros no documentados.

### 8.1 Matriz de orientación por audiencia

| Audiencia | Prioridad comunicativa | Evidencias preferentes |
|---|---|---|
| Empresas y administración | Organización, procedimientos, coordinación y adaptación | Trayectoria profesional y funciones documentadas |
| Centros de formación | Diseño instruccional, materiales, evaluación y recursos digitales | SSCE0110, FEM y productos ADGD0091 |
| Entidades de inclusión | Apoyo individualizado, accesibilidad y orientación | Formación 5SSCG0109 y actividades prácticas |
| Organizaciones tecnológicas | IA aplicada, prototipado, documentación y pensamiento sistémico | GCD-EDU, OPEN-CAREER-COACH y repositorios |
| Investigación y colaboración | Pregunta, hipótesis, método, límites y plan de evaluación | CPEA–TAE y METFI, con madurez explícita |

Esta matriz orienta la selección; no implica que todos los requisitos de una vacante estén satisfechos.

## 9. Flujo operativo

1. **Actualizar:** revisar la base maestra y el estado de evidencias.
2. **Recibir:** incorporar oferta, convocatoria, invitación o necesidad de colaboración.
3. **Analizar:** extraer requisitos, destinatario y objetivo.
4. **Mapear:** relacionar requisitos con competencias y evidencias.
5. **Diagnosticar:** identificar correspondencias, lagunas y requisitos no acreditados.
6. **Componer:** generar la pieza comunicativa adecuada.
7. **Auditar:** revisar afirmaciones, privacidad, coherencia y trazabilidad.
8. **Aprobar:** el titular valida el documento antes de utilizarlo.
9. **Registrar:** conservar versión final, contexto y correcciones autorizadas.

## 10. Control de calidad

Lista mínima antes de aprobar una salida:

- [ ] Cada afirmación factual tiene una fuente identificable.
- [ ] La formación y las acreditaciones mantienen su estado exacto.
- [ ] Se diferencia empleo, prácticas, FEM y proyectos propios.
- [ ] No se confunde diseño con impartición o implantación.
- [ ] No se presenta una hipótesis como resultado validado.
- [ ] La selección responde a los requisitos reales del destinatario.
- [ ] No hay datos personales sensibles ni información de terceros.
- [ ] No se inventan cifras, resultados, fechas o compromisos.
- [ ] El lenguaje es claro y adecuado al canal.
- [ ] El titular ha revisado y aprobado la versión final.

## 11. Evaluación del sistema

La utilidad del SCPA debe evaluarse con casos de prueba, no solo por la calidad aparente de los textos.

| Dimensión | Indicador propuesto |
|---|---|
| Fidelidad | Porcentaje de afirmaciones factuales con evidencia trazable |
| Exactitud | Número de errores de estado, fecha o alcance |
| Pertinencia | Requisitos relevantes cubiertos por evidencias válidas |
| Integridad | Afirmaciones no respaldadas detectadas en auditoría |
| Adaptación | Diferencias justificadas entre salidas para audiencias distintas |
| Eficiencia | Tiempo de preparación frente a elaboración manual |
| Usabilidad | Correcciones y valoración del titular |
| Privacidad | Incidentes o datos no autorizados incorporados |

Criterios iniciales de aceptación:
- 100 % de las afirmaciones factuales deben tener procedencia identificable antes de aprobar el documento.
- Cero invenciones conocidas de titulaciones, fechas, resultados o compromisos.
- Toda inferencia debe estar identificada y redactada como tal.
- Ninguna salida se considera aprobada sin revisión humana.

Los umbrales son criterios de diseño del sistema, no resultados experimentales ya obtenidos.

## 12. Hoja de ruta

### v3.2-A · Especificación documental
- [x] Definir arquitectura SCPA.
- [x] Definir estados epistemológicos y reglas de adaptación.
- [x] Definir cuatro familias de salida.
- [x] Definir contrato de trazabilidad y control humano.
- [x] Publicar esquema inicial de datos.

### v3.2-B · Base estructurada
- [x] Crear una semilla inicial de ocho registros estructurados.\n- [ ] Completar y normalizar todas las competencias y evidencias actuales.
- [ ] Asignar identificadores estables y referencias.
- [ ] Revisar vigencia, restricciones y permisos de publicación.
- [ ] Validar el esquema con los registros reales.

### v3.2-C · Generación asistida
- [ ] Crear briefs reutilizables para cada contexto.
- [ ] Implementar plantillas de las cuatro salidas.
- [ ] Generar fichas de trazabilidad.
- [ ] Probar con ofertas y destinatarios reales, anonimizados cuando proceda.

### v3.2-D · Evaluación y automatización
- [ ] Crear casos de prueba y controles de regresión.
- [ ] Medir fidelidad, pertinencia, errores y tiempo.
- [ ] Automatizar tareas repetitivas solo después de validar la fase asistida.
- [ ] Mantener aprobación humana obligatoria antes de enviar o publicar.

## 13. Privacidad, seguridad y gobernanza

El repositorio público no debe convertirse en un expediente personal completo. Los documentos probatorios, datos de contacto privados, datos de terceros y documentación interna permanecen en almacenamiento privado y bajo control del titular.

La IA puede ayudar a seleccionar, estructurar y redactar. No decide por la persona, no certifica competencias y no envía candidaturas ni propuestas sin autorización explícita.

Las correcciones del titular pueden mejorar las plantillas y reglas de selección, pero no deben alterar silenciosamente la fuente probatoria. Toda modificación de una evidencia debe conservar su procedencia y fecha.

## 14. Relación con el resto del GEP

SCPA se apoya en:
- **01 · Perfil profesional:** identidad y propuesta de valor.
- **02 · Experiencia FEM:** contexto y productos formativos.
- **03 · Portfolio profesional:** proyectos y trabajos demostrables.
- **04 · Identidad de marca:** coherencia expresiva.
- **05 · Evidencias y trazabilidad:** respaldo de afirmaciones.
- **06 · Comunicación estratégica:** base narrativa y Elevator Pitch.

La v3.2 convierte estos módulos en una arquitectura de entrada para comunicaciones contextualizadas. No los sustituye.

## 15. Estado de implementación

**Estado a 23/12/2026:** especificación documental, esquema JSON y semilla estructurada de ocho registros publicados. La normalización completa, la verificación documental individual, la generación asistida integrada y las pruebas automatizadas permanecen pendientes.

**Responsable del perfil:** Francisco Javier Ciborro Granados · Javi Ciborro.

*Aprender · Investigar · Crear · Compartir*

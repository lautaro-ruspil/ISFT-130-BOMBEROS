# CONTINUIDAD DEL PROYECTO — CUARTEL 038

**Sistema de Gestión Integral para Bomberos Voluntarios de Olavarría — Cuartel N.º 038**

| Campo | Valor |
|---|---|
| Documento | Punto de continuidad de la auditoría documental |
| Versión | 1.0 |
| Fecha | 2026-12-04 |
| Estado | Vigente como contexto de trabajo; **no es documentación normativa del sistema** |
| Alcance | Reconstruir el estado de la Etapa 1 y permitir retomar la Etapa 2 sin depender del historial de una conversación |
| Fuente principal | Los 48 archivos de `Documentación` y el informe de Etapa 1 |
| Restricción | No se modificó, movió, renombró ni eliminó ningún documento original ni diagrama |

> **Advertencia de uso.** Este documento ordena y resume evidencia. No reemplaza a los documentos originales. Si hay contradicción entre este resumen y un archivo original, prevalece el archivo original y debe registrarse la diferencia. No se debe tratar ninguna propuesta, recomendación o interpretación de este documento como regla aprobada por el cuartel.

---

## 0. Cómo leer este documento

Se usan cinco etiquetas para separar el estado de cada afirmación:

| Etiqueta | Significado |
|---|---|
| **[CONFIRMADO]** | Dato verificado directamente en los archivos o en sus metadatos. |
| **[HALLAZGO]** | Diferencia, contradicción, faltante o duplicación detectada al comparar artefactos. |
| **[INTERPRETACIÓN]** | Lectura técnica razonable, todavía no validada por el cuartel. |
| **[PENDIENTE CUARTEL]** | Requiere decisión funcional de los responsables del cuartel. |
| **[PENDIENTE METODOLÓGICO]** | Requiere decisión del equipo sobre cómo documentar, normalizar o modelar. |

La numeración original de RF, RN, RNF y CU se conserva. Cuando el documento original no usa un prefijo formal, se lo cita tal como aparece y se aclara.

---

## 1. Identificación del proyecto

### 1.1. Proyecto

**[CONFIRMADO]** El proyecto es el **Sistema de Gestión Integral para Bomberos Voluntarios de Olavarría — Cuartel N.º 038**. La documentación describe una institución voluntaria dependiente del Ministerio de Seguridad de la Provincia de Buenos Aires, con un cuartel central y tres destacamentos: Loma Negra, Sierras Bayas e Hinojo (`Informe de Relevamiento.docx`, contexto institucional).

**[CONFIRMADO]** La documentación cubre cinco módulos funcionales:

| Módulo | Denominación documentada |
|---|---|
| M1 | Inicio de Sesión |
| M2 | Depto. Ayudantía |
| M3 | Depto. Guardia |
| M4 | Autogestión del Bombero |
| M5 | Panel de Comandancia |

**[CONFIRMADO]** El índice de `Requerimientos-No-Funcionales.docx` declara un **Módulo 6 — Contingencias Técnicas e Integraciones**, pero no tiene cuerpo ni requisitos RNF-6.x. No existe un Módulo 6 en los RF.

### 1.2. Propósito de la auditoría documental

**[CONFIRMADO]** El propósito es revisar, completar, corregir y dejar concordante la documentación existente para que pueda iniciarse el desarrollo sin contradicciones funcionales, omisiones documentales ni inconsistencias entre artefactos. La auditoría **no desarrolla software**, **no implementa funcionalidades** y **no introduce decisiones de arquitectura**.

**[CONFIRMADO]** El stack previsto es **Laravel como API REST** y **React puro** en el frontend. Esa información es contexto técnico y **no autoriza** a desarrollar ni a tomar decisiones de arquitectura no aprobadas.

### 1.3. Fuente de verdad documental

**[CONFIRMADO]** El `Informe de Relevamiento.docx` declara que los **Requerimientos Funcionales son la “fuente de verdad”** del proyecto y que la estructura preliminar del relevamiento quedó superada. Esa declaración es del propio Informe; esta auditoría no la convierte en una decisión nueva.

**[INTERPRETACIÓN]** Por esa declaración, el Informe debe conservarse como antecedente histórico y de contexto, no como especificación vigente cuando contradice a los RF. Aun así, el Informe contiene aspiraciones y requisitos que no fueron trasladados a los RF y que no deben darse por abandonados sin decisión expresa. Ejemplos: umbral anual de 600 puntos, “tiempo real”, “proyección de cumplimiento” y “conformidad digital” de los integrantes.

### 1.4. Alcance de esta continuidad

**[CONFIRMADO]** Esta continuidad se limita a:

- reconstruir el inventario y los hallazgos de la Etapa 1;
- registrar las decisiones pendientes;
- dejar preparada la Etapa 2;
- impedir que una sesión futura confunda propuestas con reglas vigentes.

**[CONFIRMADO]** No se autoriza la Etapa 3 ni ninguna modificación documental.

---

## 2. Estado del trabajo

### 2.1. Las cinco etapas

El prompt maestro define **cinco etapas consecutivas** y exige presentar resultados y recibir autorización expresa antes de avanzar. El texto recuperable desarrolla literalmente la Etapa 1 y nombra la Etapa 2 como “auditoría de concordancia entre artefactos, exclusivamente en modo lectura”. Las Etapas 3 a 5 no tienen definición literal recuperable en el material de esta sesión; se las identifica con una denominación de trabajo, sin convertirla en decisión aprobada.

| Etapa | Denominación | Estado | Alcance |
|---|---|---|---|
| 1 | Inventario y reconocimiento documental | **Completada** | Inspección recursiva, clasificación, duplicados, versiones, fuentes de diagramas, relaciones y limitaciones de lectura. |
| 2 | Auditoría de concordancia entre artefactos | **Autorizada; todavía no ejecutada** | Solo lectura. Debe usarse el prompt de Etapa 2 ya definido. |
| 3 | Normalización documental | **Pendiente de autorización y ejecución** | Denominación de trabajo; no hay alcance literal recuperable. |
| 4 | Validación con el cuartel y cierre de decisiones | **Pendiente de autorización y ejecución** | Denominación de trabajo; no hay alcance literal recuperable. |
| 5 | Línea base documental y preparación para desarrollo | **Pendiente de autorización y ejecución** | Denominación de trabajo; no hay alcance literal recuperable. |

### 2.2. Estado exacto al cierre de esta continuidad

- **[CONFIRMADO]** La Etapa 1 está completada y su informe fue presentado.
- **[CONFIRMADO]** La Etapa 2 está autorizada, pero **no fue iniciada**.
- **[CONFIRMADO]** Las Etapas 3, 4 y 5 están pendientes de autorización y ejecución.
- **[CONFIRMADO]** No se modificó ningún documento original ni diagrama.
- **[CONFIRMADO]** No se incorporó la propuesta J como regla vigente.
- **[CONFIRMADO]** No se resolvieron las contradicciones que requieren decisión del cuartel.

### 2.3. Qué no debe hacer una sesión futura al leer este documento

- No debe asumir que la Etapa 1 equivale a una validación del cuartel.
- No debe tratar los hallazgos como correcciones ya aplicadas.
- No debe reabrir las correcciones A–I como si estuvieran pendientes.
- No debe convertir la propuesta J en regla.
- No debe comenzar la Etapa 2 sin el prompt específico y sin confirmación de la sesión.
- No debe modificar archivos durante la Etapa 2.

---

## 3. Inventario documental

### 3.1. Resumen

**[CONFIRMADO]** La carpeta se llama **`Documentación`**, no `docs`. Contiene **48 archivos**:

| Tipo | Cantidad |
|---|---:|
| Documentos Word (`.docx`) | 9 |
| Diagramas draw.io (`.drawio`) | 39 |
| **Total** | **48** |

**[CONFIRMADO]** La estructura es:

```text
Documentación/
├─ 01-Relevamiento/                        1 archivo
├─ 02-Requerimientos/                      3 archivos
├─ 03-Casos-de-Uso/
│  ├─ Diagramas de Casos de Uso/            5 archivos
│  └─ Especificaciones de Casos de Uso/     5 archivos
└─ 04-Diagramas/
   ├─ Diagrama de Clases/                   2 archivos
   ├─ Diagrama de Entidad-Relación/         2 archivos
   └─ Diagramas de Actividad/              30 archivos
```

**[CONFIRMADO]** Los 48 archivos pudieron abrirse y parsearse. No hubo archivos ilegibles.

### 3.2. Inventario completo de los 48 archivos

| # | Ruta relativa | Tipo | Función documental |
|---:|---|---|---|
| 1 | `Documentación\01-Relevamiento\Informe de Relevamiento.docx` | Documento Word | Contexto institucional, AS-IS, problemáticas, objetivos OG-01 a OG-08, alcance y consideraciones técnicas. |
| 2 | `Documentación\02-Requerimientos\Reglas-de-Negocio.docx` | Documento Word | 22 reglas de negocio (RN), fórmulas de calificación, licencias, sanciones, topes y bloqueos. |
| 3 | `Documentación\02-Requerimientos\Requerimientos-Funcionales.docx` | Documento Word | 97 requerimientos funcionales (RF), tabla de niveles y tabla RF→CU. |
| 4 | `Documentación\02-Requerimientos\Requerimientos-No-Funcionales.docx` | Documento Word | 13 requerimientos no funcionales (RNF); índice con Módulo 6 vacío. |
| 5 | `Documentación\03-Casos-de-Uso\Diagramas de Casos de Uso\Módulo 1 - Inicio de Sesión.drawio` | Diagrama draw.io | Diagrama de casos de uso del M1. |
| 6 | `Documentación\03-Casos-de-Uso\Diagramas de Casos de Uso\Módulo 2 - Depto. Ayudantía.drawio` | Diagrama draw.io | Diagrama de casos de uso del M2. |
| 7 | `Documentación\03-Casos-de-Uso\Diagramas de Casos de Uso\Módulo 3 - Depto. Guardia.drawio` | Diagrama draw.io | Diagrama de casos de uso del M3. |
| 8 | `Documentación\03-Casos-de-Uso\Diagramas de Casos de Uso\Módulo 4 – Autogestión del Bombero.drawio` | Diagrama draw.io | Diagrama de casos de uso del M4. |
| 9 | `Documentación\03-Casos-de-Uso\Diagramas de Casos de Uso\Módulo 5- Panel de Comandancia.drawio` | Diagrama draw.io | Diagrama de casos de uso del M5. |
| 10 | `Documentación\03-Casos-de-Uso\Especificaciones de Casos de Uso\Especificaciones de Casos de Uso - Módulo 1 Inicio de Sesión.docx` | Documento Word | Especificaciones CU-1.1 a CU-1.12 y RNF-1.x. |
| 11 | `Documentación\03-Casos-de-Uso\Especificaciones de Casos de Uso\Especificaciones de Casos de Uso - Módulo 2 Dpto. Ayudantía.docx` | Documento Word | Especificaciones CU-2.1 a CU-2.41 y RNF-2.x. |
| 12 | `Documentación\03-Casos-de-Uso\Especificaciones de Casos de Uso\Especificaciones de Casos de Uso - Módulo 3 Dpto. Guardia.docx` | Documento Word | Especificaciones CU-3.1 a CU-3.24 y RNF-3.x. |
| 13 | `Documentación\03-Casos-de-Uso\Especificaciones de Casos de Uso\Especificaciones de Casos de Uso - Módulo 4 Autogestión del Bombero.docx` | Documento Word | Especificaciones CU-4.1 a CU-4.9 y RNF-4.1. |
| 14 | `Documentación\03-Casos-de-Uso\Especificaciones de Casos de Uso\Especificaciones de Casos de Uso - Módulo 5 Panel de Comandancia.docx` | Documento Word | Especificaciones CU-5.1 a CU-5.11 y RNF-5.x. |
| 15 | `Documentación\04-Diagramas\Diagrama de Clases\Diagrama de Clases General.drawio` | Diagrama draw.io | Modelo de clases general: 8 páginas, 47 clases. |
| 16 | `Documentación\04-Diagramas\Diagrama de Clases\Diagrama de Clases Módulo 4.drawio` | Diagrama draw.io | Modelo de clases del M4: 9 entidades y 3 enumeraciones. |
| 17 | `Documentación\04-Diagramas\Diagrama de Entidad-Relación\Diagrama Entidad Relacion.drawio` | Diagrama draw.io | DER general: 3 páginas, 47 entidades y página de decisiones/pendientes. |
| 18 | `Documentación\04-Diagramas\Diagrama de Entidad-Relación\Diagramas ER Particulares Cuartel Bomberos.drawio` | Diagrama draw.io | DER particular por área: 7 páginas, 47 entidades. |
| 19 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.1.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.1. |
| 20 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.10.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.10. |
| 21 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.11.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.11. |
| 22 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.2.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.2. |
| 23 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.3.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.3. |
| 24 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.4.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.4. |
| 25 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.5.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.5. |
| 26 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.6.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.6. |
| 27 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.7.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.7. |
| 28 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.8.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.8. |
| 29 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 1 - Inicio de Sesión\CU-1.9.drawio` | Diagrama draw.io | Diagrama de actividad de CU-1.9. |
| 30 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.1.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.1. |
| 31 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.10.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.10. |
| 32 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.2.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.2. |
| 33 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.3.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.3. |
| 34 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.4.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.4. |
| 35 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.5.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.5. |
| 36 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.6.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.6. |
| 37 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.7.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.7. |
| 38 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.8.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.8. |
| 39 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 2 - Depto. Ayudantía\Legajo y Gestión de Usuarios\CU-2.9.drawio` | Diagrama draw.io | Diagrama de actividad de CU-2.9. |
| 40 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.1.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.1. |
| 41 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.2.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.2. |
| 42 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.3.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.3. |
| 43 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.4.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.4. |
| 44 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.5.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.5. |
| 45 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.6.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.6. |
| 46 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.7.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.7. |
| 47 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.8.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.8. |
| 48 | `Documentación\04-Diagramas\Diagramas de Actividad\Módulo 4 - Autogestión del Bombero\CU-4.9.drawio` | Diagrama draw.io | Diagrama de actividad de CU-4.9. |

### 3.3. Metadatos y estado de versión

**[CONFIRMADO]** Fechas de modificación:

- Los `.docx` de requerimientos: **2026-12-04 13:06**.
- Los `.docx` de casos de uso y todos los `.drawio`: **2026-12-04 14:39**.

**[CONFIRMADO]** Metadatos de los 9 `.docx`:

- Solo `Informe de Relevamiento.docx` tiene `creator=Lautaro Ruspil` y `created=2026-06-18T04:51:00Z`; su contenido está fechado 17/06/2026.
- Los otros 8 `.docx` no tienen título, autor ni revisión declarados.

**[CONFIRMADO]** Metadatos de los 39 `.drawio`:

- **36** no tienen metadatos de modificación, versión o autor.
- **3** tienen `agent=Claude`, sin `modified`, `version` ni `etag`: `Diagrama de Clases General.drawio`, `Diagrama Entidad Relacion.drawio` y `Diagramas ER Particulares Cuartel Bomberos.drawio`.

**[CONFIRMADO]** No hay historial de cambios, registro de aprobaciones ni control de versiones formal en los artefactos.

**[CONFIRMADO]** Comentarios abiertos en los `.docx`:

| Archivo | Ancla | Texto del comentario |
|---|---|---|
| `Requerimientos-Funcionales.docx` | “Bombero” | “acomodar licencias” |
| `Requerimientos-Funcionales.docx` | “Bombero” | “corregir los tipos de licencia. Hoy dice «médica, gremial, extraordinaria o por estudio». Los cinco tipos reales son anual, estudio, extraordinaria, médica y accidente.” |
| `Especificaciones… Módulo 2.docx` | “Si el puntaje está por debajo del mínimo reglamentario, el sistema destaca visualmente el estado ‘Observado’.” | Pregunta si debe ser automático o elección del superior; duda sobre el “mínimo reglamentario” y menciona “400 o 600”. |
| `Especificaciones… Módulo 3.docx` | “CU-3.24. Gestionar permiso especial de estadísticas” | Si el Publicador que tiene el permiso se da de baja o lo transfieren de sección, el permiso no se revoca solo y sigue ocupando uno de los 2 lugares; pregunta si se agrega otro RF/CU automático o se deja manual. |

**[CONFIRMADO]** `Informe de Relevamiento.docx` contiene una única imagen embebida (`word/media/image2.png`) de **70 bytes**, compatible con un marcador o imagen vacía. No se evaluó visualmente.

---

## 4. Resultados de la Etapa 1

### 4.1. Conteos y cobertura

**[CONFIRMADO]** Conteo de artefactos:

| Artefacto | M1 | M2 | M3 | M4 | M5 | Total |
|---|---:|---:|---:|---:|---:|---:|
| RF | 12 | 41 | 24 | 9 | 11 | **97** |
| RN | 0 | 15 | 1 | 1 | 5 | **22** |
| RNF | 4 | 3 | 2 | 1 | 3 | **13** |
| CU especificados | 12 | 41 | 24 | 9 | 11 | **97** |
| Diagramas de CU | 12/12 | 36/41 | 24/24 | 9/9 | 11/11 | **92/97** |
| Diagramas de actividad | 11/12 | 10/41 | 0/24 | 9/9 | 0/11 | **30/97** |

**[CONFIRMADO]** Las cinco especificaciones de CU cubren los 97 CU. La tabla RF→CU incluida en `Requerimientos-Funcionales.docx` cubre los 97 RF.

**[CONFIRMADO]** Los diagramas de CU contienen 98 elipses, pero no equivalen a 98 CU distintos: hay duplicados, referencias externas y faltantes. La cobertura distinta es **92/97**; los 5 CU sin diagrama son **CU-2.37, CU-2.38, CU-2.39, CU-2.40 y CU-2.41**.

**[CONFIRMADO]** Diagramas de actividad: **30 de 97 CU**. Faltan:

- M1: `CU-1.12` (1).
- M2: `CU-2.11` a `CU-2.41` (31).
- M3: los 24.
- M5: los 11.
- **Total faltante: 67.**

**[CONFIRMADO]** No existen carpetas de diagramas de actividad para M3 ni M5. La única carpeta de M2 es `Legajo y Gestión de Usuarios`.

### 4.2. Modelo de clases y Entidad-Relación

**[CONFIRMADO]** `Diagrama de Clases General.drawio` tiene **8 páginas** y **47 clases**, distribuidas en 7 áreas:

| Área | Clases |
|---|---:|
| Catálogos | 15 |
| Personal | 8 |
| Seguridad | 6 |
| Operativa | 6 |
| Calificación | 5 |
| Transversal | 5 |
| Carrera y Disciplina | 2 |
| **Total** | **47** |

**[CONFIRMADO]** `Diagrama de Clases Módulo 4.drawio` tiene **12 clases**: 9 entidades y 3 enumeraciones. Entidades: `Usuario`, `CalificacionMensual`, `DesgloseCalificacion`, `Asistencia`, `ParteServicio`, `PlantillaDeclaracionJurada`, `TicketReclamo`, `DocumentoLegajo`, `RegistroAuditoria`. Enumeraciones: `EstadoTicket`, `TipoServicio`, `BloqueLegajo`.

**[CONFIRMADO]** `Diagrama Entidad Relacion.drawio` tiene **3 páginas**:

1. “Diagrama general completo”: 47 entidades.
2. “Panorama por áreas”.
3. “Decisiones y pendientes”.

**[CONFIRMADO]** `Diagramas ER Particulares Cuartel Bomberos.drawio` tiene **7 páginas** por área (Catálogos, Personal, Seguridad, Operativa, Calificación, Transversal, Carrera y Disciplina) y también **47 entidades**.

**[INTERPRETACIÓN]** El modelo general y el DER general son los artefactos más completos por cantidad. El DER particular y el diagrama de clases M4 parecen vistas complementarias o detalles, no duplicados exactos. No se verificó una correspondencia semántica uno a uno entre las 47 clases y las 47 entidades.

### 4.3. Trazabilidad verificable

**[CONFIRMADO]** La trazabilidad documental existe por módulo y por referencias explícitas:

- Los RF citan RN, RNF y CU.
- Las RN citan CU y, en algunos casos, RF.
- Las especificaciones de CU citan RN, RNF y CU relacionados.
- Los diagramas de CU usan etiquetas `CU-x.y` en M1, M2, M3 y M5; M4 usa `x.y` sin prefijo.
- Los diagramas de actividad se nombran por CU.
- El DER y el diagrama de clases se organizan por áreas equivalentes.

**[CONFIRMADO]** No existe una matriz de trazabilidad autónoma que vincule fila por fila **RF → RN → RNF → CU → diagrama → clase/entidad**. La tabla RF→CU del documento de RF es la referencia más cercana, pero no llega a clases ni entidades.

**[INTERPRETACIÓN]** La cantidad de 47 clases y 47 entidades está alineada, pero la alineación de nombres y responsabilidades no está demostrada. No debe afirmarse que cada clase corresponde a una entidad sin una matriz de correspondencia.

### 4.4. Hallazgos estructurales

| ID | Tipo | Hallazgo | Evidencia |
|---|---|---|---|
| H-01 | **[CONFIRMADO]** | 48 archivos: 9 `.docx` y 39 `.drawio`. | Inventario recursivo de `Documentación`. |
| H-02 | **[CONFIRMADO]** | 97 RF: M1 12, M2 41, M3 24, M4 9, M5 11. | `Requerimientos-Funcionales.docx`. |
| H-03 | **[CONFIRMADO]** | 22 RN: M2 15, M3 1, M4 1, M5 5. | `Reglas-de-Negocio.docx`. |
| H-04 | **[CONFIRMADO]** | 13 RNF: M1 4, M2 3, M3 2, M4 1, M5 3. | `Requerimientos-No-Funcionales.docx`. |
| H-05 | **[CONFIRMADO]** | 97 CU especificados en 5 documentos. | Especificaciones M1–M5. |
| H-06 | **[CONFIRMADO]** | 5 diagramas de CU, 1 página cada uno; cobertura distinta 92/97. | Diagramas M1–M5. |
| H-07 | **[CONFIRMADO]** | 30 diagramas de actividad; faltan 67. | Carpetas de actividad. |
| H-08 | **[CONFIRMADO]** | 2 diagramas de clases: general 47 clases; M4 12. | `Diagrama de Clases General.drawio`; `Diagrama de Clases Módulo 4.drawio`. |
| H-09 | **[CONFIRMADO]** | 2 DER: general 3 páginas/47 entidades; particular 7 páginas/47 entidades. | `Diagrama Entidad Relacion.drawio`; `Diagramas ER Particulares Cuartel Bomberos.drawio`. |
| H-10 | **[CONFIRMADO]** | No hay control de versiones formal ni historial de aprobaciones. | 8/9 `.docx` sin título/autor/revisión; 36/39 `.drawio` sin metadatos. |
| H-11 | **[CONFIRMADO]** | Hay 4 comentarios abiertos: 2 en RF, 1 en M2, 1 en M3. | `word/comments.xml` de los `.docx`. |
| H-12 | **[HALLAZGO]** | Los 13 RNF están duplicados en el documento autónomo y en las 5 especificaciones; al menos RNF-2.3 diverge en “Aplica a”. | `Requerimientos-No-Funcionales.docx`, RNF-2.3; especificación M2, RNF-2.3. |
| H-13 | **[HALLAZGO]** | El DER general y el particular solapan 47 entidades; no son duplicados exactos. | Ambos DER. |
| H-14 | **[HALLAZGO]** | El diagrama de clases M4 usa nombres distintos al modelo general para conceptos equivalentes. | `Usuario` vs `Bombero`; `CalificacionMensual` vs `Calificacion`; `DesgloseCalificacion` vs `CalificacionDetalle`; `Asistencia` vs `RegistroAsistencia`; `RegistroAuditoria` vs `LogAuditoria`. |
| H-15 | **[HALLAZGO]** | El diagrama de CU de M2 está incompleto y desactualizado. | 38 elipses para 41 CU; faltan 2.37–2.41; 2.30 aparece como nota “Copiar a INICIO DE SESION - INCLUDE 2.30…”; 2.4 duplicado; incluye 1.1 externo; 2.9 rotulado “Consultar horas acumuladas” en lugar de “Consultar historial de asistencia”. |
| H-16 | **[HALLAZGO]** | El diagrama de CU de M3 tiene duplicados y etiquetas inconsistentes. | 28 elipses para 24 CU; duplicados 3.9, 3.10 y 3.11; referencia externa a CU-5.6; 3.5 rotulado “Registrar personal civil” frente al RF 3.5, que habla de “Restringir”; 3.18 rotulado “parte cerrado”. |
| H-17 | **[HALLAZGO]** | El diagrama de CU de M4 no usa el prefijo `CU-`. | Etiquetas `4.x`; las 9 elipses existen. |
| H-18 | **[HALLAZGO]** | El título del diagrama de M5 tiene un error tipográfico. | “Módulo 5- Panel de C omandancia.drawio”. |
| H-19 | **[HALLAZGO]** | “Estadísticas Departamentales” aparece en el índice de RF M2 y como heading vacío en la especificación M2, pero el cuerpo dice que Ayudantía no genera estadísticas propias. | `Requerimientos-Funcionales.docx`, índice y explicación M2; especificación M2, heading antes de CU-2.38. |
| H-20 | **[HALLAZGO]** | CU-2.38 está declarado en el bloque “Calificación Mensual” aunque pertenece a Sanciones/Ascensos/Catálogos. | Especificación M2, CU-2.38, campo “Módulo”. |
| H-21 | **[HALLAZGO]** | El RNF “Módulo 6” solo existe en el índice; no hay cuerpo ni RNF-6.x. | `Requerimientos-No-Funcionales.docx`, índice. |
| H-22 | **[HALLAZGO]** | No hay diagramas de secuencia, estados, componentes, despliegue, wireframes ni mockups. | Inventario de `Documentación`. |
| H-23 | **[HALLAZGO]** | No hay casos de prueba, diccionario de datos separado, glosario, registro de decisiones ni matriz de trazabilidad autónoma. | Inventario de `Documentación`. |
| H-24 | **[HALLAZGO]** | No están las planillas Excel originales ni la normativa externa citada. | `Informe de Relevamiento.docx` las menciona; no están en la carpeta. |
| H-25 | **[HALLAZGO]** | No hay registros de aprobación o validación con el cuartel. | No se encontraron actas ni firmas en los 48 archivos. |

### 4.5. Hallazgos de concordancia y contradicciones

| ID | Tipo | Hallazgo | Evidencia |
|---|---|---|---|
| H-26 | **[HALLAZGO]** | **Donación de sangre: contradicción de actor.** RF y RN dicen que la registra el personal de Ayudantía; CU-2.26 dice “Cualquier usuario habilitado del sistema” y describe autocarga. | RF 2.26; RN-2.12; CU-2.26, Actor(es) Principal(es) y Secuencia normal. |
| H-27 | **[HALLAZGO]** | **Donación de sangre: certificado y auditoría no resueltos.** No está definido si el certificado se almacena como archivo, cómo se vincula al legajo y si la carga queda auditada. | RF 2.26; CU-2.26; RNF-2.1; RNF-2.3; DER página 3, Q10; tabla `donacion_sangre`. |
| H-28 | **[HALLAZGO]** | **Donación y mes cerrado.** CU-2.26 actualiza la “calificación mensual vigente”; RN-2.8 y RN-2.15 establecen que los meses cerrados no se reabren ni recalculan. No se define qué pasa si la donación se registra con el mes ya cerrado. | CU-2.26, pasos 8–9; RN-2.8; RN-2.15. |
| H-29 | **[HALLAZGO]** | **Donación fuera de la enumeración de CU-2.16.** CU-2.16 enumera como automáticos asistencias, permanencia y licencias; la donación no está en esa lista ni se enumera como manual. RN-2.12 la define como automática. | CU-2.16, pasos 5–6; RN-2.12. |
| H-30 | **[HALLAZGO]** | **RNF-2.1 no incluye CU-2.26.** La lista de operaciones auditadas no menciona la donación de sangre. | RNF-2.1. |
| H-31 | **[HALLAZGO]** | **RNF-2.3 divergente y con frase duplicada.** El documento autónomo dice “Aplica a CU-2.31, CU-2.32, CU-2.36 y CU-4.8”; la especificación M2 dice “Aplica a CU-2.1, CU-2.4, CU-2.5, CU-2.26, CU-2.31, CU-2.32, CU-2.36 y CU-4.8”. Además, repite “deberán almacenarse cifrados en reposo.” | `Requerimientos-No-Funcionales.docx`, RNF-2.3; especificación M2, RNF-2.3. |
| H-32 | **[HALLAZGO]** | **“Calificación especial” y “calificación específica” son ítems distintos, pero el riesgo terminológico persiste.** La específica es manual (0 en adelante); la especial se compone de donación (5 puntos) y extras especiales. | RN-2.12; RF 2.16; CU-2.16. |
| H-33 | **[HALLAZGO]** | **Los 5 puntos por donación están afectados por el tope de 90.** RN-2.14 incluye la calificación especial en el subtotal y aplica el tope después de sanciones; si una licencia alcanza su máximo, el mes toma ese máximo y no se suman los demás ítems. CU-2.26 dice “5 puntos adicionales” sin mencionar el tope. | RN-2.12; RN-2.14; CU-2.26. |
| H-34 | **[HALLAZGO]** | **La calificación mensual no está documentada como carga obligatoria de Ayudantía.** RN-5.2 enumera solo “licencias”; CU-5.11 remite a RN-5.2. La calificación tiene su propio plazo (día 7, RF 2.23/CU-2.23), pero no está listada como carga obligatoria del bloqueo modular de 10 días. | RN-5.2; CU-5.11; RF 2.23; CU-2.23. |
| H-35 | **[HALLAZGO]** | **Estado “Observado”: umbral no unificado.** El Informe menciona 600 puntos y “disponibilidad”; RF 2.20 deja el umbral “observado” como parámetro configurable; el comentario de M2 duda entre 400 y 600. | `Informe de Relevamiento.docx`, §2.2 y §5; RF 2.20; CU-2.20; comentario M2. |
| H-36 | **[HALLAZGO]** | **CU-3.18 y CU-3.19 se contradicen sobre el estado del parte y el permiso del “A Cargo”.** CU-3.18 exige “parte cerrado” y permite al “A Cargo” editar dotación; CU-3.19 exige “parte Activo” y revoca el permiso al cerrar. | CU-3.18, precondiciones; CU-3.19, precondiciones y postcondiciones. |
| H-37 | **[HALLAZGO]** | **CU-3.5 titula “Registrar” pero describe “Restringir”.** | CU-3.5, título y descripción; RF 3.5. |
| H-38 | **[HALLAZGO]** | **El Informe y los RF difieren en aspiraciones y alcance.** El Informe exige “conformidad digital” (OG-06 y §6), “tiempo real” y “proyección de cumplimiento” (OG-04); los RF/CU no los recogen. | `Informe de Relevamiento.docx`, OG-04 y OG-06, §6; RF 4.1; CU-4.1. |
| H-39 | **[HALLAZGO]** | **El DER deja decisiones abiertas.** Q6: códigos de dotación 02–09; Q7a: reinicio anual de numeración; Q10: lista real de móviles y constancia de donación; Q11: significado de `bombero.apto`; Q12: `contrasena_hash`. | DER, página 3 “Decisiones y pendientes”. |
| H-40 | **[HALLAZGO]** | **El DER señala una inconsistencia en E03 `departamento`.** Menciona “Comandancia” aunque la sección 4.2 dice que no existe ese departamento. | DER, página 3. |
| H-41 | **[HALLAZGO]** | **El DER contiene una restricción marcada `[PROPUESTA v2]` para `sancion`.** No debe tratarse como aprobada. | DER, página 1. |
| H-42 | **[HALLAZGO]** | **RN-2.10 tiene una contradicción interna.** La regla dice que solo cuenta el estado “Presente” (Cód. 1); el “Ejemplo real” dice que los 54 presentes cuentan “todas las marcas de la planilla” y que con Cód. 1 el número puede ser menor. | RN-2.10, regla, fórmula y “Ejemplo real”. |
| H-43 | **[HALLAZGO]** | **RN-2.10 no define con precisión la cuota de destacamentos.** “50 % en destacamentos” no aclara si es 50 % del total de partes o 50 % de la cuota del 20 %. | RN-2.10, fórmula y parámetros. |
| H-44 | **[HALLAZGO]** | **RN-2.7 usa un ejemplo de 45 días en un mes de 31.** La regla habla de “días de sanción que caen en ese mes”; el ejemplo aplica 45 días sobre 31. | RN-2.7, regla y ejemplo. |
| H-45 | **[HALLAZGO]** | **RN-2.13 no precisa qué marca cuenta como “integrante presente” para horas pagas.** | RN-2.13, definición de horas pagas; RF 3.2. |
| H-46 | **[HALLAZGO]** | **RN-2.12 tiene una frase duplicada.** Repite “La donación de sangre aporta 5 puntos con certificado registrado; los extras especiales no tienen límite máximo propio.” | RN-2.12, comentarios. |
| H-47 | **[HALLAZGO]** | **RN-2.12 cita “CU-2.16, paso 6” en un contexto en el que la especificación no numera ese paso con ese contenido exacto.** Es una referencia potencialmente desactualizada. | RN-2.12; CU-2.16, pasos 5–6. |
| H-48 | **[HALLAZGO]** | **CU-2.26 y RF 2.26 difieren en el momento de impacto.** RF dice que los puntos “quedan disponibles al armar la planilla”; CU-2.26 dice que se actualiza automáticamente la “calificación mensual vigente”. | RF 2.26; CU-2.26. |
| H-49 | **[HALLAZGO]** | **El comentario de RF sobre tipos de licencia quedó desactualizado.** El texto de RF 2.27 y RN-2.5 ya usa los cinco tipos correctos, pero el comentario sigue pidiendo corregirlos. | RF 2.27; RN-2.5; comentario en `Requerimientos-Funcionales.docx`. |
| H-50 | **[HALLAZGO]** | **El acceso a estadísticas de Guardia queda “a definir”.** La especificación M1 lo menciona como mecanismo independiente del panel; el comentario de M3 deja abierto qué pasa si el Publicador con permiso se da de baja o es transferido. | Especificación M1; CU-3.23/CU-3.24; comentario M3. |
| H-51 | **[HALLAZGO]** | **La matriz de campos visibles por nivel no está definida.** La especificación M2 recomienda confirmarla con el cliente. | Especificación M2, CU-2.3/CU-2.4. |
| H-52 | **[HALLAZGO]** | **El rol que gestiona catálogos se asume “Editor o superior” y queda “a confirmar”.** | RF 2.41; especificación M2, CU-2.41. |
| H-53 | **[HALLAZGO]** | **La reasignación de sección del “A Cargo” de un parte activo queda pendiente: advertir o bloquear.** | Especificación M5, CU-5.8. |
| H-54 | **[HALLAZGO]** | **La modificación o anulación de una calificación ya registrada puede chocar con la regla de meses cerrados.** RF 2.18 y 2.19 permiten modificar/anular; RN-2.8 dice que un mes cerrado no se reabre ni se modifica. | RF 2.18; RF 2.19; RN-2.8; RN-2.15. |
| H-55 | **[HALLAZGO]** | **El formato del número de legajo difiere entre el Informe y la RN.** El Informe habla de “tres dígitos”; RN-2.4 define “038-523”. | `Informe de Relevamiento.docx`, §2.4; RN-2.4. |
| H-56 | **[HALLAZGO]** | **El Informe incluye factores de calificación que RN-2.12 no enumera.** Instrucciones/capacitaciones, semanas de guardia y guardias nocturnas aparecen en el Informe; RN-2.12 define seis ítems distintos. | `Informe de Relevamiento.docx`, §2.2; RN-2.12. |
| H-57 | **[HALLAZGO]** | **Hay referencias cruzadas potencialmente incorrectas.** RF 5.2 cita CU-2.36 como “vencimientos documentales de seguro y ART”, pero CU-2.36 es “Cargar Declaración Jurada anual en el legajo”. | RF 5.2; CU-2.36. |
| H-58 | **[HALLAZGO]** | **Hay una referencia a “CU-2.16, paso 6” sin que la especificación documente pasos numerados en RN.** | RN-2.12; CU-2.16. |
| H-59 | **[HALLAZGO]** | **La firma del parte se hace manualmente, pero el Informe le atribuye valor de declaración jurada.** No está definido si el sistema reemplaza o complementa el papel. | RF 3.12; `Informe de Relevamiento.docx`. |
| H-60 | **[HALLAZGO]** | **El alcance de migración, integración biométrica y hosting queda para validar.** No hay RNF que los cubra. | `Informe de Relevamiento.docx`; `Requerimientos-No-Funcionales.docx`. |

### 4.6. Puntos de atención especial

#### 4.6.1. ¿Quién registra el certificado de donación de sangre?

**[CONFIRMADO]** Hay una contradicción directa:

| Fuente | Qué establece |
|---|---|
| `Requerimientos-Funcionales.docx`, **RF 2.26** | El **Publicador, Editor y Administrador — Depto. Ayudantía, y el Súper Administrador** registran en el legajo la donación (fecha y certificado), una vez que el integrante presentó el certificado **en forma presencial**. “El integrante no puede registrar su donación ni asignarse o modificar puntos.” |
| `Reglas-de-Negocio.docx`, **RN-2.12** | “La donación de sangre… se asigna automáticamente cuando el **personal de Ayudantía** registra en el legajo el certificado de donación presentado en forma presencial.” “El bombero no puede registrar su donación ni asignarse puntos.” |
| `Especificaciones… Módulo 2.docx`, **CU-2.26** | Actor principal: **“Cualquier usuario habilitado del sistema.”** El usuario accede a su propio legajo, selecciona “Registrar donación de sangre”, ingresa fecha, centro receptor y **adjunta la constancia**; el sistema suma automáticamente 5 puntos. |
| `Diagrama Entidad Relacion.drawio`, página 3, **Q10** | “Lista real de móviles y **constancia de donación de sangre**: Pendiente… si la donación lleva archivo se vincularía a `documento_legajo` (hoy sin cambios).” |
| `Requerimientos-No-Funcionales.docx`, **RNF-2.3** | Las constancias de donación son datos sensibles y deben cifrarse. El “Aplica a” del documento autónomo **no incluye CU-2.26**; la versión de la especificación M2 sí lo incluye. |
| `Requerimientos-No-Funcionales.docx`, **RNF-2.1** | La lista de operaciones auditadas **no incluye CU-2.26**. La tabla `donacion_sangre` del ER solo tiene `id_donacion_sangre` y `fecha_donacion`; no registra quién la cargó. |

**[INTERPRETACIÓN]** No está resuelto quién registra el certificado. RF y RN atribuyen la carga a Ayudantía; CU-2.26 habilita al propio bombero. Tampoco está resuelto si el certificado se almacena como archivo, cómo se vincula al legajo y si la carga queda auditada.

**[PENDIENTE CUARTEL]** Decidir el actor, el soporte del certificado, el vínculo con el legajo, la auditoría y el tratamiento de meses cerrados.

#### 4.6.2. ¿“Calificación especial” y “calificación específica” son distintas?

**[CONFIRMADO]** Sí, son dos ítems distintos según RN-2.12:

- **Calificación especial** = donación de sangre (5 puntos) + “calificaciones especiales extras, esporádicas, que el superior puede agregar con el valor que considere, sin límite máximo propio”.
- **Calificación específica** = ítem de carga manual, “admite cualquier valor desde 0”, acotado por el tope general.

**[INTERPRETACIÓN]** No hay contradicción conceptual. El riesgo es terminológico: los nombres son muy parecidos y el RF 2.16 no enumera los ítems manuales; remite a RN-2.12. Conviene incorporar ambos términos al glosario y a la especificación CU-2.16.

**[PENDIENTE CUARTEL]** Confirmar que se mantienen como ítems separados y definir quién asigna los “extras especiales”.

#### 4.6.3. ¿Los 5 puntos por donación están afectados por el tope mensual de 90?

**[CONFIRMADO]** Sí, están afectados por el tope según RN-2.14:

> “Si no, se suman las licencias al subtotal, **que incluye la calificación especial (donación de sangre y extras, RN-2.12)**, y se restan las sanciones y los apercibimientos (RN-2.7). Después se aplica el tope: 100 si la licencia por accidente alcanzó su máximo, y **90 en cualquier otro caso**.”

**[CONFIRMADO]** Además:

> “Si algún tipo alcanza su máximo mensual, la calificación del mes pasa a ser ese máximo y **no se suman los demás ítems**.”

**[INTERPRETACIÓN]** Por tanto, los 5 puntos integran el subtotal; luego se aplica el tope de 90, o 100 si la licencia por accidente alcanzó su máximo. Si una licencia alcanza su máximo, el mes toma ese máximo y la donación no se suma.

**[HALLAZGO]** CU-2.26 dice que el sistema suma “5 puntos adicionales” sin mencionar el tope ni RN-2.14. No cambia la regla, pero puede inducir a error. También hay una diferencia de momento de aplicación entre RF 2.26 y CU-2.26.

**[PENDIENTE CUARTEL]** Precisar el momento de aplicación y qué ocurre si el mes ya está cerrado.

#### 4.6.4. ¿La calificación mensual es carga obligatoria de Ayudantía?

**[CONFIRMADO]** No está documentada como carga obligatoria a los efectos del bloqueo modular.

- RN-5.2 define como cargas obligatorias: “**Ayudantía: licencias**; Guardia: descripción de actividades en el parte”.
- CU-5.11 remite expresamente a RN-5.2.
- La calificación mensual tiene su propio plazo: RF 2.23 / CU-2.23 establecen el cierre del día 7 a las 00:00 y el bloqueo de la carga fuera de plazo.

**[INTERPRETACIÓN]** La calificación mensual **no** figura como carga obligatoria de Ayudantía en RN-5.2. Si el cuartel quiere que su omisión bloquee el módulo, falta una decisión y una especificación expresa.

**[PENDIENTE CUARTEL]** Decidir si la calificación mensual debe incluirse en RN-5.2/CU-5.11 o si alcanza con el cierre del día 7 de RF 2.23/CU-2.23.

### 4.7. Interpretaciones no validadas

Estas afirmaciones son lecturas técnicas de la documentación; **no** son decisiones del cuartel:

1. El Informe de Relevamiento es un antecedente histórico y los RF son la fuente de verdad, según la propia nota de vigencia del Informe.
2. El DER particular es una vista complementaria del DER general, no un duplicado exacto.
3. El diagrama de clases M4 es un detalle o modelo alternativo, no el modelo normativo.
4. Los 47 clases y 47 entidades están alineados en cantidad, pero no se verificó la correspondencia semántica uno a uno.
5. La donación de sangre está incluida en el tope porque RN-2.14 lo dice expresamente; no es una inferencia libre.
6. La calificación mensual no es carga obligatoria porque RN-5.2 solo enumera licencias; es una conclusión por ausencia, no una decisión del cuartel.
7. CU-3.18 y CU-3.19 se contradicen porque una permite editar un parte cerrado y la otra revoca el permiso al cerrar.
8. La falta de los CU-2.37 a CU-2.41 en el diagrama de M2 puede ser una omisión de actualización, no una decisión de alcance.
9. La falta de diagramas de actividad de M3 y M5 puede ser una deuda documental, no una exclusión aprobada.
10. El comentario de RF sobre tipos de licencia es residual: el texto ya fue corregido, pero el comentario no se eliminó.

### 4.8. Limitaciones de lectura

**[CONFIRMADO]** La inspección se basó en el XML textual de los `.docx` y los `.drawio`. No se evaluó:

- la fidelidad visual o gráfica de los diagramas;
- la disposición, superposición de líneas o legibilidad;
- capas ocultas;
- imágenes embebidas más allá de detectar su existencia;
- objetos OLE;
- control de cambios (no se detectaron inserciones/eliminaciones registradas);
- encabezados y pies no textuales;
- formato impreso, colores, saltos de página o maquetación;
- comentarios anidados o resueltos fuera del XML.

**[CONFIRMADO]** No se dispone de las planillas Excel originales, la normativa externa, las actas de validación ni las fuentes primarias citadas por el Informe. Por eso no se pueden contrastar fórmulas, criterios de negocio ni decisiones históricas contra su fuente original.

---

## 5. Decisiones pendientes

Las siguientes son las **15 decisiones pendientes** reportadas al cierre de la Etapa 1. No se resuelven en este documento.

| # | Decisión pendiente | Fundamento documental | Documentos afectados | Tipo |
|---:|---|---|---|---|
| 1 | **Donación de sangre:** ¿la registra el propio bombero o el personal de Ayudantía? ¿Se adjunta certificado? ¿Dónde se almacena? ¿Queda auditado quién lo cargó? ¿Puede impactar un mes ya cerrado? | RF 2.26 y RN-2.12 atribuyen la carga a Ayudantía; CU-2.26 habilita a “cualquier usuario habilitado”. RNF-2.1 no incluye CU-2.26; RNF-2.3 tiene “Aplica a” divergente; DER Q10 deja abierto el archivo. | RF 2.26; RN-2.12; CU-2.26; RNF-2.1; RNF-2.3; DER `donacion_sangre` y `documento_legajo`; CU-2.16; CU-4.5. | **Cuartel** |
| 2 | **Estado “Observado”:** ¿se determina por puntaje anual? ¿El umbral es 600, 400 u otro? ¿Es automático o lo marca el superior? | El Informe menciona 600 puntos y “disponibilidad”; RF 2.20 lo deja configurable; el comentario de M2 duda entre 400 y 600; la propuesta J no está en los 48 archivos. | `Informe de Relevamiento.docx` §2.2 y §5; RF 2.20; CU-2.20; CU-2.16; CU-2.18; parámetros de CU-5.10. | **Cuartel / metodológica** |
| 3 | **Calificación mensual como carga obligatoria:** ¿debe incluirse en RN-5.2/CU-5.11 o alcanza con el cierre del día 7 de RF 2.23/CU-2.23? | RN-5.2 enumera solo “licencias”; CU-5.11 remite a RN-5.2; RF 2.23/CU-2.23 fijan el día 7. | RN-5.2; CU-5.11; RF 5.11; RF 2.23; CU-2.23. | **Cuartel** |
| 4 | **“Calificación especial” vs. “calificación específica”:** confirmar que se mantienen como ítems separados y definir quién asigna los “extras especiales”. | RN-2.12 define ambos ítems; RF 2.16 no enumera los manuales; CU-2.16 remite a RN-2.12. | RN-2.12; RF 2.16; CU-2.16; CU-4.5; glosario. | **Cuartel / metodológica** |
| 5 | **M3, CU-3.18:** ¿la edición de dotación y disposiciones es sobre un parte **cerrado** o **activo**? ¿El “A Cargo” conserva permiso después del cierre? | CU-3.18 exige “parte cerrado” y permite al “A Cargo” editar dotación; CU-3.19 exige “parte Activo” y revoca el permiso al cerrar. | CU-3.18; CU-3.19; CU-3.12; CU-3.13; diagrama de CU M3. | **Cuartel** |
| 6 | **M2, diagrama de CU:** ¿los CU-2.37 a CU-2.41 quedaron fuera por decisión o por omisión? | La especificación M2 contiene los 5 CU; el diagrama de M2 no los tiene. | Diagrama de CU M2; especificación M2. | **Metodológica** |
| 7 | **Actividad M3/M5:** ¿se van a generar los diagramas o están fuera del alcance de esta etapa? | No existen carpetas ni archivos de actividad para M3 ni M5; faltan 35 diagramas entre ambos. | Todos los CU de M3 y M5; carpeta `04-Diagramas\Diagramas de Actividad`. | **Metodológica** |
| 8 | **Modelo normativo:** ¿el ER general o el particular? ¿El diagrama de clases general o el M4? ¿Se fusionan o se declara uno como fuente? | ER general y particular modelan 47 entidades; clases general 47 vs M4 12; nombres distintos para conceptos equivalentes. | `Diagrama Entidad Relacion.drawio`; `Diagramas ER Particulares Cuartel Bomberos.drawio`; `Diagrama de Clases General.drawio`; `Diagrama de Clases Módulo 4.drawio`. | **Metodológica** |
| 9 | **RNF Módulo 6:** ¿se completa o se elimina? | El índice declara “Módulo 6 (Contingencias Técnicas e Integraciones)”, pero no hay cuerpo ni RNF-6.x. | `Requerimientos-No-Funcionales.docx`. | **Metodológica** |
| 10 | **Conformidad digital:** el Informe la exige; RF/CU no la mencionan. ¿Sigue vigente? ¿Con qué mecanismo? | OG-06 y §6 del Informe exigen “conformidad digital” y “firma de conformidad digital”; no hay RF, RN, RNF ni CU que la implementen. | `Informe de Relevamiento.docx`; RF; RNF; CU; aspectos legales Ley 25.326. | **Cuartel** |
| 11 | **Acceso a estadísticas de Guardia:** el mecanismo independiente del panel “queda a definir”. ¿Cómo se otorga, revoca y audita el permiso especial? | La especificación M1 lo menciona; CU-3.23/CU-3.24 lo regulan; el comentario de M3 deja abierto qué pasa si el Publicador se da de baja o es transferido. | CU-3.23; CU-3.24; especificación M1; especificación M3; RNF-3.1. | **Cuartel / metodológica** |
| 12 | **Matriz de campos por nivel:** confirmar qué campos ve cada nivel. | La especificación M2 recomienda confirmarla con el cliente; RF/CU describen niveles, pero no una matriz completa. | RF; CU-2.3; CU-2.4; RNF; interfaz. | **Cuartel** |
| 13 | **Catálogos:** confirmar si los gestiona un Editor o un nivel superior. | RF 2.41 y CU-2.41 asumen “Editor o superior”; la especificación M2 lo deja “a confirmar”. | RF 2.41; CU-2.41; RN-2.6. | **Cuartel** |
| 14 | **“A Cargo” transferido:** si se reasigna la sección de un “A Cargo” con parte activo, ¿se advierte o se bloquea? | La especificación M5 deja “pendiente de decisión: advertir o bloquear”. | CU-5.8; CU-3.13; CU-3.19; RN-5.1. | **Cuartel** |
| 15 | **ER:** resolver Q6 (códigos de dotación 02–09), Q7a (reinicio anual de numeración), Q10 (móviles y constancia de donación), Q11 (`bombero.apto`) y Q12 (`contrasena_hash`). | DER, página 3 “Decisiones y pendientes”. | DER; RN-2.4; RF 3.x; modelo de datos. | **Cuartel / metodológica** |

> **Nota:** Q10 se solapa con la decisión 1. Se conserva separada porque el DER la registra como pregunta propia.

---

## 6. Correcciones previas A–I y propuesta J

### 6.1. Correcciones A–I

**[CONFIRMADO]** El prompt maestro indica que el usuario ya aplicó una serie de correcciones documentales identificadas anteriormente como **A–I**. Esta auditoría **no las reabre** ni las propone de nuevo.

**[LIMITACIÓN]** No se pudo recuperar el listado literal A–I desde los 48 archivos ni desde el historial disponible de esta sesión. Para no inventar, este documento **no asigna contenido a cada letra**. Se registran como aplicadas según la instrucción del usuario y se conserva su estado de “no reabrir”.

**[CONFIRMADO]** Lo que sí puede verificarse en el texto actual como evidencia de correcciones ya incorporadas:

| Evidencia verificable | Dónde |
|---|---|
| Los cinco tipos de licencia son anual, estudio, extraordinaria, médica y accidente. | RF 2.27; RN-2.5; CU-2.27. |
| El cierre del parte se atribuye al “A Cargo” y la firma se hace manualmente en papel. | CU-3.12, nota “Corrección respecto de la versión previa”. |
| CU-3.11 retira a “Sistema” como actor principal y deja solo al Publicador. | CU-3.11, nota “Corrección respecto de la versión previa”. |
| CU-3.18 acota su alcance a la dotación y no invade descripción/detalle/anexo del “A Cargo”. | CU-3.18, nota “Corrección respecto de la versión previa”. |
| CU-3.21 agrega al Publicador — Depto. Guardia entre los actores que consultan horas. | CU-3.21, nota “Corrección respecto de la versión previa”. |
| El número de legajo se define como `038-N`. | RN-2.4. |
| El tope de reingresos se define como tres bajas / dos reingresos. | RN-2.9. |
| Los roles semanales otorgan un permiso temporal de solo lectura, no un nivel de acceso. | RF 2.11. |

**[INTERPRETACIÓN]** Es probable que varias de estas correcciones formen parte de A–I, pero no se afirma una correspondencia letra por letra. La sesión futura no debe pedir que se “vuelvan a aplicar” sin antes verificar el estado actual.

### 6.2. Propuesta J

**[CONFIRMADO]** La propuesta **J** se refiere a determinar el estado **“Observado”** mediante un **puntaje anual**. Quedó **pendiente de validación por el cuartel**.

**[CONFIRMADO]** La propuesta J **no figura en los 48 archivos**. Solo aparece en el prompt maestro de esta sesión. No debe tratarse como regla vigente.

**[CONFIRMADO]** Lo que sí está documentado es distinto:

- El Informe menciona un umbral anual de 600 puntos y un estado de “disponibilidad”.
- RF 2.20 deja el umbral “observado” como parámetro configurable.
- CU-2.20 describe el marcado automático por puntaje inferior al umbral configurado.
- El comentario de la especificación M2 duda entre 400 y 600 y pregunta si debe ser automático o elección del superior.

**[PENDIENTE CUARTEL]** Validar o rechazar J. Mientras no haya validación expresa:

- no se incorpora a RN, RF, CU ni diagramas;
- no se usa para calcular el estado “Observado”;
- no se presenta como decisión aprobada.

---

## 7. Restricciones de trabajo

Estas restricciones son obligatorias para cualquier sesión futura:

1. **No desarrollar software.** No se escribe código de aplicación, migraciones, controladores, componentes ni infraestructura.
2. **No implementar funcionalidades.** La auditoría no autoriza a construir el sistema.
3. **No modificar documentación sin autorización expresa.** La Etapa 2 es solo lectura.
4. **No eliminar ni renombrar archivos.** Tampoco moverlos.
5. **No inventar requisitos, reglas de negocio, actores, permisos, entidades ni decisiones funcionales.**
6. **Mantener trazabilidad** entre relevamiento, RF, RNF, RN, CU, diagramas, clases y entidades.
7. **Separar contradicciones documentales de decisiones pendientes del cuartel.** Una contradicción no se resuelve por interpretación del auditor.
8. **No convertir propuestas en reglas vigentes.** J sigue pendiente.
9. **No reabrir A–I** como si fueran correcciones pendientes.
10. **No tratar el Informe de Relevamiento como especificación vigente** cuando contradice a los RF, sin registrar la diferencia.
11. **No afirmar que un diagrama fue revisado visualmente** si solo se parseó su XML.
12. **No agregar módulos ni funcionalidades fuera del alcance documentado.**
13. **No introducir decisiones de arquitectura** a partir del stack Laravel/React.
14. **No comenzar la Etapa 3** ni ninguna tarea de normalización, corrección o desarrollo.

---

## 8. Próxima tarea autorizada: Etapa 2

### 8.1. Alcance autorizado

**[CONFIRMADO]** La única tarea autorizada a continuación es la **Etapa 2: auditoría de concordancia entre artefactos, exclusivamente en modo lectura**.

**[CONFIRMADO]** Debe utilizarse el **prompt de Etapa 2 ya definido**. No se autoriza la Etapa 3 ni ninguna modificación documental.

**[LIMITACIÓN]** El texto literal del prompt de Etapa 2 no está en los 48 archivos ni en el historial recuperable de esta sesión. No se reproduce aquí para no inventarlo. La sesión futura debe solicitarlo al usuario o recuperarlo de la fuente donde fue definido.

### 8.2. Condiciones de ejecución

- Leer únicamente.
- No escribir, mover, renombrar ni eliminar archivos del proyecto.
- No aplicar correcciones.
- No actualizar documentos.
- No generar diagramas nuevos.
- No resolver contradicciones.
- No tratar hallazgos como decisiones.
- Presentar resultados y detenerse.

### 8.3. Entregable esperado

El entregable de la Etapa 2 debe incluir, como mínimo:

1. Matriz de concordancia entre artefactos.
2. Lista de contradicciones con cita de archivo/ID/fragmento.
3. Lista de referencias cruzadas rotas o dudosas.
4. Lista de faltantes y duplicados.
5. Separación entre hallazgo, interpretación y decisión pendiente.
6. Estado de la propuesta J (pendiente, no vigente).
7. Confirmación de que no se modificó ningún archivo.

### 8.4. Checklist de apoyo

Este checklist **no reemplaza** el prompt de Etapa 2; solo orienta la verificación:

- [ ] Verificar que los 48 archivos siguen existiendo y que no cambiaron de estado.
- [ ] Contrastar los 97 RF con los 97 CU.
- [ ] Contrastar las 22 RN con los RF y CU que las citan.
- [ ] Contrastar los 13 RNF con las especificaciones y los CU.
- [ ] Revisar las referencias cruzadas RF→CU, RN→CU, RNF→CU y CU→RN.
- [ ] Revisar los 5 diagramas de CU contra las especificaciones.
- [ ] Revisar los 30 diagramas de actividad contra sus CU.
- [ ] Revisar el DER general contra el particular.
- [ ] Revisar el diagrama de clases general contra el M4.
- [ ] Revisar los comentarios abiertos y las notas de corrección.
- [ ] Revisar los puntos de atención especial.
- [ ] Revisar las 15 decisiones pendientes.
- [ ] Confirmar que J no se incorporó.
- [ ] Confirmar que A–I no se reabrieron.
- [ ] Detenerse y pedir autorización para la Etapa 3.

---

## 9. Instrucciones para una sesión futura

### 9.1. Primeros pasos

1. Leer completo este documento.
2. Verificar que el directorio de trabajo sea `C:\Users\lauru\Desktop\Sistema-Bomberos-Olavarria`.
3. Verificar que la carpeta se llame `Documentación` y que existan los 48 archivos del inventario.
4. No asumir que el historial de la conversación anterior está disponible.
5. No asumir que la Etapa 1 fue validada por el cuartel: fue una auditoría documental.
6. Solicitar o recuperar el prompt de Etapa 2 antes de empezar.

### 9.2. Cómo leer los archivos

- Los `.docx` son binarios. Se puede extraer `word/document.xml` en memoria y convertirlo a texto; no es necesario abrir Word.
- Los `.drawio` son XML. Se pueden parsear páginas, vértices, aristas y etiquetas.
- No se debe escribir en los archivos originales.
- Si se usan archivos temporales, deben quedar fuera de `Documentación`.

### 9.3. Qué verificar primero

1. Que los conteos sigan siendo 97 RF, 22 RN, 13 RNF y 97 CU.
2. Que los 5 diagramas de CU sigan siendo 5 y que la cobertura distinta siga siendo 92/97.
3. Que los 30 diagramas de actividad sigan siendo 30.
4. Que el DER general siga teniendo 3 páginas y 47 entidades.
5. Que el DER particular siga teniendo 7 páginas y 47 entidades.
6. Que el diagrama de clases general siga teniendo 8 páginas y 47 clases.
7. Que el diagrama de clases M4 siga teniendo 12 clases.
8. Que no haya aparecido un archivo nuevo que cambie el inventario.

### 9.4. Qué no hacer

- No “corregir” un documento para que coincida con otro.
- No elegir por cuenta propia entre ER general y particular.
- No elegir por cuenta propia entre clases general y M4.
- No completar los CU faltantes de los diagramas.
- No generar los 67 diagramas de actividad faltantes.
- No eliminar el heading de “Estadísticas Departamentales” ni el Módulo 6.
- No cambiar el actor de CU-2.26.
- No incorporar J.
- No reabrir A–I.
- No declarar aprobada ninguna decisión pendiente.

### 9.5. Cómo reportar

Cada observación debe incluir:

- archivo;
- sección, ID o elemento del diagrama;
- fragmento o cita;
- tipo de observación (confirmado, hallazgo, interpretación, pendiente);
- artefactos afectados;
- si requiere decisión del cuartel o del equipo.

### 9.6. Cuándo detenerse

Detenerse al terminar la Etapa 2. No avanzar a la Etapa 3 sin autorización expresa. No modificar archivos. No emitir una línea base “aprobada” sin validación del cuartel.

---

## 10. Información que no pudo verificarse

**[LIMITACIÓN]** No se pudo verificar:

1. El listado literal de las correcciones A–I y su correspondencia letra por letra.
2. El texto literal del prompt de Etapa 2.
3. La definición literal de las Etapas 3, 4 y 5.
4. La fidelidad visual de los diagramas, capas ocultas, imágenes y objetos incrustados.
5. La correspondencia semántica uno a uno entre las 47 clases y las 47 entidades.
6. Las planillas Excel originales y la normativa externa citada por el Informe.
7. Las actas de validación o aprobación con el cuartel.
8. Si la propuesta J fue aprobada o rechazada fuera de la documentación.
9. Si alguna de las 15 decisiones pendientes ya fue resuelta fuera de los 48 archivos.
10. El estado de los comentarios de Word fuera del XML (resueltos, ocultos o eliminados en otra copia).

---

## 11. Control de este documento

| Campo | Valor |
|---|---|
| Archivo | `Documentación\CONTINUIDAD_PROYECTO_CUARTEL_038.md` |
| Versión | 1.0 |
| Fecha | 2026-12-04 |
| Estado | Contexto de continuidad; no normativo |
| Próxima revisión | Al autorizar o ejecutar la Etapa 2 |
| Documentos originales | No modificados |
| Diagramas originales | No modificados |
| Archivos movidos o renombrados | Ninguno |
| Propuesta J | Pendiente de validación; no vigente |
| Correcciones A–I | Aplicadas según el prompt maestro; no reabiertas |

---

**Fin del documento de continuidad.**

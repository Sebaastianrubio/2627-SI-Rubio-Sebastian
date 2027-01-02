# Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos

> **Estado:** ✅ Materiales y video completos · **Cierre EVA:** domingo **3 de enero de 2027, 23:59** · **Valor:** 10 puntos (PII–APE).
> **Caso de estudio (100 % ficticio):** **Clínica Ambulatoria Amazónica SaludIntegral S.A.** (Puyo, Pastaza, Ecuador — escenario académico).
> **Cubre:** Secciones **1, 2 y 3** de la Guía de Prácticas #01. **No incluye pruebas sobre sistemas**, conforme a la consigna.

---

## 🎥 Video del Avance (5 a 7 minutos)

| Dato | Detalle |
| :--- | :--- |
| **Enlace al video** | 👉 **[Ver grabación de la reunión (OneDrive / Stream)](https://ueaeduec-my.sharepoint.com/:v:/r/personal/as_rubiof_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fas_rubiof_uea_edu_ec%2FDocuments%2FGrabaciones%2FSEGURIDAD%20INFORMATICS%20avance1-20270102_014917-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQqpjRab1aJKQbrMfN4vQyjAEgUDSxjHkIq2fn2dZVzKkDpVGg)** *(con permiso de visualización para el docente)* |
| **Duración estimada del guion** | ~5 min 50 s *(rango exigido: 5:00 a 7:00 minutos)* |
| **Qué explica** | El caso (*SaludIntegral S.A.*, láminas 2–6), un riesgo prioritario (`R-01` ransomware, `NR = 20`, lámina 8) y su tratamiento (`respaldo 3-2-1 + EDR`, lámina 9) |

> ⚠️ **Antes de enviar en el EVA:** abre el enlace del video en una ventana de incógnito y confirma que el docente tiene permiso de visualización. No es necesario subir el MP4 a GitHub.

---

## 1. Índice de Materiales

| Carpeta | Archivo | Descripción |
| :--- | :--- | :--- |
| 📄 `documento/` | [`INFORME_AVANCE_01_UEA.pdf`](./documento/INFORME_AVANCE_01_UEA.pdf) · [`.md`](./documento/INFORME_AVANCE_01_UEA.md) | Informe formal en formato UEA (introducción con citas APA 7, objetivos, desarrollo, resultados, conclusiones parciales, bibliografía y anexos). |
| 📊 `presentacion/` | [`DIAPOSITIVAS_AVANCE_01.pdf`](./presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [`.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) | 10 diapositivas del avance en formato 16:9 (PDF listo para exponer y fuente Marp editable). |
| 🎬 `guion-video/` | [`GUION_EXPOSICION_AVANCE_01.md`](./guion-video/GUION_EXPOSICION_AVANCE_01.md) | Guion cronometrado lámina por lámina (~5 min 50 s, ~760 palabras). |
| 🔎 `evidencias/` | [`01_contexto_organizacional.md`](./evidencias/01_contexto_organizacional.md) | Ficha de contexto general de la organización ficticia (Guía §1.2). |
| 🗂️ `evidencias/` | [`02_inventario_y_clasificacion_activos_cid.md`](./evidencias/02_inventario_y_clasificacion_activos_cid.md) | **15 activos** en las 9 categorías, clasificados por Confidencialidad, Integridad y Disponibilidad (Guía §1.3–1.4). |
| 🗺️ `evidencias/` | [`03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) · [`.drawio`](./evidencias/diagrama_entorno_inicial_saludintegral.drawio) | Diagrama general inicial (Mermaid y Draw.io editable) con leyenda de procedencia y brechas (Guía §1.5). |
| 🛡️ `evidencias/` | [`04_tablas_controles_y_matriz_riesgos.md`](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | Fundamentos, controles ISO/IEC 27001/27002, NIST CSF 2.0 y CIS v8, **matriz de riesgos 5×5 (14 escenarios)**, mapa de calor y priorización justificada (Guía §2 y §3). |
| 🏷️ `evidencias/` | [`05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md) | Registro transparente de procedencia de datos (`🟢`, `🟣`, `⚪`) y reglas de plausibilidad. |

---

## 2. Cumplimiento de la Rúbrica del EVA (10 puntos)

| Criterio | Pts | Dónde se cumple | Estado |
| :--- | :-: | :--- | :---: |
| **Organización, activos y diagrama inicial** | 2 | [Evidencia 01](./evidencias/01_contexto_organizacional.md), 15 activos CID en [Evidencia 02](./evidencias/02_inventario_y_clasificacion_activos_cid.md), diagrama en [Evidencia 03](./evidencias/03_diagrama_general_entorno_inicial.md) y `.drawio` | ✅ |
| **Fundamentos, estándares y controles** | 1 | 8 fundamentos, ISO/IEC 27001/27002:2022, NIST CSF 2.0, CIS v8 IG1 y justificación de controles en [Evidencia 04 (Parte 1)](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | ✅ |
| **Matriz y priorización de riesgos** | 3 | 11 amenazas, 7 atacantes, matriz 5×5 (14 riesgos), mapa de calor y priorización por horizontes en [Evidencia 04 (Parte 2)](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | ✅ |
| **Informe y evidencias** | 1 | [Informe PDF](./documento/INFORME_AVANCE_01_UEA.pdf) estructurado con referencias APA 7, resultados, conclusiones y evidencias legibles | ✅ |
| **Diapositivas y guion** | 1 | [Diapositivas PDF](./presentacion/DIAPOSITIVAS_AVANCE_01.pdf) (10 láminas) y [Guion cronometrado](./guion-video/GUION_EXPOSICION_AVANCE_01.md) | ✅ |
| **Video grabado (5–7 min)** | 1 | [Grabación en OneDrive / Stream](https://ueaeduec-my.sharepoint.com/:v:/r/personal/as_rubiof_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fas_rubiof_uea_edu_ec%2FDocuments%2FGrabaciones%2FSEGURIDAD%20INFORMATICS%20avance1-20270102_014917-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQqpjRab1aJKQbrMfN4vQyjAEgUDSxjHkIq2fn2dZVzKkDpVGg); explica el caso, `R-01` y su tratamiento | ✅ |
| **Repositorio y organización** | 1 | Estructura `documento/`, `presentacion/`, `guion-video/`, `evidencias/` y este README | ⏳ *Hacer push y verificar acceso público* |

---

## 3. Convención de Datos

| Etiqueta | Significado |
| :---: | :--- |
| 🟢 | **Público verificado:** estándares oficiales y normativa citable (ISO/IEC 27001/27002, NIST CSF 2.0, CIS v8, LOPDP). |
| 🟣 | **Generado:** datos ficticios y verosímiles de *SaludIntegral S.A.* (no representa ninguna clínica ni red real). |
| ⚪ | **Juicio del analista:** valoración CID, probabilidad, impacto, nivel de riesgo y priorización. |

---

## 4. Lista Final Antes de Entregar en el EVA

- [x] Grabé el video de **5 a 7 minutos** explicando el caso, el riesgo prioritario `R-01` y su tratamiento.
- [x] Subí el video a Teams/OneDrive con permiso de visualización para el docente y pegué el enlace arriba.
- [ ] Hice `git push origin main` y verifiqué en ventana de incógnito que el repositorio público abre sin iniciar sesión.
- [ ] Pegué en el campo **Texto en línea** del EVA el enlace directo a esta carpeta:
  `https://github.com/Sebaastianrubio/2627-SI-Rubio-Sebastian/tree/main/entregas/entrega-01-fundamentos-y-riesgos`
- [ ] Guardé y confirmé la entrega en el EVA (sin adjuntar archivos).

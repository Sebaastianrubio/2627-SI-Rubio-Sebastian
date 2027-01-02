# INFORME DE PRÁCTICA — AVANCE 01 (SECCIONES 1, 2 Y 3)

**Universidad Estatal Amazónica (UEA)**
**Carrera:** Ingeniería en Telecomunicaciones e Informática
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)
**Componente:** Práctico - Experimental (Entrega 01 — Semana 4)
**Estudiante:** Rubio Sebastián
**Organización (Caso Ficticio):** Clínica Ambulatoria Amazónica SaludIntegral S.A.
**Fecha:** Diciembre 2026

---

## 1. Introducción

La protección de los activos de información en organizaciones de salud de pequeña y mediana escala constituye un desafío crítico debido a la alta sensibilidad de las historias clínicas y a la dependencia operativa de sistemas digitales (ISO, 2022). En el Ecuador, la entrada en vigencia de la Ley Orgánica de Protección de Datos Personales (LOPDP, 2021) clasifica los datos relativos a la salud como categoría especial, exigiendo medidas técnicas y organizativas proporcionales al riesgo para evitar accesos no autorizados, alteraciones o pérdida de disponibilidad.

De acuerdo con el *Cybersecurity Framework (CSF) 2.0* del National Institute of Standards and Technology (NIST, 2024), una gestión efectiva comienza por gobernar e identificar los activos críticos antes de implementar controles de protección, detección y recuperación. Asimismo, el estándar ISO/IEC 27002:2022 establece un catálogo de controles físicos, lógicos y organizativos que permiten cerrar brechas comunes en entornos PYME, como la ausencia de segmentación de red, la falta de autenticación multifactor (MFA) y la gestión deficiente de copias de seguridad (Center for Internet Security [CIS], 2021).

El presente informe documenta el **Avance 01** de la Guía de Prácticas #01 sobre un escenario organizacional **100 % ficticio y controlado**: la **Clínica Ambulatoria Amazónica SaludIntegral S.A.**, abarcando la caracterización de activos y su valoración CID (Sección 1), la vinculación con fundamentos y estándares internacionales (Sección 2) y la matriz de riesgos 5×5 con priorización justificada (Sección 3). Conforme a la consigna académica, en esta etapa no se ejecutan pruebas invasivas ni escaneos sobre sistemas reales.

---

## 2. Objetivos

### 2.1 Objetivo General
Analizar el entorno organizacional ficticio de la *Clínica Ambulatoria Amazónica SaludIntegral S.A.* para identificar sus activos críticos, vincular controles basados en estándares internacionales y priorizar los riesgos de seguridad informática mediante una matriz 5×5.

### 2.2 Objetivos Específicos
1. Caracterizar la organización, inventariar 15 activos en las 9 categorías de la guía, valorarlos según confidencialidad, integridad y disponibilidad (CID) y representar la topología inicial.
2. Aplicar los 8 fundamentos de seguridad informática al caso y alinear controles físicos y lógicos con ISO/IEC 27001/27002:2022, NIST CSF 2.0 y CIS Controls v8 IG1.
3. Evaluar 14 escenarios de riesgo mediante una matriz 5×5 y definir una hoja de ruta de tratamiento justificada por horizontes de tiempo.

---

## 3. Desarrollo (Escenario, Procedimiento y Etiquetado de Datos)

### 3.1 Escenario de Trabajo
El análisis se desarrolló en modalidad de **práctica experimental de escritorio** sobre un caso ficticio diseñado para reflejar las condiciones reales de una clínica ambulatoria privada mediana en la región amazónica ecuatoriana (~45 colaboradores, ~1,200 pacientes mensuales y 1 técnico de TI).

### 3.2 Convención de Procedencia de Datos
Para garantizar transparencia metodológica, cada dato se etiqueta según su origen:
- 🟢 **Público verificado:** Estándares y normativa oficial citable (ISO/IEC 27001/27002, NIST CSF 2.0, CIS v8, LOPDP).
- 🟣 **Generado:** Información ficticia y verosímil de *SaludIntegral S.A.* (activos, topología, usuarios).
- ⚪ **Juicio del analista:** Valoración CID, probabilidad, impacto, nivel de riesgo y priorización.

### 3.3 Procedimiento Aplicado
1. **Levantamiento de contexto y activos:** Se definió la ficha organizacional (`Evidencia 01`), se inventariaron 15 activos (`Evidencia 02`) y se elaboró el diagrama inicial en Mermaid y Draw.io (`Evidencia 03`).
2. **Alineación normativa:** Se aplicaron los 8 pilares de seguridad y se mapearon controles verificables de ISO/IEC 27002:2022, NIST CSF 2.0 y CIS v8 IG1 (`Evidencia 04`, Parte 1).
3. **Evaluación de riesgos:** Se analizaron 11 categorías de amenazas y 7 perfiles de atacantes, construyendo la matriz 5×5 y su mapa de calor (`Evidencia 04`, Parte 2).

---

## 4. Resultados Parciales

### 4.1 Sección 1: Entorno Organizacional, Activos CID y Diagrama Inicial
*SaludIntegral S.A.* opera 6 áreas con 1 servidor local (`PostgreSQL` + ERP), un portal web en VPS externo, correo en la nube y una red plana `192.168.10.0/24` sin VLANs ni firewall dedicado. Del inventario de **15 activos**:
- **7 activos (46.7 %)** resultaron 🔴 **Críticos** (`8–9` puntos CID): `ACT-01` (BD Clínica), `ACT-02` (BD Facturación), `ACT-03` (Historias Clínicas), `ACT-04` (Servidor Principal), `ACT-05` (Portal Web), `ACT-06` (Autenticación) y `ACT-07` (Nómina y SRI).
- **6 activos (40.0 %)** resultaron 🟠 **Altos** (`6–7` puntos): redes LAN/Wi-Fi, estaciones médicas/administrativas, correo nube y tablets.
- **2 activos (13.3 %)** resultaron 🟡 **Medios** (`4–5` puntos): impresoras y respaldo manual USB.

*(Detalle completo en [`01_contexto_organizacional.md`](../evidencias/01_contexto_organizacional.md), [`02_inventario_y_clasificacion_activos_cid.md`](../evidencias/02_inventario_y_clasificacion_activos_cid.md) y [`03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md)).*

### 4.2 Sección 2: Fundamentos, Estándares y Controles
Se aplicaron los 8 conceptos (Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización, Trazabilidad, No repudio y Continuidad) y se seleccionaron 10 medidas físicas y lógicas ajustadas a presupuesto PYME, vinculadas a ISO/IEC 27002:2022 (`5.15`, `5.17`, `8.2`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`), NIST CSF 2.0 y CIS v8 IG1. Se priorizaron controles de alto impacto y bajo costo: respaldos 3-2-1 offline, MFA obligatorio, cuentas nominales y segmentación VLAN para invitados (`Evidencia 04`, Parte 1).

### 4.3 Sección 3: Matriz de Riesgos 5×5 y Priorización
Se evaluaron **14 escenarios de riesgo (`R-01` a `R-14`)**:
- **4 riesgos 🔴 Críticos (`16–25`):** `R-01` Ransomware sobre `ACT-01` (`NR = 20`), `R-02` Phishing/robo de credenciales en `ACT-06` (`NR = 20`), `R-03` Ataque web en `ACT-05` (`NR = 16`) y `R-04` Acceso lateral desde Wi-Fi de pacientes en `ACT-09` (`NR = 16`).
- **6 riesgos 🟠 Altos (`10–15`):** `R-05` a `R-10` (`NR` entre `12` y `15`).
- **3 riesgos 🟡 Moderados (`5–9`):** `R-11` a `R-13`.
- **1 riesgo 🟢 Bajo (`1–4`):** `R-14`.

La hoja de ruta prioriza **6 acciones inmediatas (`0–30 días`)**, encabezadas por `R-01` (respaldo 3-2-1 offline/inmutable + EDR) y `R-02` (MFA obligatorio), seguidas de consolidación técnica (`1–3 meses`) y mejora continua (`3–6 meses`).

---

## 5. Conclusiones Parciales

1. La clasificación CID evidencia que casi la mitad de los activos (**46.7 %**) son críticos, concentrando el riesgo en las bases de datos clínicas, el servidor único y el portal web expuesto.
2. Las brechas más severas no requieren inversiones empresariales costosas para su mitigación inicial: implementar respaldos 3-2-1 desconectados, activar MFA, eliminar cuentas compartidas y aislar la red Wi-Fi de pacientes mediante VLAN reduce drásticamente los 4 riesgos críticos identificados.
3. Esta línea base documental deja preparado el escenario para la **Entrega 02**, donde se evaluará la superficie de ataque web de `ACT-05` en un entorno controlado.

---

## 6. Bibliografía (Norma APA 7ma. Edición)

- Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales (LOPDP)*. Registro Oficial Suplemento 459.
- Center for Internet Security. (2021). *CIS Critical Security Controls Version 8*. https://www.cisecurity.org/controls/v8
- International Organization for Standardization. (2022). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO.
- International Organization for Standardization. (2022). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. ISO.
- National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29

---

## 7. Anexos (Evidencias del Avance 01)

- **Anexo A:** [Contexto organizacional (`01_contexto_organizacional.md`)](../evidencias/01_contexto_organizacional.md)
- **Anexo B:** [Inventario y clasificación CID (`02_inventario_y_clasificacion_activos_cid.md`)](../evidencias/02_inventario_y_clasificacion_activos_cid.md)
- **Anexo C:** [Diagrama general del entorno inicial (`03_diagrama_general_entorno_inicial.md`)](../evidencias/03_diagrama_general_entorno_inicial.md) y [archivo editable `.drawio`](../evidencias/diagrama_entorno_inicial_saludintegral.drawio)
- **Anexo D:** [Controles ISO/NIST/CIS y Matriz de riesgos 5×5 (`04_tablas_controles_y_matriz_riesgos.md`)](../evidencias/04_tablas_controles_y_matriz_riesgos.md)
- **Anexo E:** [Registro de procedencia de datos (`05_registro_procedencia_datos.md`)](../evidencias/05_registro_procedencia_datos.md)
- **Anexo F:** [Video de exposición — Entrega 01 (OneDrive / Stream)](https://ueaeduec-my.sharepoint.com/:v:/r/personal/as_rubiof_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fas_rubiof_uea_edu_ec%2FDocuments%2FGrabaciones%2FSEGURIDAD%20INFORMATICS%20avance1-20270102_014917-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQqpjRab1aJKQbrMfN4vQyjAEgUDSxjHkIq2fn2dZVzKkDpVGg)

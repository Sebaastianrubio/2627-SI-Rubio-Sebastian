---
marp: true
theme: default
paginate: true
size: 16:9
---

# Seguridad Informática (`UEA-L-UFPTI-015`)
## Entrega 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) — Ing. en Telecomunicaciones e Informática |
| **Organización (Caso Ficticio)** | Clínica Ambulatoria Amazónica *SaludIntegral S.A.* (Puyo, Ecuador) |
| **Alcance del Avance** | Secciones 1, 2 y 3 de la Guía de Prácticas #01 *(sin pruebas sobre sistemas)* |
| **Estudiante** | Rubio Sebastián |
| **Marco Normativo** | ISO/IEC 27001/27002:2022 · NIST CSF 2.0 · CIS Controls v8 · LOPDP Ecuador |
| **Video de Exposición** | [Ver grabación en OneDrive / Stream (Entrega 01)](https://ueaeduec-my.sharepoint.com/:v:/r/personal/as_rubiof_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fas_rubiof_uea_edu_ec%2FDocuments%2FGrabaciones%2FSEGURIDAD%20INFORMATICS%20avance1-20270102_014917-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQqpjRab1aJKQbrMfN4vQyjAEgUDSxjHkIq2fn2dZVzKkDpVGg) |

---

## 1. Contexto Organizacional y Procedencia de Datos

| Dimensión | Descripción del Caso Ficticio (`🟣`) |
| :--- | :--- |
| **Actividad y Escala** | Clínica ambulatoria privada (consulta, laboratorio y farmacia): **45 colaboradores**, **6 áreas**, **1 técnico TI** y **~1,200 pacientes/mes**. |
| **Sistemas Principales** | ERP clínico + `PostgreSQL` on-premise (`ACT-01`/`02`), portal web de citas en VPS (`ACT-05`) y correo en la nube (`ACT-12`). |
| **Protección Requerida** | Datos de salud clasificados como categoría especial, exigiendo confidencialidad e integridad estrictas (Asamblea Nacional del Ecuador, 2021). |
| **Brechas Iniciales (`⚪`)** | Red plana `192.168.10.0/24` sin VLANs, Wi-Fi de pacientes compartida, sin MFA ni firewall UTM, respaldo manual en USB conectado. |

| Etiqueta | Significado | Uso en esta Presentación |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Estándares oficiales y normativa citable (ISO, NIST, CIS, LOPDP). |
| 🟣 | **Generado** | Datos 100 % ficticios y verosímiles de *SaludIntegral S.A.* |
| ⚪ | **Juicio del analista** | Valoración CID, probabilidad, impacto y priorización de riesgos. |

---

## 2. Inventario y Clasificación CID (15 Activos en 9 Categorías)

| Nivel CID | Rango | Cantidad | % | Activos Representativos |
| :-: | :-: | :-: | :-: | :--- |
| 🔴 **Crítico** | 8–9 | **7** | **46.7 %** | `ACT-01` BD Clínica, `ACT-02` BD Facturación, `ACT-03` Historias Clínicas, `ACT-04` Servidor, `ACT-05` Portal Web, `ACT-06` Auth, `ACT-07` Nómina |
| 🟠 **Alto** | 6–7 | **6** | **40.0 %** | `ACT-08` Red LAN, `ACT-09` Wi-Fi, `ACT-10` PCs Médicas (14), `ACT-11` PCs Caja (6), `ACT-12` Correo Nube, `ACT-13` Tablets (4) |
| 🟡 **Medio** | 4–5 | **2** | **13.3 %** | `ACT-14` Impresoras/Escáneres (3), `ACT-15` Respaldo manual en disco USB |
| 🟢 **Bajo** | 3 | **0** | **0.0 %** | — |

| Conclusión de Valoración CID (`⚪`) | Referencia Normativa (`🟢`) |
| :--- | :--- |
| Casi la mitad de los activos (**46.7 %**) son críticos por concentrar datos sensibles de salud y sostener la continuidad clínica. | La identificación y clasificación de activos según su criticidad responde al principio de inventario y gobierno de riesgos (ISO, 2022; NIST, 2024). |

---

## 3. Entorno Tecnológico Inicial y Brechas por Capa

> *Modelo académico ficticio, no representa una red real (`🟣`).*

| Capa / Zona | Estado Actual Existente (`🟣`) | Controles Faltantes Críticos (`⚪`) |
| :--- | :--- | :--- |
| **Perímetro** | Router ISP fibra óptica 100 Mbps con NAT básico | **Sin** firewall UTM/NGFW dedicado, **sin** IPS ni VPN |
| **Red LAN (`ACT-08`)** | Switch no administrable 24 puertos (`192.168.10.0/24`) | **Sin** VLANs de segmentación, **sin** Port-Security (802.1X) |
| **Red Wi-Fi (`ACT-09`)** | 2 APs WPA2 para personal y pacientes en misma subred | **Sin** aislamiento de invitados (acceso lateral al servidor) |
| **Núcleo (`ACT-04/01`)** | Servidor local ERP + PostgreSQL + disco USB semanal | **Sin** EDR, **sin** cifrado en reposo, **sin** respaldo 3-2-1 offline |
| **Externo (`ACT-05/12`)** | Portal web de citas en VPS (HTTPS) y correo en nube | **Sin** WAF ni auditoría OWASP; correo **sin** MFA ni DMARC |

---

## 4. Fundamentos de Seguridad Aplicados (8 Pilares)

| Pilar | Aplicación Concreta en *SaludIntegral S.A.* (`🟣⚪`) | Activos Clave |
| :--- | :--- | :--- |
| **Confidencialidad** | Acceso restringido a historias clínicas y resultados de laboratorio solo al personal tratante y paciente. | `ACT-01`, `ACT-03` |
| **Integridad** | Protección contra alteración indebida de diagnósticos, recetas médicas y registros contables. | `ACT-01`, `ACT-02` |
| **Disponibilidad** | Operación continua del ERP y portal de citas durante la jornada médica sin interrupciones. | `ACT-04`, `ACT-05` |
| **Autenticación** | Verificación robusta mediante credenciales únicas y MFA en correo y accesos administrativos. | `ACT-06`, `ACT-12` |
| **Autorización** | Mínimo privilegio por rol: médicos editan HCE; recepción agenda; farmacia despacha recetas. | `ACT-06`, `ACT-11` |
| **Trazabilidad** | Registro de auditoría (logs) de consultas, modificaciones clínicas y facturación por 90 días. | `ACT-01`, `ACT-02` |
| **No repudio** | Eliminación de cuentas genéricas compartidas en caja/recepción mediante cuentas nominales. | `ACT-11`, `ACT-02` |
| **Continuidad** | Estrategia de respaldo 3-2-1 y recuperación ante incidentes en menos de 4 horas. | `ACT-04`, `ACT-15` |

---

## 5. Alineación con Estándares Internacionales (`🟢`)

| Estándar / Marco | Cláusulas o Controles Aplicados | Aporte al Caso PYME (*SaludIntegral S.A.*) |
| :--- | :--- | :--- |
| **ISO/IEC 27001:2022** *(ISO, 2022a)* | Cláusula `4` (Contexto), Cl. `6.1.2` (Evaluación de riesgos), Cl. `8.2–8.3` (Tratamiento). | Estructura formal del análisis de contexto, matriz de riesgos y plan de tratamiento. |
| **ISO/IEC 27002:2022** *(ISO, 2022b)* | `5.15` Acceso, `8.5` Autenticación segura, `8.7` Antimalware, `8.13` Respaldos, `8.15` Logs, `8.22` Segregación de redes, `8.24` Criptografía. | Selección directa de 10 controles físicos y lógicos verificables para cerrar brechas. |
| **NIST CSF 2.0** *(NIST, 2024)* | Funciones `GV`, `ID.AM`, `PR.AA`, `PR.DS`, `PR.PS`, `DE.CM`, `RC.RP`. | Equilibrio entre gobernanza, protección preventiva, monitoreo y recuperación. |
| **CIS Controls v8 IG1** *(CIS, 2021)* | `CIS 1` (Activos), `CIS 5–6` (Cuentas/MFA), `CIS 10` (Malware), `CIS 11` (Backups). | Priorización de higiene cibernética de bajo costo y alto impacto para PYMEs. |

---

## 6. Matriz de Riesgos 5×5 (14 Escenarios) y Mapa de Calor

| Nivel | Rango (`P×I`) | Cant. | Escenarios de Riesgo Identificados (`R-01` a `R-14`) |
| :-: | :-: | :-: | :--- |
| 🔴 **Crítico** | `16–25` | **4** | `R-01` Ransomware (**20**), `R-02` Phishing/Credenciales (**20**), `R-03` Ataque Web (**16**), `R-04` Wi-Fi Invitados (**16**) |
| 🟠 **Alto** | `10–15` | **6** | `R-05` Servidor (15), `R-06` Facturación (12), `R-07` Fuga HCE (12), `R-08` Malware PCs (12), `R-09` LAN (12), `R-10` Tablets (12) |
| 🟡 **Moderado** | `5–9` | **3** | `R-11` Correo BEC (9), `R-12` Falla Restore (9), `R-13` Errores Caja (6) |
| 🟢 **Bajo** | `1–4` | **1** | `R-14` Impresoras compartidas sin retención por PIN (4) |

| Probabilidad \ Impacto | 1 (Mínimo) | 2 (Menor) | 3 (Moderado) | 4 (Mayor) | 5 (Catastrófico) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **4 (Probable)** | — | — | `R-08` (12) | `R-03`, `R-04` (16) | **`R-01`, `R-02` (20)** |
| **3 (Posible)** | — | `R-13` (6) | `R-11`, `R-12` (9) | `R-06`, `R-07`, `R-09`, `R-10` (12) | `R-05` (15) |
| **2 (Improbable)** | — | `R-14` (4) | — | — | — |

---

## 7. Riesgo Prioritario: `R-01` (Ransomware sobre `ACT-01`)

| Atributo de Evaluación | Detalle Técnico del Riesgo `R-01` (`🟣⚪`) |
| :--- | :--- |
| **Activo Afectado** | `ACT-01` Base de datos clínica e historias médicas (`PostgreSQL`, **CID = 9 🔴 Crítico**). |
| **Amenaza y Vector** | Cifrado malicioso (ransomware) propagado desde estaciones médicas/recepción o correo sin MFA. |
| **Vulnerabilidad Crítica** | Respaldo semanal manual en disco USB conectado permanentemente al servidor + ausencia de EDR. |
| **Probabilidad (`P = 4`)** | Alta exposición por cuentas con administrador local (`ACT-10`) y correo sin MFA ni DMARC (`ACT-12`). |
| **Impacto (`I = 5`)** | Paralización total de la atención clínica, pérdida de trazabilidad médica y sanción legal (Asamblea Nacional del Ecuador, 2021). |
| **Nivel de Riesgo (`NR`)** | **`P × I = 4 × 5 = 20` (🔴 Crítico — Prioridad #1)**. |
| **Justificación de Prioridad** | Al permanecer el disco USB conectado, un ataque cifraría tanto la base de datos activa como la única copia de respaldo. |

---

## 8. Plan de Tratamiento y Hoja de Ruta por Horizontes

| Horizonte | Riesgos | Medidas de Tratamiento Concretas | Estándar (`ISO / NIST / CIS`) |
| :--- | :--- | :--- | :--- |
| **0–30 días** *(Inmediato)* | **`R-01`** *(Prioritario)* | Implementar **respaldo 3-2-1** diario (copia local, copia **offline/inmutable** y copia cifrada en nube) + **EDR gestionado**. | ISO `8.13`, `8.7` · NIST `PR.DS-11` · CIS `11`, `10` |
| **0–30 días** *(Inmediato)* | `R-02`, `R-04`, `R-06`, `R-08`, `R-12` | Activar **MFA** obligatorio, aislar Wi-Fi pacientes en **VLAN**, cuentas nominales en caja, retirar admin local y probar *restore*. | ISO `8.5`, `8.22`, `5.15` · NIST `PR.AA-03` · CIS `6`, `5` |
| **1–3 meses** *(Mediano)* | `R-03`, `R-05`, `R-07`, `R-09`, `R-10`, `R-11` | Revisión **OWASP** en portal web (Entrega 02), firewall UTM, cifrado BD/USB, switch administrable, MDM tablets y DMARC. | ISO `8.20`, `8.24`, `8.26` · NIST `PR.PS-02` · CIS `12`, `16` |
| **3–6 meses** *(Continuo)* | `R-13`, `R-14` | Capacitación operativa en caja/recepción y política de escritorio limpio e impresión segura. | ISO `6.3`, `5.10` · NIST `GV.AT-01` |

---

## 9. Conclusiones Parciales

| Dimensión | Conclusión del Avance 01 | Proyección al Siguiente Avance |
| :--- | :--- | :--- |
| **Activos (Sección 1)** | El **46.7 %** de los activos (7 de 15) son críticos por contener datos especiales de salud y sostener la operación diaria. | Proteger prioritariamente `ACT-05` (Portal Web) y `ACT-01` (BD Clínica). |
| **Controles (Sección 2)** | La alineación con ISO 27002, NIST CSF 2.0 y CIS IG1 permite cerrar brechas críticas sin requerir inversiones empresariales fuera de alcance PYME. | Verificar controles de desarrollo seguro en la capa web. |
| **Riesgos (Sección 3)** | Los 4 riesgos críticos (`R-01` a `R-04`) se reducen drásticamente en `0–30 días` con **respaldos 3-2-1 offline, MFA y VLAN de invitados**. | **Entrega 02:** Evaluación controlada de vulnerabilidades web OWASP en `ACT-05`. |
| **Video Exposición** | Grabación disponible con explicación del caso, riesgo prioritario `R-01` y su tratamiento. | [Abrir grabación en OneDrive / Stream](https://ueaeduec-my.sharepoint.com/:v:/r/personal/as_rubiof_uea_edu_ec/_layouts/15/stream.aspx?id=%2Fpersonal%2Fas_rubiof_uea_edu_ec%2FDocuments%2FGrabaciones%2FSEGURIDAD%20INFORMATICS%20avance1-20270102_014917-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&share=cQqpjRab1aJKQbrMfN4vQyjAEgUDSxjHkIq2fn2dZVzKkDpVGg) |

---

## 10. Referencias Bibliográficas (Norma APA 7ma. Edición)

| Cita en Texto | Referencia Completa (APA 7ma. Edición) |
| :--- | :--- |
| *(Asamblea Nacional del Ecuador, 2021)* | Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales (LOPDP)*. Registro Oficial Suplemento 459. |
| *(CIS, 2021)* | Center for Internet Security. (2021). *CIS Critical Security Controls Version 8*. https://www.cisecurity.org/controls/v8 |
| *(ISO, 2022a)* | International Organization for Standardization. (2022). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO. |
| *(ISO, 2022b)* | International Organization for Standardization. (2022). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. ISO. |
| *(NIST, 2024)* | National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29 |

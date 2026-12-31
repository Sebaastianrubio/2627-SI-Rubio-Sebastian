---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section { font-family: 'Segoe UI', Arial, sans-serif; font-size: 22px; }
  h1 { color: #0f4c81; }
  h2 { color: #1b6ca8; border-bottom: 2px solid #e0e6ed; padding-bottom: 6px; }
  table { font-size: 17px; }
---

# Seguridad Informática (`UEA-L-UFPTI-015`)
## Entrega 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos

- **Organización (Caso Ficticio):** Clínica Ambulatoria Amazónica *SaludIntegral S.A.*
- **Alcance:** Secciones 1, 2 y 3 de la Guía de Prácticas #01
- **Estudiante:** Rubio Sebastián · **UEA**

---

## 1. Contexto de la Organización Ficticia

> **Convención de datos:** 🟣 **Generado** (caso 100 % ficticio) · 🟢 **Público** (estándares ISO/NIST/CIS y LOPDP) · ⚪ **Juicio del analista**.

- **Actividad:** Atención médica ambulatoria, laboratorio clínico y farmacia (Puyo, Ecuador — escenario académico).
- **Escala:** 45 colaboradores internos, 6 áreas, 1 técnico de TI y ~1,200 pacientes/mes.
- **Sistemas clave:** ERP clínico + `PostgreSQL` on-premise, portal web de citas (VPS) y correo en la nube.
- **Brechas iniciales:** Red plana sin VLANs, Wi-Fi de pacientes compartida, sin MFA ni firewall UTM, respaldo manual en USB conectado.

---

## 2. Inventario y Clasificación CID (15 Activos)

| Nivel CID | Rango | Cantidad | Activos Representativos |
| :-: | :-: | :-: | :--- |
| 🔴 **Crítico** | 8–9 | **7 (46.7 %)** | `ACT-01` BD Clínica, `ACT-02` BD Facturación, `ACT-03` Historias, `ACT-04` Servidor, `ACT-05` Portal Web, `ACT-06` Auth, `ACT-07` Nómina |
| 🟠 **Alto** | 6–7 | **6 (40.0 %)** | `ACT-08` LAN, `ACT-09` Wi-Fi, `ACT-10/11` PCs, `ACT-12` Correo Nube, `ACT-13` Tablets |
| 🟡 **Medio** | 4–5 | **2 (13.3 %)** | `ACT-14` Impresoras, `ACT-15` Respaldo manual USB |

- **Hallazgo:** El **46.7 %** de los activos son críticos por sensibilidad de datos de salud (LOPDP) y continuidad clínica.

---

## 3. Diagrama General del Entorno Inicial

*Modelo académico ficticio, no representa una red real.*

- **Perímetro:** Router ISP 100 Mbps (NAT básico, **sin Firewall UTM**).
- **LAN (`192.168.10.0/24`):** Switch no administrable 24p (**sin VLANs**).
- **Wi-Fi (`ACT-09`):** Pacientes y tablets médicas en la **misma subred** que el servidor `ACT-04`.
- **Núcleo:** Servidor on-premise (`ACT-01`/`ACT-02`/`ACT-06`) + disco USB semanal conectado (`ACT-15`).
- **Externo:** Portal de citas (`ACT-05`) en VPS sin WAF y correo (`ACT-12`) sin MFA.

---

## 4. Fundamentos Aplicados al Caso (8 Pilares)

| Pilar | Aplicación en *SaludIntegral S.A.* |
| :--- | :--- |
| **Confidencialidad / Autorización** | Acceso por rol: médicos editan HCE; recepción solo agenda citas. |
| **Integridad / No repudio** | Cuentas nominales en caja (`ACT-11`) y control de cambios en `ACT-02`. |
| **Disponibilidad / Continuidad** | Respaldos 3-2-1 para reanudar atención en < 4 horas ante fallo. |
| **Autenticación / Trazabilidad** | MFA en correo/admin (`ACT-06`, `ACT-12`) y logs de acceso por 90 días. |

---

## 5. Estándares y Controles Seleccionados

- **ISO/IEC 27001:2022:** Contexto (Cl. 4), evaluación y tratamiento de riesgos (Cl. 6.1.2, 8.2–8.3).
- **ISO/IEC 27002:2022:** `5.15` Acceso, `8.5` Autenticación segura, `8.7` Antimalware, `8.13` Respaldos, `8.15` Logs, `8.22` Segregación de redes, `8.24` Criptografía.
- **NIST CSF 2.0:** `ID.AM`, `PR.AA`, `PR.DS`, `PR.PS`, `DE.CM`, `RC.RP`.
- **CIS Controls v8 (IG1):** Higiene cibernética básica acorde al presupuesto de una clínica PYME.

---

## 6. Matriz de Riesgos 5×5 (14 Escenarios)

| Nivel | Rango | Cantidad | Riesgos Identificados |
| :-: | :-: | :-: | :--- |
| 🔴 **Crítico** | 16–25 | **4** | `R-01` Ransomware (**20**), `R-02` Phishing/Credenciales (**20**), `R-03` Ataque Web (**16**), `R-04` Acceso Wi-Fi (**16**) |
| 🟠 **Alto** | 10–15 | **6** | `R-05` Servidor (15), `R-06` Facturación (12), `R-07` Fuga HCE (12), `R-08` Malware PCs (12), `R-09` LAN (12), `R-10` Tablets (12) |
| 🟡 **Moderado** | 5–9 | **3** | `R-11` Correo BEC (9), `R-12` Falla Restore (9), `R-13` Errores Caja (6) |
| 🟢 **Bajo** | 1–4 | **1** | `R-14` Impresoras compartidas (4) |

---

## 7. Riesgo Prioritario: `R-01` (Ransomware sobre `ACT-01`)

- **Activo afectado:** `ACT-01` Base de datos clínica e historias médicas (`CID = 9`).
- **Vulnerabilidad:** Respaldo semanal en disco USB conectado permanentemente al servidor + ausencia de EDR.
- **Valoración:** Probabilidad `4` (alta exposición vía correo/PCs sin MFA) × Impacto `5` (paralización total de la clínica y riesgo legal LOPDP) = **`NR = 20` (🔴 Crítico)**.
- **Por qué es prioridad #1:** Un cifrado exitoso afectaría simultáneamente el servidor y el disco USB conectado, dejando a la clínica sin respaldo recuperable.

---

## 8. Plan de Tratamiento y Hoja de Ruta

- **Tratamiento para `R-01` (0–30 días):**
  1. Implementar **respaldos 3-2-1** automatizados diarios (copia local, copia **offline/inmutable** y copia cifrada en nube) — *ISO 8.13 / NIST PR.DS-11*.
  2. Desplegar **EDR/antimalware gestionado** y retirar privilegios de administrador local en estaciones (`R-08`).
- **Horizontes del plan completo:**
  - `0–30 días`: `R-01`, `R-02` (MFA), `R-04` (VLAN Wi-Fi), `R-06` (cuentas nominales), `R-08`, `R-12`.
  - `1–3 meses`: `R-03` (revisión OWASP en Entrega 02), `R-05` (firewall UTM), `R-07`, `R-09`, `R-10`, `R-11`.
  - `3–6 meses`: `R-13`, `R-14`.

---

## 9. Conclusiones Parciales

1. El **46.7 %** de los activos son críticos y requieren protección inmediata sobre datos de salud y continuidad operativa.
2. Los 4 riesgos críticos (`R-01` a `R-04`) se mitigan con controles de alto impacto y costo asumible para una PYME: **respaldo 3-2-1 offline, MFA y segmentación VLAN**.
3. **Siguiente paso (Entrega 02):** Análisis de seguridad web (OWASP) sobre el portal de citas (`ACT-05`) en entorno controlado.

> **Repositorio:** `2627-SI-Rubio-Sebastian/entregas/entrega-01-fundamentos-y-riesgos`

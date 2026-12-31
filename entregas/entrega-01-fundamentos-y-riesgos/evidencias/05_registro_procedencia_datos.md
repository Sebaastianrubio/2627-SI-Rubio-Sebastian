# Evidencia 05: Registro de Procedencia de Datos

Este documento transparenta el origen de cada dato utilizado en la **Entrega 01** de la **Clínica Ambulatoria Amazónica SaludIntegral S.A.**, garantizando rigor académico y cumplimiento ético.

---

## 1. Convención de Etiquetas

| Etiqueta | Significado | Aplicación en este proyecto |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Normativas, estándares y marcos oficiales citables (ISO/IEC 27001, ISO/IEC 27002:2022, NIST CSF 2.0, CIS Controls v8, LOPDP Ecuador). |
| 🟣 | **Generado** | Datos ficticios pero verosímiles de la organización *SaludIntegral S.A.* (infraestructura, activos, cantidad de usuarios, topología). |
| 🟢🟣 | **Mixto** | No aplica en este caso por ser 100 % ficticio en lo organizacional. |
| ⚪ | **Juicio del analista** | Valoración CID (`1–3`), probabilidad (`1–5`), impacto (`1–5`), nivel de riesgo y priorización de controles. |

---

## 2. Datos Públicos Verificados (`🟢`)

| Dato / Marco de Referencia | Fuente Pública | Uso en la Entrega 01 |
| :--- | :--- | :--- |
| Estructura de controles de **ISO/IEC 27002:2022** y cláusulas de **ISO/IEC 27001:2022** | ISO (2022) | Vinculación de activos y controles en Sección 2 (`Evidencia 04`) |
| Funciones y subcategorías del **NIST Cybersecurity Framework (CSF) 2.0** | NIST (2024) | Mapeo de controles preventivos, detectivos y de recuperación (`Evidencia 04`) |
| Controles básicos **CIS Controls v8 (IG1)** | Center for Internet Security (2021) | Selección de controles de bajo costo para PYME (`Evidencia 04`) |
| Principios de protección de datos de salud (categoría especial) | Ley Orgánica de Protección de Datos Personales (LOPDP, Ecuador, 2021) | Justificación de criticidad de historias clínicas (`Evidencia 01` y `02`) |

---

## 3. Datos Generados (`🟣`) y Reglas de Plausibilidad

| Elemento Generado | Valor / Configuración | Razón de Plausibilidad (Coherencia PYME) |
| :--- | :--- | :--- |
| Tamaño de la organización | 45 colaboradores, 6 áreas, 1 técnico de TI | Corresponde a una clínica ambulatoria privada mediana en una ciudad intermedia |
| Red LAN y Wi-Fi | Switch no administrable 24p, red plana `192.168.10.0/24`, Wi-Fi sin VLAN | Escenario frecuente en PYMEs sin inversión previa en arquitectura de seguridad |
| Servidor y BDs | 1 servidor on-premise (`PostgreSQL`) + VPS web externo | Arquitectura realista de bajo costo para operar ERP local y portal de citas |
| Respaldos | Copia manual semanal en disco USB conectado | Brecha clásica en organizaciones sin procedimientos formalizados de continuidad |

### Reglas de generación aplicadas
1. **Ningún dato real o personal:** No se incluyen nombres de personas reales, cédulas, RUC reales, correos reales, contraseñas ni direcciones IP públicas reales.
2. **Coherencia presupuestaria:** Los controles propuestos se ajustan a la capacidad financiera de una clínica de 45 personas (priorizando higiene cibernética, MFA, respaldos 3-2-1 y segmentación VLAN antes que soluciones empresariales costosas).
3. **Sin pruebas invasivas:** No se ejecutaron escaneos ni ataques sobre ningún sistema real o externo.

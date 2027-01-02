# 2627-SI-Rubio-Sebastian

Proyecto de la **Guía de Prácticas #01** de la asignatura **Seguridad Informática (`UEA-L-UFPTI-015`)** — Carrera de Ingeniería en Telecomunicaciones e Informática, Universidad Estatal Amazónica (UEA), desarrollado bajo una metodología incremental de **4 entregas parciales** con memoria persistente en **Graphify**.

---

## Estado Actual del Proyecto

- **Organización / caso de estudio (ficticio):** **Clínica Ambulatoria Amazónica SaludIntegral S.A.** (Puyo, Pastaza, Ecuador — escenario académico ficticio).
- **Guía oficial PDF:** Analizada y almacenada en [`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`](./guia/Guia_Practicas_01_Seguridad_Informatica.pdf).
- **Memoria persistente (`Graphify`):** Configurada e inicializada en `graphify-out/` (reglas en `.agents/rules/graphify.md`, workflow en `.agents/workflows/graphify.md`, wiki en `graphify-out/wiki/` y hooks de Git instalados).
- **Avance actual:** **Entrega 01** (Secciones 1, 2 y 3) completada con materiales y video enlazado en [`entregas/entrega-01-fundamentos-y-riesgos/`](./entregas/entrega-01-fundamentos-y-riesgos/).

---

## Ficha de la Asignatura y Práctica

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad de Organización Curricular** | Profesional |
| **Componente** | Práctico - Experimental (Prácticas Experimentales de Escritorio) |
| **Práctica** | Guía de Prácticas #01 (Duración: 32 horas, Semanas 1–15; entrega final en Semana 16) |
| **Título** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Modalidad** | Individual o grupal (máximo 3 personas) |

---

## Restricciones Éticas, Legales y Académicas

- **Entornos controlados:** Todo análisis, prueba o simulación debe realizarse exclusivamente en **escenarios propios, simulados o académicamente autorizados** (por ejemplo, OWASP Juice Shop, DVWA, WebGoat, Cisco Packet Tracer, GNS3, EVE-NG).
- **Prohibición expresa:** Está terminantemente prohibido realizar escaneos, pruebas de penetración, accesos o intervenciones sobre sistemas reales que no cuenten con autorización expresa.
- **Formato de informe:** Formato oficial UEA para el Componente de Aplicación y Experimentación (*Introducción, Desarrollo, Resultados, Conclusiones, Bibliografía, Anexos*).
- **Citas y referencias:** **Norma APA 7ma. Edición**, utilizando fuentes con no más de **5 años de antigüedad** (salvo excepciones debidamente justificadas).

---

## Hoja de Ruta y Checklist de las 9 Secciones

Las actividades se distribuyen en **4 entregas acumulativas e incrementales**:

### Entrega 01 — Fundamentos y Riesgos (`entregas/entrega-01-fundamentos-y-riesgos/`)
- [x] **Sección 1:** Caracterización del entorno organizacional y activos de información (contexto, 15 activos CID y diagrama general en Mermaid + `.drawio`).
- [x] **Sección 2:** Análisis de fundamentos, modelos y estándares de seguridad informática (8 conceptos, ISO/IEC 27001/27002:2022, NIST CSF 2.0, CIS v8 IG1, 10 medidas).
- [x] **Sección 3:** Gestión del riesgo, amenazas y vulnerabilidades (11 amenazas, 7 atacantes, matriz 5×5 con 14 riesgos, mapa de calor y priorización por horizontes).

### Entrega 02 — Seguridad Web (`entregas/entrega-02-seguridad-web/`)
- [ ] **Sección 4:** Seguridad para sistemas web (escenario web, arquitectura, superficie de ataque, vulnerabilidades OWASP, práctica controlada con Juice Shop/DVWA/WebGoat + OWASP ZAP/Burp Suite Community, controles de desarrollo seguro).

### Entrega 03 — Seguridad en Bases de Datos (`entregas/entrega-03-seguridad-bases-datos/`)
- [ ] **Sección 5:** Seguridad en bases de datos (definición de BD, activos/riesgos, control de acceso y mínimo privilegio, controles en MySQL/PostgreSQL/MariaDB/SQLite/phpMyAdmin, prevención de SQL Injection, controles avanzados).

### Entrega 04 — Redes LAN/Wi-Fi y Propuesta Final (`entregas/entrega-04-redes-y-propuesta-final/`)
- [ ] **Sección 6:** Seguridad en redes LAN e inalámbricas (topología en Packet Tracer/GNS3/EVE-NG/Draw.io, amenazas LAN, controles VLAN/ACL/hardening, red Wi-Fi segura WPA2/WPA3, comparación insegura vs. segura).
- [ ] **Sección 7:** Análisis de tráfico, monitoreo y evidencias técnicas (captura con Wireshark/simulador de ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP; interpretación y logs/Wazuh).
- [ ] **Sección 8:** Propuesta integral de seguridad informática (integración de inventario, riesgos, controles por capa, políticas, respaldo, plan básico de respuesta ante incidentes y diagrama final).
- [ ] **Sección 9:** Presentación final del proyecto (informe final UEA, video/exposición virtual de 10 a 15 minutos y anexos completos).

---

## Herramientas Recomendadas en la Guía

- **Diagramación y presentación:** Draw.io, Lucidchart, Microsoft Visio, PowerPoint, Canva.
- **Redes y tráfico:** Cisco Packet Tracer, GNS3, EVE-NG, Wireshark.
- **Seguridad Web (entorno controlado):** OWASP ZAP, Burp Suite Community, OWASP Juice Shop, DVWA, WebGoat, herramientas del navegador.
- **Bases de Datos:** MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin.
- **Monitoreo y auditoría:** Wazuh, Kali Linux, registros del sistema operativo / servidor web / BD.

---

## Estructura del Repositorio

```text
2627-SI-Rubio-Sebastian/
├── .agents/
│   ├── rules/graphify.md                           # Regla activa para consultar memoria
│   └── workflows/graphify.md                       # Flujo /graphify
├── .gitattributes                                  # Merge driver para graph.json
├── .gitignore
├── README.md                                       # Análisis de la guía y hoja de ruta
├── guia/
│   ├── Guia_Practicas_01_Seguridad_Informatica.pdf # Guía oficial UEA
│   ├── INSTRUCCIONES_BASE_ESTUDIANTES.md           # Instructivo de configuración base
│   └── INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md     # Instructivo para Entrega 01
├── entregas/
│   ├── README.md                                   # Metodología incremental
│   ├── entrega-01-fundamentos-y-riesgos/           # Secciones 1, 2 y 3
│   ├── entrega-02-seguridad-web/                   # Acumulado + Sección 4
│   ├── entrega-03-seguridad-bases-datos/           # Acumulado + Sección 5
│   └── entrega-04-redes-y-propuesta-final/         # Acumulado + Secciones 6, 7, 8 y 9
└── graphify-out/                                   # Grafo de conocimiento y wiki
```

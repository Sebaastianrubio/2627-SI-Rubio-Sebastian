# Evidencia 02: Inventario y Clasificación de Activos de Información (CID)

> **Escala de valoración CID (`⚪` juicio del analista):** Cada dimensión (**C**onfidencialidad, **I**ntegridad, **D**isponibilidad) se evalúa de `1` (bajo) a `3` (alto).
> **Total = C + I + D** (`3–9`): 🔴 **Crítico** (`8–9`) · 🟠 **Alto** (`6–7`) · 🟡 **Medio** (`4–5`) · 🟢 **Bajo** (`3`).

---

## 1. Inventario de Activos (15 Activos en las 9 Categorías de la Guía §1.3–1.4)

| ID | Categoría | Activo | Propietario | C | I | D | Total | Criticidad | Justificación | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :---: |
| **ACT-01** | Bases de datos | Base de datos clínica e historias médicas (`PostgreSQL` on-premise) | Dir. Médica | 3 | 3 | 3 | **9** | 🔴 Crítico | Contiene datos sensibles de salud y sostiene la atención médica diaria | 🟣⚪ |
| **ACT-02** | Bases de datos | Base de datos de facturación y contabilidad | Administración y Facturación | 3 | 3 | 3 | **9** | 🔴 Crítico | Sustenta la operación financiera, cobros y emisión de comprobantes | 🟣⚪ |
| **ACT-03** | Información sensible | Historias clínicas digitales, diagnósticos y resultados de laboratorio | Dir. Médica | 3 | 3 | 2 | **8** | 🔴 Crítico | Datos personales de categoría especial cuya fuga o alteración genera daño grave | 🟣⚪ |
| **ACT-04** | Servidores | Servidor principal on-premise (ERP clínico y archivos compartidos) | Soporte TI | 3 | 3 | 3 | **9** | 🔴 Crítico | Aloja los sistemas centrales y las bases de datos de la clínica | 🟣⚪ |
| **ACT-05** | Aplicaciones web | Portal web de agendamiento de citas y consulta de resultados (VPS) | Soporte TI | 3 | 2 | 3 | **8** | 🔴 Crítico | Expuesto a Internet; punto de entrada para pacientes y superficie de ataque web | 🟣⚪ |
| **ACT-06** | Sistemas de autenticación | Directorio local de usuarios y credenciales del sistema clínico y portal | Soporte TI | 3 | 3 | 2 | **8** | 🔴 Crítico | Controla el acceso lógico; su compromiso permite suplantación y escalada | 🟣⚪ |
| **ACT-07** | Información sensible | Registros de nómina, RUC, comprobantes SRI y datos de empleados | Administración y Facturación | 3 | 3 | 2 | **8** | 🔴 Crítico | Incluye datos financieros, tributarios y personales del personal interno | 🟣⚪ |
| **ACT-08** | Redes LAN/Wi-Fi | Red LAN cableada (switch no administrable 24 puertos y cableado) | Soporte TI | 2 | 2 | 3 | **7** | 🟠 Alto | Interconecta todas las áreas con el servidor central durante la jornada | 🟣⚪ |
| **ACT-09** | Redes LAN/Wi-Fi | Red inalámbrica Wi-Fi (2 APs compartidos sin VLANs) | Soporte TI | 3 | 2 | 2 | **7** | 🟠 Alto | Permite acceso inalámbrico interno y de pacientes sin aislamiento lógico | 🟣⚪ |
| **ACT-10** | Equipos informáticos | Estaciones de trabajo de Consulta Externa y Laboratorio (14 PCs) | Consulta Externa / Lab | 2 | 2 | 3 | **7** | 🟠 Alto | Terminales donde se registran diagnósticos y resultados en tiempo real | 🟣⚪ |
| **ACT-11** | Equipos informáticos | Estaciones de Recepción, Caja y Farmacia (6 PCs) | Administración y Facturación | 2 | 3 | 2 | **7** | 🟠 Alto | Procesan cobros, entrega de medicamentos y registro de pacientes | 🟣⚪ |
| **ACT-12** | Servicios en la nube | Correo electrónico corporativo y almacenamiento en la nube (plan PYME) | Administración | 2 | 2 | 3 | **7** | 🟠 Alto | Canal principal de comunicación con proveedores, aseguradoras y pacientes | 🟣⚪ |
| **ACT-13** | Dispositivos móviles | Tablets médicas de ronda y teléfonos de coordinación (4 dispositivos) | Dir. Médica | 2 | 2 | 2 | **6** | 🟠 Alto | Portan información clínica temporal y acceso al correo corporativo | 🟣⚪ |
| **ACT-14** | Equipos informáticos | Impresoras multifunción en red y escáneres de documentos (3 equipos) | Administración | 2 | 1 | 2 | **5** | 🟡 Medio | Procesan recetas y resultados impresos con riesgo moderado de exposición | 🟣⚪ |
| **ACT-15** | Servicios en la nube | Respaldo manual semanal en disco externo USB y carpeta compartida | Soporte TI | 2 | 2 | 1 | **5** | 🟡 Medio | Única copia de recuperación actual; disponibilidad limitada por ser manual | 🟣⚪ |

---

## 2. Resumen Estadístico por Criticidad

| Nivel de Criticidad | Rango CID | Cantidad de Activos | Porcentaje |
| :--- | :---: | :---: | :---: |
| 🔴 **Crítico** | 8–9 | 7 | 46.7 % |
| 🟠 **Alto** | 6–7 | 6 | 40.0 % |
| 🟡 **Medio** | 4–5 | 2 | 13.3 % |
| 🟢 **Bajo** | 3 | 0 | 0.0 % |
| **Total** | — | **15** | **100.0 %** |

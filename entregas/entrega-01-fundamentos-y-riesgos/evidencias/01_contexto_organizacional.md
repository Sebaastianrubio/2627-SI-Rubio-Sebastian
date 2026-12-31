# Evidencia 01: Contexto General de la Organización Ficticia

> **Convención de datos:** Toda la información organizacional de este documento es **ficticia y verosímil (`🟣`)**, diseñada exclusivamente con fines académicos para la **Entrega 01** de Seguridad Informática (`UEA-L-UFPTI-015`).

---

## 1. Ficha de Contexto General (Guía §1.2)

| Elemento | Descripción | Origen |
| :--- | :--- | :---: |
| **Nombre ficticio** | **Clínica Ambulatoria Amazónica SaludIntegral S.A.** | 🟣 |
| **Ubicación referencial** | Cantón Pastaza, ciudad de Puyo, Ecuador *(escenario académico ficticio)* | 🟣 |
| **Actividad principal** | Prestación de servicios médicos ambulatorios: consulta externa, laboratorio clínico básico, farmacia interna y emisión de certificados médicos | 🟣 |
| **Número aproximado de usuarios** | **45 colaboradores internos** (12 médicos, 10 enfermeras/auxiliares, 6 laboratoristas, 4 farmacia, 12 administración/recepción/facturación, 1 técnico de TI) y **~1,200 pacientes atendidos al mes** (~1,800 registros activos en portal web) | 🟣 |
| **Áreas o departamentos** | 1. Dirección Médica · 2. Consulta Externa · 3. Laboratorio Clínico · 4. Farmacia · 5. Administración y Facturación · 6. Soporte TI | 🟣 |
| **Servicios tecnológicos utilizados** | Red LAN cableada, Wi-Fi corporativa y de pacientes, correo electrónico corporativo en la nube, almacenamiento compartido local, sistema de historia clínica electrónica (HCE), facturación electrónica y portal web de citas | 🟣 |
| **Sistemas de información principales** | - **Sistema Clínico y Facturación (ERP local)** sobre servidor on-premise con PostgreSQL.<br>- **Portal Web de Citas y Resultados** alojado en VPS externo.<br>- **Servicio de Correo Corporativo** en la nube (plan PYME). | 🟣 |
| **Conectividad interna y externa** | - **Interna:** Switch no administrable de 24 puertos (red plana sin VLANs) y 2 puntos de acceso Wi-Fi conectados al mismo segmento.<br>- **Externa:** Enlace de fibra óptica comercial (100 Mbps) mediante router del ISP sin firewall perimetral dedicado ni VPN configurada. | 🟣 |
| **Necesidades de protección de la información** | Alta confidencialidad e integridad para historias clínicas, resultados de laboratorio y datos personales de pacientes (alineado como referencia a la *Ley Orgánica de Protección de Datos Personales — LOPDP* de Ecuador); alta disponibilidad para agendamiento, consulta y facturación diaria. | 🟣⚪ |

---

## 2. Problemática Inicial Observada (Situación de Partida)

1. **Red plana sin segmentación:** El Wi-Fi utilizado por pacientes y visitantes comparte la misma subred que las estaciones clínicas y el servidor principal.
2. **Ausencia de autenticación robusta:** No existe doble factor de autenticación (MFA) en el correo corporativo ni en el portal administrativo; algunas estaciones de recepción usan cuentas genéricas por turno.
3. **Respaldos vulnerables:** Las copias de seguridad se realizan de forma manual una vez por semana hacia un disco duro externo USB que permanece conectado al servidor.
4. **Falta de controles perimetrales y de monitoreo:** No se dispone de firewall dedicado, sistema de detección de intrusos (IDS/EDR) ni registro centralizado de eventos (logs).

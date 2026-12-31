# Evidencia 04: Fundamentos, Controles (ISO/NIST/CIS) y Matriz de Riesgos 5×5

Este documento consolida el análisis técnico de las **Secciones 2 y 3** de la Guía de Prácticas #01 para la **Clínica Ambulatoria Amazónica SaludIntegral S.A.**

---

## Parte 1: Fundamentos, Estándares y Controles (Guía §2)

### 1.1 Aplicación de los 8 Conceptos de Seguridad Informática (§2.1)

| Concepto | Definición Aplicada al Caso (*SaludIntegral S.A.*) | Origen |
| :--- | :--- | :---: |
| **Confidencialidad** | Garantizar que solo el médico tratante y el paciente autorizado accedan a diagnósticos e historias clínicas (`ACT-01`, `ACT-03`), evitando fugas por Wi-Fi o correo. | 🟣⚪ |
| **Integridad** | Asegurar que los resultados de laboratorio y registros de facturación (`ACT-02`) no sean alterados sin autorización ni por errores de digitación. | 🟣⚪ |
| **Disponibilidad** | Mantener operativos el sistema clínico, el servidor (`ACT-04`) y el portal de citas (`ACT-05`) durante el horario de atención sin caídas por ransomware o fallas eléctricas. | 🟣⚪ |
| **Autenticación** | Verificar la identidad de cada médico, enfermera y recepcionista mediante credenciales únicas y MFA antes de acceder al ERP o correo (`ACT-06`, `ACT-12`). | 🟣⚪ |
| **Autorización** | Aplicar mínimo privilegio para que recepción solo agende citas, farmacia despache recetas y solo médicos editen historias clínicas. | 🟣⚪ |
| **Trazabilidad** | Registrar en bitácoras (logs) qué usuario consultó o modificó una historia clínica o emitió una factura, con fecha y hora exacta. | 🟣⚪ |
| **No repudio** | Impedir que un usuario niegue haber registrado una receta, cobro o modificación clínica mediante cuentas nominales (eliminando usuarios compartidos en `ACT-11`). | 🟣⚪ |
| **Continuidad de servicios** | Disponer de respaldos 3-2-1 y un plan básico de recuperación para reanudar la atención de pacientes en menos de 4 horas ante un incidente grave. | 🟣⚪ |

---

### 1.2 Alineación con Estándares y Marcos de Referencia (§2.2)

| Marco / Estándar | Vínculo Concreto con *SaludIntegral S.A.* | Origen |
| :--- | :--- | :---: |
| **ISO/IEC 27001:2022** | **Cláusula 4** (contexto de salud y LOPDP), **Cláusula 6.1.2** (evaluación de riesgos de TI), **Cláusula 8.2–8.3** (tratamiento de riesgos sobre activos críticos). | 🟢⚪ |
| **ISO/IEC 27002:2022** | Controles específicos: `5.15` (Control de acceso), `5.17` (Información de autenticación), `8.2` (Derechos de acceso privilegiado), `8.5` (Autenticación segura), `8.7` (Protección contra malware), `8.8` (Gestión de vulnerabilidades técnicas), `8.13` (Respaldo de la información), `8.15` (Registro de eventos), `8.20` (Seguridad de redes), `8.22` (Segregación de redes) y `8.24` (Uso de criptografía). | 🟢⚪ |
| **NIST CSF 2.0** | **GV** (Gobernanza y políticas mínimas), **ID.AM** (Inventario de activos), **PR.AA** (Gestión de identidades y acceso), **PR.DS** (Seguridad de datos y respaldos), **PR.PS** (Seguridad de plataformas), **DE.CM** (Monitoreo continuo) y **RC.RP** (Recuperación). | 🟢⚪ |
| **CIS Controls v8 (IG1)** | Grupo de Implementación 1 (higiene cibernética básica para PYMEs): `CIS 1` (Inventario de activos), `CIS 4` (Configuración segura), `CIS 5` (Gestión de cuentas), `CIS 6` (Control de acceso/MFA), `CIS 10` (Defensa contra malware) y `CIS 11` (Recuperación de datos). | 🟢⚪ |

---

### 1.3 Diez Medidas de Seguridad Física y Lógica (§2.3)

1. **Control de acceso físico:** Instalar cerradura y control de llave en el cuarto/rack donde opera el servidor `ACT-04`.
2. **Protección eléctrica y de equipos:** Mantener UPS con autonomía mínima para apagado seguro del servidor y protección contra picos de voltaje.
3. **Copias de seguridad 3-2-1:** Automatizar respaldos diarios de `ACT-01` y `ACT-02` con una copia desconectada/offline y otra cifrada en la nube.
4. **Antimalware / EDR gestionado:** Reemplazar antivirus gratuitos desactualizados en `ACT-10`, `ACT-11` y `ACT-04` por protección centralizada.
5. **Actualización de sistemas (parches):** Establecer ventana mensual obligatoria de parches para SO, PostgreSQL y portal web (`ACT-05`).
6. **Gestión de contraseñas y MFA:** Exigir contraseñas ≥ 12 caracteres y habilitar MFA en correo (`ACT-12`) y accesos administrativos.
7. **Políticas de usuarios nominales:** Eliminar cuentas compartidas en recepción/caja (`ACT-11`) y retirar privilegios de administrador local en PCs (`ACT-10`).
8. **Registro de eventos (Logs):** Activar auditoría de accesos en PostgreSQL, ERP y portal web con retención mínima de 90 días.
9. **Segmentación de red (VLANs):** Separar la red de pacientes/invitados (`ACT-09`) de la red clínica, administrativa y de servidores.
10. **Cifrado de información:** Habilitar TLS/HTTPS estricto en `ACT-05`, cifrado de discos en `ACT-13` (tablets) y cifrado en reposo de respaldos.

---

### 1.4 Tabla Relacional: Activo → Amenaza → Vulnerabilidad → Impacto → Control (§2.4)

| Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002:2022 / CIS v8) | NIST CSF 2.0 | Origen |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **ACT-01** BD Clínica | Ransomware | Respaldo USB conectado; sin EDR | Paralización total y pérdida de historias | ISO `8.13`, `8.7` / CIS `11`, `10` | `PR.DS-11`, `DE.CM-09` | 🟢🟣⚪ |
| **ACT-06** Autenticación | Robo de credenciales / Phishing | Sin MFA; contraseñas débiles | Acceso ilegítimo a datos médicos | ISO `5.17`, `8.5` / CIS `6` | `PR.AA-01`, `PR.AA-03` | 🟢🟣⚪ |
| **ACT-05** Portal Web | Ataque web (SQLi / XSS) | Sin WAF ni validación estricta | Exfiltración de citas y resultados | ISO `8.26`, `8.28` / CIS `16` | `PR.PS-02`, `DE.CM-06` | 🟢🟣⚪ |
| **ACT-09** Red Wi-Fi | Interceptación / Acceso lateral | Wi-Fi invitados en misma subred LAN | Acceso directo de terceros al servidor | ISO `8.20`, `8.22` / CIS `12` | `PR.IR-01` | 🟢🟣⚪ |
| **ACT-04** Servidor | Compromiso remoto / Explotación | Sin firewall UTM ni parches periódicos | Caída del ERP y compromiso total | ISO `8.8`, `8.20` / CIS `7`, `4` | `PR.PS-02`, `ID.RA-01` | 🟢🟣⚪ |
| **ACT-02** BD Facturación | Fraude o alteración interna | Cuentas compartidas en caja | Pérdida financiera y de trazabilidad | ISO `5.15`, `8.15` / CIS `5`, `8` | `PR.AA-05`, `DE.CM-03` | 🟢🟣⚪ |
| **ACT-03** Historias Clínicas | Fuga de información | Puertos USB abiertos; sin cifrado | Sanción legal (LOPDP) y daño reputacional | ISO `8.24`, `5.12` / CIS `3` | `PR.DS-01`, `PR.DS-02` | 🟢🟣⚪ |
| **ACT-10** Estaciones Médicas | Malware por navegación/USB | Usuarios con admin local | Propagación lateral en la clínica | ISO `8.2`, `8.7` / CIS `5.4`, `10` | `PR.AA-05`, `PR.PS-01` | 🟢🟣⚪ |

---

### 1.5 Justificación de Controles Prioritarios

Para una clínica PYME de 45 personas, los recursos son limitados; por ello se priorizan controles con **alta reducción de riesgo por dólar invertido**:
- **Respaldos 3-2-1 offline/inmutables (`ISO 8.13`) frente a un SIEM costoso:** Un SIEM empresarial supera el presupuesto inicial; en cambio, desconectar o hacer inmutable el respaldo y automatizar copias cifradas cierra la brecha crítica de `R-01` (ransomware) con costo mínimo.
- **MFA y cuentas nominales (`ISO 8.5 / 5.15`) frente a biometría física compleja:** Activar MFA en el correo y eliminar cuentas genéricas en caja no requiere hardware nuevo y bloquea de inmediato la mayoría de ataques de phishing y fraude interno (`R-02`, `R-06`).
- **Segmentación VLAN para Wi-Fi de pacientes (`ISO 8.22`):** Reconfigurar los APs y adquirir un switch administrable básico cuesta una fracción de un NAC empresarial y elimina el acceso lateral desde dispositivos de visitantes (`R-04`).

---

## Parte 2: Gestión del Riesgo, Amenazas y Vulnerabilidades (Guía §3)

### 2.1 Amenazas Internas y Externas (§3.1)

| Categoría de Amenaza | Tipo | Escenario en *SaludIntegral S.A.* |
| :--- | :---: | :--- |
| **Malware / Ransomware** | Externa / Interna | Cifrado del servidor `ACT-04` y `ACT-01` tras apertura de adjunto malicioso en recepción. |
| **Phishing** | Externa | Correo falso suplantando al proveedor de correo o SRI para robar credenciales (`ACT-06`). |
| **Accesos no autorizados** | Externa / Interna | Ingreso al ERP usando cuentas compartidas o desde la red Wi-Fi de pacientes. |
| **Pérdida de información** | Interna | Daño físico del disco USB conectado o borrado accidental sin respaldo probado. |
| **Robo de credenciales** | Externa / Interna | Reutilización de contraseñas simples en portal web y correo corporativo. |
| **Ingeniería social** | Externa | Llamada fraudulenta a recepción solicitando resultados médicos de terceros. |
| **Errores humanos** | Interna | Digitación errónea en facturación o envío de resultados clínicos al destinatario equivocado. |
| **Fallas de configuración** | Interna | Switch plano sin VLANs, puertos innecesarios abiertos y permisos de admin local. |
| **Ataques a servicios web** | Externa | Inyección SQL o XSS sobre el portal de citas (`ACT-05`) expuesto a Internet. |
| **Ataques a bases de datos** | Externa / Interna | Explotación de `PostgreSQL` (`ACT-01`) por falta de parches o acceso sin mínimo privilegio. |
| **Interceptación en redes Wi-Fi** | Externa | Sniffing o ataque *Man-in-the-Middle* desde el Wi-Fi compartido (`ACT-09`). |

---

### 2.2 Perfiles de Posibles Atacantes (§3.2)

| Perfil de Atacante | Motivación y Capacidad en el Caso |
| :--- | :--- |
| **Usuario interno negligente** | Médico o recepcionista que usa USB personal, deja sesión abierta o cae en phishing por falta de capacitación. |
| **Usuario interno malintencionado** | Colaborador inconforme que altera cobros en `ACT-02` o extrae listados de pacientes aprovechando cuentas compartidas. |
| **Atacante externo** | Individuo que intenta acceder al servidor desde el Wi-Fi de pacientes o explotar el portal web `ACT-05`. |
| **Ciberdelincuente** | Grupo organizado que distribuye ransomware buscando extorsión por la criticidad de las historias clínicas. |
| **Bot automatizado** | Escáneres en Internet que buscan puertos expuestos, contraseñas débiles o vulnerabilidades web conocidas en `ACT-05`. |
| **Competidor desleal** | Tercero interesado en obtener cartera de pacientes o tarifas de laboratorio (`ACT-03`). |
| **Actor oportunista** | Visitante que aprovecha la red Wi-Fi abierta/compartida o una tablet médica desatendida (`ACT-13`). |

---

### 2.3 Matriz de Riesgos 5×5 (14 Escenarios, Guía §3.3)

> **Criterio de Nivel de Riesgo (`NR = P × I`):** 🔴 **Crítico** (`16–25`) · 🟠 **Alto** (`10–15`) · 🟡 **Moderado** (`5–9`) · 🟢 **Bajo** (`1–4`).

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento | Plazo | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :-: | :---: |
| **R-01** | `ACT-01` BD Clínica | Ransomware / cifrado malicioso | Sin respaldo 3-2-1 inmutable; disco USB conectado; sin EDR | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** Respaldo 3-2-1 offline/inmutable + EDR gestionado | 0–30 d | 🟣⚪ |
| **R-02** | `ACT-06` Autenticación | Robo de credenciales / Phishing | Ausencia de MFA, contraseñas débiles y falta de capacitación | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** MFA obligatorio + política de contraseñas + capacitación | 0–30 d | 🟣⚪ |
| **R-03** | `ACT-05` Portal Web | Ataque web (SQLi / XSS / acceso indebido) | Sin WAF ni validación estricta ni auditoría OWASP previa | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** Validación de entradas, consultas preparadas, HTTPS y revisión OWASP | 1–3 m | 🟣⚪ |
| **R-04** | `ACT-09` Red Wi-Fi | Interceptación o acceso lateral desde Wi-Fi invitados | Wi-Fi de pacientes en la misma subred LAN sin VLAN | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** VLAN dedicada para invitados + WPA2/WPA3 AES | 0–30 d | 🟣⚪ |
| **R-05** | `ACT-04` Servidor | Compromiso remoto del servidor on-premise | Sin firewall perimetral UTM ni parches automatizados | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** Firewall/UTM básico + plan mensual de parches | 1–3 m | 🟣⚪ |
| **R-06** | `ACT-02` BD Facturación | Alteración o fraude en registros | Cuentas compartidas en caja sin trazabilidad individual | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** Cuentas nominales + mínimo privilegio + logs | 0–30 d | 🟣⚪ |
| **R-07** | `ACT-03` Historias Clínicas | Fuga de información por correo o USB | Sin cifrado en reposo ni bloqueo de puertos USB | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** Cifrado de BD/discos + restricción de USB | 1–3 m | 🟣⚪ |
| **R-08** | `ACT-10` Estaciones Médicas | Infección por malware en consultorios | Antivirus gratuito desactualizado y admin local activo | 4 | 3 | **12** | 🟠 Alto | **Mitigar:** Retirar admin local + antimalware centralizado | 0–30 d | 🟣⚪ |
| **R-09** | `ACT-08` Red LAN | Conexión de equipos no autorizados | Switch no administrable sin port-security ni rack cerrado | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** Cerradura en rack + switch administrable con port-security | 1–3 m | 🟣⚪ |
| **R-10** | `ACT-13` Tablets Médicas | Pérdida o robo de dispositivo con datos | Sin MDM, bloqueo uniforme ni cifrado de almacenamiento | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** PIN/biometría + cifrado + borrado remoto MDM | 1–3 m | 🟣⚪ |
| **R-11** | `ACT-12` Correo Nube | Suplantación / compromiso de correo (BEC) | Sin SPF/DKIM/DMARC ni MFA en cuentas | 3 | 3 | **9** | 🟡 Moderado | **Mitigar:** Configurar SPF/DKIM/DMARC + MFA en correo | 1–3 m | 🟣⚪ |
| **R-12** | `ACT-15` Respaldos | Falla al restaurar copia ante incidente | Respaldo manual semanal sin pruebas de restauración | 3 | 3 | **9** | 🟡 Moderado | **Mitigar:** Automatizar copias diarias y probar restore trimestral | 0–30 d | 🟣⚪ |
| **R-13** | `ACT-11` PCs Recepción/Caja | Errores humanos de digitación o borrado | Sin validaciones en interfaz ni capacitación operativa | 3 | 2 | **6** | 🟡 Moderado | **Mitigar:** Confirmaciones en sistema + guía operativa | 3–6 m | 🟣⚪ |
| **R-14** | `ACT-14` Impresoras | Exposición de documentos impresos | Impresoras compartidas sin retención por PIN | 2 | 2 | **4** | 🟢 Bajo | **Aceptar / Mitigar:** Política de escritorio limpio y retiro inmediato | 3–6 m | 🟣⚪ |

---

### 2.4 Mapa de Calor 5×5

| Probabilidad \ Impacto | 1 (Mínimo) | 2 (Menor) | 3 (Moderado) | 4 (Mayor) | 5 (Catastrófico) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **5 (Casi seguro)** | — | — | — | — | — |
| **4 (Probable)** | — | — | `R-08` (12) | `R-03`, `R-04` (16) | **`R-01`, `R-02` (20)** |
| **3 (Posible)** | — | `R-13` (6) | `R-11`, `R-12` (9) | `R-06`, `R-07`, `R-09`, `R-10` (12) | `R-05` (15) |
| **2 (Improbable)** | — | `R-14` (4) | — | — | — |
| **1 (Raro)** | — | — | — | — | — |

---

### 2.5 Priorización Justificada y Hoja de Ruta (§3.4)

1. **Justificación de Probabilidad e Impacto:**
   - Se asignó **Probabilidad 4** a `R-01`, `R-02`, `R-03`, `R-04` y `R-08` porque combinan exposición directa (correo sin MFA, portal en Internet, Wi-Fi compartida) con ausencia de controles preventivos básicos, patrón altamente explotado en PYMEs de salud.
   - Se asignó **Impacto 5** a `R-01`, `R-02` y `R-05` porque comprometen la disponibilidad e integridad total de las historias clínicas y facturación, deteniendo la atención médica y generando responsabilidad legal (LOPDP).
2. **Criterios de Priorización:** (1) Nivel de riesgo (`NR ≥ 16`), (2) Impacto directo en la continuidad clínica y protección de datos sensibles de salud, y (3) Relación costo/esfuerzo favorable para implementación inmediata.
3. **Hoja de Ruta por Horizontes:**
   - **Corto plazo (`0–30 días` — Atención inmediata):** `R-01` (respaldo 3-2-1 offline), `R-02` (MFA + contraseñas), `R-04` (VLAN Wi-Fi invitados), `R-06` (cuentas nominales), `R-08` (retirar admin local) y `R-12` (automatizar backups).
   - **Mediano plazo (`1–3 meses` — Consolidación técnica):** `R-03` (endurecimiento web y pruebas OWASP en Entrega 02), `R-05` (firewall UTM y parches), `R-07` (cifrado y bloqueo USB), `R-09` (switch administrable y rack cerrado), `R-10` (MDM tablets) y `R-11` (SPF/DKIM/DMARC).
   - **Largo plazo (`3–6 meses` — Mejora continua):** `R-13` (capacitación operativa) y `R-14` (política de impresión segura).

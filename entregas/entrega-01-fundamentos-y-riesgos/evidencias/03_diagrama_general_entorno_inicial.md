# Evidencia 03: Diagrama General del Entorno Tecnológico Inicial

> **Aviso importante:** **Modelo académico ficticio, no representa una red real.**
> **Leyenda de procedencia:** 🟣 Datos generados (arquitectura ficticia verosímil de *Clínica Ambulatoria Amazónica SaludIntegral S.A.*) · ⚪ Juicio del analista (identificación de brechas).
> **Archivo editable:** [`diagrama_entorno_inicial_saludintegral.drawio`](./diagrama_entorno_inicial_saludintegral.drawio)

---

## 1. Diagrama General del Entorno Inicial (Guía §1.5)

```mermaid
flowchart TB
    subgraph EXT["Internet y Servicios Externos (🟣)"]
        PAC["Pacientes / Usuarios Externos"]
        VPS["ACT-05: Portal Web de Citas y Resultados (VPS Externo)"]
        NUBE["ACT-12: Correo Corporativo y Nube (Plan PYME)"]
    end

    subgraph PER["Perímetro Actual (🟣 / ⚠️ Sin Firewall Dedicado)"]
        ISP["Router ISP Fibra Óptica 100 Mbps\n(NAT básico · SIN Firewall UTM / SIN IPS)"]
    end

    subgraph LAN["Red LAN Plana — 192.168.10.0/24 (🟣 / ⚠️ Sin VLANs)"]
        SW["ACT-08: Switch No Administrable 24p\n(SIN Port-Security / SIN Segmentación)"]

        subgraph AREAS["Áreas y Equipos Finales"]
            PC_MED["ACT-10: 14 PCs Consulta Externa y Lab\n(Antivirus básico · Admin local activo)"]
            PC_ADM["ACT-11: 6 PCs Recepción, Caja y Farmacia\n(Cuentas compartidas por turno)"]
            IMP["ACT-14: 3 Impresoras / Escáneres en Red\n(Sin retención por PIN)"]
        end

        subgraph WIFI["ACT-09: Wi-Fi Compartida (SIN Aislamiento)"]
            AP["2 Puntos de Acceso Wi-Fi"]
            MOV["ACT-13: 4 Tablets Médicas / Móviles"]
            INV["Dispositivos de Pacientes / Visitantes\n(⚠️ Misma subred que servidor)"]
        end

        subgraph CORE["Núcleo On-Premise (⚠️ Sin Rack Cerrado ni EDR)"]
            SRV["ACT-04: Servidor Principal On-Premise\n(ERP Clínico + Archivos + ACT-06 Auth)"]
            BD_CLI["ACT-01: BD Historias Clínicas (PostgreSQL)"]
            BD_FAC["ACT-02: BD Facturación y Contabilidad"]
            USB["ACT-15: Disco Externo USB\n(Respaldo manual semanal conectado)"]
        end
    end

    PAC -->|HTTPS| VPS
    PAC -->|HTTPS| ISP
    ISP <-->|Tráfico sin filtrado UTM| SW
    SW <--> NUBE
    SW <--> PC_MED
    SW <--> PC_ADM
    SW <--> IMP
    SW <--> AP
    AP <--> MOV
    AP <--> INV
    SW <--> SRV
    SRV --- BD_CLI
    SRV --- BD_FAC
    SRV -.->|Copia manual semanal| USB
```

---

## 2. Controles Existentes vs. Controles Faltantes (Brechas Iniciales)

| Componente | Estado Actual (Existente `🟣`) | Controles que NO Existen (`⚪`) |
| :--- | :--- | :--- |
| **Perímetro** | Router del ISP con NAT básico | Firewall perimetral dedicado (UTM/NGFW), IPS, VPN |
| **Red LAN / Wi-Fi** | Switch no administrable + 2 APs WPA2 | Segmentación por VLANs (Clínica, Admin, Servidores, Invitados), 802.1X / Port-Security |
| **Servidor y BDs** | Servidor local con PostgreSQL y ERP | EDR/XDR, cifrado en reposo, registro centralizado de logs (SIEM), rack físico con cerradura |
| **Autenticación** | Usuario y contraseña simple en sistema local | MFA (doble factor), cuentas nominales únicas en recepción/caja, política de complejidad |
| **Respaldos** | Copia manual semanal en disco USB local | Estrategia 3-2-1 automatizada, copia inmutable/offline, pruebas periódicas de restauración |
| **Portal Web** | Alojado en VPS externo con HTTPS | WAF, pruebas de seguridad OWASP, limitación de tasa (rate limiting) |

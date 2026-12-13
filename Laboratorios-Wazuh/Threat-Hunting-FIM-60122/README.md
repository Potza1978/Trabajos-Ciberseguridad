# 🔍 Threat Hunting, Detección de Fallos de Autenticación y Monitoreo FIM en Wazuh

Documentación de triaje SOC y análisis de telemetría en Wazuh sobre eventos de autenticación fallida, caza de amenazas, mapeo MITRE ATT&CK y supervisión de integridad de archivos (FIM).

---

## 📊 Resumen General del Entorno (`Overview`)

Vista general del estado de agentes, distribución de alertas por severidad en las últimas 24 horas y módulos activos en la consola de Wazuh:

* **Agentes:** `1` activo (`Active`) y `1` desconectado (`Disconnected`), con actividad registrada en `Windows-Fisico`, `DESKTOP-10UHGTL` (`192.168.1.13`, agente `003`) y `wazuh-server`.
* **Alertas (24h):** `1,331` alertas totales distribuidas en `3` críticas (`Critical severity`, nivel >= 15), `9` altas (`High severity`, nivel 12–14), `782` medias (`Medium severity`, nivel 7–11) y `554` bajas (`Low severity`, nivel 0–6).
* **Módulos Activos:** *Configuration Assessment*, *Malware Detection*, *File Integrity Monitoring*, *Threat Hunting*, *Vulnerability Detection* y *MITRE ATT&CK*.

![Overview Wazuh](04-overview.png)

---

## 🔎 Análisis de Eventos en Discover (`rule.id: 60122`)

Búsqueda en el índice `wazuh-alerts-*` filtrando `rule.id: 60122` durante las últimas 24 horas:

* **Coincidencias (`hits`):** `3` eventos registrados el `May 23, 2026` (`13:05:08.132`, `13:05:02.078` y `13:05:00.250`).
* **Agente y origen:** `DESKTOP-10UHGTL` (`agent.id: 003`, `agent.ip: 192.168.1.13`) reportando al gestor `wazuh-server` con `data.win.eventdata.ipAddress: 127.0.0.1` y `data.win.eventdata.logonProcessName: User32`.
* **Proceso y estado:** `C:\Windows\System32\svchost.exe` (`processId: 0x998`), paquete `Negotiate`, `subStatus: 0xc0000380` y `failureReason: %%2304`.

![Discover rule.id 60122](01-discover-60122.jpg)

---

## 🎯 Caza de Amenazas (`Threat Hunting`)

Panel de `Threat Hunting` filtrado por `manager.name: wazuh-server` en las últimas 24 horas:

* **Métricas clave:** `1,331` alertas totales (`Total`), `7` alertas de nivel 12 o superior (`Level 12 or above alerts`), `3` fallos de autenticación (`Authentication failure`) y `7` autenticaciones correctas (`Authentication success`).
* **Distribución por agente (`Top 5 agents`):** predominio de `Windows-Fisico` y `DESKTOP-10UHGTL`, con menor volumen en `wazuh-server`.
* **Técnicas visibles (`Top 10 MITRE ATT&CKS`):** destacan *Ingress Tool Transfer*, *Stored Data Manipulation*, *Modify Registry*, *File Deletion*, *PowerShell*, *Account Discovery* y *Valid Accounts*.

![Threat Hunting Dashboard](02-threat-hunting.png)

---

## 🛡️ Mapeo Adversario (`MITRE ATT&CK`)

Panel de `MITRE ATT&CK` filtrado por `manager.name: wazuh-server` y `rule.mitre.id: exists` en las últimas 24 horas:

* **Tácticas principales (`Top tactics`):** *Defense Evasion*, *Command and Control*, *Impact*, *Execution*, *Privilege Escalation*, *Discovery*, *Persistence*, *Initial Access* y *Lateral Movement*.
* **Comportamiento por agente (`Top tactics by agent` y `Mitre techniques by agent`):** mayor concentración de técnicas en `Windows-Fisico`, seguida por `DESKTOP-10UHGTL` y `wazuh-server`.

![MITRE ATT&CK Dashboard](03-mitre-attack.png)

---

## 📁 Supervisión de Integridad de Archivos (`File Integrity Monitoring`)

Panel de `File Integrity Monitoring` filtrado por `manager.name: wazuh-server` y `rule.groups: syscheck` en las últimas 24 horas:

* **Acciones (`Actions`):** predominio de cambios `modified` frente a `deleted` y `added`, con registros de *Registry Value Integrity*, *Registry Key Integrity* y cambios en archivos.
* **Actividad por agente y usuario (`Top 5 agents` y `Top 5 users`):** actividad concentrada en `Windows-Fisico` (`Administradores` con `9` eventos, `SYSTEM` con `7` y `SERVICIO\ LOCAL` con `1`) y `wazuh-server` (`root` con `6` eventos).

![File Integrity Monitoring Dashboard](05-fim-syscheck.png)

---

## ⚖️ Veredicto y Triaje SOC

* **Veredicto:** Actividad de laboratorio / pruebas locales sin indicios de compromiso externo confirmado (`127.0.0.1` en `DESKTOP-10UHGTL` y eventos esperables de administración/prueba en el entorno).
* **Severidad:** Media en el conjunto de alertas de 24h (`782` medias, `9` altas y `3` críticas), con `3` fallos de autenticación aislados (`rule.id: 60122`).
* **Decisión:** Mantener monitorización continua de `syscheck`, eventos de autenticación y reglas MITRE; escalar a investigación profunda solo si aparecen orígenes externos no autorizados o cambios inesperados en binarios/servicios críticos.

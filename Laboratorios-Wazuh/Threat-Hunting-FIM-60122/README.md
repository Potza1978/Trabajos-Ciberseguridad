# 🔍 Threat Hunting, Detección de Fallos de Autenticación y Monitoreo FIM en Wazuh

Documentación de triaje SOC y análisis de telemetría en Wazuh sobre eventos de autenticación, caza de amenazas, mapeo MITRE ATT&CK y supervisión de integridad de archivos (FIM).

---

## 📊 Resumen General del Entorno

Vista general de Wazuh con el estado de agentes, la distribución de alertas por severidad en las últimas 24 horas y los módulos activos del entorno.

* **Agentes:** `Windows-Fisico`, `DESKTOP-10UHGTL` (`192.168.1.13`, agente `003`) y `wazuh-server`.
* **Alertas (24h):** `1,331` alertas totales (`3` críticas, `9` altas, `782` medias y `554` bajas).
* **Módulos Activos:** *Configuration Assessment*, *Malware Detection*, *File Integrity Monitoring*, *Threat Hunting*, *Vulnerability Detection* y *MITRE ATT&CK*.
---

## 🔎 Análisis de Eventos en Discover (`rule.id: 60122`)

Búsqueda en el índice `wazuh-alerts-*` filtrando `rule.id: 60122` (eventos de autenticación fallida en Windows) durante las últimas 24 horas:

* **Coincidencias (`hits`):** `3` eventos registrados el `May 23, 2026` (`13:05:08.132`, `13:05:02.078` y `13:05:00.250`).
* **Agente y origen:** `DESKTOP-10UHGTL` (`agent.id: 003`, `agent.ip: 192.168.1.13`) reportando al gestor `wazuh-server` con `data.win.eventdata.ipAddress: 127.0.0.1` y `logonProcessName: User32`.
* **Proceso y estado:** `svchost.exe` (`processId: 0x998`), paquete `Negotiate`, `subStatus: 0xc0000380` y `failureReason: %%2304`.

![Discover rule.id 60122](Captura%20de%20pantalla%202026-12-13%20215202.png)

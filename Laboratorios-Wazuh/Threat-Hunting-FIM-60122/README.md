# 🔍 Threat Hunting, Detección de Fallos de Autenticación y Monitoreo FIM en Wazuh

Documentación de triaje SOC y análisis de telemetría en Wazuh sobre eventos de autenticación, caza de amenazas, mapeo MITRE ATT&CK y supervisión de integridad de archivos (FIM).

---

## 📊 Resumen General del Entorno

Vista general de Wazuh con el estado de agentes, la distribución de alertas por severidad en las últimas 24 horas y los módulos activos del entorno.

* **Agentes:** `Windows-Fisico`, `DESKTOP-10UHGTL` (`192.168.1.13`, agente `003`) y `wazuh-server`.
* **Alertas (24h):** `1,331` alertas totales (`3` críticas, `9` altas, `782` medias y `554` bajas).
* **Módulos Activos:** *Configuration Assessment*, *Malware Detection*, *File Integrity Monitoring*, *Threat Hunting*, *Vulnerability Detection* y *MITRE ATT&CK*.

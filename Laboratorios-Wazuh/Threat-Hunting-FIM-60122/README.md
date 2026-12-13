# Threat Hunting, Detección de Fallos de Autenticación y Monitoreo FIM en Wazuh

## Descripción del Escenario
Despliegue y auditoría de un entorno SOC multi-agente en **Wazuh SIEM** (`wazuh-server`) monitorizando endpoints Windows (`Windows-Fisico` y `DESKTOP-10UHGTL`). El laboratorio cubre tres vectores principales de análisis defensivo: triaje de fallos de inicio de sesión mediante DQL en Discover, caza proactiva de amenazas correlacionadas con MITRE ATT&CK y supervisión de integridad de archivos y registro (FIM).

---

## Fase 1: Triaje de Fallos de Autenticación (`Rule ID: 60122`)
A través del módulo **Discover** (`wazuh-alerts-*`), se ejecutó la consulta `rule.id: 60122` para aislar eventos de inicio de sesión fallidos en el endpoint `DESKTOP-10UHGTL` (`192.168.1.13`).

* **Proceso de origen:** `C:\Windows\System32\svchost.exe` (`LogonProcessName: User32`)
* **Paquete de autenticación:** `Negotiate`
* **Código de subestado (`subStatus`):** `0xc0000380` (razón de fallo `%2304`)
* **SID del sujeto:** `S-1-5-18` (Local System)

![Análisis de Rule ID 60122 en Discover](evidencias/01-discover-rule-60122.jpg)

---

## Fase 2: Threat Hunting y Mapeo Táctico MITRE ATT&CK
En el dashboard de **Threat Hunting** se analizaron **1.331 eventos** generados en una ventana de 24 horas, aislando **7 alertas de severidad crítica o alta (Nivel 12 o superior)**, 3 fallos de autenticación y 7 autenticaciones exitosas.

El cruce con el marco **MITRE ATT&CK** reveló actividad concentrada principalmente en las tácticas **Defense Evasion**, **Command and Control**, **Impact** y **Execution**, identificando técnicas como:
* *Ingress Tool Transfer*
* *Stored Data Manipulation*
* *Modify Registry*
* *File Deletion*
* *PowerShell*

![Dashboard de Threat Hunting](evidencias/02-threat-hunting-dashboard.png)

![Correlación MITRE ATT&CK](evidencias/03-mitre-attack-mapping.png)

![Vista General de Severidad](evidencias/04-wazuh-overview-severity.png)

---

## Fase 3: Monitoreo de Integridad de Archivos y Registro (FIM)
Mediante el módulo **File Integrity Monitoring (`syscheck`)**, se auditaron cambios críticos (`modified`, `deleted`, `added`) sobre claves y valores del Registro de Windows y archivos del sistema, identificando los perfiles con mayor volumen de modificaciones (`Administradores` y `SYSTEM` en `Windows-Fisico`, y `root` en `wazuh-server`).

![Panel de File Integrity Monitoring](evidencias/05-fim-syscheck-windows.png)

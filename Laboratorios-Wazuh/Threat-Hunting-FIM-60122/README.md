# 🔍 Threat Hunting, Detección de Fallos de Autenticación y Monitoreo FIM en Wazuh

Documentación de triaje SOC y análisis de telemetría en Wazuh sobre eventos de autenticación, caza de amenazas, mapeo MITRE ATT&CK y supervisión de integridad de archivos (FIM).

---

## 📊 Resumen General del Entorno

* **Agentes:** `Windows-Fisico`, `DESKTOP-10UHGTL` (`192.168.1.13`, agente `003`) y `wazuh-server`.
* **Alertas (24h):** `1,331` alertas totales (`3` críticas, `9` altas, `782` medias y `554` bajas).
* **Módulos Activos:** *Configuration Assessment*, *Malware Detection*, *File Integrity Monitoring*, *Threat Hunting*, *Vulnerability Detection* y *MITRE ATT&CK*.

![Resumen General en Wazuh](60122.jpg)

---

## 🔎 Análisis de Regla 60122 en Discover

* **Regla Wazuh:** `60122` (`3 hits` en `DESKTOP-10UHGTL`, `192.168.1.13`, agente `003`).
* **Autenticación:** `authenticationPackageName: Negotiate`, `ipAddress: 127.0.0.1`, `logonProcessName: User32` y `failureReason: %%2304`.
* **Proceso:** `C:\Windows\System32\svchost.exe` reportado hacia `wazuh-server`.

![Búsqueda de Rule ID 60122 en Discover](60122_2.png)

---

## 🎯 Threat Hunting

* **Métricas (24h):** `1,331` alertas totales y `7` alertas de nivel 12 o superior.
* **Autenticación:** `3` fallos de autenticación y `7` autenticaciones correctas.
* **Distribución:** Actividad repartida entre `Windows-Fisico`, `DESKTOP-10UHGTL` y `wazuh-server`.

![Panel de Threat Hunting en Wazuh](60122_3.png)

---

## 🧩 Correlación MITRE ATT&CK

* **Tácticas:** *Defense Evasion*, *Command and Control*, *Impact*, *Execution*, *Privilege Escalation*, *Discovery*, *Persistence*, *Initial Access* y *Lateral Movement*.
* **Técnicas y Actividad:** *Ingress Tool Transfer*, *Stored Data Manipulation*, *Modify Registry*, *File Deletion* y *PowerShell*.

![Correlación MITRE ATT&CK en Wazuh](60122_4.png)

---

## 🛡️ Monitoreo FIM (Syscheck)

* **Acciones:** Eventos `modified`, `deleted` y `added` (`rule.groups: syscheck`).
* **Cuentas con Mayor Actividad:** `Administradores` y `SYSTEM` en `Windows-Fisico`, `root` en `wazuh-server` y `SERVICIO\ LOCAL` en `Windows-Fisico`.

![Monitoreo FIM Syscheck en Wazuh](60122_5.png)

---

## 📌 Conclusión

Procesos de análisis como este son fundamentales en la operativa diaria de un analista N1/SOC para filtrar el ruido de la red, validar la telemetría del sistema y optimizar la respuesta ante amenazas reales.

# Reto 2: Expediente Perdido — Protección de Datos en Reposo

**Asignatura:** Seguridad de Sistemas Operativos  
**Grupo:** Grupo 2 (`D-CS-3-1`)  
**Integrantes:**
* **Eliam Gómez** — Arquitecto de Infraestructura (VMware, segmentación de red, prueba de robo y repositorio Git)
* **Moisés Gálvez** — Especialista Linux y Automatización (`SRV-LNX01`, LUKS2, ACL/POSIX, Docker secrets y `check-perms.sh`)
* **Marilyn Bernal** — Especialista Windows (`DC01` / `WIN-LCHAT0IADEE`, BitLocker, SMB/NTFS y `Audit-SharePermissions.ps1`)

---

## Descripción del Proyecto
Solución integral de endurecimiento y cifrado en reposo diseñada para la **Policlínica Azuero** bajo los requerimientos de la **Ley 81 de 2019 (ANTAI)**, mitigando el riesgo de exposición de expedientes clínicos ante robo o pérdida física de equipos/discos, permisos excesivos y credenciales en texto plano.

## Estructura del Repositorio
* `01-entregables/` — Documentos PDF de los Avances 1, 2, 3 y 4.
* `02-scripts/` — Scripts de auditoría automatizada (`check-perms.sh` y `Audit-SharePermissions.ps1`).
* `03-configuracion-docker/` — Despliegue seguro con Docker Compose y gestión de secretos (`boveda-app`).
* `04-evidencias/` — Capturas de diagnóstico, cifrado LUKS2/BitLocker y prueba de acceso sin clave (`crypto_LUKS`).

## Marcos de Referencia Aplicados
* **NIST SP 800-53:** `SC-28` (Protección de información en reposo), `AC-3` / `AC-6` (Control de acceso y mínimo privilegio), `IA-5` (Gestión de autenticadores/secretos) y `CP-9`.
* **CIS Controls v8:** Control 3 (Protección de datos).
* **ISO/IEC 27001:** Control `A.8.24` (Uso de criptografía) y `A.5.12` (Clasificación de la información).
* **Legislación Nacional:** Ley 81 de 2019 sobre Protección de Datos Personales (Panamá / ANTAI).

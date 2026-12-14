# Entregables — Reto 2: Expediente Perdido

* **Entregable 1 (16/11/2026 — Involucrar):** Caso Policlínica Azuero, Ley 81 de 2019 (ANTAI), roles del equipo, arquitectura de red en VMware (`VMnet2`, `VMnet3`, `VMnet4`, `VMnet8`), discos adicionales, `VM-ROBO` y clasificación inicial de activos/accesos.
* **Avance 2 (23/11/2026 — Investigar):** Despliegue inicial de `SRV-LNX01` y `DC01` (`WIN-LCHAT0IADEE`), snapshots de línea base insegura, diagnóstico con `Lynis` (índice 61/256) y revisión inicial de discos/SMB.
* **Avance 3 (29/11/2026 — Actuar I):** Grupos y usuarios departamentales (`medicos`, `recepcion`, `auditoria`), `/srv/EXPEDIENTES` (`2770`, SGID y ACL), `UFW` y SSH sin `root`; política de contraseñas, permisos NTFS sin herencia en `C:\EXPEDIENTES` y recurso `EXPEDIENTES$` con `EncryptData: True`.
* **Avance 4 (Cierre técnico):** Volumen LUKS2 (`aes-xts-plain64`, `argon2id`) y prueba `crypto_LUKS`, `check-perms.sh` y SUID/SGID, `boveda-app` con Docker secrets (`/run/secrets/db_password`), `BitLocker` al 100% en `C:`, `Audit-SharePermissions.ps1` y matriz de marcos normativos.

# Triage de fallos de autenticación en Linux (lab personal)

Laboratorio en Kali Linux (VirtualBox), sin SIEM. Análisis manual con `journalctl` y `grep`.

## Hallazgo
- `authentication failure` y `3 incorrect password attempts` en `sudo[5375]` (23:02:41 - 23:02:51).
- `uid=1000` -> `euid=0`, `TTY=pts/0`, `rhost=` vacío (consola local), `COMMAND=ls/root`.
- Veredicto: prueba controlada en lab. En producción, si no es esperada, marcar como **Investigate** y revisar sesión, historial y persistencia (`cron`).
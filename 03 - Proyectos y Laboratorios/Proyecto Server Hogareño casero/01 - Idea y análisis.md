objetivo para crear un servidor casero orientado a tu desarrollo profesional y a servicios útiles para el hogar. Nos enfocaremos en aprovechar tu hardware (i5 7.ª gen, 12 GB de RAM y almacenamiento) priorizando la seguridad de tus datos, especialmente por el disco con sectores reasignados.

Se decidio usar Proxmox VE porque es el estándar en empresas y homelabs para administración de sistemas, redes virtuales y backups. Ideal para aislar entornos (una VM para practicar Linux/redes y contenedores LXC para servicios del hogar) y también permite crear "instantáneas" (snapshots) antes de hacer cambios peligrosos. Ventaja para cuando se consiga un ssd y pasar el SO ahí gracias a los packetes de backup

Se empezara levantando servicios hogareños en Contenedores LXC (Debian):  un entorno listo gastando ~150 MB de RAM para montar un servicio útil para el hogar (como Pi-hole o AdGuard Home para bloquear publicidad en toda tu red local y aprender sobre DNS). Además se aprendera documentando la creación, red y snapshot de un LXC.

Opciones de Servicios para LXC:
 Opción A: Servidor DNS Local y Bloqueador de Red (DNS Sinkhole) Primero probado en mi pc
 Opción B: Servidor de Archivos en Red (NAS ligero con Samba)
 Opción C: Servidor VPN de Acceso Remoto (WireGuard)
Opción D: Monitor de Disponibilidad y Alertas (Uptime Kuma)

Reserva las Máquinas Virtuales para tu laboratorio pesado:
Una vez que tengas ese primer servicio funcionando, descarga la ISO de Debian (netinst) o alpine, para crear una VM dedicada exclusivamente a Docker (donde correrán múltiples microservicios aislados del host) o para prácticas de Ciberseguridad y Redes (donde necesites modificar el kernel, reglas complejas de iptables/nftables o VPNs).


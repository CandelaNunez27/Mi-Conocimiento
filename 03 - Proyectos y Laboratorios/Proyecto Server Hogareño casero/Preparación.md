# Elección de sistema operativo 

### Fase 1: Preparación BIOS 

1. **Configuración de la BIOS (MSI H110M-PRO VH PLUS)**: Al encender el equipo, presiona repetidamente la tecla `Supr (Delete)`  para entrar a la BIOS, ve a *Advanced Mode (F7)* y verifica estos 3 ajustes críticos para virtualización:

    - **Virtualización de CPU:** Ve a `OC` > `CPU Features` y habilita *Intel Virtualization Tech (VT-x)* y *Intel VT-d* (esto permite pasar hardware directo a las VMs en el futuro).
    - **Modo de arranque:** Ve a `Settings` > `Boot` y asegúrate de que esté en *UEFI* (no Legacy).
    - **Recuperación ante cortes de luz:** Ve a `Settings` > `Advanced` > `Power Management Setup` y cambia *Restore after AC Power Loss_* a *Power On* (así, si se corta la luz en tu casa, el servidor vuelve a encenderse solo cuando regresa).
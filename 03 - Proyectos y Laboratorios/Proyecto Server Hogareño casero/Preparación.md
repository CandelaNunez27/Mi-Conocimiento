# Elección de sistema operativo 

### Fase 1: Preparación BIOS 

1. **Configuración de la BIOS (MSI H110M-PRO VH PLUS)**: Al encender el equipo, presiona repetidamente la tecla `Supr (Delete)`  para entrar a la BIOS, ve a *Advanced Mode (F7)* y verifica estos 3 ajustes críticos para virtualización:

    - **Virtualización de CPU:** Ve a `OC` > `CPU Features` y habilita *Intel Virtualization Tech (VT-x)* y *Intel VT-d* (esto permite pasar hardware directo a las VMs en el futuro).
    - **Modo de arranque:** Ve a `Settings` > `Boot` y asegúrate de que esté en *UEFI* (no Legacy).
    - **Recuperación ante cortes de luz:** Ve a `Settings` > `Advanced` > `Power Management Setup` y cambia *Restore after AC Power Loss_* a *Power On* (así, si se corta la luz en tu casa, el servidor vuelve a encenderse solo cuando regresa).

### Fase 2: Descarga y Creación del USB Booteable

1. Descarga la ISO oficial de *Proxmox VE* (la última versión estable disponible en https://proxmox.com/en/downloads.
   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215024422.png)

2. Descarga *Rufus* (en Windows) o *BalenaEtcher* (en Windows/Linux/Mac). O usar un pendrive con *Ventoy*
3. Conecta un pendrive de al menos 4 GB y graba la ISO. _(Nota: Si usas Rufus en Windows, cuando te pregunte el modo de escritura, selecciona **Modo imagen DD** —es fundamental para que el instalador de Proxmox no dé error de montaje)._

### Fase 3: Instalación de Proxmox en el WD Blue de 1 TB

Conecta el pendrive al servidor, enciéndelo y presiona **`F11`** para abrir el menú de arranque de MSI y elegir el USB.

1. Selecciona **Install Proxmox VE (Graphical)**.
    
2. **Target Harddisk (Paso crítico):**
    
    - Selecciona tu **WD Blue de 1 TB** (`WDC WD10EZEX...`).
        
    - Haz clic en **Options** (al lado del selector de disco). Como tienes un solo disco y 12 GB de RAM, asegúrate de que el sistema de archivos sea **ext4** (LVM). _(No elijas ZFS aquí, ya que ZFS consumiría demasiada RAM sin tener redundancia de discos)._
        
3. **Ubicación y Zona Horaria:** Configura tu país (Argentina), zona horaria (`America/Argentina/Mendoza` o `Buenos Aires`) y distribución de teclado.
    
4. **Contraseña y Correo:** Crea una contraseña robusta para el usuario `root` (anótala en tu gestor de contraseñas, no en GitHub público) y un correo para alertas del sistema.
    
5. **Configuración de Red (Management Network):**
    
    - **Hostname (FQDN):** Ponle un nombre profesional, por ejemplo: `pve-homelab.local` o `proxmox.casa.lan`.
        
    - **IP Address (CIDR):** Asigna una IP estática que esté dentro del rango de tu router, pero **fuera del rango DHCP** para evitar conflictos (por ejemplo, si tu router entrega IPs del `.100` al `.200`, asígnale `192.168.1.50/24` o `192.168.0.50/24` según tu red).
        mi router: 192.168.1.254 
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215034728.png)
        Proxmox: 192.168.1.50/24
    - **Gateway y DNS Server:** Pon la IP de tu router (ej. `192.168.1.1`).
        

Al finalizar, retira el pendrive y el sistema reiniciará. Cuando veas la pantalla negra con la dirección `https://TU_IP:8006/`, ya podrás conectarte desde el navegador de cualquier PC de tu hogar.

![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215105740.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215105839.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215105849.png)

Fase 4: Proxmox 100% funcional con actualizaciones gratuitas y sin errores

**2.Desactivar el repositorio empresarial (Enterprise):**Panel izquierdo.

En el árbol de la izquierda, haz clic en el nodo **`pve-homelab`** (debajo de _Centro de datos_). En el menú central que se despliega, ve a **Actualizaciones** > **Repositorios**. Selecciona la fila que dice `[https://enterprise.proxmox.com/debian/pve](https://enterprise.proxmox.com/debian/pve)` y haz clic en el botón **Deshabilitar** arriba. _(Si ves otro repositorio enterprise de Ceph, deshabilítalo también)_. _Verification:_ La columna _Habilitado_ de esos repositorios pasa a decir `No`.

![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111106.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111254.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111335.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111401.png)



**3.Agregar el repositorio gratuito (No-Subscription):**Misma pantalla de Repositorios.

Haz clic en el botón **Agregar**, acepta el aviso que aparece, despliega la lista **Repositorio**, selecciona **No-Subscription** y haz clic en **Agregar**.

_Verification:_ Aparece una nueva fila activa apuntando a `[http://download.proxmox.com/debian/pve](http://download.proxmox.com/debian/pve)` con el componente `pve-no-subscription`.

![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111445.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111515.png)

**4.Actualizar el sistema:**Pestaña Actualizaciones.

Vuelve a la sección **Actualizaciones** (justo arriba de _Repositorios_) y haz clic en el botón **Refrescar** (Refrescar índice de paquetes). Una vez que termine sin errores rojos, haz clic en **Actualizar** para instalar los últimos parches de seguridad.

_Verification:_ La ventana de tareas muestra `TASK OK` en color neutro/verde sin errores de autenticación.

_(Nota adicional para tu guía: El aviso amarillo de **"Inseguro"** en la barra de direcciones del navegador también es normal porque Proxmox genera un certificado SSL autofirmado localmente; como estás dentro de tu red privada en `192.168.1.50`, el tráfico sigue cifrado y es seguro)._

![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111800.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261215111847.png)
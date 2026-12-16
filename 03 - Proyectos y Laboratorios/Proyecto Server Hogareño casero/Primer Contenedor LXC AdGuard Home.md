### Fase 1: Descargar la plantilla LXC de Debian en Proxmox

1. Entra a la interfaz web de Proxmox https://192.168.1.50:8006

2. En el menú lateral izquierdo, despliega tu nodo `pve-homelab` y haz clic en el almacenamiento `local`.
   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216003612.png)

3. En el panel central, selecciona *CT Templates (Plantillas de contenedores)* y luego haz clic en el botón *Templates (Plantillas)* arriba.
   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216003730.png)

4. En el buscador (arriba a la derecha de la ventana emergente), escribe `debian`.
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216003858.png)

5. Selecciona la plantilla estándar más reciente disponible y haz clic en *Download (Descargar)*. Espera a que aparezca `TASK OK` en la ventana de progreso y ciérrala.
   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216004023.png)
![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216004136.png)


### Fase 2: Crear el Contenedor LXC (CT)

Con la plantilla descargada, haz clic en el botón *Create CT* y completa cada pestaña con estos valores optimizados para tu hardware:

1. **General:**
    
    - **CT ID:** `100` (es buena práctica numerar los servicios de infraestructura del `100` al `199`).
    - **Hostname:** `adguard-dns`
    - **Unprivileged container:** Déjalo marcado (regla básica de ciberseguridad: evita que el usuario `root` del contenedor tenga privilegios de `root` en tu servidor Proxmox).
    - **Password:** Crea una contraseña para el usuario `root` del contenedor.
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216010205.png)

2. **Template:**
    
    - **Storage:** `local`
    - **Template:** Selecciona la plantilla de Debian que acabas de descargar.
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216010246.png)

3. **Disks:**
    
    - **Storage:** `local-lvm`
    - **Disk size (GiB):** `4` (AdGuard Home ocupa menos de 100 MB; 4 GB sobran para el sistema y registros).
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216010352.png)


4. **CPU:**
    
    - **Cores:** `1` (un hilo de tu i5-7400 procesa miles de consultas DNS por segundo sin esfuerzo).
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216010529.png)

5. **Memory:**
    
    - **Memory (MiB):** `512`
    - **Swap (MiB):** `512`
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216010604.png)

6. **Network:** _(Paso crítico: un servidor DNS siempre debe tener IP fija)_
    
    - **Bridge:** `vmbr0`
    - **IPv4:** Selecciona *Static*.
    - **IPv4/CIDR:** `192.168.1.51/24` 
    - **Gateway (IPv4):** `192.168.1.254` .
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216010939.png)

7. **DNS:**
    
    - Déjalo por defecto (_use host settings_).
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216010958.png)

8. **Confirm:**
    
    - Revisa el resumen, marca la casilla *Start after created* (Iniciar después de crear) y haz clic en *Finish (Finalizar)*.
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216011110.png)

8. Una vez creado, ve a `100 (adguard-dns) > Options (opciones) > Start at boot (iniciar en el arranque)`, haz doble clic y márcalo en *Yes (Sí)*. Así, si reinicias Proxmox o vuelve la luz tras un corte, el DNS arrancará automáticamente).
	![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216011244.png)
	![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216011302.png)
	![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216011453.png)

### Fase 3: Actualizar Debian e instalar AdGuard Home

1. En el menú izquierdo de Proxmox, haz clic sobre tu nuevo contenedor `100 (adguard-dns)` y luego en *Console*.
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216011605.png)

2. Inicia sesión escribiendo el usuario `root` y la contraseña que definiste en la Fase 2.
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216011709.png)

3. Ejecuta este comando para actualizar los paquetes base e instalar `curl` (necesario para descargar el instalador):
    
    ```shell
    apt update && apt upgrade -y && apt install curl -y
    ```
    
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216012126.png)

4. Ejecuta el script oficial de instalación de AdGuard Home:
    
    ```shell
    curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
    ```
    
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216012756.png)
    Sale en consola un mensaje indicando que el servicio está activo y escuchando en el puerto `3000` para la configuración inicial.


### Fase 4: Configuración inicial y Snapshot de seguridad

1. Abre una nueva pestaña en tu navegador y entra a `http://192.168.1.51:3000` .
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216013101.png)
    

2. En el asistente web de bienvenida:
    
    - **Crear usuario y contraseña:** `ad-home` y contraseña 
      ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216013809.png)
    
    - **Interfaz web de administración:** Déjala escuchando en todas las interfaces (`0.0.0.0`) y puerto `80` (así en el futuro entrarás simplemente poniendo `[http://192.168.1.51](http://192.168.1.51)`).
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216013927.png)
    
	- **Servidor DNS:** Déjalo escuchando en todas las interfaces (`0.0.0.0`) y puerto `53`.
	   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216014113.png)
	   
	-  Le damos *siguiente* > *abrir el panel de control* > *iniciar secion* > 
	   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216014314.png)
	   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216014407.png)
	   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216014455.png)
	   ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216014645.png)
	   
   
2. **Crea tu red de seguridad en Proxmox:** Vuelve a Proxmox, selecciona `100 (adguard-dns) > Snapshots > Take Snapshot (Tomar un Snapshot)`, ponle de nombre `instalacion-limpia` y guárdalo. Si más adelante tocas algo que no funciona, podrás volver a este punto exacto en 5 segundos.
	
	![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216015121.png)
	![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216015154.png)



### Fase 5: Primera prueba solo en mi PC

1. Volver a AdGuard Home ( http://192.168.1.51 ) ve al menú superior *Configuración* > *Configuración DNS*.
    
    ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216015930.png)
    
    - En el cuadro *Direcciones del servidor*, borra lo que viene por defecto y pega estas dos direcciones cifradas (Cloudflare y Quad9):
        
        ```
        https://dns.cloudflare.com/dns-query
        https://dns.quad9.net/dns-query
        ```
        
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216020323.png)
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216020342.png)
        
    - Baja un poco y haz clic en *Probar upstreams*. Aparecerá un cartel verde indicando que los servidores DNS especificados funcionan correctamente.
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216020402.png)
        ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216020415.png)
        
    
      


2. **Prueba el bloqueo solo en tu PC (sin afectar el resto de la casa):**
    
    * Identificar el nombre de tu conexión de red en CachyOS:
		
		```shell
		nmcli connection show
		```
		![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216020948.png)
		
	
	* Asignar los servidores DNS (Primario y Respaldo):
		
		Reemplaza `"NOMBRE_CONEXION"` por el nombre que obtuviste en el paso anterior (manteniendo las comillas) y ejecuta
		
		```shell
		nmcli connection modify "Conexión cableada 1" ipv4.dns "192.168.1.51 1.1.1.1"
		```
		
		![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216021203.png)
		
	
	* Ignorar el DNS automático del router (DHCP):
		
		Para evitar que tu router sobrescriba tu configuración con los DNS de tu proveedor de internet, ejecuta
		
		```shell
		nmcli connection modify "NOMBRE_CONEXION" ipv4.ignore-auto-dns yes
		```
		
		![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216021345.png)
	
	* Aplicar los cambios reiniciando la interfaz:
		
		Recarga el perfil de red para activar el nuevo DNS inmediatamente
		
		```shell
		nmcli connection up "NOMBRE_CONEXION"
		```
		
		![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216021544.png)
		
		
	- Luego ejecuta `resolvectl status` o `cat /etc/resolv.conf` para comprobar que `192.168.1.51` figura como servidor DNS activo.
		![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216021651.png)
		![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216021632.png)
		
	- _Verificación:_ Abre una página con mucha publicidad (como un diario digital o un test de bloqueo DNS) y recarga el panel de AdGuard Home; verás cómo empiezan a subir los contadores de *Consultas DNS* y *Bloqueado por filtros*.
	  ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216022112.png)
	  
	  Test sin bloqueador de navegador, AdGuard Home a nivel de red (DNS):
	  ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216023329.png)
	  ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216023434.png)
	  ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216023451.png)
	  
	  Con bloqueador de navegador complementando, Brave rutas internas, código HTML/JavaScript dentro de una web:
	  ![](../../04%20-%20Otros/Imagenes/Pasted%20image%2020261216023547.png)

### Fase 6: Segunda prueba solo en mi PC

1. Lista más restrictivas:
2. 
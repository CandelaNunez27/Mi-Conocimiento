# Práctica: FinOps
### Preparación Entorno 1 (mala práctica)

1. AWS:
	Antes que nada verificamos si tenemos conectada nuestra cuenta aws a la terminal con `aws sts get-caller-identity`, `aws configure get region`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130032307.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130032425.png)

2. Tenemos:
	Creamos un archivo llamado crear_ec2_sin_tags.sh donde creamos un AMI_ID de amazon linux, especificamos el tipo de instancia con INSTANCE_TYPE="t3.micro", luego creamos e iniciamos el EC2 de desarrollo con INSTANCE_DEV y la EC2 de Producción con INSTANCE_PROD
	
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130033312.png)
	

3. Ec2:
	Creamos los EC2 sin tags `bash crear_ec2_sin_tags.sh`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130033533.png)
	
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130033627.png) 
	Las creamos pero no tienen tag ni nombre que las identifique

4. Crear Optimizador de costos
	Tenemos un archivo llamado lambda_apga_todo.py que contiene la lib boto3 que sirve para aws, tenemos una función lambda_handler que busca todas las ec2 activas, un if que su logica es si no es de produccion o si no tienen tags las apagara y las coloca en la lista de ec2 ha apagar, leugo otro if de que si hay elementos en esa lista pues las apaga y si no hay solo muestra un mensaje de que no hay instancias ha apagar.
	
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130034605.png)
	
	Lo ejecutamos `python3 lambda_apaga_todo.py` pero sin nos falta la libreria boto3 usar `sudo pacman -S python-boto3`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130034930.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130034949.png)
	
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130035018.png)
	
	Sin los tags se borraron las instancias
	

5  Eliminar todo
	Tenemos el archivo llamado eliminar_ec2_sin_tags.py

---
# Guía del Profesor

  
---

# Material de Clase




---

# Grabación de la Clase

**Clase Grabada:** https://drive.google.com/file/d/1-2LVPfYbpPi7qVdj7TADBWtAl-jP0lgQ/view

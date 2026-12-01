# Práctica: FinOps
### Entorno 1 (mala práctica)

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
	

5.  Eliminar todo
	Tenemos el archivo llamado eliminar_ec2_sin_tags.py que tiene la misma lib boto3, una función llamada eliminar_instancias_sin_tags donde busca las ec2 activas o detenidas, un if que su logica es que si no tiene la etiqueta "CentroDeCostos" se les agrega a la lista para eliminar, y luego las elimina
	
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130035753.png)
	
	Ejecutamos con `python3 eliminar_ec2_sin_tags.py`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130035941.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130040001.png)
	
	

### Entorno 2 (Buenas prácticas)

1. SCP:
	Creamos la organización `aws organizations create-organization`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130040553.png)
	 
	 y le habilitamos la politica SERVICE_CONTROL_POLICY 
	 ```
	 aws organizations enable-policy-type \
        --root-id $(aws organizations list-roots --query "Roots[0].Id" --output text) \
        --policy-type SERVICE_CONTROL_POLICY
	 ```
	 
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130040758.png)
	 
	 Se me acabo la cuenta de aws
	 # 43 min
	 

---
# Guía del Profesor

  
---

# Material de Clase




---

# Grabación de la Clase

**Clase Grabada:** https://drive.google.com/file/d/1-2LVPfYbpPi7qVdj7TADBWtAl-jP0lgQ/view

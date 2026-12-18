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
	 
	Ahora creamos la política que tenemos en el archivo scp_politica_tags.json con el siguiente comando
	```
	aws organizations create-policy \
	--content file://scp_politica_tags.json \
	--description "Fuerza la inclusion del tag CentroDeCostos al crear EC2" \
	--name "SCP-Obligar-CentroDeCostos" \
	--type SERVICE_CONTROL_POLICY
	
	
	```
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218005617.png)
	 
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218010103.png)
	 
	 `aws organizations list-policies --filter SERVICE_CONTROL_POLICY --query "Policies[?Name=='SCP-Obligar-CentroDeCostos'].Id" --output text` pero ahora lo guardamos en una variable con `POLICY_ID=$(aws organizations list-policies --filter SERVICE_CONTROL_POLICY --query "Policies[?Name=='SCP-Obligar-CentroDeCostos'].Id" --output text)`
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218010406.png)
	 
	 Guardamos en una variable ACCOUNT_ID
	 `ACCOUNT_ID=$(aws sts get-caller-identity --query "Account" --output text)`, `echo "ACCOUNT_ID=$ACCOUNT_ID"` y  `echo "POLICY_ID=$POLICY_ID"`
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218010827.png)
	 
	 Attach policy con 
	 ```
	 aws organizations attach-policy \
	--policy-id $POLICY_ID \
	--target-id $ACCOUNT_ID
	 
	 ```
	 
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218010851.png)
	 
	 ```
	 aws iam create-policy \
        --policy-name DenyEC2WithoutCostCenter \
        --policy-document file://scp_politica_tags.json
	 ```
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218011154.png)
	 
	 Ahora para el caso del usuario admin se le afjunte tambien la polititca. Veamos el usuario que tenemos con `USER_NAME=$(aws sts get-caller-identity --query "Arn" --output text | cut -d'/' -f2) `, `echo $USER_NAME`
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218011324.png)
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218011333.png)
	 
	 Le adjuntamos la politica tambien al usuario 
	 ```
	 aws iam attach-user-policy \
	--user-name $USER_NAME \
	--policy-arn arn:aws:iam::$(aws sts get-caller-identity --query "Account" --output text):policy/DenyEC2WithoutCostCenter
	 
	 ```
	 
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218011644.png)
	 
	 Verificamos en aws > iam > iam user > Buscamos el nombre de nuestro usuario admin > permisos > DenyEC2WithoutCostCenter
	 
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218011909.png)
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218011947.png)
	 
	 
	 

2. Infraestructura terraform
	Tenemos el archivo infraestructura.tf que tiene: provide aws y region, data aws_ami con amazon linux, que sea 2023 x86_64. Luego instancia de desarrollo con los recurso de aws_instance ec2_desarrollo instancia t3.mocro. y una instancia de producción resource aws_instance ec2_produccion instancia t3.micro. Para la primera prueba se comenta partes del código
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218012757.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218012806.png)
	
	Arrancamos con el primer comando de terraform `terraform init`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218015358.png)
	
	Segundo comando de terraform `terraform plan`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218015543.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218015604.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218015620.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218015634.png)
	
	Ahora si, `terraform apply -auto-approve` aunque da error por nuestra politica deny
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020034.png)
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020043.png)
	 
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020114.png)
	 
	 
	 Ahora ejecutamos sacando los comentarios del código menos centrodecostos. deberia de volver a fallar por el deny
	 `terraform apply -auto-approve`
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020547.png)
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020629.png)
	 ![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020650.png)
	 
	 
	Finalmente si ejecutamos con todo descomentado `terraform apply -auto-approve`
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020717.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020856.png)
	
	Verificamos en aws > ec2 > instancias 
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218020950.png)
	
	No tienen nombre pero nos vamos a tag para ver que salga lo que le pusimos en el código
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218021044.png)
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218021129.png)
	
	

3. Lambda para optimizar costos
	Tenemos el archivo lambda_finops_segura.py  que tiene: import boto3, funcion lambda_handler con ec2, filtra las instancias que estan en runing y creamos una lista para colocar instancias en stop con for que evalua el tag evalue el horario que tiene que trabajar.
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218021549.png)
	
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218021726.png)
	
	Volvemos a aws y vemos que esta detenida
	![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261218021808.png)
	

---
# Guía del Profesor

  # Entorno 1

  

## Crear Ec2

bash crear_ec2_sin_tags.sh

  

## Verificar lo creado

  

## ejecutar el python

python3 lambda_apaga_todo.py

  

si falla por: "ModuleNotFoundError: No module named 'boto3'" -> pip install boto3

  

## Se apagan las Ec2

  

## Eliminar entorno1

python3 eliminar_ec2_sin_tags.py

  

## Moraleja

Resultado en vivo: La Lambda apaga tanto la EC2 de Desarrollo como la de Producción. Lección FinOps: Intentar automatizar el ahorro de costos (Operar) sin antes haber clasificado la infraestructura (Informar) causa interrupciones de negocio críticas.

  

# Entorno 2

  

## Crear SCP

Pasos previos:

# 1. Crear la Organización en tu cuenta

aws organizations create-organization

  

# 2. Habilitar el tipo de política SERVICE_CONTROL_POLICY

aws organizations enable-policy-type \

--root-id $(aws organizations list-roots --query "Roots[0].Id" --output text) \

--policy-type SERVICE_CONTROL_POLICY

aws organizations create-policy \

--content file://scp_politica_tags.json \

--description "Fuerza la inclusion del tag CentroDeCostos al crear EC2" \

--name "SCP-Obligar-CentroDeCostos" \

--type SERVICE_CONTROL_POLICY

  

aws organizations list-policies --filter SERVICE_CONTROL_POLICY --query "Policies[?Name=='SCP-Obligar-CentroDeCostos'].Id" --output text -> p-8njrh3jw

  

POLICY_ID=$(aws organizations list-policies --filter SERVICE_CONTROL_POLICY --query "Policies[?Name=='SCP-Obligar-CentroDeCostos'].Id" --output text)

  

aws organizations attach-policy \

--policy-id $POLICY_ID \

--target-id $ACCOUNT_ID

<<<<<<< HEAD

############

=======

######################################

>>>>>>> b3bd0574aeae0990c51d124c8b6cfad47d188661

aws iam create-policy \

--policy-name DenyEC2WithoutCostCenter \

--policy-document file://scp_politica_tags.json

  

<<<<<<< HEAD

=======

#Caso particular para usaurios admin

>>>>>>> b3bd0574aeae0990c51d124c8b6cfad47d188661

# Obtener el nombre del usuario actual

USER_NAME=$(aws sts get-caller-identity --query "Arn" --output text | cut -d'/' -f2)

  

# Adjuntar la política al usuario

aws iam attach-user-policy \

--user-name $USER_NAME \

--policy-arn arn:aws:iam::$(aws sts get-caller-identity --query "Account" --output text):policy/DenyEC2WithoutCostCenter

  

<<<<<<< HEAD

=======

  
  

>>>>>>> b3bd0574aeae0990c51d124c8b6cfad47d188661

## Crear infraestructura con terraform

  

## Ejecucion lambda apagado

python3 lambda_finops_segura.py

  
  
---

# Material de Clase




---

# Grabación de la Clase

**Clase Grabada:** https://drive.google.com/file/d/1-2LVPfYbpPi7qVdj7TADBWtAl-jP0lgQ/view

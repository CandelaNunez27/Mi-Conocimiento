# Teoría: Cloud Financial Mgmt (FinOps)

# Fundamentos FinOps

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261126020442.png)

Planear como irnos a la nube. Lo primero que uno pensaría sería plantear lo que tengo como on-price tratar de copiarlo en la nube, aunque no sería lo más eficiente a largo plazo. Luego sería más eficaz desglosarlo por servicios, con docker o clusters o kubernetes. 

Para esto se busca al empleado con perfil FinOps, que es la persona que tiene que velar por la parte financiera operativamente hablando, evaluando costos y beneficios de usar distintas arquitecturas como puede ser la nube.

# Fundamentos El riesgo vs El éxito

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261126024436.png)

Hay que tener cuidado, ya que se es fácil crear cosas en aws pero si uno no tiene cuidado se puede ir de mambo con los gastos, por ende se busca una escalabilidad progresivo porque sino viene una factura muy grande de golpe o de manera incremental incontrolada. Aunque en el principio puede que sea escalonado de subidas de bajas para la calibración pero a largo plazo se busca que sea estable.

# Fundamentos FinOps el cambio cultural

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261126024929.png)

El mito: mientras menos gastemos, mejor estaremos. 
La realidad: Pero por no abaratar costos no invertimos en innovar y nos quedamos atrás con la competencia. 

Se necesita los tres ejes de ingeniería, finanzas y negocio para la velocidad, el costo y el rendimiento optimo, y en base a estos ejes poder tomar decisiones inteligentes para poder avanzar. 

# Fundamentos 6 principios de FinOps

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261126030032.png)

1. Colaboración: con el equipo de IT, administración y financias
2. Propiedad del gasto: 
3. Equipo centralizado: tener a alguien que busque las mejores ofertas, descuentos o tener contacto con los proveedores para negociar.
4. Reportes en tiempo real: reportes de cuanto consume los recursos para hacer ajustes en ellos según el precio.
5. Decisiones por valor empresarial: Analizar realmente la rentabilidad global.
6. Aprovechamiento de modelos de costos: Poder explorar distintas opciones según el precio.
   
# Fundamentos Iterar FinOps

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130011158.png)

1. Informar: son informe y comunicar lo bueno y lo malo a la empresa.
2. Optimizar: Identificar recursos que se puedan recortar o mejorar para que valga el precio.
3. Operar: es probar lo que se trato de optimizar, se busca la automatización de estas pruebas.

Este proceso se repite constantemente para tener una mejora continua de la empresa.

# Fundamentos Fase 1: Informar

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130011826.png)

Si la empresa ve que para un mes a otro la factura subio el doble sin ninguna explicación se le hará molesto, luego iran  a consultarle al FinOps y les dirá que la factura es correcta por que se duplico la infraestructura pero la empresa ni enterada.

Para ello están las etiquetas, que especifican cada uno de los costos que justifican el monto final de la factura. Contienen el monto, para qué es y quién lo solicito. También se debe tener políticas para que no se cree infraestructura sin etiqueta.

# Fundamentos Fase 2: Optimizar

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130012522.png)

Usar cada modelo cuando convenga.
- On-Demand: No tengo descuento pero tengo total flexibilidad para hacer o probar tareas cortas.
- Savings Plans / Instancias Reservadas: podemos conseguir descuentos entre 30 a 72% con una flexibilidad de un 75% donde podemos contratar por año o mes el servicio, siendo estable. 
- Spot (outlet de la nube):Descuentos grandes pero copa flexibilidad porque esa para nosotros para siempre. Bueno para procesos básicos o estandarizados.

# Fundamento Fase 3: Operar

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130013331.png)

Tener gráficos para ver las alertas tales como Budget (presupuestos automáticos) que es recibir alertas cuando se acercan o superan ciertos umbrales de presupuestos, Los Cost Explorer (análisis de tendencias) para ver como venimos gráficamente cada mes del año y la detección de anomalías (IA) para ver si un dia se detecta que se gasto más de lo normal. 

# Fundamento Alertado

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130024203.png)

Prepararnos para el mes con determinado presupuesto mensual, tener proyectado como serían nuestros gastos (Proyectada con IA). Si vemos que tenemos algunos gastos que se estan disparando, usar un plan de acción que nos permite llegar con el presupuesto pensado para llegar a fin de mes.

# Fundamento Automatizado

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130024618.png)

Si somos una empresa que trabaja de lunes a viernes de 9 a 18 hs sin trabajar los sábados y domingos, y automatizamos apagados de clusters (script con Lambda)nos ahorramos horas que vendrían en la factura del mes. 

# Fundamento El ROI

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130025308.png)

El ROI es el retorno de inversión, para la rentabilidad, con el plan planteado anteriormente de la automatización de apagado es un método de ahorro siéndola una operación más rentable. 

# Conclusión

![](../../../../04%20-%20Otros/Imagenes/Pasted%20image%2020261130025636.png)

Si logramos mantener la infraestructura acorde a lo que se invierte y se necesite, estamos bien. Pero el problema es cuando nos pasamos de  infraestructura indiscriminadamente o dejamos los servidores 24/7. 



---

# Material de Clase




---

# Grabación de la Clase

**Clase Grabada:** https://drive.google.com/file/d/15yHVN1tWTYwwSmDsg3c-pavz_xB_DO82/view

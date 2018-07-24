# **Ejercicio Java Call Center**

De acuerdo al ejercicio propuesto la solución sigue el siguiente diagrama de clases:

![](https://github.com/luchinho9321/CallCenterAlMundo/blob/master/Imagenes/CallCenterClassDiagram.png)

Como se puede observar se definió la clase Dispatcher propuesta con su método dispatchCall para la asignación de llamadas , a parte de esto se definieron las siguientes clases:

1. Llamadas contiene información básica de la llamada
2. Empleado con toda la información concerniente al empleado que adicional aplica una herencia con respecto a las siguientes clases

* Operador
* Director
* Supervisor

Con respecto a los puntos adicionales las soluciones propuestas fueron las siguientes

1. _Dar alguna solución sobre qué pasa con una llamada cuando no hay ningún empleado libre._

Lo que se hizo para esta parte fue definir un nuevo método llamado **esperar()** dentro de la clase Dispatcher que se ejecuta cada vez que no hay agentes disponibles para atender la llamada. 

Este método encola las llamadas y un thread independiente en la misma clase se encuentra verificando ese encolamiento y la disponibilidad de los agentes para atender las llamadas , de esta manera si por algún motivo no hay agentes para atender las llamadas en un momento dado , siempre se mantendrán a la espera hasta que un agente las retome.

2. _Dar alguna solución sobre qué pasa con una llamada cuando entran más de 10 llamadas concurrentes._

Con la solución aportada para el punto anterior se soluciona este inconveniente ya que cuando todos los agentes disponibles se encuentran ocupados se encolan y se espera hasta que se encuentre algún agente disponible.

3. _Agregar los tests unitarios que se crean convenientes._

Se agregaron los siguientes tests:

* **DiezLlamadasACallCenter**  Este es el caso de prueba propuesto inicialmente
* **TreintaLlamadasACallCenter** Este caso con el fin de demostrar el comportamiento del programa con pruebas de carga
* **DobleLlamadasACallCenter** Este caso para demostrar como se distribuyen la carga cuando las llamadas sobre pasan la cantidad de agentes
* **LlamadasSinAgentesACallCenter** Este caso para demostrar el comportamiento del programa cuando no hay agentes asignados al call center y se reciben llamadas.



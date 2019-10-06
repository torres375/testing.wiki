El grupo de trabajo ha definido trabajar bajo los parámetros de fábrica mediante parámetros

Igualmente se tendrán en cuenta aspectos del modelo de desarrollo de activos CORE propuesto por Clements y Northrop ya que acorde a nuestro modelo de trabajo nos fortalece el resultado de definición actualizada del alcance de la línea y el conjunto actualizado de planes de producción


## Módulos, Componentes y/o Servicios de la línea de productos del proyecto del curso

Mediante la implementación de la solución, se prestaran diferentes servicios para los cuales inicialmente se contara con una serie de activos, que se pondrán a disposición del cliente entregándole características mandatarias u obligatorias para el funcionamiento mínimo de la solución y características opcionales acorde a sus requerimientos así:

De carácter mandatorio: 
Sincronización con dispositivos
Soporte Técnico
Redes Sociales
Rutas
Insignias

De carácter opcional:
Eventos
Identificación de bicicletas
Renta
Registro
Personalización

Todos estos componentes deberán cumplir transversalmente con una serie de requerimientos no funcionales como atributos de calidad estipulados por el equipo de desarrollo acorde a una matriz de peso postulada con base a la cual se concluye enfocarse en:
Funcionalidad
Usabilidad 
Portabilidad
Mantenibilidad

Acorde a la arquitectura planteada se estima un total de 73728 posibles productos como resultado de esta línea de productos teniendo en cuenta:
6 mandatarias que se cuentan como 1, total 1
11 opcionales potencia a la cual se elevara 2 total 2048
6 XOR agregando 6opciones a la ecuación total 6
2 OR elevando cada una como 2 al valor de la potencia 2 menos 1, total 6
RESULTADO: 1*2048*6*6= 73728 productos posibles




## Técnicas de implementación para los diferentes elementos y variantes 

Teniendo en cuenta el análisis del grupo, se dispusieron los siguientes parámetros y variables

Inicialmente se propone la arquitectura general del producto con base a la recolección de requerimientos según el estudio del caso (acorde a diagrama realizado en la herramienta LucidChart)

Para la implementación, se trabajara de manera reactiva teniendo en cuenta que ya se tiene un primer requerimiento referente al cual se inició a trabajar. Frente a este requerimiento, se iniciara con la producción de unos activos, distribuidos en 3 áreas.

Área Funcional: Logística
7 activos

Área Funcional: Tecnología
4 activos

Área Funcional: Adicionales
7 activos

Condiciones a tener en cuenta:
Fabricas con if
Fabricas con instancias 
Fabricas con cdi


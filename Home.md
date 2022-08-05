# Bienvenido al curso de Epanet. Uso y aplicaciones. 

<div align="center">
  <img src="https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/5e4e6f45e715bf4b5054fa289e045ede8dc073c9/.jpg/IconoEpanetV3.png" width="600px">
</div>

<div align="center">
<b> Universidad Escuela Colombiana de Ingeniería Julio Garavito</b>
<br><i>Andrés Humberto Otálora Carmona, andres.otalora@escuelaing.edu.co </i>
</div>



# Introducción. 

Un modelo númerico corresponde Todos los modelos numéricos son representaciones de la física que domina el comportamiento de un sistema. En el caso particular de la hidráulica, existen diferentes aproximaciones numéricas a los fenómenos físicos que determinan el comportamiento del flujo en un canal a superficie libre. En el caso particular del flujo permanente unidimensional, los modelos hidráulicos buscan estimar numéricamente la profundidad de la lámina de agua utilizando los conceptos del flujo gradualmente variado, conservación de la masa y conservaciones de la energía.

# EPANET. Historia. 

EPANET es un software de modelación hidráulica de sistemas a presión. Corresponde a un programa de dominio
púlico, desarrollado por la Agencia de Protección Ambiental de Estados Unidos y difundido ampliamente en 
el mundo para el desarrollo de actividades de consultoría, investigación aplicada, investigación teórica y
como software de gestión para todo tipo de programas de tuberías presurizadas.Si bien fue diseñado para 
el análisis de sistemas con agua potable, también puede ser utilizado para el análisis de cualquier 
fluido no compresible con flujo a presión.

La primera versión de EPANET fue lanzada en 1993 y posteriormente se lanzó EPANET 2, versión que dispone
de código libre en lenguaje C. 

El software permite realizar análisis hidráulicos en sistemas de tuberías presurizadas a partir de las 
características físicas de las tuberías (longitud, material, coeficiente de rugosidad, diámetro) y la 
dinámica de los nodos, los cuales puede incluir demandas de caudales (demanda constante o demanda variable).

El software permite integrar, además de las redes de tuberías y nodos, tanques de alimentación, sistemas
de bombeos y accesorios tipo válvulas a partir de la inclusión de coeficentes de pérdidas localizadas. 

Con el desarrollo de las herramientas computacionales, diseñadores y programadores de todo el mundo han
elaborado distintas aplicaciones compatibles con el software original, permitiendo una interacción entre
otros programas tales como: AutoCAD, QGis, ArcGis, SWMM, Python, R, entre otros. Esta interacción de 
software ha permitido aumentar el volumen de procesamiento, acortando los procesos de construccion de la
geometría, la inclusión de información y los análisis simultaneos para distintos escenarios. 

La versión original del programa fue desarrollada en inglés por la EPA y ha sido traducida al español por 
varias instituciones. En España y Latinoamérica una de las de mayor difusión es la desarrollada por la 
Universidad Politécnica de Valencia.

### Link de descarga del software. 

# Objetivo principal del curso. 
El objetivo general de este curso corresponde al estudio y aplicación del software de simulación hidráulica
EPANET, en su versión 2.2 en español. El curso se desarrolla a partir de la solición de diferentes ejercicios
aplicados tomando como punto de partida los fundamentos básicos de la hidráulica a presión, los conceptos de
conservación de la energía que incluyen los conceptos de pérdidas localizadas y por fricción y los fundamentos
de las redes abiertas y redes cerradas en un sistema presurizado.

# Objetivos secundarios del curso. 
**1.** Conceptualización de los fundamentos de la hidráulica a presión.

**2.** Análisis de las herramientas básicas del software de EPANET.

**3.** Aplicación del software de EPANET en problemas aplicados para la solución de probloemas en sistemas
       de flujo a presión.

**4.** Análisis de de las herramientas avanzadas del software de EPANET.

**5.** Análisis de los resultados para la toma de decisiones utilizando EPANET.

**6.** Conceptualización y aplicación de algunas herramientas complementarias para la programación de EPANET. 


# Contenido Programático

Con base en el alcance del curso y los objetivos de aprendizaje definidos en el apartado anterior se ha 
dividio el curso en tres módulo. El contenido de estos módulos permite que el estudiante aprenda de manera
gradual y escalonada el uso y aplicación de las herramientas del software. El estudiante no solo podrá
aplicar el sofwtare, sino también estará en la capacidad de analizar el orden de magnitud de los resultantes
y podrá tomar decisiones en futuros diseños o planes de gestión. 

A continuación se presentan el contenido programático, con una pequeña descripción de su temática y de las
actividades que el estudiante deberá realizar para completarlas. 

## Módulo No. 1 - Conceptos básicos de hidráulica a presión

| Actividad                                                                                                                                                                                                                                                                                                                       | Alcance                                             | 
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| [Conceptos generales de flujo a presión](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/bfbf1f4a437c912f38bd30ebad3c4b1efbedda50/ModulosClases/Modulo%20No.%201/Conceptos%20generales%20de%20flujo%20a%20presi%C3%B3n.md)                                                                                 | Descripción de los conceptos generales de los flujos a presión. Definiciones conceptuales de los fundamentos de la hidráulica. Descripción y detalle de las ecuaciones básicas que rigen los sistemas presurizados.                                          | 
| [Conservación de la masa. Caudal en flujos a presión](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/be22d58a4322199c62bd8b9341fdd5a6a01f2e17/ModulosClases/Modulo%20No.%201/Conservaci%C3%B3n%20de%20la%20energ%C3%ADa.md)                                                                                                           | Análisis y aplicación de la ecuación de conservación de energía. Aplicación de la ecuación de Bernoulli para sistemas con flujos a presión. Descripción de las partes que componen las ecuaciones.| 
| [Conservación de la energía](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/be22d58a4322199c62bd8b9341fdd5a6a01f2e17/ModulosClases/Modulo%20No.%201/Conservaci%C3%B3n%20de%20la%20energ%C3%ADa.md)                                                                                                        | Análisis y aplicación de la ecuación de conservación de energía. Aplicación de la ecuación de Bernoulli para sistemas con flujos a presión. Descripción de las partes que componen las ecuaciones.|  
| [Pérdidas de energía. Pérdidas localizadas y pérdidas por fricción](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/be22d58a4322199c62bd8b9341fdd5a6a01f2e17/ModulosClases/Modulo%20No.%201/P%C3%A9rdidas%20de%20energ%C3%ADa.%20P%C3%A9rdidas%20localizadas%20y%20p%C3%A9rdidas%20por%20fricci%C3%B3n.md) | Descripción de las pérdidas de energía localizadas utilizando la ecuación de Darcy - Weisbach.Revisión de los coeficientes de rugosidad de las tuberías. Análisis de las ecuación de pérdidas localizadas. Revisión de coeficientes de pérdidas localizadas. |  
| [Bombas. Conceptos y aplicaciones. Bombas en serie y en paralelo](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/be22d58a4322199c62bd8b9341fdd5a6a01f2e17/ModulosClases/Modulo%20No.%201/Conceptos%20de%20bombas%20hidr%C3%A1ulicas.md)                                                                                                   | Descripción de los tipos de bombas hidráulicas. Bombas en serie y en paralelo. Curvas de eficiencia de las bombas. Concepto de NPSH de las bombas. Revisión de sumergencia  |  
| [Conceptos de redes abiertas](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/be22d58a4322199c62bd8b9341fdd5a6a01f2e17/ModulosClases/Modulo%20No.%201/Conceptos%20de%20redes%20abiertas.md)                                                                                                                | Conceptos y aplicaciones de redes de tuberías abiertas.   | 
| [Conceptos de redes cerradas](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/be22d58a4322199c62bd8b9341fdd5a6a01f2e17/ModulosClases/Modulo%20No.%201/Conceptos%20de%20redes%20cerradas.md)                                                                                                                | Conceptos y aplicaciones de redes de tuberías cerradas.    |
| [Taller de aplicación de las unidades anteriores](https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/be22d58a4322199c62bd8b9341fdd5a6a01f2e17/ModulosClases/Modulo%20No.%201/Taller%20de%20aplicaci%C3%B3n%20de%20las%20tres%20unidades%20anteriores.md)                                                      | Planteamiento de ejercicios resueltos de los numerales anteriores. Planteamiento de ejercicios para que el estudiante pueda practicar lo aprendido.  | 

## Módulo No. 2 - Uso y aplicación básica de EPANET. Ventanas y herramientas

| Actividad                                                                                    | Alcance                                                                                                                                                                                                                                                                                                                                                                                         | 
|----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Generalidades de Epanet                                                                      | Detalle de las funcionalidades y aplicaciones del software EPANET. Descripción de las partes, ventanas y herramientas que conforman el software.                                                                                                                                                                                                                                                | 
| Elaboración y trazado de una red hidráulica. Construcción del esqueleto del modelo hidráulico | Detalle de las funcionalidades y aplicaciones del software EPANET. Descripción de las partes, ventanas y herramientas que conforman el software.                                                                                                                                                                                                                                                | 
| Alimentación del modelo Epanet. Elementos de la red| Un vez construido el esqueleto de la red, se ingresarán los elementos complementarios que componen la red. Entre los elementos y características de la red que se aprenderán a ingresar al modelo se tiene: diámetros, longitudes, nodos y coeficientes de rugosidad. En este módulo se enseñarán las herramientas que permiten adicionar,editar y eliminar accesorios, nodos, tanques y bombas. | 
|Resultados. Análisis y revisión| Con la red construida, los accesorios definidos y las características de la red, se describirán los procedimientos para la ejecución del modelo hidráulico y la extración de los resultados. Se aprenderá metodología para el análisis de la información utilizando herramientas de Office, herramientas SIG y las herramientas integradas directamente en EPANET.                              | 
|Taller de aplicación de las unidades anteriores| Planteamiento de ejercicios resueltos de los numerales anteriores. Planteamiento de ejercicios para que el estudiante pueda practicar lo aprendido.                                                                                                                                                                                                                                    | 

## Módulo No. 3 - Uso y aplicación intermedia de EPANET. 


| Actividad                                                                                                 | Alcance                                                                                                                                                                                                                                                                                               | 
|-----------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Inclusión de demanda variable en los nodos                                                                | Se definirán demandas variables en en los nodos que componen la red. Se describirá su aplicación real y se evaluarán los resultados a partir de la definición de diferentes tasas de demanda.                                                                                                         | 
| Ecuaciones para el cálculo de las pérdidas por fricción. Análisis de la variación de los resultados | En este módulo se describe conceptualmente las diferentes ecuaciones que utiliza Epanet para la determinación de las pérdidas por fricción en los sistemas a presión. Se realizará una comparación de los resultados, modificando las ecuaciones que estiman las pérdidas de energía.                 | 
|Inclusión de rociadores| Utilizando las herramientas de Epanet se simularán los accesorios tipo rociadores en sistema hidráulico a presión.                                                                                                                                                                                    | 
|Curvas de rendimiento| Utilizando las herramientas de Epanet se incluirán curvas de rendimiento de bombas hidráulicas. Se analizarán las características de una curva de rendimiento real y se analizará la variación de los caudales en un sistema hidráulico a presión cuando variando la curva de rendimiento de una bomba | 
|Tanque de alimentación asimétricos| Utilizando las herramientas de Epanet se incluirán tanques de alimentación con formas asimétrica (diferentes a un cubo o a un paralelepipedo) en un sistema hidráulico con una red de flujo a presión.                                                                                                | 
| Programación en Epanet.| A partir de diferentes herramientas de programación se realizará el cargue de información, edición de parámetros y análisis de información utilizando diferentes programadores de consola, entre ellos la integración de Epanet y Python                                                              |
|Taller de aplicación de las unidades anteriores| Planteamiento de ejercicios resueltos de los numerales anteriores. Planteamiento de ejercicios para que el estudiante pueda practicar lo aprendido. |

*En la siguiente imagen se presenta el contenido programático resumido en un diagrama de flujo.*

<div align="center">

  <img src="https://github.com/AndresOtalora92/CursoEpanetBasico-Intermedio/blob/e4e8cdc60110ffe29c5b52a9cf2aef657e770e28/.jpg/DiagramasCursob.svg" width="500px">

</div>

# Material del curso por módulos. Notas aclararorias

Tal como se describió anteriormente, se recomienda que el estudiante revise, estudie y analice la 
información contenida en cada submódulo, siguiendo el orden definido en el contenido programático. En el 
caso que el estudiante requiera la certificación del cursos,este deberá realizar las actividades 
y presentarlas al tutor siguiendo las instrucciones del caso.

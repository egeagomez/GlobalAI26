# Titulo y ponente
  -usar fondo slides.jpg para la pagina principal e incorporar AgentCamp Graphics 2 (1650 x 1150).png como logo de la conferencia. Estará en la pagina inicial a la derecha ocupando media pagina sin deformarlo
    - titulo Fabric + MCP: La Nueva Arquitectura Inteligente para Modelos Semánticos y Reports
    - añadir Miguel Egea como autor
# Gracias patrocinadores
Añade una diapositiva con patrocinio.jpg a pantalla completa para agradecer a los patrocinadores   
# Abstract
En esta sesión exploraremos cómo un servidor MCP puede transformar la forma en que equipos de datos diseñan, documentan y mantienen soluciones en Microsoft Fabric. Veremos cómo este MCP es capaz de parsear modelos semánticos y reports, convertirlos en modelos de clases estructurados, inferir dependencias reales entre informes y datasets, y generar automáticamente documentación técnica mediante IA. Además, mostraremos cómo puede crear nuevos modelos semánticos a partir de simples descripciones o del análisis de un informe existente, e incluso producir mockups SVG de reports para acelerar el diseño. Una charla para entender cómo la automatización inteligente puede reducir tiempos, errores y fricción en proyectos de BI modernos
# Objetivos. 
Escribe un objetivo que sirva para : 
"Muchos de los asistentes son expertos o al menos usuarios de inteligencia artificial en sus trabajos, se trata de compartir experiencia usando las nuevas tecnologías de agentes para mejorar, agilizar y ayudarnos en el dia a dia a los profesionales"
# Agenda.

# Formatos en PowerBI 
En este trozo de la presentacion hablaremos de como los cambios tras la entrada de Rui Romano en Microsoft han propiciado que los formatos sean mas abiertos. Hablaremos de que la definición de los modelos semánticos se ha hecho mayormente en YAML , aunque es una version que mezcla YAML y json y que  eso hace que librerias de python específicas de YAML no sirvan para parser estructura.
Hablaremos de que algunos ambitos de uso de este formato son
- Unificacion de nomenclatura
- Detección de medidas duplicadas
- Generación de particiones al vuelo
- integracion con CI-CD, 

Al principio se grababa en formato .pbix que era un formato que básicamente era un zip que contenía
- MetDatos del modelo semántico contenido
- MetaDatos de los informes
- los datos en si mismos como cache.abf
Esa misma informacion está ahora, pero no en un único json, como consecuencia la integración con repositorios de código basados en git resulta muy adecuada a partir de este momento

En el archivo DimCustomer.tmdl tiene un ejemplo de código tmdl que parseamos , no quiero ponerlo todo sino algo resaltable para que se entienda la estructura

Lanzar ideas de lo sencillo que resulta habilitar una pipeline de azure devops que documente --lamando a nuestro mcp y usando jinja por ejemplo-- de manera que la documentacion siempre esté actualizada. Que compruebe guias de estilos, en definitiva que use procesos complejos de ia para garantizar la calidad tanto de la información subyacente, como del aspecto, modelo etc. 

En este punto usa todos los repositorios de iconos o graficos que consideres oportuno de internet para hacer una animación del proceso de dev-ops incluyendo la pull request y los agentes de ia.

Completamos el repaso a las funcionalidades de powerbi añadiendo referencias al formato pbir. Indicaremos que las opciones ahora permiten guardar en un formato que ya separa los visuales por carpetas y que cada objeto, visual, pagina, etc es un fichero json, lo que ayuda a los controles de código fuentes. 

En el archivo visual.json tienes un ejemplo de visual, no quiero poner todo que abruma, quiero mostrar lo mas resaltable que nos sirve para encontrar columnas y medidas en nuestro proceso.


# Model Context Protocol  MCP
Hablaremos del paso a paso de  implementar un servidor MCP en python, con los detalles tecnicos en modo secuencia  desde la concepcion, herencia, decoración de métodos, hasta que esté corriendo , haz de 3 a cuatro diapositivas con esto

Hablaremos del concepto de vibe coding y como usando github copilot estas tareas se pueden generar casi 100% automaticas, incluye como crear guarda railes, como hacer que el código quede estructurado en clases y la tentacion que es de hacer "spaguetti programing" a la que te descuides, que se use siempre un sistema de versión de código y ramas y que se repase, porque no basta con que funcione sino que hay que mantenerlo, y esa tarea se puede complicar mucho si no tenemos la comprensión de lo que hace el código.

Me gustaria resaltar el mensaje de que la figura del experto, no solo en programación sino en la materia que resuelva el MCP sigue resultando muy importante en la opinión del presentador. 

Hablaremos de que para usar el mcp podemos usar github copilot y daremos unas pinceladas de lo que habría que hacer

Despues hablaremos de que sin embargo la forma mas sencilla de probarlo es Claude Desktop, contaremos lo que se configura y pasaremos a la demostración.

# Demostración

# preguntas
# Agradecimientos
Aquí pon la frase del maestro Fernando G. Guerrero "Comparte lo que sepas, aprende lo que no", en español y en ingles y atribuyeselo a fernando. 

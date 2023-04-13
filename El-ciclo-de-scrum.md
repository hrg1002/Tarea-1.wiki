# Comprometidos e implicaciones 
## Resumen 
Cuando hay un proyecto en desarrollo, las personas que intervienen pueden diferenciarse entre "__comprometidos__" (intervienen en la construcción del producto o servicio) e "__implicados__" (dirección, gerencia...). Esto se asimila a un cerdo y una gallina, donde el jamón implica estar comprometido y los huevos, sólo implicarse, por lo que los nombres de ambos animales son adoptados para llamar a las personas de un proyecto.
## Diagrama conceptual 
![Untitled (2)](https://user-images.githubusercontent.com/126702795/231003605-d63f7818-b47e-4861-95fc-8e508b9d3a7a.jpg)

# Roles
## Resumen 
Hay tres roles principales en el desarrollo de un producto:
- __Propietario:__ toma las decisiones del cliente, una única persona. Su responsabilidad es el valor del producto. En empresas suelen ser los responsables de marketing.
Asume el desarrollo y administración de la pila del producto (decide como será y el orden de construcción) y la exposición de la visión del producto e historias de usuario (conoce el plan, la inversión, las ganancias...). Ha de estar al corriente del mercado.
- __Desarrollador:__ realiza un incremento de cada sprint. Entre 3 y 9 desarrolladores. Son multifuncionales, aunque pueden estar especializados en áreas concretas.
Hay dos diferencias respecto a las responsabilidades:
(1) Grupo de trabajo: las personas tienen asignación específica de tareas. Jefe en común pero cada uno responde de forma individual.
(2) Equipo: espíritu de colaboración y propósito común. Los desarrolladores se autogestionan para trabajar y responder de forma conjunta. No hay un gestor. Todos familiarizados con scrum.
- __Scrum master:__ responsable del cumplimiento de las reglas del marco de scrum. Se asegura de que son entendidas por la organización y que se trabaja conforme a ellas. Responsabilidad moderar las reuniones de scrum diarias, gestionar las dificultades, solucionar los impedimentos...
## Diagrama conceptual 
![Mind Map](https://user-images.githubusercontent.com/126702795/230793687-8c3e50b3-b967-4ce9-9d67-7af5584f069b.jpg)

# Artefactos
## Resumen 
Los artefactos son las herramientas de construir. ´
Podemos destacar 3:
- __Pila del producto:__ registra y prioriza los requisitos desde la visión del cliente.
Es un inventario dinámico de funcionalidades, mejoras, tecnología y correcciones de errores que deben incorporarse al producto a través de sucesivos sprints. Representa todo lo que esperan clientes, usuarios y otras partes interesadas. Al comienzo del proyecto, la pila contiene pocos requisitos, que se expandirán y cambiarán a medida que avance el desarrollo. La pila se mantiene y ordena por el propietario del producto en función de su prioridad, y el nivel de detalle de cada historia de usuario es proporcional a su prioridad. Las tareas de priorización, refinamiento y pre-estimación de las historias se realizan antes del sprint, y se realizan de forma colaborativa entre el propietario del producto y los desarrolladores. El objetivo de la pila del producto es describir el estado que tendrá el producto en el futuro y que dibuja la visión compartida por el equipo para planificar.
- __Pila del sprint:__ refleja los requisitos desde la visión de los desarrolladores, y las tareas necesarias para construir las historias de usuario, que se descomponen en unidades de tamaño adecuado para monitorizar el avance. Todo el equipo colabora e indica el esfuerzo que se prevée. Las tareas más difíciles se trocean. La pila proporciona una comunicación visual del estado del avance, que incluya la lista de tareas, la persona responsable y el estado y esfuerzo para completarla.
- __Incremento:__ resultado de cada sprint en condiciones de ser entregado. Los prototipos, módulos o partes pendientes de pruebas no se consideran incrementos. En idealmente, cada elemento de la pila del producto se refiere a funcionalidades entregables y se produce un incremento en cada iteración/sprint. Sin embargo, el primer sprint suele ser una excepción y se llama "sprint cero". Si la parte desarrollada requiere documentación o procesos de validación y verificación documentados, estos también deben estar completos para considerar el incremento "terminado" o "done". El objetivo del incremento es cumplir con las medidas de calidad requeridas para el producto y no se considera terminado hasta que se cumpla la "definición de hecho" compartida por todo el equipo.

También: 
- __Gráfico de avance:__ indica trabajo pendiente
- __Gráfico de producto:__ mide cuánto se ha construido
- __Definition of Ready:__ define cuándo una historia está lista
- __Definition of Done:__ criterios para determinar si está terminada una parte del trabajo

## Diagrama conceptual 
![Mind Map (1)](https://user-images.githubusercontent.com/126702795/230795217-d07a5fe0-8ed4-44b8-902a-49830898b988.jpg)

# Eventos
## Resumen 
En Scrum, existen prácticas y actividades que forman parte de la rutina de trabajo del equipo de desarrollo. Algunas de estas son:

- __Sprint:__ evento clave de Scrum para mantener un ritmo de avance continuo, durante el cual se construye un incremento del producto. La duración recomendada del sprint es de 4 semanas o menos, y marca el ritmo de avance diario y las reuniones de planificación, revisión y retrospectiva del sprint. En implementaciones más maduras de Scrum, es posible separar las reuniones del ámbito del sprint para tener mayor flexibilidad.

- __Reunión de planificación del sprint:__ Marca el inicio de cada sprint y es en ella donde se determina el objetivo del sprint y las tareas necesarias para alcanzarlo .La reunión de planificación del sprint es el inicio de cada sprint en Scrum. En ella, el propietario del producto expone en qué forma el producto puede incrementar su valor con el resultado del sprint que se va a realizar, los desarrolladores determinan los elementos de la pila del producto que van a realizar y descomponen cada elemento en tareas que se deberían poder realizar en un día de trabajo o menos. La reunión se recomienda articular en dos partes de duración similar, separadas por una pausa.

- __Scrum diario:__ La reunión diaria de Scrum breve en la que se establece el plan para las 24 horas siguientes. En la reunión están presentes todos los desarrolladores y se actualiza sobre la pila del sprint el esfuerzo que estima pendiente en las tareas asignadas. Los desarrolladores son responsables de esta reunión. Se trata de una de comunicación entre el equipo para compartir el estado del trabajo, chequear el ritmo de avance y colaborar en posibles dificultades. El scrum master realizará las gestiones adecuadas para resolver estas últimas tras la reunión

- __Revisión del sprint:__ análisis del incremento y aportación de sugerencias. Asiste todo el equipo scrum y cualquier persona interesada en el proyecto. En ella se presentan las historias de usuario que se planificaron y las que se han desarrollado, así como los impedimentos encontrados. El objetivo es marcar el ritmo de construcción y la trayectoria de la visión del producto, permitiendo que los interesados aporten sugerencias para seguir evolucionando. La reunión es informal y muestra el resultado de la iteración en funcionamiento, pudiendo incluir documentación técnica o de usuario según el proyecto. Los desarrolladores exponen el objetivo del sprint y se abre un turno de preguntas y sugerencias para que el propietario del producto y el equipo en general puedan mejorar la visión del producto. 
 
- __Retrospectiva del sprint:__ práctica de scrum que se realiza al final de cada sprint para reflexionar sobre la forma de trabajar del equipo scrum. Se identifican fortalezas y debilidades, y se planifican acciones de mejora. Es importante que participen todos los miembros del equipo, incluyendo al propietario de producto, y que se centren en el "cómo" se está trabajando en lugar del "qué" se está construyendo.
## Diagrama conceptual 
![SOFTWARE (2)](https://user-images.githubusercontent.com/126705310/230991613-94832072-27ab-464f-bd6e-b661b3fa4735.jpg)


# Medición y estimación ágil
## Resumen 
El control y medición del desarrollo del proyecto es clave a este. Para realizar dicha medición hemos de aceptar dos conceptos. El primero, el tiempo restante a la finalización del proyecto es el que se mide, no al tiempo realizado. El segundo, implica que la medición se realiza con unidades relativas. Esto se debe a que pueden surgir imprevistos, o cambios que aceleran el proceso.
Para medir el tiempo se necesitan unidades y criterios de cuantificación, generalmente relevantes al producto a desarrollo. Las unidades más comunes son los puntos o historia de puntos, dependerá de la organización.
	Este tipo de medición ayuda a comprender la dificultad de la tarea, para cada miembro de desarrolladores. Por eso, lo ideal es que la persona que realizará la tarea sea la que estime el tiempo que requerirá dicha tarea. 
	La velocidad será equivalente a la cantidad de trabajo hecho por el equipo por cada sprint. En caso de que el sprint dure mucho más que lo normal, la velocidad será cantidad de trabajo por unidad de tiempo.
	En cuanto a la creación de un calendario de realización de tareas, se tiene en cuenta dos conceptos; tiempo ideal, y tiempo real.  Tiempo ideal se define como el tiempo que requiere el desarrollo del proyecto en condiciones óptimas. El tiempo real, como bien indica su nombre, es el tiempo realmente invertido en la realización del proyecto. Es importante entender la diferencia entre estos conceptos para evitar retrasos, o estrés adicional para realizar la meta indicada.
## Diagrama conceptual
![Untitled](https://user-images.githubusercontent.com/126705310/230991716-be73f678-9da6-4148-beb6-6b8c4880fadb.jpg)


# Conjunto
## Preguntas
1. ¿Cuál de los tres artefactos expuestos es el más efectivo?
2. ¿En que consiste la retrospectiva del sprint en los eventos?
3. ¿Qué funciones tiene el rol de desarrollador ?
4. ¿Diferencia entre tiempo real y tiempo ideal ?
5. ¿Quiénes participan en la revisión del sprint?
## Respuestas
1. El más efectivo en este caso sería el incremento ya que su principal misión es indicarnos los resultados de cada sprint y el estado del producto que vamos a ofrecer al cliente, lo que nos permite saber si es correcto y cumple las condiciones que se requerían. Es una especie de herramienta que nos sirve para echar un vistazo final antes de entregar el producto final.

2. Esta práctica consiste en el trabajo en equipo del scrum. En ella se identifican Se identifican fortalezas y debilidades para planificar una lista de mejoras. Es necesaria la participación de todos los miembros del equipo y propietario del producto, centrándose en el 'como' se trabaja y no el 'que' se esta construyendo.

3. Su principal función es realizar incrementos de cada sprint, lo que se traduce a realizar el trabajo propuesto en cada uno de ellos, lo que son distintos pasos que nos llevarán a terminar el proyecto. Básicamente se encarga de que el proyecto avance, y aunque son multifuncionales, suelen especializarse en un área concreta. Están familiarizados con scrum y lo utilizan para cerciorarse del avance y como seguimiento.

4. El tiempo real es el que se invierte realmente en el proyecto mientras que el tiempo ideal es el que se estima tardar en condiciones óptimas. 

5. En este caso como tratamos de verificar que el proyecto este en perfectas condiciones participaran los integrantes del proyecto y aquellos interesados en él. 

## Glosario de términos
- __Comprometido:__ intervienen directamente en la construcción del producto.
- __Implicado:__ otras partes interesadas, tales como dirección, gerencia,
comerciales, marketing...
- __Desarrollador:__ desarrolla incremento de Sprint.
- __Scrum Master:__ responsable del cumplimiento de las reglas.
- __Pila del producto:__ registra y prioriza requisitos desde punto de vista del cliente.
- __Pila del Sprint:__ refleja los requisitos desde el punto de vista de los desarrolladores
- __Incremento:__ parte del producto que se produce en un Sprint en condiciones de entregar
- __Sprint:__ periodo de tiempo acotado durante el que se incrementa el producto
- __Scrum:__ reunión diaria breve para sincronizar y establecer el plan
- __Puntos de historia:__ unidades relativas para estimar de forma ágil
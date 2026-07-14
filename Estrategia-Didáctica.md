## Fase 1: Administración de Sistemas

La estrategia de aprendizaje se basa en la sucesión alternada de clases teórico-demostrativas (a cargo del docente) y clases prácticas (centradas en los alumnos). Todo tema comienza con una clase de demostración, la cual se graba siempre para que el alumno, cuando vuelva a su casa terminar el proyecto, pueda revisar los pequeños detalles.
 
Las dos clases siguientes serán netamente prácticas (horas de taller). El alumno tiene de guía el video, y al mismo profesor. El alumno replicará la demostración. Como aliciente, desde una perspectiva lúdica, y con el objeto de lograr un Aprendizaje Significativo, el alumno puede ajustar la entrega a sus deseos y necesidades, en tanto cumpla la complejidad mínima de la demostración.
Por ejemplo, si tiene conocimientos de Javascript, puede armar su demostración en base a una instalación de NodeJS, en lugar del Python usado en el ejemplo. O puede montar una página web que sirva a sus fines, hobby, proyecto personal, o incluso trabajo de un cliente, en lugar del ejemplo genérico del profesor.

### Dinámica Áulica: Fase de ZDP (Zona de Desarrollo Pŕoximo) y Método Socrático en grupo

Mesa redonda y roles: La fase de configuración inicial la "timonea" el alumno que tenga más dudas, bajo una modalidad de Pair Programming con el docente, haciendo circular otro teclado y otro mouse, además del que tiene en la notebook. Si el alumno se atasca irremediablemente, y nadie sabe seguir, el profesor avisa “ok, tomo el control”
Rol del docente: El profesor no se aparta, no “camina”: lleva el ritmo e indica los pasos como si fuera un compañero de trabajo que ya lleva años en la empresa. Ante las dudas, destraba preguntando de forma socrática: ¿Seguro que vas a correr ese comando? ¿Qué te está diciendo ese error? ¿Qué faltó primero? 

El profesor arbitra, convierte los aportes de los compañeros en hipótesis, e induce el ensayo y error aprovechando los conocimientos previos del grupo. Incluso si sabe que el siguiente paso fallará, deja que los alumnos fallen, para que luego lo expliquen.
Gestión del error y resiliencia: Antes de comenzar, el profesor prepara un container y le genera un snapshot (foto del sistema estable). Como no está esquivando los errores, deja que se generen para que los alumnos comprueben la validez de sus hipótesis. Si el container se rompe, el profesor restaura la snapshot y el ciclo comienza de nuevo, limpio. El objetivo es que adquieran resiliencia: mil intentos y un invento (Anteojito y Antifaz, 2025).

### Rotación

Con el primer sistema ya configurado entre todos, el resto pasa a la siguiente Fase: replican la configuración cada uno. El alumno que "timoneó" la configuración, queda como ayudante de cátedra por el resto de la clase. A la clase siguiente, el profesor escoge a otro alumno para tomar el timón.

### Fase personal del alumno

Tras haber pasado la fase grupal, en el servidor de Desarrollo del Laboratorio, cada alumno debe configurar su propia versión del sistema que hicieron entre todos, en su propio container (un sistema operativo completo tipo LXC). El profesor tiene acceso por si el alumno se traba.

### Flujo de trabajo (CI/CD)

Todo el proyecto se mantiene versionado en GIT mediante ramas. Antes de pasar a producción, el alumno debe mezclar (mergear) su trabajo a la rama principal (master). Una vez que el Home-Lab funciona correctamente, se despliega en el servidor de producción.

### Orientación profesional

Los containers, los proyectos y los repositorios en GIT de cada alumno quedan online y operativos, sirviendo como portafolio para el Currículum Vitae del alumno. Los alumnos deben cuidar sus containers, y generar documentación técnica en el repositorio. Esto le permitirá mostrarlos en vivo a los reclutadores de las empresas durante futuras pruebas técnicas. Puesto que ambos elementos (sistema andando, y repositorio con el código e instrucciones) es en lo que más se fijan en las pruebas técnicas, se augura una entrevista de trabajo sumamente fructífera.

## Fase de Administración de Sistemas Avanzados

La estrategia se basa en la sucesión alternada de clases teórico-demostrativas (a cargo del docente) y clases prácticas (centradas en los alumnos). Todo tema comienza con una clase de demostración, la cual se graba siempre para que el alumno, cuando vuelva a su casa terminar el proyecto, pueda revisar los pequeños detalles. 

Las dos clases siguientes serán netamente prácticas (horas de taller), organizadas en base a un proyecto grupal de tipo empresarial, en el cual el curso entero parte de una situación clásica de empresas ortodoxas: un sistema monolítico ya no puede escalar. Hay que desarmar en grupo al monolito mediante microservicios y balanceadores. Luego hay escalar, mantener y defender.

El trabajo se basa en un repositorio de código donde el proyecto se formará en grupo. Cada alumno obtiene porciones de código que luego debe ramificar, completar y entregar.

Cada alumno tiene su VPS: un servidor propio donde ir montando servicios. Debe configurar Linux y diversas herramientas. Debe además conectarse desde su notebook, equipo o notebook facilitada por el docente.

Cada entrega va acompañada de la configuración y revisión del CI/CD: entrega continua, mezcla de versiones, configuración de ambientes de prueba y de producción. En el argot se le llama “deploy”, o “despliegue”.

El sistema final queda en línea para siempre en el servidor del colegio, de modo que sirva para que el alumno muestre cómo portfolio en su Curriculum Vitae.

Sus contribuciones deben contar con ticket de trabajo. Cada rama de GIT debe estar asociada a un ticket, y el ticket no pasa a Completado hasta contar con la documentación técnica en Markdown: los reclutadores siempre miran en la calidad del código, la buenas prácticas, la coherencia, lógica empleada, y fundamentalmente, que aquello que muestra el aspirante al empleo sea un sistema andando, no solo un prototipo.
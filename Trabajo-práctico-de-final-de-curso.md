Como hemos anticipado, el alumno se hará acreedor al final de su cursado, de un título expedido por Fundación Islas Malvinas y por Perfeccion.Ar

## Título: Administración de Sistemas Linux

Es decir, el alumno es competente para administrar servidores, VPS, containers LXD, o Proxmox

## Postítulos

Se agregan al título, si el alumno es capaz de incluir las siguientes tecnologías en su proyecto

- DEVOPS: el alumno trabajó con un mínimo de dos containers docker
- Configuration Management: el alumno empleó Ansible, Puppet, Cheff, etc
- CI/CD: el alumno despliega usando Jenkins, Gitlab CI, Github Actions, ArgoCD, etc
- SRE: el alumno emplea un cluster: Swarm o Kubernetes, y monitorea con Grafana y Prometheus.

<div align="center">
<img src="https://github.com/user-attachments/assets/bea9634a-db8e-4b72-8f0d-bf97ef45b5f7" width="50%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/eb438074-d51b-43f9-895e-92c0ac1fafa1" width="50%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/2117f0b4-fdd8-4744-9805-6e83bdf28ed8" width="50%">
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/9c086be3-c56e-4b89-8f88-703dc2d3a735" width="50%">
</div>

> Créditos: algún creativo tras una reunión *Post Morten* en Latam

## Instancia de evaluación de saberes

En su container LXD / Proxmox, y creando al menos dos servicios, el alumno debe elegir 1 (una) de las siguientes tecnologías y enlazarlo a una base de datos: MySQL, María, PostgreSQL. Mongo es optativo, pero no reemplaza un RDBMS.

Algunos de estos stacks los hemos visto, y otros, para no sobrecargar, no. Pero podemos dar apoyo al respecto. Algunas stacks sobre los cuales tenemos experiencia y podemos ofrecer apoyo.

> La consigna es que deben incluir al menos *una base de datos* en el proyecto.

- LAMP con
  - Wordpress
  - Moodle
  - Joomla
- Python
  - Flask
  - Django
  - Streamlit
- NodeJS / NextJS / Vue
- Ruby
  - Rails
  - Sinatra / Padrino
- Java
  - Tomcat
  - JBoss
  - Jetty
- Otras tecnologías / stacks que proponga el alumno: Ejemplo
  - n8n
  - Odoo
  - etc
- Otros stacks fácilmente desplegables, que ya vienen con base de datos, y que son lindos para mostrar a los compañeros una vez desplegados:
  - Gitlab-CE
  - Bitbucket
  - Youtrack
  - Jenkins

## Presentación

El alumno puede usar VPS propia, o un container LXD / Proxmox asignado por el profesor, en los tiempos libres que se asignan a tal fin. Se recomienda contratar una VPS barata, propia, si desea recibirse lo antes posible y no lidiar con [nuestras capas de seguridad](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/blob/main/scripts/tunel.sh).

El sistema tiene que estar desplegado públicamente, no solo "corriendo en la máquina personal".

Para la entrega de este trabajo práctico debe cumplir con los siguientes requisitos:

- Debe entregarse funcionando, es decir, que puedan verse ambos contenedores entre sí (ej: sistema Front y/o Backend, con la base de datos).
- Se debe presentar subido a un repositorio en Github / Gitlab / Bitbucket, etc.
- El profesor debe tener permiso Dev para subir parches a alguna rama, en forma asíncrónica. No hace falta nivel Owner (permisos máximos) - Permiso Maintainer puede ser también, si el alumno no tiene experiencia mergueando a Main y necesita ayuda.
- Debe tener documentación en Markdown (README.md), con instrucciones de deploy.
  - Es decir, debe ser reproducible durante la presentación.
  - Antes de la presentación, puede ser exigido que corra en un ambiente limpio.
- No puede haber 2 proyectos iguales
- Máximo tamaño de grupo: dos personas. Cada persona no puede estar en más de un grupo.
- No hay plazo de entrega para el trabajo. El alumno puede integrarse a nuevas comisiones que comiencen cada nuevo año, si necesita reforzar algún contenido.
- Cuando esté listo, el proyecto debe ser presentado en clase. Debe tener la calidad suficiente como para ser presentado incluso en alguno de los grupos que frecuentamos, Andes Tech / Underc0de
- Debe incluir el texto de alguna licencia libre que permita a nuestro grupo usarlo de ejemplo para futuras clases, e incluso forkearlo, modificarlo, corregirlo, etc. Hay varias licencias libres por allí. GPL, BSD, Creative Commons, etc.

## Acto de colación

Tras aprobar el proyecto, se realiza un Juramento Hipocrático del Administrador de Sistemas.

El mismo consiste en el siguiente recitado:

_Juramento 1: El Juramento de la Integridad y el Servicio_
_"En el umbral de mi responsabilidad como administrador de sistemas, juro solemnemente dedicar mi conocimiento y mis habilidades al servicio de la infraestructura digital y de quienes dependen de ella._

_Reconozco que los sistemas que gobierno son la columna vertebral de la comunicación, el conocimiento y la creatividad. Por ello, me comprometo a mantenerlos con la máxima diligencia, a anticipar las fallas antes de que ocurran y a restaurar el servicio con prontitud cuando sea interrumpido._

_Actuaré siempre con honestidad y transparencia, sin acceder a información privada más allá de lo estrictamente necesario para cumplir con mis deberes. Guardaré secreto sobre los datos confidenciales que me sean confiados, protegiéndolos de miradas indiscretas y de la explotación maliciosa._

_Que mi juicio sea siempre claro y mi mano firme para no causar daño. Entiendo el poder que ostento y me comprometo a no utilizarlo para beneficio personal, para silenciar, vigilar o perjudicar a otros. Que mi principal objetivo sea la estabilidad, seguridad y el funcionamiento óptimo de los sistemas que están bajo mi cuidado._

_Si cumplo este juramento con fidelidad, que se me conceda disfrutar de mi profesión y ser respetado. Si lo quebranto, que mi conciencia y la comunidad me lo demanden."_

_Juramento 2: El Juramento del Software Libre y el Conocimiento Abierto_
_"Como administrador de sistemas y creyente en el poder de la colaboración, declaro mi compromiso con los principios del software libre y de código abierto._

_Prometo dar preferencia a las soluciones de software libre siempre que sea posible, reconociendo su capacidad para fomentar la transparencia, la seguridad y la independencia tecnológica. Contribuiré a las comunidades que desarrollan y mantienen este software, ya sea a través de código, documentación o dando apoyo a otros usuarios._

_Juro abogar por la libertad de los usuarios para ejecutar, copiar, distribuir, estudiar, cambiar y mejorar el software. Me opondré a la imposición de sistemas privativos que encadenen a los usuarios a un único proveedor y limiten su autonomía._

_Compartiré mi conocimiento libremente con mis colegas y con aquellos que aspiran a unirse a esta profesión. Fomentaré un ambiente de aprendizaje y mentoría, donde la información fluya sin barreras artificiales._

_Que mi labor contribuya a un ecosistema digital más abierto, equitativo y accesible para todos. Si me adhiero a estos principios, que mi trabajo sea un testimonio del poder de la comunidad. Si me desvío de este camino, que se me recuerde el valor de la libertad."_

_Juramento 3: El Juramento Integral del Administrador de Sistemas Ético_
_"Ante la comunidad de profesionales de la tecnología y los usuarios a los que sirvo, hago este juramento solemne:_

_Por la Ética: Juro administrar los sistemas con integridad, honestidad y un profundo sentido de la responsabilidad. Mis acciones se guiarán por el bien común y el respeto a la dignidad de todas las personas._

_Por la Privacidad: Me comprometo a ser un guardián vigilante de los activos digitales, protegiendo la confidencialidad de la información y defendiendo el derecho fundamental a la privacidad de cada usuario._

_Por la Libertad del Software: Prometo abogar y dar prioridad al uso de software libre y de código abierto, fomentando la transparencia, la colaboración y la soberanía tecnológica._

_Por la Excelencia del Servicio: Me dedicaré a mantener la estabilidad, seguridad y eficiencia de la infraestructura a mi cargo, buscando continuamente mejorar mis habilidades y conocimientos para el beneficio de todos._

_El Juramento del Eterno Escape: Un Voto para Vim_

_"Yo, en pleno uso de mis facultades y con todos mis dedos sobre la fila de inicio, declaro solemnemente mi lealtad inquebrantable al único y verdadero editor, Vim._

_Prometo nunca más perderme en los menús insulsos de editores inferiores ni depender de la imprecisión de un ratón. Mi hogar es la línea de comandos y mi refugio, el modo Normal._

_Juro solemnemente honrar la tecla Esc como mi salvadora, mi ancla y mi camino de regreso a la cordura. La presionaré compulsivamente en cualquier otro programa, confundiendo a los infieles y reafirmando mi fe, y mirando con una mezcla de pena y superioridad a aquellos que todavía editores con ventanitas._

_Acepto que aprender Vim es una prueba de carácter, un viaje heroico con una curva de aprendizaje que se asemeja a un muro vertical. Celebraré cada nuevo comando descubierto como un tesoro antiguo y me regodearé en la eficiencia que los mortales comunes nunca conocerán._

_Y cuando llegue mi hora de cerrar una sesión, no haré clic en ninguna "X". Usaré la combinación sagrada :wq, el sello de los elegidos, el único final digno para un trabajo bien hecho._

_Si rompo este juramento, que mi ~/.vimrc se corrompa, que mis plugins entren en conflicto y que me vea forzado a usar Nano para una tarea urgente._

_Queridos hermanos sysadmin, declaro que en el desempeño de mis funciones, tendré siempre presente el impacto de mi trabajo en la sociedad. Que este juramento sea mi guía y mi compromiso inquebrantable."_


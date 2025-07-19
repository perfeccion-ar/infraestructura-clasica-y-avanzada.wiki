Para el cursado de Kubernetes, establecemos tres ambientes

- Dev: en la propia máquina de los alumnos. Puede ser microk8s, minikube, etc. Por la simpleza en su instalación, no lo hemos desarrollado (todavía) aquí.
- Staging: en el Proxmox del Grupo, que mantenemos en bunker4.perfeccion.ar
- Producción: en algún cluster que levantamos a demanda, y de a ratos con AWS (Javier) o Gcloud (Sergio)

<div align="center">
<img src="https://github.com/user-attachments/assets/af53dbeb-6703-43d5-8730-6b2dea11fb7e" width="70%">
</div>

## Kubernetes Staging: Bitácora de pasos realizados

Observe la siguiente captura de pantalla

<img width="649" height="543" alt="image" src="https://github.com/user-attachments/assets/2de19b27-4f92-4684-b840-16ea30a5d0fe" />

Aquí puede la dirección http del PVE del Proxmox. Es decir, puede ver al "Hypervisor" propiamente dicho.

Solicite acceso, si no lo tiene, a una versión limitada de este Dashboard, para poder acceder a su container.

Además, 

- En (1) puede ver al master Kubernetes que hemos armado con microk8s
- En (2) puede ver algunos containers de alumnos
- En (3) puede ver al Bastión

Lo ideal es que el alumno **no tenga acceso SSH ni consola PVE al masterk8s**. Es decir, se busca que tenga la misma limitación que si contrata un AKS, un EKS o un GKS: Kubernetes contratados en el Cloud, donde técnicamente, no es necesario, ni deben llegar ni al Master ni a los nodos Workers, más que con la utilidad kubectl.

Entendiendo esto, el alumno accederá con kubectl a la API de nuestro Master Microk8s, de dos formas

1. Desde su container, emulando en cierta forma a los [Cloud Shell de los Clouds](https://cloud.google.com/shell/docs/launching-cloud-shell?hl=es-419).

2. Desde su casa, mediante el túnel. También mediante kubectl, o mediante alguna herramienta gráfica como KubeLens

## Acceso al Microk8s desde el container

Solicite la creación, si no lo tiene, de un container en el grupo. Los pasos que haremos no son muy especiales:

Creamos un CT (Container)

<img width="1439" height="265" alt="image" src="https://github.com/user-attachments/assets/7fab688c-7d18-4fa5-8883-f8f5c562ed51" />

<img width="712" height="280" alt="image" src="https://github.com/user-attachments/assets/a4b49109-2bfe-4c6e-b8f2-ef9e956b32ac" />





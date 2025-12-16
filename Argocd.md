> Para acceder vea https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes#t%C3%BAnel-para-el-kubectl-por-consola

# Experiencia dic 2025

Instalado por Adrián mediante estas instrucciones: 

- https://www.youtube.com/watch?v=pJCfvREZFdU
- https://github.com/TheAutomationRules/argocd/blob/main/Video_01/README.md

La única diferencia es que la conexión al servicio no anduvo, luego lo investigamos bien, porque nosotros tenemos mas capas de red, y porque el tutorial estaba basado en Minikube, no en Microk8s

La conexión la hicimos al pod, no al service

Para reproducir: chequear con `kubectl get ns` [si tenemos el túnel andando](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes#t%C3%BAnel-para-el-kubectl-por-consola). No debería ser uno de nuestros containers adentro del Proxmox, porque necesitamos un navegador completo.

Debemos además tener [el `.kube/config` bien configurado](https://github.com/perfeccion-ar/infraestructura-clasica-y-avanzada/wiki/Kubernetes#el-archivo-de-contexto).

Si llegamos bien al cluster, buscamos este pod:

    ❯ kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-server                                                             ⏎
    NAME                             READY   STATUS    RESTARTS        AGE
    argocd-server-565799988d-tnb6p   1/1     Running   293 (17m ago)   3d1h

Ya tenemos el nombre del pod. Si lo editamos con `kubectl edit pod argocd-server-565799988d-tnb6p -n argocd`y lo miramos un poco, vamos a enterarnos que exhibe el 8080, no el 443. Nos proxeamos ahí:

    ❯ kubectl port-forward pod/argocd-server-565799988d-tnb6p -n argocd 8080:8080

Y listo, ya se puede usar entrando a http://localhost:8080

Para la clave:

    ❯ kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath={.data.password} | base64 -d                              ⏎

Clave obtenida (no hay peligro que se vea aquí): SzmMdjAj6oNq6g8i (usuario admin)

## Acceso por terminal

Además de usar un navegador apuntado a http://localhost:8080, también podemos conectarnos a un shell llamado **argocd**

Para instalar ese shell en Archlinux:

    sudo pacman -S argocd

Para instalar en Ubuntu

- https://www.dropvps.com/blog/install-argocd-cli-ubuntu-25-10/

Ahora si, veamos que se puede hacer con esa shell. Primero, nos conectamos:

```shell
argocd login localhost:8080                                                                                                                                                                                                                                           
WARNING: server certificate had error: error creating connection: tls: failed to verify certificate: x509: certificate signed by unknown authority. Proceed insecurely (y/n)? y

Username: admin
Password: 
'admin:login' logged in successfully
Context 'localhost:8080' updated
```

Allí se pueden lanzar algunos comandos, como

    argocd account update-password

TODO: Continuar video e instrucciones en https://github.com/TheAutomationRules/argocd/blob/main/Video_01/README.md
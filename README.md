# Despliegue de una aplicación con Argo CD y Kubernetes (GitOps)

Este repositorio es la **fuente de verdad** de una aplicación web desplegada en Kubernetes.
Argo CD observa la carpeta `k8s/` y sincroniza automáticamente cualquier cambio con el clúster.

## Estructura

```
k8s/
  deployment.yml   # Deployment: 2 réplicas, labels/selectors, requests/limits, puerto 80
  service.yml      # Service NodePort 30080 -> targetPort 80
  hpa.yml          # HPA: min 2, max 5, CPU objetivo 50 %
argocd/
  application.yml  # Aplicación de Argo CD con Automated Sync (prune + selfHeal)
```

> `argocd/application.yml` ignora `spec.replicas` del Deployment para que Argo CD no pelee con el HPA
> (sin esto, *Self Heal* regresaría siempre a 2 réplicas). Si creas la app desde la interfaz web,
> agrega lo mismo en *App Details → Edit → Ignore differences* o usa la opción A.

| Recurso | Detalle |
|---|---|
| Imagen | `registry.k8s.io/hpa-example` (PHP + Apache; cada petición consume CPU, ideal para probar el HPA) |
| Labels / selector | `app: web-app` (el Service y el Deployment usan el mismo selector) |
| Recursos | requests `cpu: 200m, memory: 64Mi` · limits `cpu: 500m, memory: 128Mi` |
| Service | `NodePort` · `port: 80` · `targetPort: 80` · `nodePort: 30080` |
| HPA | `minReplicas: 2` · `maxReplicas: 5` · `averageUtilization: 50` |

---

## Guía paso a paso (Windows + Docker Desktop)

### 0. Requisitos
1. Docker Desktop abierto → **Settings → Kubernetes → Enable Kubernetes** → *Apply & restart*.
2. Comprobar el clúster:
   ```powershell
   kubectl get nodes
   ```
   📸 **Captura 1:** nodo `docker-desktop` en estado `Ready`.

### 1. Instalar Metrics Server (necesario para el HPA)
```powershell
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json -p '[{\"op\":\"add\",\"path\":\"/spec/template/spec/containers/0/args/-\",\"value\":\"--kubelet-insecure-tls\"}]'
kubectl top nodes
```
> En Docker Desktop el parámetro `--kubelet-insecure-tls` es obligatorio porque el kubelet usa un certificado autofirmado.

📸 **Captura 2:** salida de `kubectl top nodes` mostrando CPU y memoria.

### 2. Instalar Argo CD
```powershell
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd -w
```
En equipos con poca RAM se pueden apagar los componentes que no se usan (login externo y notificaciones):
```powershell
kubectl scale deploy argocd-dex-server argocd-notifications-controller -n argocd --replicas=0
```
Esperar a que todos los pods estén `Running`, luego abrir la interfaz web (dejar esta terminal abierta):
```powershell
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
Contraseña inicial del usuario `admin`:
```powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String((kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}")))
```
Entrar a <https://localhost:8080> (aceptar el aviso del certificado) con `admin` / contraseña.

📸 **Captura 3:** pods de Argo CD en `Running` y pantalla de inicio de Argo CD.

### 3. Subir este repositorio a GitHub (público)
El repositorio de este proyecto es `https://github.com/esteban200211/-ARGO-CD-10-P2`.
Para publicarlo desde una copia local:
```powershell
git remote add origin https://github.com/esteban200211/-ARGO-CD-10-P2.git
git push -u origin main
```

📸 **Captura 4:** repositorio en GitHub con la carpeta `k8s/` y los tres YAML.

### 4. Crear la aplicación en Argo CD
**Opción A – con el manifiesto (recomendada):**
```powershell
kubectl apply -f argocd/application.yml
```
**Opción B – desde la interfaz web:** *+ NEW APP*
- Application Name: `web-app` · Project: `default` · Sync Policy: **Automatic** (marcar *Prune Resources* y *Self Heal*)
- Repository URL: `https://github.com/esteban200211/-ARGO-CD-10-P2.git` · Revision: `main` · Path: `k8s`
- Cluster URL: `https://kubernetes.default.svc` · Namespace: `web-app` · marcar *Auto-create namespace*

📸 **Captura 5:** aplicación `web-app` en estado **Synced** y **Healthy**, con el árbol Deployment → ReplicaSet → Pods, Service y HPA.
📸 **Captura 6:** detalle *App Details* mostrando la ruta `k8s` y *Sync Policy: Automated*.

### 5. Verificar los recursos y el acceso a la aplicación
```powershell
kubectl get all -n web-app
kubectl get hpa -n web-app
```
**Comprobar el NodePort** (en Docker Desktop con Kubernetes tipo *kind* el nodo es un contenedor,
así que el puerto 30080 se prueba desde dentro del nodo):
```powershell
docker exec desktop-control-plane curl -s http://localhost:30080
```
Debe responder `OK!`.

**Abrir la aplicación en el navegador de Windows** (dejar la terminal abierta):
```powershell
kubectl port-forward svc/web-app-service -n web-app 30080:80
```
y entrar a <http://localhost:30080>.
> Con Kubernetes en modo *kubeadm* de Docker Desktop o con Minikube (`minikube service web-app-service -n web-app`)
> el NodePort se abre directamente sin `port-forward`.
📸 **Captura 7:** `kubectl get all -n web-app` con 2 pods `Running` y el Service `NodePort 80:30080`.
📸 **Captura 8:** navegador mostrando la respuesta de la aplicación.

### 6. Probar el escalamiento automático (HPA)
Terminal 1 – observar el HPA:
```powershell
kubectl get hpa web-app-hpa -n web-app --watch
```
Terminal 2 – generar carga:
```powershell
kubectl run load-generator -n web-app --rm -i --tty --image=busybox:1.36 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://web-app-service; done"
```
En 1–2 minutos el uso de CPU supera el 50 % y las réplicas suben hasta 5 como máximo.
Detener la carga con `Ctrl + C`; tras ~1–5 minutos las réplicas vuelven a 2.

📸 **Captura 9:** HPA con CPU > 50 % y `REPLICAS` aumentando (3, 4, 5).
📸 **Captura 10:** `kubectl get pods -n web-app` con más de 2 pods.
📸 **Captura 11:** HPA de nuevo en 2 réplicas tras quitar la carga.

### 7. Probar la sincronización automática (GitOps)
Cambiar algo en el repositorio, por ejemplo el `nodePort` o agregar una etiqueta `version: v2` en `k8s/deployment.yml`, luego:
```powershell
git add .
git commit -m "Cambio de prueba para Argo CD"
git push
```
Argo CD revisa el repositorio cada ~3 minutos (o pulsar *Refresh*) y aplica el cambio sin intervención.

📸 **Captura 12:** historial de Argo CD (*History and Rollback*) mostrando el nuevo commit sincronizado automáticamente.

**Prueba de Self Heal (opcional):**
```powershell
kubectl delete service web-app-service -n web-app
```
Argo CD vuelve a crear el Service en segundos. 📸 **Captura 13.**

> Nota: no uses `kubectl scale` para cambiar réplicas; el HPA controla el número de réplicas del Deployment.

---

## Limpieza
```powershell
kubectl delete -f argocd/application.yml
kubectl delete namespace web-app
kubectl delete namespace argocd
```

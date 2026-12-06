# Kubernetes и Argo CD

Учебный Nginx в кластере devops15. Манифесты находятся в k8s/.
После подключения Argo CD изменения отправляются в main.

Проверка:

```bash
kubectl --context k3d-devops15 -n devops-demo get deploy,pods,svc
kubectl --context k3d-devops15 -n devops-demo exec deployment/demo-web -- wget -qO- http://demo-web/
```

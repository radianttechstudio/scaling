Metrics API Server

**Install Metrics API Server**

kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

**Edit Metrics Server Deployment (Important for Kind)**
**Edit deployment:**
kubectl edit deployment metrics-server -n kube-system

**Under the Section**
containers:
- args:

**Add these lines under args::**
- --kubelet-insecure-tls
- --kubelet-preferred-address-types=InternalIP

:wq

**Restart**
kubectl -n kube-system rollout restart deployment metrics-server

**then Verify**
kubectl get pods -n kube-system
kubectl top nodes



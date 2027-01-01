This repo is to test resource creation in eks.

Use the below repo to create the EKS control node and EKS cluster.

```
https://github.com/sridevopsb80/roboshop-eks.git
```

Kubectl commands:

Apply command to create resource:

```yml
kubectl apply -f <yaml_name.yml>
```

Get commands:
```yml
kubectl get ns
kubectl get pods -n <namespace>
kubectl describe pod <pod_name> -n <namespace>
kubectl edit pod <pod_name> -n <namespace>
kubectl get service -n <namespace>
kubectl describe service <service_name> -n <namespace>
kubectl get secret -n <namespace>
kubectl get cm -n <namespace> - get config maps

```

Command to delete resource:

```yml
kubectl delete -f <yaml_name.yml>
```
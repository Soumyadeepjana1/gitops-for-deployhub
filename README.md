# gitops-for-deployhub

GitOps manifests for deploying the Flask website with Argo CD and Kustomize.

## Structure

```
gitops-for-deployhub/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── README.md
```

## Resources

- **Deployment** (`flask-website`): 2 replicas running `soumyadeep7872/flask-website:initial` on port 5000.
- **Service** (`flask-website-service`): `NodePort` exposing port 80 to container port 5000.
- **Kustomization**: Groups the resources under the `argocd-jenkins` namespace.

## Deploy

```bash
kubectl apply -k base
```

ARGOCD
======
1) create the argocd ns
2) kubectl kustomize . --enable-helm | kubectl apply -f -
3) self signed cert for local.lab
4) argocd.local.lab


Prefect
=======
1) create ns prefect
2) prefect.local.lab


KIND Cluster
=======
# create the cluster
kind create cluster --config kind-config-local-lab.yaml

# install nginx ingress
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.13.0/deploy/static/provider/kind/deploy.yaml

# add to hosts file
127.0.0.1 web.local.lab
127.0.0.1 argocd.local.lab
127.0.0.1 prefect.local.lab
